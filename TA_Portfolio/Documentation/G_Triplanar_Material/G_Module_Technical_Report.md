# UE5 HLSL 三平面纹理映射材质的实现与参数化

## 一、实践目的

本模块围绕 HLSL Custom Node 实现三平面纹理映射（Triplanar Mapping），从基础的三方向投影与法线权重混合开始，逐步扩展到实际纹理采样、颜色混合和材质参数化控制，最终完成一个可以应用于不同模型的三平面纹理材质。

此前的单平面投影只能在特定朝向的表面上获得比较理想的结果。例如，使用 `WorldPos.xy` 时，垂直于 Z 轴方向的表面表现较好，但其他朝向的表面可能出现纹理拉伸或投影不符合预期的问题。

三平面映射通过同时计算 YZ、XZ、XY 三个方向的投影结果，再根据表面法线计算对应权重，使不同朝向的表面主要使用更合适的投影方向，从而减少单一投影带来的问题。

本模块主要完成以下内容：

- 理解三平面投影的基本原理和三个方向的坐标构建方式。
- 使用世界空间法线计算三个方向的混合权重。
- 使用 HLSL 分别生成三个方向的程序化网格和纹理采样结果。
- 实现三方向遮罩与纹理颜色的加权混合。
- 理解 Frequency、BlendSharpness、Tint 和 Contrast 等参数对最终材质的影响。
- 创建 Material Instance，实现材质参数的独立调整。
- 在 Cube、Sphere 和斜面等不同模型上验证材质表现。

## 二、整体实现思路

整个三平面材质的实现可以分为四个主要部分：

1. **构建三个方向的投影坐标**

   使用 Absolute World Position 获取世界空间位置，分别选取 YZ、XZ、XY 坐标分量，构建三个方向的二维投影坐标。

2. **计算法线混合权重**

   使用 PixelNormalWS 获取世界空间法线，根据法线 XYZ 分量计算三个投影方向的权重，并通过 BlendSharpness 调整权重的集中程度。

3. **生成投影结果并进行混合**

   Day28 使用三个方向的程序化网格遮罩验证投影和权重混合；Day29 将网格遮罩替换为实际纹理采样结果，再按照法线权重混合三个方向的颜色。

4. **材质参数化**

   Day30 在最终颜色上增加 Tint 和 Contrast 控制，并通过 Material Instance 调整材质参数，验证材质在不同模型上的适用情况。

## 三、三平面投影与法线权重混合

### 1. 三个方向的投影坐标

使用 Absolute World Position 获取世界空间位置，从中选取两个坐标分量，构建三个方向的二维投影坐标。

| 投影方向 | 使用的坐标 | 对应投影平面 |
|---|---|---|
| X 方向 | `WorldPos.yz` | YZ 平面 |
| Y 方向 | `WorldPos.xz` | XZ 平面 |
| Z 方向 | `WorldPos.xy` | XY 平面 |

这里的投影方向指被忽略的坐标轴方向。例如，X 方向投影使用 Y、Z 两个坐标分量，因此沿 X 轴方向进行投影。

单一投影方向无法同时适应模型上所有朝向不同的表面。三个方向分别计算，可以让不同朝向的表面都有对应的投影结果。

### 2. 根据法线计算投影权重

本次使用 PixelNormalWS 获取世界空间法线，并根据法线方向分配三个投影方向的权重。

```hlsl
float3 N = normalize(WorldNormal);

float3 Weights = abs(N);

Weights = pow(Weights, BlendSharpness);

Weights /= max(
    Weights.x + Weights.y + Weights.z,
    0.0001
);
```

各部分的作用：

- `normalize()`：将法线归一化，使其长度为 1。
- `abs()`：取法线各分量的绝对值，使同一轴向的正负方向使用相同的权重计算方式。
- `pow()`：通过 BlendSharpness 调整权重分布，让主要投影方向更加突出。
- 归一化：将三个权重的总和调整为 1，使它们可以作为混合比例使用。
- `max(..., 0.0001)`：为分母设置一个最小值，避免除零或分母过小的问题。

例如：

- 表面法线主要朝向 X 轴时，X 方向投影获得较高权重。
- 表面法线主要朝向 Y 轴时，Y 方向投影获得较高权重。
- 表面法线主要朝向 Z 轴时，Z 方向投影获得较高权重。

这里需要注意，世界空间位置和世界空间法线应当处于一致的坐标空间，才能正确对应三个投影方向。

### 3. BlendSharpness 对权重的影响

BlendSharpness 用于控制三个方向之间的权重分布。

本次对比了 1、2、4、8 四个数值：

- 数值较小时，多个投影方向参与混合的区域通常更宽。
- 数值增大时，主要投影方向的权重更加突出，过渡区域通常变窄。
- 数值过大时，不同投影方向之间的交界可能变得更加明显。

从实践结果可以看到，随着 BlendSharpness 增大，投影结果逐渐集中到主要方向。不过，它并不能保证完全消除不同投影之间的重叠、接缝或残影。

因此，BlendSharpness 并不是越大越好，需要结合模型形状和表面朝向观察最终效果。

## 四、三平面程序化网格的实现

Day28 首先使用程序化网格验证三个方向的投影坐标和法线权重是否正常工作。

### 1. 单方向网格遮罩

单个方向的网格生成过程：

```hlsl
float2 F = frac(Coord);

float2 GridDist = min(F, 1.0 - F);

float DistToLine = min(GridDist.x, GridDist.y);

float Mask = 1.0 - smoothstep(
    LineWidth,
    LineWidth + Softness,
    DistToLine
);
```

主要步骤：

- `frac()` 提取坐标的小数部分，形成重复的周期。
- `min(F, 1.0 - F)` 计算当前位置到周期边界的距离。
- 取两个方向中的较小值，得到当前位置到最近网格线的距离。
- 使用 `smoothstep()` 控制网格线边缘的过渡。
- 使用 `1.0 - smoothstep()` 得到网格线区域的遮罩。

三个方向分别生成 `Mask_X`、`Mask_Y` 和 `Mask_Z`。

### 2. 三方向网格混合

```hlsl
float FinalMask =
    Mask_X * Weights.x +
    Mask_Y * Weights.y +
    Mask_Z * Weights.z;

return FinalMask;
```

三个方向的网格不再简单地叠加，而是根据表面法线决定各自对最终结果的影响。

通过 Cube 和 Sphere 观察最终效果，可以发现：

- Cube 的大部分表面法线接近 X、Y、Z 主轴方向，对应投影通常占据主要权重，因此网格表现比较清晰。
- Sphere 的表面法线连续变化，三个方向会在不同区域共同参与混合，因此部分区域可能出现重叠或残影。

这一步验证了三方向投影和法线权重混合的基本思路，为后续实际纹理采样打下基础。

## 五、三平面纹理采样与颜色混合

Day29 在 Day28 的基础上，将三个方向的程序化网格遮罩替换为实际纹理采样结果，实现完整的 Triplanar Mapping 材质。

### 1. Texture Object 与纹理采样

本次使用 Texture Object 节点提供纹理资源，并将其连接到 Custom Node 的 Texture2D 输入。

在 HLSL 中使用 UE 提供的 `Texture2DSample()` 进行纹理采样：

```hlsl
Texture2DSample(MyTexture, MyTextureSampler, UV_X)
```

其中：

- `MyTexture`：传入的纹理资源。
- `MyTextureSampler`：对应的纹理采样器。
- `UV_X`：用于读取纹理的二维坐标。

纹理采样根据 UV 坐标读取对应位置的纹理数据，因此投影坐标的变化会影响纹理在物体表面的显示位置和重复密度。

### 2. 三个方向的纹理采样

使用世界空间位置分别构建三个方向的投影坐标：

```hlsl
float2 UV_X = WorldPos.yz * Frequency;
float2 UV_Y = WorldPos.xz * Frequency;
float2 UV_Z = WorldPos.xy * Frequency;
```

随后使用同一张纹理进行三次采样：

```hlsl
float4 ColorX = Texture2DSample(
    MyTexture,
    MyTextureSampler,
    UV_X
);

float4 ColorY = Texture2DSample(
    MyTexture,
    MyTextureSampler,
    UV_Y
);

float4 ColorZ = Texture2DSample(
    MyTexture,
    MyTextureSampler,
    UV_Z
);
```

为了观察每个方向的单独表现，可以暂时将输出改成：

```hlsl
return ColorX;
```

或：

```hlsl
return ColorY;
```

```hlsl
return ColorZ;
```

通过分别输出三个方向，可以观察到单一投影只适合观察法线接近对应投影轴向的表面。在其他朝向的表面上，投影坐标可能缺少一个方向上的变化，导致纹理出现拉伸，甚至呈现条纹。

这也是需要将三个方向的投影进行权重混合的原因。

### 3. 三方向纹理颜色混合

沿用 Day28 的法线权重计算：

```hlsl
float3 N = normalize(WorldNormal);

float3 Weights = pow(
    abs(N),
    BlendSharpness
);

Weights /= max(
    Weights.x + Weights.y + Weights.z,
    0.0001
);
```

与 Day28 不同的是，本次混合的对象从程序化网格遮罩变成了三个方向采样得到的纹理颜色。

最终颜色计算：

```hlsl
float3 FinalColor =
    ColorX.rgb * Weights.x +
    ColorY.rgb * Weights.y +
    ColorZ.rgb * Weights.z;

return FinalColor;
```

通过这种方式，表面法线所对应的主要投影方向会占据更大的权重，其他方向则参与过渡，从而减少单一投影在不同朝向表面上的拉伸问题。

### 4. Frequency 对纹理密度的影响

Frequency 用于控制世界空间投影坐标的缩放程度，也就是纹理在物体表面的重复密度。

- Frequency 增大：纹理重复更密集，单个纹理图案占据的空间范围更小。
- Frequency 减小：纹理重复更稀疏，单个纹理图案占据的空间范围更大。

本次使用的 Frequency 为 0.005。

由于 Absolute World Position 使用世界空间距离单位，Frequency 需要结合实际场景尺度和纹理大小进行调整。

Frequency 过大时，纹理细节还可能受到采样和 Mipmap 过滤影响，视觉上不容易分辨。

## 六、材质参数化与 Material Instance

Day30 在完成三平面纹理采样和颜色混合后，进一步增加 Tint 和 Contrast 控制，并通过 Material Instance 实现参数化调整。

### 1. Tint 颜色调整

Tint 用于调整纹理的整体色调。

其基本思路是将原始纹理颜色与 TintColor 相乘：

```hlsl
float3 TintResult = TextureColor * TintColor;
```

其中：

- 白色 Tint：基本保留原始纹理颜色。
- 黑色 Tint：会使纹理颜色接近黑色。
- 其他颜色：改变纹理整体色调。

需要注意，Tint 并不是直接将纹理替换为指定颜色，而是将原始纹理颜色与 TintColor 相乘，因此最终结果仍然受到原始纹理颜色分布的影响。

### 2. Contrast 对比度调整

Contrast 用于调整纹理颜色相对于 0.5 中点的偏离程度。

本次采用围绕 0.5 调整对比度的常见计算方式：

```hlsl
float3 ContrastColor =
    (TextureColor - 0.5) * Contrast + 0.5;
```

计算过程：

1. 减去 0.5，将颜色值转换为相对于中点的偏移。
2. 乘以 Contrast，调整颜色偏离中点的程度。
3. 加回 0.5，将颜色值恢复到原本的数值区间。

参数变化：

- Contrast 小于 1：颜色值向 0.5 靠近，对比度降低。
- Contrast 等于 1：保持原始颜色。
- Contrast 大于 1：颜色值远离 0.5，对比度提高。

其中，原本高于 0.5 的颜色会进一步提高，低于 0.5 的颜色则会进一步降低。

为了将结果限制在 0–1 范围内，可以使用：

```hlsl
ContrastColor = saturate(ContrastColor);
```

`saturate()` 会将超出范围的数值截断到 0 或 1，但它不会修正对比度计算本身。Contrast 过高时，仍然可能出现高光或暗部细节丢失的问题。

### 3. Material 与 Material Instance

Material 负责定义材质内部的节点结构、HLSL 计算逻辑和可调整参数。

Material Instance 则继承父材质的内部逻辑，可以直接调整父材质中已经暴露出来的参数，而不需要重新修改 HLSL 代码或节点结构。

本次创建的可调整参数包括：

- TintColor：控制纹理整体色调。
- Contrast：控制纹理对比度。
- Frequency：控制纹理重复密度。
- BlendSharpness：控制三个方向之间的权重集中程度。

通过 Material Instance，可以在保留同一套三平面映射逻辑的情况下，快速获得不同的材质表现。

## 七、不同模型上的效果验证

为了观察材质在不同表面形状上的适用情况，本次使用 Cube、Sphere 和斜面进行验证。

### 1. Cube

Cube 的大部分平面法线接近 X、Y、Z 主轴方向，因此对应方向的投影通常占据主要权重。

纹理在各个面上的表现比较清晰，Frequency 和 BlendSharpness 都可以正常调整。面与面交界处仍然可能受到法线插值和权重变化的影响。

### 2. Sphere

Sphere 的表面法线会随着表面位置不断变化，因此三个方向的投影会持续参与混合。

可以观察到部分区域存在不明显的方向过渡痕迹。增大 BlendSharpness 后，主要投影方向更加突出，过渡区域通常变窄，但不能保证完全消除所有混合痕迹。

### 3. 斜面

斜面上的法线通常不会完全对齐某一个坐标轴，因此多个方向的投影会同时参与混合。

投影交界和过渡痕迹与表面朝向有关。调整 BlendSharpness 后，主要投影方向的权重会发生变化，过渡区域也会相应改变。

### 4. UV Mapping 与 Triplanar Mapping 对比

**UV Mapping**

纹理坐标来自模型自身的 UV。物体移动或旋转时，纹理随物体一起移动，纹理在物体表面的位置保持不变。

**Triplanar Mapping**

本次使用世界空间位置作为投影坐标，纹理固定在世界空间中。物体移动或旋转时，物体表面会经过不同的世界空间纹理区域，因此视觉上会呈现纹理在物体表面移动的效果。

三平面映射不需要依赖模型自身的 UV 坐标，但仍然可能存在投影过渡、纹理拉伸等问题。

## 八、实践总结

本模块从三平面程序化网格开始，逐步完成了三方向纹理采样、法线权重混合和材质参数化，最终实现了一个可以应用于不同模型的 HLSL 三平面纹理材质。

通过 Day28 的实践，我将之前学习的世界空间坐标、法线和 HLSL 遮罩计算结合起来，理解了三平面投影的基本原理：先分别计算三个方向的投影结果，再根据表面法线判断哪个方向更适合当前表面，最后使用权重将三个结果混合起来。

Day29 将程序化网格扩展为实际纹理采样。通过分别输出 ColorX、ColorY 和 ColorZ，观察了单方向投影在不同朝向表面上的表现，也进一步理解了为什么需要使用三个方向的投影进行混合。

Day30 则在完整材质上增加 Tint 和 Contrast 控制，并通过 Material Instance 实现参数化调整。在 Cube、Sphere 和斜面上进行验证后，进一步理解了同一套材质逻辑如何通过参数适应不同模型。

通过这次实践，我掌握了以下内容：

- 使用世界空间位置构建三个方向的二维投影坐标。
- 根据世界空间法线计算三平面投影权重。
- 使用 `abs()`、`pow()` 和归一化调整权重分布。
- 使用 HLSL Custom Node 完成三个方向的程序化网格生成与混合。
- 使用 Texture Object 和 `Texture2DSample()` 完成三个方向的纹理采样。
- 根据法线权重混合三个方向的纹理颜色。
- 使用 Frequency 和 BlendSharpness 控制纹理密度与投影过渡。
- 使用 Tint 和 Contrast 调整纹理颜色表现。
- 创建 Material Instance，实现材质参数的独立调整。
- 理解 UV Mapping 与世界空间 Triplanar Mapping 的区别。

这次实践让我对三平面映射从坐标构建、权重计算到纹理采样和参数化控制有了完整的认识，也进一步熟悉了如何将之前学习的 HLSL 基础运用到一个相对完整的材质效果中。
