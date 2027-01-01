# D2 — 径向、圆环与极坐标角度遮罩

**学习范围：Day 16–Day 19**  
**实践环境：Unreal Engine 5.4.4 / Material Custom Node**

## 一、实践目的

在前面掌握 UV 遮罩、周期性遮罩和时间驱动扫描条后，本阶段开始从一维 UV.x 遮罩扩展到二维 UV 空间，学习如何根据像素到指定中心点的距离，以及像素相对于中心点的角度构造遮罩。

主要学习内容：

- 使用 `length()` 和 `distance()` 计算 UV 到中心点的距离。
- 使用 Step 和 SmoothStep 构造圆形遮罩。
- 使用内外半径构造圆环遮罩。
- 使用 Time 控制圆环半径，实现动态径向扩散。
- 使用 `abs()` 计算像素与当前扫描圆环之间的距离。
- 使用 `atan2()` 将二维坐标转换为角度。
- 将角度映射到 0–1 范围，构造扇形区域。
- 使用 StartAngle、AngleWidth 和 Rotation 控制扇形的起始方向、角度范围和旋转。
- 结合径向遮罩和角度遮罩，构造更复杂的极坐标效果。

## 二、Day 16：基于距离的圆形遮罩

### 2.1 从 UV 坐标得到相对位置

之前构造遮罩时，主要使用 UV.x 或 UV.y 作为输入，得到沿单一方向变化的遮罩。

如果希望构造一个以指定位置为中心的圆形遮罩，就需要同时使用 U、V 两个分量。

首先定义中心点：

```hlsl
float2 Center = float2(0.5, 0.5);

float2 P = UV - Center;
```

其中：

- UV：当前像素的二维 UV 坐标。
- Center：圆形遮罩的中心位置。
- P：当前 UV 相对于中心点的偏移量。

P 描述了当前像素相对于中心点的位置和方向。

例如，某个像素位于中心点右侧，那么 P.x 为正；位于中心点左侧，那么 P.x 为负。

但 P 本身仍然是一个二维向量，不能直接表示它距离中心有多远。

### 2.2 使用 Length 计算距离

通过 `length()` 可以计算向量的长度：

```hlsl
float Dist = length(P);
```

对于二维向量：

\[
Dist=\sqrt{P.x^2+P.y^2}
\]

这样就得到了当前像素到中心点的直线距离。

我对这一步的理解是：P 表示相对位置，Dist 则把这个相对位置转换成一个具体的距离数值。只要两个像素到中心点的距离相同，它们的 Dist 就相同，即使它们位于不同方向。

因此，以 Dist 作为遮罩输入，就可以让同一个距离上的像素得到相同结果，最终形成以 Center 为中心的圆形分布。

### 2.3 使用 Step 构造硬边圆形遮罩

得到距离后，可以通过 Step 判断当前像素是否在指定半径内：

```hlsl
float Dist = length(UV - Center);

float Mask = 1.0 - step(Radius, Dist);

return Mask;
```

其中：

- Radius：圆形遮罩的半径。
- Dist：当前像素到中心点的距离。
- `step(Radius, Dist)`：当 Dist 达到或超过 Radius 时输出 1。
- `1.0 -`：将结果反转。

最终结果：

- Dist 小于 Radius：Mask 为 1。
- Dist 大于或等于 Radius：Mask 为 0。

因此，中心区域为白色，半径以外为黑色，形成一个硬边圆形遮罩。

### 2.4 使用 SmoothStep 柔化圆形边缘

如果希望圆形边缘不那么生硬，可以使用 SmoothStep：

```hlsl
float Dist = length(UV - Center);

float Mask = 1.0 - smoothstep(
    Radius,
    Radius + Softness,
    Dist
);

return Mask;
```

这里：

- Radius：平滑过渡开始的位置。
- Softness：边缘过渡范围。

当 Dist 小于 Radius 时，Mask 保持为 1；当 Dist 从 Radius 增加到 Radius + Softness 时，Mask 平滑地从 1 变为 0；超过过渡范围后，Mask 为 0。

Softness 越大，数值过渡范围越宽，圆形边缘看起来越柔和。

需要区分 Radius 和 Softness：Radius 决定圆形主体的范围，Softness 决定边缘的过渡范围。

### 2.5 Length 与 Distance 的区别

实践中还涉及 `length()` 和 `distance()` 两种写法：

```hlsl
float DistA = length(UV - Center);

float DistB = distance(UV, Center);
```

对于这里的二维坐标计算，两者结果相同。

- `length(P)`：计算一个向量的长度。
- `distance(A, B)`：计算两个点之间的距离。

从数学上看：

\[
distance(A,B)=length(A-B)
\]

因此，两种写法都可以用于圆形遮罩。区别主要在于表达方式：一种先得到相对位置向量，再计算长度；另一种直接表达两个点之间的距离。

## 三、Day 17：圆环遮罩与动态径向扩散

### 3.1 使用内外半径构造圆环

圆形遮罩只有一个半径，而圆环需要同时定义内边界和外边界。

```hlsl
float2 P = UV - Center;

float Dist = length(P);

float InnerMask = step(InnerRadius, Dist);

float OuterMask = 1.0 - step(OuterRadius, Dist);

float Mask = InnerMask * OuterMask;

return Mask;
```

其中：

- InnerRadius：圆环内半径。
- OuterRadius：圆环外半径。
- Dist：当前像素到中心点的距离。

两个遮罩分别控制：

- InnerMask：排除内半径以内的区域。
- OuterMask：排除外半径以外的区域。

两者相乘后，只保留内外半径之间的区域，形成一个圆环。

### 3.2 圆环厚度

圆环厚度可以通过内外半径的差值计算：

\[
Thickness=OuterRadius-InnerRadius
\]

因此：

- 增大 OuterRadius、保持 InnerRadius 不变：圆环变厚。
- 增大 InnerRadius、保持 OuterRadius 不变：圆环变薄。
- 同时调整两个半径：可以改变圆环的位置和厚度。

这里的厚度是 UV 空间中的径向宽度，不一定等于屏幕上的像素宽度。

### 3.3 使用 SmoothStep 柔化圆环边缘

如果希望圆环的内外边缘都具有平滑过渡，可以分别处理两个边界：

```hlsl
float2 P = UV - Center;

float Dist = length(P);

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

其中：

- InnerMask：控制圆环从内侧向外侧逐渐出现。
- OuterMask：控制圆环从外侧向内侧逐渐消失。
- Softness：控制两个边缘的过渡范围。

将两者相乘后，得到内外边缘都比较柔和的圆环遮罩。

需要注意，这里的 Softness 控制的是边界过渡范围，并不直接决定圆环主体厚度。

### 3.4 使用 Time 控制圆环扩散

静态圆环的半径固定。如果希望它从中心向外扩散，可以让当前圆环半径随时间变化：

```hlsl
float CurrentRadius = frac(Time * Speed) * MaxRadius;
```

其中：

- Time：时间输入。
- Speed：控制半径变化的速度。
- Frac：让变化周期重复。
- MaxRadius：控制扩散的最大半径。

当时间不断增加时，CurrentRadius 会从 0 附近逐渐增大到 MaxRadius，之后重新开始下一轮。

### 3.5 使用 Abs 计算当前扫描环的距离

有了随时间变化的 CurrentRadius 后，需要判断当前像素距离中心的 Dist 与当前圆环半径有多接近。

```hlsl
float RingDist = abs(Dist - CurrentRadius);
```

这里的 Abs 用于计算两个数值之间差值的绝对值。

- Dist 与 CurrentRadius 相等时，RingDist 为 0。
- 两者越接近，RingDist 越小。
- 两者相差越大，RingDist 越大。

因此，RingDist 可以理解为：当前像素距离正在扩散的圆环有多远。

再通过 SmoothStep 构造扫描环：

```hlsl
float Mask = 1.0 - smoothstep(
    Width,
    Width + Softness,
    RingDist
);

return Mask;
```

其中：

- Width：扫描环的半宽度。
- Softness：扫描环边缘的过渡范围。
- RingDist：当前像素与扫描环之间的径向距离。

当 RingDist 小于 Width 时，Mask 为 1；超过 Width 后进入平滑衰减区域；超过 Width + Softness 后，Mask 为 0。

这里的 Width 与前面圆环的内外半径差值有所不同：它表示围绕 CurrentRadius 向内外两侧延伸的半宽度，因此扫描环的主体总宽度约为 `2 * Width`。

### 3.6 多重周期性圆环与宽度衰减

在单个动态圆环的基础上，还可以通过周期性数值构造多个重复圆环：

```hlsl
float D = frac(Dist * Frequency - Time * Speed);
```

这里：

- Dist：实际径向距离。
- Frequency：控制径向周期的密度。
- Time * Speed：让周期图案随时间变化。
- D：经过 Frac 后得到的 0–1 周期性径向数值。

随后可以根据 D 构造一个周期内的圆环：

```hlsl
float RingWidth = BaseWidth / (1.0 + Dist * Falloff);

float InnerRadius = RingCenter - RingWidth * 0.5;
float OuterRadius = RingCenter + RingWidth * 0.5;

float InnerMask = smoothstep(
    InnerRadius - Softness,
    InnerRadius,
    D
);

float OuterMask = 1.0 - smoothstep(
    OuterRadius,
    OuterRadius + Softness,
    D
);

float Mask = InnerMask * OuterMask;

return Mask;
```

这里需要区分 Dist 和 D：

- Dist 是实际的径向距离。
- D 是经过 Frequency、Time 和 Frac 处理后的周期性数值。

RingWidth 则根据实际距离 Dist 调整：

- Falloff = 0：不同距离上的圆环宽度相同。
- Falloff 增大：距离越远，RingWidth 越小。
- BaseWidth：控制基础宽度。

Frequency 控制重复周期密度，而 Falloff 控制圆环宽度随距离变化的程度，两者不是同一个作用。

另外，由于 D 已经乘过 Frequency，所以 RingWidth 实际上处于 D 的周期数值空间中，换算到 UV 空间时还会受到 Frequency 的影响。

## 四、Day 18：极坐标与角度遮罩

### 4.1 从二维位置得到角度

之前的圆形和圆环遮罩主要使用 Dist，也就是当前像素距离中心点的长度。

但如果希望只显示圆形中的某个方向区域，例如扇形或雷达扫描区域，仅有距离还不够，还需要知道当前像素相对于中心点处于哪个角度。

首先计算相对位置：

```hlsl
float2 P = UV - Center;
```

再使用 `atan2()` 计算角度：

```hlsl
float Angle = atan2(P.y, P.x);
```

`atan2(y, x)` 根据二维向量的 X、Y 分量返回对应角度。

它的输出范围为：

\[
-\pi \leq Angle \leq \pi
\]

在常见数学坐标约定下：

| 方向 | Angle |
|---|---:|
| 右侧 | 0 |
| 上方 | π/2 |
| 左侧 | π 或 -π |
| 下方 | -π/2 |

这里的角度是弧度，不是角度制。

### 4.2 将角度映射到 0–1

由于 Angle 的范围是 -π 到 π，如果希望像处理 UV 一样使用 0–1 范围，可以进行归一化：

```hlsl
float Angle01 = frac(Angle / (2.0 * PI) + 1.0);
```

处理过程：

1. 除以 `2π`，将角度转换为以完整圆周为单位的数值。
2. 加 1，将负值部分移动到正数范围。
3. 使用 Frac 将结果转换为周期性的 0–1 数值。

在上述坐标约定下：

| 方向 | Angle01 |
|---|---:|
| 右侧 | 0 或 1 |
| 上方 | 0.25 |
| 左侧 | 0.5 |
| 下方 | 0.75 |

因此，Angle01 可以理解为围绕中心点的一圈归一化角度坐标。

这里也需要注意：0 和 1 实际上代表同一个方向。角度坐标具有周期性，所以在 0/1 交界处需要考虑接缝问题。

### 4.3 使用 Step 构造角度区域

有了 Angle01 后，就可以根据角度阈值划分区域：

```hlsl
float Mask = 1.0 - step(AngleThreshold, Angle01);

return Mask;
```

这会根据 Angle01 与阈值的关系生成一个角度范围遮罩。

由于角度是围绕中心点循环的，因此它与之前直接使用 UV.x 构造的直线遮罩有所不同。

### 4.4 使用 Rotation 控制角度旋转

如果希望角度遮罩随时间旋转，可以在归一化角度上减去一个随时间变化的 Rotation：

```hlsl
float Rotation = Time * Speed;

float RotatedAngle = frac(Angle01 - Rotation);
```

其中：

- Rotation：控制角度偏移。
- Speed：控制旋转变化速度。
- Frac：保证角度偏移后的结果继续保持周期性。

正负号会影响角度坐标的变化方向，但最终视觉上的顺时针或逆时针，还会受到 UV 的 V 轴方向和当前坐标映射方式影响。

我在实践中也注意到，不能只根据数学坐标约定就直接判断画面中的旋转方向，需要结合实际 UV 方向观察。

### 4.5 结合径向遮罩和角度遮罩

径向遮罩负责控制距离范围，角度遮罩负责控制方向范围。

因此，可以把两者相乘：

```hlsl
float FinalMask = RadialMask * AngularMask;

return FinalMask;
```

这样就可以同时限制：

- 距离中心点的范围。
- 相对于中心点的角度范围。

通过这种方式，可以从圆形遮罩进一步构造扇形区域、雷达扇区等效果。

### 4.6 角度周期接缝

角度归一化后，右侧方向同时对应 0 和 1。

例如，角度数值可能从 0.98 变化到 0.99，再跳回 0.00，然后继续到 0.01。

这并不意味着角度发生了不连续的空间变化，而是周期数值在边界处重新开始。

因此，如果扇形区域跨越 0/1 接缝，不能简单地使用普通的起始值和结束值比较，否则可能把本应连续的扇形切成两个区域。

## 五、Day 19：角度范围、起始方向与边缘控制

### 5.1 AngleWidth 控制扇形角度范围

前一天已经可以根据 Angle01 构造角度遮罩，但如果希望控制扇形的角度范围，就需要引入 AngleWidth。

AngleWidth 使用 0–1 表示一整圈的比例，因此：

\[
AngleDegrees=AngleWidth\times360^\circ
\]

例如：

- AngleWidth = 0.25：对应 90°。
- AngleWidth = 0.5：对应 180°。
- AngleWidth ≈ 0.0833：对应约 30°。

因此，AngleWidth 越大，扇形覆盖的角度范围越大。

### 5.2 StartAngle 控制起始方向

为了让扇形不再固定从某个角度开始，可以使用 StartAngle：

```hlsl
float RelativeAngle = frac(Angle01 - StartAngle);
```

这里的逻辑是：

1. Angle01 表示当前像素的绝对归一化角度。
2. 减去 StartAngle，将角度坐标相对于新的起始方向重新计算。
3. Frac 将结果重新映射到 0–1 周期范围。

这样就可以把扇形的起点移动到指定方向。

我对这一步的理解是：**Angle01 决定像素原本位于圆周的哪个方向，StartAngle 则决定从哪个方向开始重新计算角度。**

StartAngle 改变后，扇形整体会沿圆周移动，但不会直接改变扇形的角度宽度。

### 5.3 使用 AngleWidth 限制扇形范围

得到 RelativeAngle 后，就可以根据 AngleWidth 构造角度遮罩：

```hlsl
float AngularMask = 1.0 - step(
    AngleWidth,
    RelativeAngle
);

return AngularMask;
```

当 RelativeAngle 小于 AngleWidth 时，遮罩为 1；超过 AngleWidth 后，遮罩为 0。

因此：

- StartAngle 控制扇形从哪里开始。
- AngleWidth 控制扇形覆盖多大的角度范围。

两者共同决定扇形的起始方向和范围。

### 5.4 AngularSoftness 控制结束边缘

如果不希望扇形结束位置出现硬边，可以使用 SmoothStep：

```hlsl
float AngularMask = 1.0 - smoothstep(
    AngleWidth,
    AngleWidth + AngularSoftness,
    RelativeAngle
);

return AngularMask;
```

AngularSoftness 控制扇形结束边界的平滑过渡范围。

需要注意，这种写法主要处理的是结束边缘，并没有同时柔化开始边缘。

### 5.5 StartSoftness 控制开始边缘

如果还希望起始边缘也有平滑过渡，可以增加一个 StartMask：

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

其中：

- StartMask：负责起始边缘从 0 平滑变为 1。
- EndMask：负责结束边缘从 1 平滑变为 0。
- 两者相乘：保留中间完整的角度区域。

这里需要注意，StartSoftness 和 AngularSoftness 不应占满整个 AngleWidth，否则两个过渡区域可能互相挤压，导致中间没有足够的完整亮度区域。

一个基本条件是：

\[
StartSoftness+AngularSoftness<AngleWidth
\]

这样才能保留中间的完整遮罩区域。

## 六、本阶段的核心理解与调试思路

### 6.1 径向遮罩与角度遮罩解决不同问题

本阶段逐渐从一维遮罩扩展到二维极坐标遮罩。

两种遮罩的输入不同，控制的内容也不同：

| 遮罩类型 | 主要输入 | 控制内容 |
|---|---|---|
| 圆形遮罩 | Dist | 距离中心点的范围 |
| 圆环遮罩 | Dist、InnerRadius、OuterRadius | 距离范围中的环形区域 |
| 动态圆环 | Dist、CurrentRadius | 当前扫描环的位置 |
| 角度遮罩 | Angle01 | 围绕中心点的方向 |
| 扇形遮罩 | RelativeAngle、AngleWidth | 角度起点和覆盖范围 |

如果只需要控制离中心多远，使用 Dist；如果还需要控制方向，就需要加入 Angle。

### 6.2 识别不同变量所在的空间

在这些代码中，虽然很多变量都是 float，但它们表达的含义并不相同。

例如：

- UV：二维坐标。
- P：相对于中心点的二维偏移向量。
- Dist：实际径向距离。
- Angle：弧度角。
- Angle01：归一化后的周期角度。
- RelativeAngle：相对于 StartAngle 的角度位置。

不能只看变量类型判断含义，还需要理解它经过了哪些计算。

### 6.3 先单独输出中间结果

如果最终扇形或圆环效果不正确，可以逐步检查：

1. 输出 Dist，确认径向距离分布。
2. 输出 RadialMask，确认圆形或圆环范围。
3. 输出 Angle01，确认角度分布。
4. 输出 RelativeAngle，确认 StartAngle 是否正确。
5. 输出 AngularMask，确认角度范围。
6. 最后将径向和角度遮罩相乘，检查最终效果。

这样可以把问题定位到具体的计算环节，而不是直接修改最终代码。

## 七、本阶段总结

Day 16–19 的实践，是从简单的 UV 阈值遮罩逐渐扩展到基于二维坐标的程序化遮罩。

整个学习过程可以概括为：

- Day 16：通过 UV 到中心点的距离构造圆形遮罩。
- Day 17：使用内外半径构造圆环，并通过 Time 和 Abs 实现动态径向扫描。
- Day 18：使用 atan2 将二维坐标转换成角度，构造角度遮罩。
- Day 19：使用 StartAngle、AngleWidth 和边缘柔化参数控制扇形区域。

其中最重要的认识是：

**Dist 负责描述距离，Angle 负责描述方向。**

当两者结合时，就可以在二维 UV 空间中同时控制径向范围和角度范围，为后续雷达扫描等综合效果提供基础。
