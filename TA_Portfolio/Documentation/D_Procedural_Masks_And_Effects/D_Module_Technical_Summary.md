# D 模块技术总结：HLSL 动态遮罩、径向效果与雷达扫描

**学习范围：Day 14–20**  
**技术方向：UE5 Material / HLSL / Procedural Masks**

## 一、模块学习目标

这个模块主要围绕动态遮罩和程序化效果展开。

在前面的学习中，我已经接触了基础 Mask、Lerp 混合、数值重映射，以及基于 UV 的周期性程序化遮罩。这一阶段则是在这些基础上继续深入，学习如何让遮罩随时间发生变化，以及如何利用 UV 坐标、距离和角度构造不同形状的程序化效果。

整个模块的学习过程可以分为三个部分：

1. **动态遮罩与扫描条（Day 14–15）**：学习 Time、frac、Sin、Cos 等函数，理解如何让静态遮罩产生周期性运动和明暗变化。
2. **径向、圆环与角度遮罩（Day 16–19）**：从 UV 坐标计算距离和角度，构造圆形、圆环、动态扩散效果，以及具有方向和范围控制的扇形遮罩。
3. **雷达扫描效果（Day 20）**：将前面学到的径向遮罩、角度遮罩、时间驱动和参数控制组合起来，完成一个综合性的动态效果。

这一阶段最重要的收获，是开始理解如何从基础数学运算出发，逐步构造具有明确空间范围、运动规律和视觉表现的程序化效果。

---

## 二、动态遮罩与时间驱动（Day 14–15）

### 2.1 Time 驱动 UV 动画

之前的 UV 遮罩主要是静态的，通过改变 UV 坐标或参数来控制遮罩分布。这一阶段开始引入 Time，让 UV 坐标能够随时间持续变化。

基本实现：

```hlsl
float2 NewUV = UV + float2(Time * Speed, 0.0);
return NewUV;
```

这里的 `Time * Speed` 可以理解为随着时间不断累积的 UV 偏移量。

- `Time`：表示经过的时间。
- `Speed`：控制 UV 坐标随时间变化的速度。
- 正负号：控制 UV 坐标偏移的方向。

我在实践中逐渐理解到，Time 本身并不是直接控制物体或纹理移动，而是通过改变每一帧参与纹理采样的 UV 坐标，让采样位置发生变化，最终产生动画效果。

还需要注意，UV 采样坐标的变化方向与最终看到的纹理移动方向可能相反。例如，采样坐标向 U 正方向偏移时，纹理在画面中的视觉移动方向可能是向左的。

### 2.2 使用 frac() 实现周期性变化

Time 持续增加时，UV 偏移量也会持续增加。如果希望效果能够重复循环，就可以使用 `frac()`：

```hlsl
float U = frac(UV.x + Time * Speed);
return U;
```

`frac()` 会保留数值的小数部分，使结果回到 0–1 范围内，从而形成周期性变化。

例如：

- 原始值为 0.2，结果为 0.2。
- 原始值为 1.2，结果为 0.2。
- 原始值为 2.2，结果仍然为 0.2。

这样就能让 UV 偏移不断循环，而不是无限增大。

这里需要区分两个概念：

- `frac()`：处理 HLSL 数值，让坐标或相位形成周期性变化。
- Texture Sampler 的 Wrap：处理超出 0–1 范围的纹理采样坐标，让纹理重复采样。

两者都可能参与重复效果，但作用位置不同。

### 2.3 Sin 和 Cos 的周期性变化

除了通过 UV 偏移产生运动，还可以使用 Sin 和 Cos 产生周期性的数值变化。

```hlsl
float Wave = sin(Time);
float Pulse = Wave * 0.5 + 0.5;
return Pulse;
```

Sin 的原始输出范围为 -1 到 1，经过 `* 0.5 + 0.5` 后，可以映射到 0–1。

这样就能得到一个周期性变化的数值，可以用来控制颜色、亮度或遮罩强度。

进一步增加 Frequency：

```hlsl
float Pulse = sin(Time * Frequency) * 0.5 + 0.5;
return Pulse;
```

- `Frequency`：控制时间变化的频率。
- Frequency 越大，变化周期越短。
- Frequency 越小，变化周期越长。

对于 `sin(Time * Frequency)`，其周期为：

\[
T=\frac{2\pi}{|Frequency|}
\]

这里的 Sin 输入使用弧度，而不是角度。

通过这一部分，我开始区分两种不同的时间控制方式：

- `Time * Speed`：常用于控制 UV 偏移和连续运动。
- `sin(Time * Frequency)`：常用于控制周期性的数值变化，例如亮度脉冲。

两者都与 Time 有关，但实际控制的内容不同。

### 2.4 构造动态扫描条

在理解 UV 动画和周期性遮罩之后，开始将两者结合，构造一条能够持续移动的扫描条。

首先使用：

```hlsl
float U = frac(UV.x - Time * Speed);
```

让 U 坐标随时间变化，并通过 frac 实现循环。

然后设置扫描条左右边界：

```hlsl
float Left = 0.5 - Width;
float Right = 0.5 + Width;
```

使用两个 SmoothStep 构造扫描条的左右边缘：

```hlsl
float Mask = smoothstep(Left, 0.5, U)
           * (1.0 - smoothstep(0.5, Right, U));

return Mask;
```

这里实际上是通过两个不同方向的遮罩相乘，得到一个中间亮、两侧逐渐变暗的扫描条。

- 第一个 SmoothStep：负责扫描条左侧的渐变进入。
- 第二个 SmoothStep：负责扫描条右侧的渐变退出。
- 两者相乘：只保留两个遮罩都满足条件的区域。

这里的 Width 是以中心位置为基准的半宽度，因此扫描条的总宽度约为 `2 * Width`。

通过这个过程，我理解到，SmoothStep 不只是单独用来制作柔和边缘，也可以通过组合多个 SmoothStep，构造具有不同形状的遮罩。

### 2.5 扫描条参数化与脉冲效果

在 Day 15 中，进一步将扫描条整理为可以调节的效果。

主要参数：

| 参数 | 作用 |
|---|---|
| Center | 控制扫描条中心位置 |
| Width | 控制扫描条半宽度 |
| Speed | 控制扫描条移动速度和方向 |
| Frequency | 控制 Sin 脉冲变化频率 |

通过调整 Center，可以改变扫描条所在的位置；通过 Width，可以控制扫描条的宽度；通过 Speed，可以改变移动速度和方向。

同时，可以将 Sin 产生的脉冲值与扫描条遮罩相乘：

```hlsl
float Pulse = sin(Time * Frequency) * 0.5 + 0.5;
float FinalMask = Mask * Pulse;

return FinalMask;
```

这样扫描条不仅能够移动，还能随时间产生周期性的明暗变化。

这里需要注意，Pulse 是对已有遮罩强度进行调制，并不会改变扫描条原本的空间分布。

**这一阶段的核心理解：**

动态效果并不是完全不同于静态遮罩的新东西，而是在原本的遮罩计算中引入 Time，让坐标、阈值或数值强度随时间变化。

---

## 三、径向遮罩与圆环效果（Day 16–17）

### 3.1 使用距离构造圆形遮罩

之前的遮罩主要依赖 UV.x、UV.y 等单独坐标分量。这一阶段开始使用二维向量的长度，计算当前像素与指定中心点之间的距离。

```hlsl
float2 P = UV - Center;
float Dist = length(P);

float Mask = 1.0 - step(Radius, Dist);

return Mask;
```

其中：

- `Center`：圆形遮罩的中心位置。
- `P`：当前 UV 坐标相对于中心点的偏移向量。
- `Dist`：当前点到中心点的距离。
- `Radius`：圆形遮罩的半径。

这里的 `P` 不仅包含相对位置，也包含方向信息；而 `Dist` 只保留距离大小。

当 Dist 小于 Radius 时，遮罩为 1；当 Dist 大于或等于 Radius 时，遮罩为 0。

因此可以得到一个中心为亮、外部为暗的圆形遮罩。

也可以使用：

```hlsl
float Dist = distance(UV, Center);
```

它与 `length(UV - Center)` 的计算结果相同，只是表达方式不同。

### 3.2 使用 SmoothStep 制作柔和边缘

如果直接使用 Step，遮罩边缘会比较生硬。

因此可以改为：

```hlsl
float Mask = 1.0 - smoothstep(
    Radius,
    Radius + Softness,
    Dist
);

return Mask;
```

这里：

- `Radius`：开始过渡的位置。
- `Softness`：边缘过渡的宽度。

在 Radius 内部，遮罩保持较高值；超过 Radius 后，遮罩逐渐衰减；超过 Radius + Softness 后，遮罩变为 0。

通过调整 Softness，可以控制圆形边缘的柔和程度。

我在实践中也逐渐理解到，Center、Radius 和 Softness 控制的是不同内容：

- Center 控制位置。
- Radius 控制范围。
- Softness 控制边界过渡。

如果将 Center 移出 0–1 的 UV 范围，圆形效果也会跟着移动到平面范围之外，而不是简单地缩小。

### 3.3 从圆形遮罩构造圆环

理解圆形遮罩后，可以通过同时设置内外边界，得到一个中间有宽度的圆环。

```hlsl
float InnerMask = step(InnerRadius, Dist);
float OuterMask = 1.0 - step(OuterRadius, Dist);

float Mask = InnerMask * OuterMask;

return Mask;
```

这里：

- `InnerRadius`：圆环内边界。
- `OuterRadius`：圆环外边界。
- `InnerMask`：排除内圆区域。
- `OuterMask`：限制外圆范围。
- 两者相乘：保留内外边界之间的区域。

圆环的宽度为：

\[
Thickness=OuterRadius-InnerRadius
\]

如果希望圆环边缘柔和，可以分别使用 SmoothStep 处理内外边界：

```hlsl
float InnerMask = smoothstep(
    InnerRadius - Softness,
    InnerRadius,
    Dist
);

float OuterMask = 1.0 - smoothstep(
    OuterRadius,
    OuterRadius + Softness,
    Dist
);

float Mask = InnerMask * OuterMask;

return Mask;
```

这里内侧边缘逐渐从 0 过渡到 1，外侧边缘逐渐从 1 过渡到 0。

这让我进一步理解到，圆环本质上也是由两个不同范围的遮罩组合得到的，而不是必须使用一个专门的圆环函数。

### 3.4 动态扩散圆环

在静态圆环的基础上，可以让圆环半径随时间变化：

```hlsl
float CurrentRadius = frac(Time * Speed) * MaxRadius;

float RingDist = abs(Dist - CurrentRadius);

float Mask = 1.0 - smoothstep(
    Width,
    Width + Softness,
    RingDist
);

return Mask;
```

这里：

- `CurrentRadius`：当前圆环的半径。
- `MaxRadius`：圆环扩散的最大范围。
- `RingDist`：当前像素距离圆环中心线的距离。
- `Width`：圆环半宽度。
- `Softness`：圆环边缘过渡范围。

`abs(Dist - CurrentRadius)` 是这一效果的关键。

当 Dist 与 CurrentRadius 越接近时，RingDist 越小，遮罩值越高；当两者相差较大时，遮罩逐渐衰减。

因此，圆环能够随着时间向外扩散，并在达到最大范围后重新开始。

### 3.5 多重周期性圆环与宽度衰减

进一步可以使用距离和频率构造重复圆环：

```hlsl
float D = frac(Dist * Frequency - Time * Speed);
```

这里 D 是一个周期性变化的距离相位。

- Dist：实际径向距离。
- Frequency：控制周期密度。
- Time * Speed：控制周期相位随时间变化。
- frac：将结果限制在一个重复周期内。

需要注意，D 已经不是原始的实际距离，而是经过 Frequency 和 frac 处理后的周期性数值。

为了控制不同距离位置上的圆环宽度，可以加入：

```hlsl
float RingWidth = BaseWidth / (1.0 + Dist * Falloff);
```

当 Falloff 为 0 时，RingWidth 等于 BaseWidth；随着 Falloff 增大，距离越远的位置，圆环宽度越小。

这一部分让我开始意识到，程序化效果中经常会同时出现多个坐标或数值变量。虽然它们可能都与距离有关，但经过不同的数学运算后，实际含义已经发生变化。

例如：

- Dist 表示真实径向距离。
- D 表示重复周期中的位置。
- RingWidth 表示根据距离计算出的局部宽度。

在后续编写 HLSL 时，需要明确每个变量当前代表的实际含义，不能只看变量名称。

---

## 四、极坐标与角度遮罩（Day 18–19）

### 4.1 从 UV 坐标计算角度

前面使用距离构造了圆形和圆环，这一阶段则开始计算当前像素相对于中心点的方向。

```hlsl
float2 P = UV - Center;
float Angle = atan2(P.y, P.x);
```

`atan2()` 根据向量的 X、Y 分量计算角度，输出范围为：

\[
[-\pi,\pi]
\]

以标准数学坐标方向为例：

| 方向 | Angle |
|---|---:|
| 右 | 0 |
| 上 | π/2 |
| 左 | π 或 -π |
| 下 | -π/2 |

为了方便进行周期性计算，可以将角度转换到 0–1：

```hlsl
float Angle01 = frac(Angle / (2.0 * PI) + 1.0);
```

转换后：

| 方向 | Angle01 |
|---|---:|
| 右 | 0 或 1 |
| 上 | 0.25 |
| 左 | 0.5 |
| 下 | 0.75 |

这样就可以把一个完整的圆周看作 0–1 的循环范围。

### 4.2 使用角度构造扇形遮罩

有了 Angle01，就可以根据角度范围判断当前像素是否位于指定扇形区域。

例如：

```hlsl
float Mask = 1.0 - step(AngleWidth, Angle01);

return Mask;
```

通过阈值可以得到一个角度范围内的遮罩。

如果希望控制扇形的起始方向，可以使用：

```hlsl
float RelativeAngle = frac(Angle01 - StartAngle);
```

这里：

- `StartAngle`：控制扇形从哪个方向开始。
- `RelativeAngle`：将当前角度转换为相对于起始方向的周期性角度。

这样就不需要始终从固定的右侧方向开始计算。

### 4.3 角度旋转与动态效果

可以将 Time 引入角度计算：

```hlsl
float Rotation = Time * Speed;

float RotatedAngle = frac(Angle01 - Rotation);

return RotatedAngle;
```

通过 Rotation 改变角度相位，可以实现动态旋转。

与之前的 UV 平移不同，这里的变化不再是直接移动 UV 坐标，而是改变当前像素参与角度判断的数值。

这也是我在这一阶段逐渐理解的一个区别：

- UV 平移：改变采样坐标。
- 角度旋转：改变角度遮罩的判断位置。
- 两者都能产生运动效果，但计算对象和实现方式不同。

### 4.4 控制扇形角度范围

为了更精确地控制扇形范围，可以使用 AngleWidth。

AngleWidth 表示归一化后的角度范围：

\[
AngleDegrees=AngleWidth\times360^\circ
\]

例如，30° 对应：

\[
AngleWidth=\frac{30}{360}\approx0.0833
\]

通过调整 AngleWidth，就可以控制扇形覆盖的角度大小。

### 4.5 扇形起始边缘与结束边缘的柔化

如果只对扇形结束位置使用 SmoothStep，只能控制结束边缘的过渡。

为了同时控制起始和结束边缘，可以分别构造两个遮罩：

```hlsl
float StartMask = smoothstep(
    0.0,
    StartSoftness,
    RelativeAngle
);

float EndMask = 1.0 - smoothstep(
    AngleWidth,
    AngleWidth + AngularSoftness,
    RelativeAngle
);

float AngularMask = StartMask * EndMask;

return AngularMask;
```

这里：

- StartMask：控制扇形起始边缘。
- EndMask：控制扇形结束边缘。
- AngularMask：将两个遮罩相乘，得到完整的角度范围。

通过两个遮罩的组合，可以同时控制扇形两侧的柔和程度。

如果希望中间保留完整的高亮区域，通常需要让起始和结束的过渡范围之和小于 AngleWidth。

另外，角度是周期性数据，0 和 1 实际上代表同一个方向。如果扇形跨越 0/1 的边界，就需要特别处理角度循环问题，不能简单地将它当作普通线性数值范围。

---

## 五、综合实践：HLSL 雷达扫描效果（Day 20）

### 5.1 雷达效果的构成思路

Day 20 将之前学习的内容组合起来，完成一个综合性的雷达扫描效果。

从效果构成来看，主要包含：

1. 径向遮罩：限制雷达显示的圆形范围。
2. 角度遮罩：控制扫描扇形的方向和角度范围。
3. Time：控制扫描扇形随时间旋转。
4. 参数化控制：调整圆形范围、边缘柔和程度、扫描角度和运动速度。
5. 颜色输出：将最终遮罩与雷达颜色结合，输出到 Emissive。

这次实践并不是从一个新的节点或函数开始，而是将前面已经学过的多个基础计算组合起来。

### 5.2 径向遮罩

首先根据 UV 和中心点计算距离：

```hlsl
float2 P = UV - Center;
float Dist = length(P);
```

然后构造圆形范围：

```hlsl
float RadialMask = 1.0 - smoothstep(
    Radius,
    Radius + RadialSoftness,
    Dist
);
```

这样可以得到一个中心较亮、外部逐渐变暗的圆形遮罩。

RadialMask 负责限制整个雷达效果的空间范围。

### 5.3 角度遮罩

接下来计算当前像素的角度：

```hlsl
float Angle = atan2(P.y, P.x);
float Angle01 = frac(Angle / (2.0 * PI) + 1.0);
```

然后根据起始角度和时间旋转量，计算当前扫描角度：

```hlsl
float RelativeAngle = frac(Angle01 - StartAngle);

float Rotation = Time * Speed;

float RotatedAngle = frac(RelativeAngle - Rotation);
```

最后使用起始和结束遮罩控制扫描扇形：

```hlsl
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
```

这样就得到了一个可以随时间旋转、并且能够控制两侧柔和程度的角度遮罩。

### 5.4 组合径向和角度遮罩

有了 RadialMask 和 AngularMask 后，就可以将两者相乘：

```hlsl
float FinalMask = RadialMask * AngularMask;

return FinalMask;
```

这里的乘法相当于取两个遮罩的共同有效区域：

- 径向遮罩限制圆形范围。
- 角度遮罩限制扫描扇形范围。
- 两者相乘后，只保留同时满足两个条件的区域。

这也是整个雷达效果中很重要的一步。

我在这一阶段开始更明确地理解，复杂的程序化效果不一定需要一个复杂的单独算法，而是可以先将不同功能拆成独立遮罩，再通过乘法、加法或 Lerp 等方式组合。

### 5.5 最终颜色输出

最终可以将雷达颜色与遮罩相乘：

```hlsl
float3 FinalColor = RadarColor * FinalMask;

return FinalColor;
```

将结果连接到 Emissive，就可以让扫描区域呈现发光颜色。

需要注意，连接 Emissive 并不意味着一定能看到明显的 Bloom 光晕。Bloom 还需要后处理相关设置配合。

### 5.6 实践中遇到的问题与调试思路

在 Day 20 的实践中，我遇到过角度计算重复的问题，后来通过检查计算过程，将角度相关的变量整理清楚并修正。

这让我意识到，HLSL 代码中如果重复计算或混用中间变量，很容易导致逻辑不一致。

对于这种由多个遮罩组合而成的效果，可以按照以下顺序调试：

1. 单独输出 RadialMask，检查圆形范围是否正确。
2. 单独输出 AngularMask，检查扫描扇形的角度和方向。
3. 检查 Time 和 Speed，确认旋转方向与速度。
4. 将两个遮罩相乘，检查最终扫描区域。
5. 最后再加入颜色和 Emissive。

这样能够更容易定位问题，而不是在最终效果出现异常时直接修改整段代码。

---

## 六、模块核心知识总结

### 6.1 关键函数与用途

| 函数 | 主要用途 | 本模块中的应用 |
|---|---|---|
| `frac()` | 保留小数部分，构造周期性数值 | UV 循环、动态扫描、角度循环 |
| `sin()` | 周期性数值变化 | 明暗脉冲、波形调制 |
| `cos()` | 周期性数值变化 | 与 Sin 配合构造周期运动 |
| `length()` | 计算向量长度 | 圆形、圆环和径向距离 |
| `distance()` | 计算两点之间的距离 | 与 length(UV-Center) 等价 |
| `atan2()` | 根据二维向量计算角度 | 极坐标和扇形遮罩 |
| `abs()` | 计算绝对值 | 计算像素到圆环中心线的距离 |
| `step()` | 构造硬边界遮罩 | 圆形、圆环和角度范围 |
| `smoothstep()` | 构造平滑过渡 | 柔和边缘、扫描条、径向遮罩 |
| `min()` | 取两个数值中的较小值 | 周期网格中寻找最近边界（后续模块 Day 27 深入） |

### 6.2 重要参数及其作用

| 参数 | 主要控制内容 |
|---|---|
| Center | 遮罩中心位置 |
| Radius | 圆形遮罩范围 |
| Softness | 边缘过渡宽度 |
| InnerRadius / OuterRadius | 圆环内外边界 |
| Width | 扫描条或圆环的半宽度 |
| Speed | 时间驱动的运动速度 |
| Frequency | 周期变化频率或空间重复密度，具体含义取决于表达式 |
| StartAngle | 扇形起始方向 |
| AngleWidth | 扇形覆盖角度 |
| StartSoftness | 扇形起始边缘过渡范围 |
| AngularSoftness | 扇形结束边缘过渡范围 |
| RadialSoftness | 雷达径向边缘过渡范围 |

需要特别注意，Frequency 并不是任何情况下都代表同一种东西。例如：

- `sin(Time * Frequency)`：控制时间上的变化频率。
- `frac(Dist * Frequency)`：控制径向方向上的重复密度。

因此，理解参数时不能只看名称，还需要结合它所在的表达式判断。

### 6.3 遮罩组合的基本思路

这一模块中反复使用了遮罩相乘的方式。

例如：

```hlsl
float FinalMask = MaskA * MaskB;
```

当两个遮罩都处于有效范围时，最终结果才会保留较高值。

这可以用于：

- 圆形范围与角度范围组合。
- 扫描条左右边界组合。
- 圆环内外边界组合。
- 局部范围与动态变化组合。

另外，遮罩也可以与颜色相乘，控制颜色显示范围和强度：

```hlsl
float3 FinalColor = Color * Mask;
```

或者作为 Lerp 的 Alpha：

```hlsl
float3 FinalColor = lerp(ColorA, ColorB, Mask);
```

因此，Mask 不仅能控制材质之间的混合，也能作为程序化效果的空间控制信号。

---

## 七、个人实践收获与后续思考

完成 Day 14–20 后，我对 HLSL 程序化遮罩的理解比之前更加完整。

最开始学习的是如何通过 UV 和基础数学运算得到一个 0–1 的遮罩；之后开始学习如何通过 Time 让遮罩发生变化；再往后，则开始从二维坐标中提取距离和角度，用来构造圆形、圆环和扇形等不同空间形状。

最后在雷达扫描效果中，将这些计算组合起来，形成一个相对完整的动态材质效果。

这一阶段我认为比较重要的几个收获是：

**1. 学会从静态效果出发，再逐步加入动态变化。**

例如扫描条，先构造静态范围，再加入 Time 和 frac；径向圆环也是先计算静态距离范围，再让半径随时间变化。先确认基础遮罩正确，再加入动态逻辑，会更容易理解和调试。

**2. 开始理解不同数学变量代表的空间含义。**

例如 Dist 是实际距离，Angle01 是归一化角度，RelativeAngle 是相对于起始方向的角度，RotatedAngle 则进一步加入了时间旋转。

这些变量之间虽然存在计算关系，但不能直接当作相同的数值使用。

**3. 理解多个遮罩可以通过组合构造更复杂的效果。**

雷达扫描效果是这一点最直接的体现。径向遮罩和角度遮罩分别负责不同的空间限制，最后通过相乘得到完整的扫描区域。

**4. 参数化不仅是为了方便调节，也是为了让效果更容易复用。**

将 Center、Radius、Speed、AngleWidth、Softness 等参数分离后，可以在不修改核心代码的情况下调整效果的位置、范围、速度和边缘表现。

**5. 逐渐形成分步骤调试的习惯。**

当效果由多个遮罩组合而成时，应该先分别检查每一个中间结果，再检查组合结果，最后处理颜色和发光。这样能够更准确地找到问题所在。

总体来说，Day 14–20 让我从基础的 HLSL 数值和遮罩运算，进一步过渡到了能够独立构造具有空间范围和时间变化的程序化效果。这些知识也为后续更复杂的 Shader 效果打下了基础。

