# C1 — HLSL Mask 基础、混合与数值重映射

**学习范围：Day 9–Day 12**  
**实践环境：Unreal Engine 5.4.4 / Material Custom Node**

## 一、实践目的

前面已经学习了 HLSL 的基础数据类型、向量和运算。本阶段开始将这些基础知识应用到材质遮罩中，理解如何通过数值计算生成遮罩，并利用遮罩控制材质颜色混合。

主要学习内容：

- 理解 Mask 的基本概念和用途。
- 使用 `Lerp` 控制两个颜色或材质属性之间的混合。
- 使用 Dot Product 生成基于方向关系的遮罩。
- 使用 `normalize`、`saturate` 等函数处理输入数值。
- 使用 `step`、`smoothstep` 构造不同类型的遮罩。
- 使用 `Power` 和 `OneMinus` 调整遮罩的数值分布。
- 学会单独输出遮罩，观察它的实际分布。

## 二、Day 9：Mask 基础与 Lerp 混合

### 2.1 Mask 的基本概念

Mask（遮罩）可以理解为一个用于控制效果范围的数值信号。

在 Shader 中，Mask 通常使用 0–1 范围内的标量值：

- 0：不参与或不显示目标效果。
- 1：完全参与或显示目标效果。
- 0–1 之间：根据数值控制参与程度。

Mask 本身并不一定是一张黑白贴图，也可以通过数学运算、UV、法线、世界坐标、时间等方式实时计算出来。

例如，使用 UV.x 作为输入，通过阈值判断生成一个简单遮罩：

```hlsl
float Mask = step(0.5, UV.x);
return Mask;
```

这样就可以根据 UV.x 的数值，把表面划分成两个区域。

### 2.2 使用 Lerp 控制颜色混合

`lerp(A, B, Alpha)` 用于在 A 和 B 之间进行线性插值。

```hlsl
float3 ColorA = float3(0.0, 0.0, 1.0);
float3 ColorB = float3(1.0, 0.0, 0.0);

float3 FinalColor = lerp(ColorA, ColorB, Mask);

return FinalColor;
```

其中：

- Mask = 0：输出 ColorA。
- Mask = 1：输出 ColorB。
- Mask = 0.5：输出两者之间的中间颜色。

可以把 Mask 理解成控制 A、B 混合比例的参数。

这里需要注意，Lerp 不负责生成遮罩。它只根据传入的 Alpha 决定混合比例，遮罩的形状和分布由输入的 Mask 决定。

### 2.3 Mask 的不同来源

Mask 可以通过不同数据来源生成，例如：

| 来源 | 控制依据 | 常见用途 |
|---|---|---|
| UV | 表面纹理坐标 | 条纹、渐变、重复图案 |
| N·V | 法线与视线方向 | Fresnel 类效果 |
| World Position | 世界坐标 | 世界高度渐变、场景扫描 |
| Object Position | 物体局部坐标 | 跟随物体的局部效果 |
| 灰度贴图 | 贴图像素亮度 | 材质混合、细节控制 |
| Slope / Normal | 表面朝向 | 积雪、地表材质混合 |

这些来源决定 Mask 在空间中的分布方式，后续还可以通过数学函数进一步修改它的数值。

## 三、Day 10：Dot Product 与基础数值处理

### 3.1 Normalize

`normalize()` 用于将向量转换为单位向量，也就是保持方向不变，将长度调整为 1。

```hlsl
float3 Direction = normalize(InputVector);
```

单位向量的长度为 1。

在使用 Dot Product 判断两个方向之间的夹角时，通常会先对输入向量进行归一化，这样点积结果才能直接对应夹角余弦值。

### 3.2 Dot Product 生成遮罩

Dot Product 可以计算两个向量对应分量相乘后相加的结果。

```hlsl
float DotValue = dot(A, B);
```

当 A、B 都是单位向量时：

\[
DotValue = \cos(\theta)
\]

其中 θ 是两个向量之间的夹角。

对于单位向量：

- 同方向：结果为 1。
- 垂直：结果为 0。
- 反方向：结果为 -1。

可以通过 Dot Product 得到一个反映方向关系的数值，再将它用于遮罩计算。

### 3.3 Saturate

` saturate()` 用于将数值限制在 0–1 范围内。

```hlsl
float Mask = saturate(DotValue);
return Mask;
```

它的作用是：

- 小于 0 的值变为 0。
- 大于 1 的值变为 1。
- 处于 0–1 之间的值保持不变。

Dot Product 的结果可能处于 -1 到 1 之间，因此使用 `saturate()` 可以将其转换为适合直接控制 Lerp 的数值范围。

需要注意，`saturate()` 只负责限制范围，不会自动改变遮罩的空间分布来源。

### 3.4 Dot、Saturate 与 Lerp 组合

将 Dot Product、Saturate 和 Lerp 组合起来，可以构造一个简单的方向混合效果：

```hlsl
float DotValue = dot(normalize(A), normalize(B));

float Mask = saturate(DotValue);

float3 FinalColor = lerp(ColorA, ColorB, Mask);

return FinalColor;
```

整体逻辑：

1. 对两个输入方向进行归一化。
2. 使用 Dot Product 计算方向关系。
3. 使用 Saturate 将结果限制在 0–1。
4. 将处理后的结果作为 Lerp 的 Alpha，控制颜色混合。

这也是后续构造方向遮罩、角度遮罩和表面朝向效果时会用到的基础思路。

### 3.5 单独观察 Mask

实践中需要养成一个习惯：当遮罩效果不符合预期时，先不要直接观察最终混合结果，而是将 Mask 单独接到 Base Color 或 Emissive 上。

这样可以把数值分布转换成黑白或灰度显示：

- 黑色：Mask 接近 0。
- 白色：Mask 接近 1。
- 灰色：Mask 处于中间值。

通过单独观察遮罩，可以更容易判断问题来自遮罩计算本身，还是后面的颜色混合。

## 四、Day 11：Step、SmoothStep 与遮罩边缘

### 4.1 Step：硬边遮罩

`step(edge, x)` 根据阈值生成二值结果。

```hlsl
float Mask = step(0.5, UV.x);
return Mask;
```

判断规则：

- `x < edge`：输出 0。
- `x >= edge`：输出 1。

因此，Step 生成的遮罩只有 0 和 1，没有中间的渐变值，适合构造清晰的硬边区域。

### 4.2 SmoothStep：平滑过渡遮罩

` smoothstep(edge0, edge1, x)` 可以在两个阈值之间生成平滑过渡。

```hlsl
float Mask = smoothstep(0.1, 0.9, UV.x);
return Mask;
```

其基本表现为：

- 小于 0.1：输出 0。
- 等于 0.1：输出 0。
- 处于 0.1–0.9：从 0 平滑过渡到 1。
- 等于 0.9：输出 1。
- 大于 0.9：输出 1。

与 Step 相比，SmoothStep 会产生中间灰度值，因此可以让遮罩边缘不再是完全生硬的黑白分界。

### 4.3 Transition Width

SmoothStep 的两个边界值决定了过渡区间。

例如：

```hlsl
float Mask = smoothstep(0.2, 0.8, UV.x);
```

与：

```hlsl
float Mask = smoothstep(0.4, 0.6, UV.x);
```

相比：

- 0.2–0.8 的过渡区间更宽。
- 0.4–0.6 的过渡区间更窄。

因此，两个阈值之间的差值决定了数值过渡范围。

这里的过渡范围是输入数值空间中的范围。最终在模型表面上看起来有多宽，还取决于输入数值在空间中的分布。

### 4.4 Step 与 SmoothStep 的区别

| 对比 | Step | SmoothStep |
|---|---|---|
| 输出 | 0 或 1 | 0 到 1 |
| 边界 | 硬边 | 平滑过渡 |
| 中间灰度 | 没有 | 有 |
| 常见用途 | 二值判断、硬边遮罩 | 柔和混合、渐变边缘 |

两者都可以用于 Lerp 的 Alpha。

Step 生成的结果会让 A、B 之间形成明显的区域分界；SmoothStep 则允许两个结果在过渡区间内逐渐混合。

## 五、Day 12：Power 与 OneMinus 数值重映射

### 5.1 Power 调整遮罩分布

`pow(x, Power)` 用于对输入数值进行幂运算。

```hlsl
float Mask = pow(InputMask, Power);
return Mask;
```

当输入值处于 0–1 范围内时：

- Power = 1：数值保持不变。
- Power > 1：中间数值变小。
- 0 < Power < 1：中间数值变大。

例如：

\[
0.5^2=0.25
\]

\[
\sqrt{0.5}\approx0.707
\]

因此，Power 可以改变遮罩中间数值的分布，使某些区域更接近 0 或 1。

需要区分：Power 修改的是已经生成的数值分布，并不直接决定遮罩最初从哪里来。

### 5.2 OneMinus 反转遮罩

`1.0 - Mask` 可以将遮罩反转：

```hlsl
float InvertedMask = 1.0 - Mask;
return InvertedMask;
```

当原始 Mask 为：

- 0：反转后为 1。
- 0.5：反转后仍为 0.5。
- 1：反转后为 0。

因此，OneMinus 可以交换遮罩的黑白区域。

如果将反转后的遮罩用于 Lerp：

```hlsl
float3 FinalColor = lerp(ColorA, ColorB, 1.0 - Mask);
```

那么原来由 A 控制的区域会转而显示 B，反之亦然。

### 5.3 OneMinus 与交换 Lerp 输入

下面两种写法在数学结果上等价：

```hlsl
float3 ResultA = lerp(A, B, 1.0 - Mask);

float3 ResultB = lerp(B, A, Mask);
```

因为：

\[
lerp(A,B,1-M)=lerp(B,A,M)
\]

所以，反转 Mask 和交换 Lerp 的 A、B 输入，都可以改变两个内容的对应关系。

但两者的操作位置不同：

- OneMinus：修改遮罩数值。
- 交换 A、B：修改混合两端的内容顺序。

实际制作时，可以根据节点结构和代码可读性选择合适的方式。

## 六、遮罩构造与调试思路

通过 Day 9–12 的学习，可以把一个基础遮罩效果拆成三个部分：

### 6.1 确定遮罩来源

先确定希望根据什么信息划分区域：

- UV 坐标。
- 法线或方向关系。
- 世界坐标或局部坐标。
- 灰度贴图。
- 其他程序化计算结果。

### 6.2 调整数值分布

根据需要使用不同函数处理遮罩：

| 函数 | 主要作用 |
|---|---|
| `step()` | 根据阈值生成硬边二值遮罩 |
| `smoothstep()` | 生成平滑过渡 |
| `saturate()` | 将数值限制在 0–1 |
| `pow()` | 改变中间数值的分布 |
| `1.0 - Mask` | 反转遮罩 |

这些函数可以组合使用，但需要清楚每一步修改的是输入范围、边缘过渡还是数值分布。

### 6.3 使用 Lerp 控制最终效果

最后将处理后的 Mask 接入 Lerp：

```hlsl
float3 FinalColor = lerp(ColorA, ColorB, Mask);

return FinalColor;
```

Mask 决定 A、B 在不同区域中的混合比例。

### 6.4 调试时单独观察遮罩

如果最终效果不正确，可以依次检查：

1. 遮罩输入来源是否正确。
2. 输入数值是否处于预期范围。
3. Step 或 SmoothStep 的阈值是否合理。
4. Power 是否改变了预期的数值分布。
5. OneMinus 是否反转了遮罩。
6. Lerp 的 A、B 顺序和 Alpha 是否正确。

不要只根据最终颜色判断遮罩是否正确。先将 Mask 单独接到 Base Color 或 Emissive，确认它的黑白分布，再检查最终混合。

## 七、本阶段总结

Day 9–12 是从 HLSL 基础语法进入 Shader 遮罩构造的重要阶段。

通过这几天的实践，逐步建立了一个比较完整的遮罩处理思路：

**确定遮罩来源 → 计算遮罩数值 → 调整数值分布 → 使用 Lerp 控制最终效果。**

其中：

- Lerp 负责根据 Alpha 混合两个输入。
- Dot Product 可以根据向量方向关系生成数值。
- Saturate 可以限制数值范围。
- Step 和 SmoothStep 可以根据阈值生成不同边缘特征的遮罩。
- Power 可以改变遮罩的中间数值分布。
- OneMinus 可以反转遮罩。

这部分内容也是后续程序化遮罩、径向效果、扫描效果、UV 扭曲和世界空间效果的基础。
