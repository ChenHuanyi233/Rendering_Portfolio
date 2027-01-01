# World Space Planar Projection 与程序化网格

**学习范围：Day 27**

## 一、实践目的

本阶段主要学习 World Space Planar Projection（世界空间平面投影），以及如何利用世界坐标构造重复的程序化网格。

在前面 Day25-26 中，已经学习了 World Space 和 Object Space 的区别，以及如何根据不同坐标空间生成高度遮罩和局部条纹。

这一天进一步使用 World Position 的不同分量构造二维坐标，并通过 frac、min、step 和 smoothstep 等函数制作重复网格。

核心思路是：**从三维世界坐标中选取两个分量，得到二维投影坐标，再利用数学运算生成重复图案。**

## 二、World Space Planar Projection

### 1. 平面投影的基本原理

World Position 是一个 float3，包含 X、Y、Z 三个分量。

如果从中选取两个分量，就可以得到一个 float2，作为二维图案的坐标来源。

常见的三种投影方式：

| 投影平面 | 使用坐标 | 投影方向 |
|---|---|---|
| XY | `WorldPos.xy` | 沿 Z 轴投影 |
| XZ | `WorldPos.xz` | 沿 Y 轴投影 |
| YZ | `WorldPos.yz` | 沿 X 轴投影 |

例如：

```hlsl
float2 UV = WorldPos.xy;
```

这里并不是使用模型原本的 UV，而是直接使用世界空间中的 X、Y 坐标作为二维投影坐标。

因此，图案不再依赖模型的 UV 展开，而是由模型在世界空间中的位置决定。

### 2. 不同投影平面的效果

- XY 投影：适合观察水平面上的二维图案，例如地面网格。
- XZ 投影：使用世界 X、Z 坐标生成图案。
- YZ 投影：使用世界 Y、Z 坐标生成图案。

投影到不同朝向的表面时，最终可见图案也会不同。

例如，使用 WorldPos.xy 时，如果某个表面的 X 或 Y 坐标变化很小，投影图案在该表面上就可能表现为单方向的条纹，而不是完整的二维网格。

需要注意：WorldPos.xy 并不意味着只能投影到 XY 平面上的模型。它可以作用于任意表面，只是最终图案取决于该表面上 X、Y 坐标的变化情况。

另外，WorldPos.xy 与模型 UV 并不相同：

- UV 是模型表面的二维纹理坐标。
- WorldPos.xy 是世界空间位置的两个分量。

因此，即使模型 UV 展开不同，只要世界位置相同，基于 WorldPos.xy 计算的投影坐标就可以保持一致。

## 三、使用 World Space 构造重复网格

### 1. 基础坐标与重复周期

首先获取二维世界空间坐标：

```hlsl
float2 Coord = WorldPos.xy * Frequency;
```

Frequency 用于控制坐标变化的频率。

Frequency 越大，坐标变化越快，单位世界距离内产生的重复图案越多，网格也越密集。

然后使用 frac 将坐标转换为重复的 0-1 周期：

```hlsl
float2 F = frac(Coord);
```

frac 会分别处理两个坐标分量，使其在每个整数周期内重复。

这样就得到了一个不断重复的二维网格单元坐标。

### 2. 使用 min 计算到网格边界的距离

接下来是整个网格算法中比较关键的部分：

```hlsl
float2 GridDist = min(F, 1.0 - F);
```

这里的 min 是逐分量运算。

对于 F 的每个分量：

- `F` 表示当前坐标距离周期起点的距离。
- `1.0 - F` 表示当前坐标距离周期终点的距离。
- `min(F, 1.0 - F)` 则取距离两侧边界中较近的一个。

因此，GridDist.x 和 GridDist.y 分别表示当前点在 X、Y 两个方向上距离最近网格边界的距离。

再使用：

```hlsl
float DistToLine = min(GridDist.x, GridDist.y);
```

取两个方向中更小的距离，也就是当前点距离最近一条网格线的距离。

这里需要区分两次 min 的作用：

1. 第一次 min：分别计算 X、Y 两个方向距离最近边界的距离。
2. 第二次 min：从两个方向中选择距离更近的那一条网格线。

### 3. 使用 step 生成硬边界网格

```hlsl
float Mask = 1.0 - step(LineWidth, DistToLine);

return Mask;
```

step 根据 LineWidth 和 DistToLine 的大小关系生成 0 或 1。

- 当 DistToLine 小于 LineWidth 时，step 输出 0，最终 Mask 为 1，显示网格线。
- 当 DistToLine 大于或等于 LineWidth 时，step 输出 1，最终 Mask 为 0，隐藏网格线。

这样就得到了重复分布的黑白网格遮罩。

## 四、参数与效果观察

### 1. Frequency

Frequency 控制世界空间中网格的重复密度。

实践中测试过：

- Frequency = 0.05
- Frequency = 0.02

调整后可以观察到网格的疏密变化。

Frequency 越大，单位世界距离内重复次数越多；Frequency 越小，网格间距越大。

### 2. LineWidth

LineWidth 控制网格线在经过 Frequency 缩放后的坐标空间中的宽度。

实践中测试过：

- LineWidth = 0.01
- LineWidth = 0.05
- LineWidth = 0.1

LineWidth 越大，满足网格线遮罩条件的区域越宽，最终看到的网格线也越粗。

由于 LineWidth 是在乘以 Frequency 之后的坐标空间中使用的，因此它对应的世界空间宽度会受到 Frequency 影响。

在较小线宽的情况下，可以近似理解为：

\[
\text{世界空间线宽}\approx
\frac{\text{LineWidth}}{\text{Frequency}}
\]

### 3. Softness

在 step 的基础上，可以使用 smoothstep 制作柔和边缘：

```hlsl
float Mask = 1.0 - smoothstep(
    LineWidth,
    LineWidth + Softness,
    DistToLine
);

return Mask;
```

其中：

- LineWidth：网格线主要宽度的边界。
- Softness：额外增加的边缘过渡范围。

Softness 越大，网格线边缘过渡越宽，遮罩从 1 到 0 的变化也越平滑。

实践中测试过不同的 Softness 数值，例如 0.05、0.2、0.1，并观察网格边缘的变化。

## 五、World Space 与 Object Space 网格对比

Day27 还结合前两天的知识，对世界空间和物体空间下的图案进行了对比。

### World Space 网格

使用 World Position 生成投影坐标：

```hlsl
float2 Coord = WorldPos.xy * Frequency;
```

图案以世界坐标为参考，因此在物体移动或旋转时，图案不会作为物体自身的局部图案一起移动和旋转。

从模型表面观察时，图案可能表现为相对模型滑动或变化。

### Object Space 网格

如果改用 Local Position 的两个分量构造网格，图案就会以物体自身的局部坐标为参考。

因此，物体移动和旋转时，图案会跟随物体自身的坐标系。

这与前面 Day25-26 的高度遮罩和局部条纹原理一致，只是这次将坐标空间应用到了二维平面投影和网格生成中。

## 六、实践总结

这一天主要学习了如何从三维世界坐标中提取两个分量，构造二维投影坐标，并通过 frac、min、step 和 smoothstep 生成重复网格。

其中，最初比较难理解的是 min 的作用。通过拆分两次 min 的计算过程，可以明确：

- 第一次 min 是计算每个方向距离最近周期边界的距离。
- 第二次 min 是选择距离最近网格线的方向。
- 最后通过 step 判断当前点是否位于网格线范围内。

经过实践，已经能够独立构造世界空间网格，并解释 Frequency、LineWidth 等主要参数的作用，也能够结合 World Space 和 Object Space 的区别选择坐标空间。

本阶段进一步串联了前面学习的坐标空间、程序化遮罩和周期性函数，为之后制作更复杂的世界空间材质效果打下基础。

