# D3 — HLSL 雷达扫描效果：从遮罩构造到综合实现

**学习范围：Day 20**  
**实践环境：Unreal Engine 5.4.4 / Material Custom Node**

## 一、实践目的

在 Day 16-19 已经分别掌握圆形遮罩、圆环遮罩和极坐标角度遮罩的基础上，将这些技术组合起来，独立构造一个完整的动态雷达扫描效果。

本次实践主要完成：

- 使用 UV 和中心点计算径向距离。
- 使用 Radius 和 RadialSoftness 构造扫描范围。
- 使用 `atan2()` 计算角度，并转换为 0-1 范围。
- 使用 Time 和 Speed 控制扫描扇区旋转。
- 使用 AngleWidth 控制扇区覆盖范围。
- 使用 StartAngle 控制扇区起始方向。
- 使用 StartSoftness 和 AngularSoftness 分别柔化扇区两侧边缘。
- 将径向遮罩与角度遮罩组合，形成最终雷达区域。
- 使用 RadarColor 和 Emissive 表现扫描效果。

## 二、整体构造思路

雷达扫描效果可以拆分成两个主要部分：

**径向遮罩：决定扫描区域距离中心点有多远。**

**角度遮罩：决定扫描区域朝向哪个方向，以及覆盖多大的角度。**

两者相乘后，可以得到一个既有距离范围、又有方向范围的扇形区域。

整体流程：

```text
UV + Center
    │
    ├── 距离计算 length()
    │       │
    │       └── RadialMask
    │
    └── 角度计算 atan2()
            │
            ├── Angle01
            │
            ├── StartAngle
            │
            ├── Time + Speed
            │
            └── AngularMask

RadialMask × AngularMask
          │
       FinalMask
          │
   RadarColor × FinalMask
          │
       Emissive
```

## 三、径向遮罩构造

### 3.1 计算当前像素到中心点的距离

首先通过 UV 和 Center 得到相对位置：

```hlsl
float2 P = UV - Center;
float Dist = length(P);
```

其中：

- UV：当前像素的二维坐标。
- Center：雷达中心点。
- P：当前像素相对于中心点的偏移向量。
- Dist：当前像素到中心点的距离。

这里延续了 Day 16 的圆形遮罩思路：P 表示相对位置，Dist 将二维偏移转换成一个距离数值。

### 3.2 使用 Radius 和 RadialSoftness 控制扫描范围

```hlsl
float RadialMask = 1.0 - smoothstep(
    Radius,
    Radius + RadialSoftness,
    Dist
);
```

参数作用：

- Radius：径向遮罩的主体半径。
- RadialSoftness：外侧边缘的平滑过渡范围。
- Dist：当前像素的径向距离。

当 Dist 小于 Radius 时，遮罩保持为 1；从 Radius 到 Radius + RadialSoftness 之间逐渐衰减；超过过渡范围后，遮罩为 0。

这样就得到一个中心较亮、外围逐渐消失的圆形范围。

## 四、角度遮罩构造

### 4.1 使用 atan2 计算角度

```hlsl
float Angle = atan2(P.y, P.x);
```

`atan2()` 根据相对位置向量的 Y、X 分量计算角度，输出范围为 -π 到 π。

### 4.2 将角度转换到 0-1

```hlsl
float Angle01 = frac(Angle / (2.0 * PI) + 1.0);
```

这样可以将角度转换为周期性的归一化数值。

在常见数学坐标约定下：

- 右侧：0 或 1。
- 上方：0.25。
- 左侧：0.5。
- 下方：0.75。

0 和 1 对应同一个方向，因此角度坐标具有周期接缝。

### 4.3 使用 StartAngle 控制起始方向

```hlsl
float RelativeAngle = frac(Angle01 - StartAngle);
```

Angle01 表示当前像素原本的角度位置；减去 StartAngle 后，角度会相对于新的起始方向重新计算。

因此：

- StartAngle 改变：扇区整体沿圆周移动。
- AngleWidth 改变：扇区覆盖范围改变。

### 4.4 使用 Time 和 Speed 控制旋转

```hlsl
float Rotation = Time * Speed;

float RotatedAngle = frac(RelativeAngle - Rotation);
```

Time 持续变化，Speed 控制角度偏移的变化速度。

通过 Frac，可以让角度偏移保持周期性。

需要注意，正负号决定角度数值变化方向，但最终画面上的顺时针或逆时针方向还受到 UV 坐标方向影响。

## 五、角度范围与边缘柔化

### 5.1 AngleWidth 控制扇区范围

AngleWidth 使用 0-1 表示完整圆周的比例：

\[
AngleDegrees=AngleWidth\times360^\circ
\]

例如，AngleWidth = 0.25 时，对应 90° 的扇区范围。

### 5.2 使用 StartSoftness 和 AngularSoftness

在最初的角度遮罩中，使用一个 SmoothStep 可以控制扇区结束边缘，但起始边缘仍然是硬边。

为了让两侧边缘都平滑，需要分别构造两个遮罩。

**起始边缘：**

```hlsl
float StartMask = smoothstep(
    0.0,
    StartSoftness,
    RotatedAngle
);
```

它负责从扇区起始位置开始，逐渐将遮罩从 0 提升到 1。

**结束边缘：**

```hlsl
float EndMask = 1.0 - smoothstep(
    AngleWidth,
    AngleWidth + AngularSoftness,
    RotatedAngle
);
```

它负责在扇区结束位置逐渐将遮罩从 1 降低到 0。

最后相乘：

```hlsl
float AngularMask = StartMask * EndMask;
```

这样就能得到起始边缘和结束边缘都经过柔化的角度遮罩。

### 5.3 两侧 Softness 的关系

StartSoftness 和 AngularSoftness 分别控制两个边缘的过渡范围。

如果两者过大，就会挤压中间的完整亮度区域。

因此，为了保留中间较完整的扫描区域，需要满足：

\[
StartSoftness+AngularSoftness<AngleWidth
\]

这个关系也可以帮助判断为什么某些参数组合下，扇区中间会变得很窄，甚至几乎没有完整的亮度区域。

## 六、组合径向与角度遮罩

径向遮罩和角度遮罩分别控制距离与方向。

将两者相乘：

```hlsl
float FinalMask = RadialMask * AngularMask;
```

这样可以同时限制：

- 扇区的最大径向范围。
- 扇区的角度起点和覆盖范围。
- 扇区两侧的平滑边缘。

最终得到一个动态扇形扫描区域。

## 七、雷达颜色与 Emissive 输出

得到 FinalMask 后，可以使用颜色控制扫描区域：

```hlsl
float3 FinalColor = RadarColor * FinalMask;

return FinalColor;
```

在材质中将颜色结果连接到 Emissive Color，可以让扫描区域呈现自发光效果。

需要注意，Emissive 提供的是自发光颜色和强度，并不代表画面一定会出现明显的光晕。若希望看到 Bloom 效果，还需要在后处理设置中启用并调整对应效果。

## 八、实践中遇到的问题与理解

### 8.1 角度接缝问题

角度归一化后，0 和 1 表示同一个方向。

例如：

```text
0.98 → 0.99 → 0.00 → 0.01
```

这只是周期数值从末尾重新回到起点，并不代表空间方向突然发生变化。

因此，在构造扇区时，需要考虑它是否跨越 0/1 接缝。不能直接把角度数值当成普通的线性坐标处理。

### 8.2 角度计算重复导致的问题

实践过程中曾经出现过角度计算重复的问题。

原本已经通过 Angle01 和 StartAngle 得到了相对角度，后续又重复计算或重复引入角度偏移，导致最终角度遮罩的结果不符合预期。

排查时需要明确区分：

- Angle01：原始归一化角度。
- RelativeAngle：相对于 StartAngle 的角度。
- RotatedAngle：再加入时间旋转后的角度。

每个变量只承担一个明确步骤，避免重复减去 StartAngle 或重复加入 Rotation。

### 8.3 将遮罩拆开调试

当最终雷达效果不正确时，可以分别输出：

1. RadialMask：检查径向范围。
2. Angle01：检查角度分布。
3. RelativeAngle：检查起始方向。
4. RotatedAngle：检查旋转结果。
5. StartMask：检查扇区起始边缘。
6. EndMask：检查扇区结束边缘。
7. AngularMask：检查完整角度遮罩。
8. FinalMask：检查最终组合结果。

这样可以判断问题发生在距离计算、角度计算、时间旋转还是遮罩组合阶段。

## 九、完整代码参考

下面将前面的步骤整合成一份完整的 Custom Node 代码示例。

```hlsl
float2 P = UV - Center;

// Radial Mask
float Dist = length(P);

float RadialMask = 1.0 - smoothstep(
    Radius,
    Radius + RadialSoftness,
    Dist
);

// Angle
float Angle = atan2(P.y, P.x);

float Angle01 = frac(
    Angle / (2.0 * PI) + 1.0
);

// Relative Angle and Rotation
float RelativeAngle = frac(Angle01 - StartAngle);

float Rotation = Time * Speed;

float RotatedAngle = frac(RelativeAngle - Rotation);

// Angular Mask
float StartMask = smoothstep(
    0.0,
    StartSoftness,
    RotatedAngle
);

float EndMask = 1.0 - smoothstep(
    AngleWidth,
    AngleWidth + AngularSoftness,
    RotatedAngle
);

float AngularMask = StartMask * EndMask;

// Final Mask
float FinalMask = RadialMask * AngularMask;

return FinalMask;
```

如果希望输出雷达颜色，可以在 Custom Node 外部将 FinalMask 与 RadarColor 相乘，并连接到 Emissive Color。

## 十、本阶段总结

Day 20 将前面几天学习的径向遮罩、角度遮罩、周期性变化和边缘柔化组合起来，完成了一个综合性的雷达扫描效果。

本次实践的核心不是某一个单独函数，而是将不同功能拆分后再组合：

- `length()`：计算径向距离。
- `smoothstep()`：控制径向边缘。
- `atan2()`：计算角度。
- `frac()`：处理周期性角度。
- StartAngle：控制起始方向。
- Time 和 Speed：控制旋转。
- AngleWidth：控制扇区角度范围。
- StartSoftness 和 AngularSoftness：控制两侧边缘。
- RadialMask × AngularMask：组合出最终扫描区域。

通过这次实践，我开始能够把一个相对完整的视觉效果拆分成不同的遮罩模块，再逐步组合起来，而不是直接依赖一段完整代码。

这也是后续制作更复杂程序化 Shader 时非常重要的思路：先明确每个部分负责什么，再确定它们之间的数据关系，最后组合成完整效果。

