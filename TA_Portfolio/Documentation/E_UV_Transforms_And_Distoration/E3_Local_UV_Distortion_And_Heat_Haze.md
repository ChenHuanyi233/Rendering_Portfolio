# E3 — 局部 UV 扭曲与热扰动效果

**对应学习内容：Day 24**  
**技术方向：UE5 Material / HLSL / Local UV Distortion / Heat Haze**

## 一、实践目的

本次实践主要学习如何将之前的 UV 扭曲与局部遮罩结合，让 UV 扰动只发生在指定区域内，而不是影响整个材质表面。

之前 Day 22-23 已经学习了如何通过 Sin、Frequency、Speed 和 Amplitude 构造单轴、双轴以及多重波形扭曲。本次则是在这些基础上加入一个局部范围遮罩，通过遮罩控制 UV 偏移的强度和影响区域，最终独立构造局部热扰动效果。

这次实践主要包含三个部分：

1. 使用 UV 和 Center 计算径向距离，构造局部圆形遮罩。
2. 使用 Sin 构造两个方向的波形偏移。
3. 将偏移与局部遮罩相乘，让扭曲只在指定区域内发生。

## 二、构造局部径向遮罩

### 2.1 计算相对位置与距离

首先，需要确定局部扭曲发生的位置和范围。

```hlsl
float2 P = UV - Center;
float Dist = length(P);
```

这里：

- `UV`：当前像素的 UV 坐标。
- `Center`：局部效果的中心位置。
- `P`：当前 UV 相对于 Center 的偏移向量。
- `Dist`：当前像素到 Center 的直线距离。

其中，P 保留了相对位置和方向信息，而 Dist 只保留距离大小。

通过这种方式，可以判断当前像素距离局部效果中心有多远。

### 2.2 构造圆形范围遮罩

得到距离后，使用 SmoothStep 构造一个中心为 1、边缘逐渐衰减的圆形遮罩：

```hlsl
float Mask = 1.0 - smoothstep(
    Radius,
    Radius + EdgeSoftness,
    Dist
);

return Mask;
```

参数作用：

- `Radius`：控制局部遮罩的主要范围。
- `EdgeSoftness`：控制边缘过渡的宽度。

当 Dist 小于 Radius 时，Mask 保持为 1；当 Dist 进入 Radius 到 Radius + EdgeSoftness 的范围时，Mask 逐渐从 1 过渡到 0；超过这个范围后，Mask 为 0。

这里的 `1.0 - smoothstep()` 是为了反转原本由 0 向 1 增长的 SmoothStep 结果，使圆形内部为高值，外部为低值。

通过调整 Center、Radius 和 EdgeSoftness，就可以控制局部遮罩的位置、范围和边缘柔和程度。

## 三、构造双轴 UV 波形扭曲

### 3.1 计算两个方向的波形

在 Day 22-23 中，已经学习了如何使用 Sin 构造 UV 扰动。本次继续使用两个不同方向的波形：

```hlsl
float WaveX = sin(UV.y * Frequency + Time * Speed);
float WaveY = sin(UV.x * Frequency + Time * Speed);
```

这里：

- `WaveX`：根据 UV.y 计算，用于控制 U 方向的偏移。
- `WaveY`：根据 UV.x 计算，用于控制 V 方向的偏移。
- `Frequency`：控制空间波形的密度。
- `Time`：让波形随时间变化。
- `Speed`：控制波形随时间变化的速度。

两个波形分别根据不同的 UV 分量计算，因此能够在两个方向上产生不同的偏移。

### 3.2 组合成二维偏移

将两个波形分别乘以对应的振幅，组合成一个 float2：

```hlsl
float2 Offset = float2(
    WaveX * AmplitudeX,
    WaveY * AmplitudeY
);
```

其中：

- `AmplitudeX`：控制 U 方向采样坐标的偏移幅度。
- `AmplitudeY`：控制 V 方向采样坐标的偏移幅度。

两个振幅可以分别调整，因此不需要让两个方向的扭曲强度保持一致。

需要注意，这里控制的是 UV 采样坐标的偏移，不是直接控制纹理在画面中的移动方向。最终视觉效果还会受到纹理采样方向的影响。

## 四、将局部遮罩与 UV 扰动结合

### 4.1 使用 Mask 控制偏移强度

如果直接将 Offset 加到 UV 上，整个材质表面都会发生扭曲。

为了让扭曲只发生在指定范围内，可以将 Offset 与前面计算的 Mask 相乘：

```hlsl
float2 NewUV = UV + Offset * Mask;

return NewUV;
```

这是本次实践中最关键的部分。

Mask 不再只是用于颜色混合，而是直接控制 UV 偏移的强度：

| Mask | UV 扰动表现 |
|---|---|
| 0 | 不发生扰动，NewUV = UV |
| 0.5 | 使用一半的偏移幅度 |
| 1 | 使用完整的偏移幅度 |

因此，局部遮罩可以控制扰动从中心到边缘逐渐减弱，让效果自然地过渡到未受影响的区域。

### 4.2 完整计算流程

将前面的计算组合起来：

```hlsl
// 1. Calculate local radial mask
float2 P = UV - Center;
float Dist = length(P);

float Mask = 1.0 - smoothstep(
    Radius,
    Radius + EdgeSoftness,
    Dist
);

// 2. Calculate two-axis waves
float WaveX = sin(UV.y * Frequency + Time * Speed);
float WaveY = sin(UV.x * Frequency + Time * Speed);

// 3. Build UV offset
float2 Offset = float2(
    WaveX * AmplitudeX,
    WaveY * AmplitudeY
);

// 4. Apply local mask
float2 NewUV = UV + Offset * Mask;

return NewUV;
```

整个过程可以分成四步：

1. 根据 UV 和 Center 计算距离，得到局部遮罩。
2. 使用 Sin 计算两个方向的波形。
3. 将波形与对应的 Amplitude 组合成二维偏移。
4. 使用 Mask 控制偏移强度，并将偏移加到原始 UV 上。

这样就实现了一个只在指定区域内发生的双轴 UV 扭曲效果。

## 五、热扰动效果的实现与参数观察

### 5.1 从局部扭曲到热扰动

本次实践中，我独立推导并完成了局部热扰动效果。

实现思路并不是直接制作一个完整的热扰动材质，而是先拆分成几个能够独立理解的部分：

- 使用 Center、Radius 和 EdgeSoftness 确定扰动区域。
- 使用 Sin 和 Time 构造持续变化的波形。
- 使用 AmplitudeX 和 AmplitudeY 控制两个方向的偏移幅度。
- 使用 Mask 限制扰动区域，让扭曲从中心向边缘逐渐减弱。

最终通过改变 UV 采样坐标，让原本的纹理产生局部波动和扭曲，从而形成类似热空气扰动的视觉表现。

### 5.2 关键参数观察

| 参数 | 主要影响 | 实践中的理解 |
|---|---|---|
| Center | 扰动位置 | 控制局部效果发生在哪里 |
| Radius | 扰动范围 | 控制局部遮罩的主要范围 |
| EdgeSoftness | 遮罩边缘 | 控制扰动从中心向外减弱的过渡 |
| Frequency | 波形密度 | 控制波形在空间中的疏密 |
| Speed | 时间变化 | 控制波形随时间变化的速度 |
| AmplitudeX | U 方向偏移 | 控制水平方向采样坐标的扰动幅度 |
| AmplitudeY | V 方向偏移 | 控制垂直方向采样坐标的扰动幅度 |

在实际调整时，我发现 AmplitudeX、AmplitudeY 和 Frequency 对最终视觉效果的影响比较明显。

Amplitude 决定纹理被扰动的程度，Frequency 决定扰动的空间变化密度。两者需要配合调整，才能得到合适的波动效果。

## 六、性能与实现上的思考

这次实践还需要注意一个容易产生误解的地方：使用 Mask 限制 UV 扰动区域，并不代表遮罩外的像素就完全不执行波形计算。

在当前代码中，WaveX、WaveY 和 Offset 都是在计算 Mask 后独立计算的，最后才通过 `Offset * Mask` 控制实际偏移量。

因此：

- Mask 为 0 时，最终 UV 不发生偏移。
- 但波形计算本身仍然可能执行。
- 局部遮罩限制的是实际偏移结果，不会自动跳过遮罩外的 HLSL 运算。

另外，UV 扰动主要改变纹理采样坐标，并不意味着自动增加或减少纹理采样次数。实际性能还需要结合最终编译出的 Shader 和材质使用情况进行分析。

## 七、实践总结

本次实践让我将之前学习的 UV 波形扭曲与局部遮罩结合起来，完成了一个局部热扰动效果。

相比之前的全局 UV 扭曲，这次最大的变化是开始使用 Mask 控制偏移本身，而不只是控制最终颜色。

这次实践主要掌握了：

1. 使用 UV - Center 和 length() 构造径向距离。
2. 使用 SmoothStep 构造具有柔和边缘的局部遮罩。
3. 使用两个 Sin 波形构造双轴 UV 偏移。
4. 使用 AmplitudeX 和 AmplitudeY 分别控制两个方向的扰动幅度。
5. 使用 Offset * Mask 控制局部扰动范围和强度。

其中，我认为最重要的是理解：

```hlsl
float2 NewUV = UV + Offset * Mask;
```

这行代码将空间范围遮罩与 UV 坐标扰动结合起来，使原本作用于整个材质的扭曲变成了局部效果。

通过 Day 21-24 的学习，我已经从基础 UV 平移、缩放和旋转，逐渐过渡到动态波形扭曲和局部扰动，为后续更复杂的程序化材质效果打下了基础。

