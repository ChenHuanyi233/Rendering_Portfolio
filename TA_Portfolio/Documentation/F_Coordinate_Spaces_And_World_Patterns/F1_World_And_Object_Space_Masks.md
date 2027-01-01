# World Space 与 Object Space：坐标空间和程序化遮罩

**学习范围：Day 25-26**

## 一、实践目的

本阶段主要学习 World Space（世界空间）与 Object Space（物体空间 / 局部空间）的区别，并通过高度遮罩和程序化条纹，理解不同坐标空间对材质效果的影响。

之前制作材质时，主要使用 UV 作为纹理采样坐标。这次开始接触三维空间坐标，理解材质如何根据物体在场景中的位置，或者物体自身的局部位置，生成不同的遮罩效果。

最重要的是理解：**World Space 以整个场景为参考，Object Space 以物体自身的局部坐标系为参考。** 选择不同的坐标空间，会直接影响效果是否跟随物体移动、旋转和缩放。

## 二、Day 25：World Space 与世界高度遮罩

### 1. World Position

World Position 表示当前着色位置在世界空间中的三维坐标，通常包含 X、Y、Z 三个分量。

在 UE5 材质中，可以通过 Absolute World Position 获取当前像素的世界空间位置。

与 UV 不同，World Position 不依赖模型表面的 UV 展开，而是直接使用场景中的世界坐标作为参考。

- X：世界空间中的 X 轴位置。
- Y：世界空间中的 Y 轴位置。
- Z：世界空间中的 Z 轴高度。

因此，如果只提取 World Position 的 Z 分量，就可以根据物体在场景中的高度生成遮罩。

### 2. 世界高度遮罩

核心实现思路：

```hlsl
float Height = WorldPos.z;

float Mask = smoothstep(
    MinHeight,
    MaxHeight,
    Height
);

return Mask;
```

其中：

- `WorldPos.z`：当前像素在世界空间中的高度。
- `MinHeight`：遮罩开始过渡的高度。
- `MaxHeight`：遮罩结束过渡的高度。
- `smoothstep`：在两个高度之间生成平滑的 0-1 过渡。

当高度低于 MinHeight 时，Mask 接近 0；高于 MaxHeight 时，Mask 接近 1；处于两者之间时，Mask 平滑变化。

MinHeight 和 MaxHeight 之间的距离决定了过渡范围。两者距离越大，渐变区域越宽；距离越小，渐变区域越窄。

### 3. 使用 Lerp 控制颜色混合

得到遮罩后，可以使用 Lerp 将两种颜色混合：

```hlsl
float3 FinalColor = lerp(ColorA, ColorB, Mask);
```

Mask 为 0 时显示 ColorA，Mask 为 1 时显示 ColorB，中间值则按照比例混合。

这样就可以实现根据世界高度变化的颜色渐变效果。

### 4. 参数与效果观察

实践中通过调整 MinHeight 和 MaxHeight，观察遮罩的过渡位置和范围。

同时移动模型，观察世界高度遮罩相对于模型表面的变化：

- 沿世界 Z 轴移动时，模型表面对应的 World Position.z 发生变化，因此渐变区域相对于模型会发生变化。
- 沿世界 X、Y 方向移动时，如果遮罩只使用 Z 分量，理论上不会因为这两个方向的移动而改变高度遮罩值。

这说明世界高度遮罩关注的是模型在场景中的实际高度，而不是模型自身的局部高度。

## 三、Day 26：Object Space 与局部程序化遮罩

### 1. Object Space / Local Space

Object Space 是以物体自身的局部坐标系作为参考的空间。

它与 World Space 最大的区别是参考原点和坐标轴不同：

- World Space：整个场景共用世界坐标系。
- Object Space：每个物体都有自己的局部坐标系。

物体的局部坐标原点通常由模型 Pivot 决定，不一定在几何体中心。

对于同一个模型表面点：

- 物体移动时，它的局部坐标可以保持不变，但世界坐标会发生变化。
- 物体旋转时，它的局部坐标仍然保持原有含义，而局部坐标系会随物体一起旋转。
- 物体缩放时，局部坐标值通常不变，但对应到世界空间的实际尺寸会发生变化。

因此，使用 Object Space 制作的程序化效果通常能够跟随物体自身的变换。

### 2. World Space 转换为 Object Space

在材质中，可以通过 TransformPosition 将位置从 World Space 转换到 Local Space。

实践中使用的转换方向为：

- Source：World
- Destination：Local

这里需要区分两个节点：

- TransformPosition：用于位置坐标转换，需要考虑坐标原点的变化。
- TransformVector：用于方向向量转换，不包含位置平移的影响。

因为位置和方向向量的含义不同，所以不能随意将两个节点互换。

### 3. 局部高度遮罩

将 Day25 的世界高度遮罩改为使用 Local Position 的 Z 分量：

```hlsl
float Height = LocalPos.z;

float Mask = smoothstep(
    MinHeight,
    MaxHeight,
    Height
);

return Mask;
```

与 World Space 版本相比，主要变化是坐标来源不同。

World Space 使用世界高度，Object Space 使用物体自身的局部高度。

因此，局部高度遮罩不会因为物体整体移动而改变其在模型表面上的分布；当物体旋转时，遮罩方向也会跟随局部坐标系一起旋转。

### 4. 使用 frac 和 step 构造局部条纹

在局部高度的基础上，可以进一步制作周期性程序化条纹：

```hlsl
float Pattern = frac(Height * Frequency);

float Mask = step(0.5, Pattern);

return Mask;
```

实现过程：

1. 使用 LocalPos.z 获取局部高度。
2. 乘以 Frequency 控制坐标变化频率。
3. 使用 frac 将连续数值转换为重复的 0-1 周期。
4. 使用 step 在指定阈值处生成黑白遮罩。

Frequency 越大，单位局部高度内产生的重复周期越多，条纹也就越密集。

### 5. 使用 smoothstep 制作柔和条纹

```hlsl
float Pattern = frac(Height * Frequency);

float Mask = smoothstep(0.45, 0.55, Pattern);

return Mask;
```

与 step 直接产生硬边界不同，smoothstep 会在 0.45 到 0.55 之间生成平滑过渡。

因此，可以通过调整两个边界值控制条纹边缘的过渡宽度。

### 6. 参数与效果观察

实践中通过调整 Frequency，观察局部条纹的重复密度和分布。

同时对模型进行移动、旋转和缩放，观察局部程序化图案与模型之间的关系。

与世界空间高度遮罩相比，局部空间条纹会跟随模型自身的坐标系，不会固定在场景中的某个世界高度上。

## 四、World Space 与 Object Space 对比

| 对比内容 | World Space | Object Space |
|---|---|---|
| 参考坐标系 | 整个场景 | 物体自身 |
| 坐标原点 | 世界原点 | 物体 Pivot |
| 物体移动 | 世界坐标随位置改变 | 对应局部坐标保持不变 |
| 物体旋转 | 世界坐标轴方向不随物体旋转 | 局部坐标系随物体旋转 |
| 物体缩放 | 世界空间中的实际位置随变换改变 | 局部坐标值通常保持原有含义 |

### 如何选择坐标空间

- 如果希望效果统一依赖场景中的位置，例如世界高度渐变、场景统一高度遮罩，可以优先考虑 World Space。
- 如果希望效果跟随模型自身，例如局部条纹、模型上的局部渐变，可以优先考虑 Object Space。
- 如果效果主要依赖模型表面的纹理映射位置，则可以使用 UV。

## 五、实践总结

这两天最重要的收获是理解了坐标空间会影响材质效果的参考对象。

之前制作 UV 遮罩时，主要考虑的是模型表面上的二维坐标变化；现在使用 World Position 和 Local Position 后，可以根据三维空间中的位置关系生成遮罩。

World Space 更适合与整个场景的位置关系相关的效果，而 Object Space 更适合与模型自身结构和方向相关的效果。

通过世界高度遮罩、局部高度遮罩和局部程序化条纹的实践，进一步理解了坐标转换、遮罩生成和程序化图案之间的关系。

