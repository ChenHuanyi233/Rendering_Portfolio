# E2 — UV 动画与程序化波形扭曲

**对应学习内容：Day 22-23**  
**技术方向：UE5 Material / HLSL / UV Animation / Procedural Distortion**

## 一、实践目的

本次实践主要学习如何使用 Time、Sin 等函数改变 UV 坐标，让纹理产生连续运动、周期性运动以及波形扭曲效果。

Day 21 已经学习了 UV 平移、缩放和旋转，本次则是在这些基础上进一步加入时间和波形，让 UV 坐标不再只是进行固定变换，而是能够根据时间和空间位置动态变化。

这两天的内容主要分为三个部分：

1. 使用 Time 控制 UV 坐标平移，实现连续或周期性动画。
2. 使用 Sin 构造波形，让不同位置的 UV 产生不同偏移，实现扭曲。
3. 将多个波形组合，构造更复杂的 UV 扰动效果。

## 二、基于 Time 的 UV 动画（Day 22）

### 2.1 连续 UV 平移

最基础的动态 UV 仍然是通过 Time 改变 UV 坐标：

```hlsl
float2 NewUV = UV + Time * Speed;
return NewUV;
```

其中：

- `Time`：表示经过的时间。
- `Speed`：控制 U、V 两个方向的偏移速度。
- `NewUV`：最终用于纹理采样的新坐标。

Speed 是 float2，因此可以分别控制两个方向：

- Speed.x 控制 U 方向。
- Speed.y 控制 V 方向。

如果某个方向的 Speed 为负数，就会反转该方向的坐标变化趋势。

这里与 Day 21 的静态 UV 平移相同，只是将原本固定的 Offset 替换成了随时间变化的数值。

### 2.2 周期性 UV 偏移

如果希望 UV 偏移能够周期性重复，可以使用 frac：

```hlsl
float2 Offset = frac(Time * Speed);
float2 NewUV = UV + Offset;

return NewUV;
```

`frac()` 会将数值限制在周期性的 0-1 范围内，使偏移量重复变化。

需要注意，frac 不是简单地将数值限制在 0-1 后保持不变，而是每当数值跨过整数时，就重新从小数部分开始。

另外，纹理采样是否能够重复，还与 Texture Sampler 的寻址模式有关：

- Wrap：超出 0-1 的 UV 会重复采样。
- Clamp：超出范围的 UV 会被限制在纹理边缘。

因此，UV 数值周期变化与纹理采样重复是两个需要分别理解的概念。

### 2.3 使用 Sin 构造周期性偏移

除了使用 frac 让偏移循环，还可以通过 Sin 构造往复运动：

```hlsl
float Wave = sin(Time * Speed);
float Offset = Wave * Amplitude;

float2 NewUV = UV + float2(Offset, 0.0);

return NewUV;
```

Sin 的原始输出范围为 -1 到 1，因此 Offset 会围绕 0 进行正负变化。

- `Speed`：控制波形随时间变化的速度。
- `Amplitude`：控制 UV 偏移的幅度。
- `Wave`：随时间周期性变化的数值。

如果希望偏移只在 0 到正向范围内变化，可以将 Sin 映射到 0-1：

```hlsl
float Wave = sin(Time * Speed) * 0.5 + 0.5;
float Offset = Wave * Amplitude;
```

这样就得到一个单方向范围内变化的偏移量。

这里我逐渐理解到，Sin 不只是用来制作颜色明暗变化，也可以直接作为 UV 偏移的数值来源。

## 三、基于 UV 位置的波形扭曲（Day 22）

### 3.1 从整体移动到局部位置变化

前面的 UV 动画主要依赖 Time，因此同一时刻的偏移量对整个平面基本相同。

如果希望不同位置产生不同的偏移，就可以把 UV 的某个分量加入 Sin 的输入：

```hlsl
float Wave = sin(UV.y * Frequency + Time * Speed);

float Offset = Wave * Amplitude;

float2 NewUV = UV + float2(Offset, 0.0);

return NewUV;
```

这里的关键是：

```hlsl
sin(UV.y * Frequency + Time * Speed)
```

UV.y 决定不同位置的波形相位，Time 则让波形随时间变化。

由于不同 V 位置的 Sin 输入不同，所以每一行会得到不同的 U 方向偏移，最终使纹理产生弯曲和波动效果。

### 3.2 参数作用

| 参数 | 作用 |
|---|---|
| Frequency | 控制空间波形的疏密 |
| Speed | 控制波形随时间变化的速度 |
| Amplitude | 控制 UV 偏移幅度 |

其中：

- Frequency 越大，同样的 UV 范围内波形变化越密集。
- Speed 越大，波形相位变化越快。
- Amplitude 越大，UV 偏移距离越大，扭曲程度越明显。

这里需要区分 Frequency 和 Speed：

- Frequency 主要控制空间方向上的波形密度。
- Speed 主要控制时间方向上的变化速度。

例如：

```hlsl
sin(UV.y * Frequency + Time * Speed)
```

前半部分决定不同位置的波形分布，后半部分决定波形如何随时间移动。

### 3.3 双轴 UV 扭曲

如果只改变 U 坐标，纹理主要表现为单方向扭曲。

为了让 U、V 两个方向都产生变化，可以分别计算两个波形：

```hlsl
float WaveX = sin(UV.y * Frequency + Time * Speed);
float WaveY = sin(UV.x * Frequency + Time * Speed);

float2 Offset = float2(WaveX, WaveY) * Amplitude;

float2 NewUV = UV + Offset;

return NewUV;
```

这里：

- WaveX 根据 UV.y 计算，用来控制 U 方向的偏移。
- WaveY 根据 UV.x 计算，用来控制 V 方向的偏移。
- 两个波形组合成一个 float2 Offset。

通过这种方式，纹理不再只沿一个方向产生扭曲，而是可以在两个方向同时发生变化。

需要注意，WaveX 使用 UV.y，并不意味着它改变的是 V 坐标；实际偏移方向由 Offset.x 和 Offset.y 的位置决定。

## 四、多重波形组合（Day 23）

### 4.1 多个波形叠加

单个 Sin 波形的变化比较规律，如果希望得到更复杂的扭曲形状，可以将多个不同频率和速度的波形叠加：

```hlsl
float Wave1 = sin(UV.y * Frequency1 + Time * Speed1);
float Wave2 = sin(UV.y * Frequency2 + Time * Speed2);

float Offset = Wave1 * Amplitude1
             + Wave2 * Amplitude2;

float2 NewUV = UV + float2(Offset, 0.0);

return NewUV;
```

这里两个波形分别拥有自己的 Frequency、Speed 和 Amplitude。

- 不同 Frequency 会改变波形在空间中的疏密。
- 不同 Speed 会改变波形随时间变化的速度。
- 不同 Amplitude 会改变各波形对最终偏移的影响程度。

两个波形相加后，最终 Offset 不再是单一 Sin 曲线，而是由多个波形共同决定的复合结果。

### 4.2 双轴多重波形

同样可以将多重波形应用到两个方向：

```hlsl
float WaveX = sin(UV.y * Frequency + Time * Speed);
float WaveY = sin(UV.x * Frequency + Time * Speed);

float2 Offset = float2(WaveX, WaveY) * Amplitude;

float2 NewUV = UV + Offset;

return NewUV;
```

在进一步参数化时，可以让两个方向使用独立的 Frequency、Speed 和 Amplitude，从而分别控制两个方向的扭曲表现。

例如：

- U 方向使用一组波形参数。
- V 方向使用另一组波形参数。

这样能够避免两个方向的变化完全一致，让最终扭曲效果更灵活。

### 4.3 Frequency、Speed 和 Amplitude 的关系

在这次实践中，我逐渐理解到这三个参数虽然都会影响最终效果，但控制的是不同方面：

**Frequency：空间变化密度**

在 `sin(UV * Frequency)` 中，Frequency 控制 UV 空间中波形变化的密集程度。

例如，当 UV 范围为 0-1 时：

- Frequency = 2π：在一个 UV 单位范围内完成一个周期。
- Frequency = 4π：在一个 UV 单位范围内完成两个周期。

这里的 Frequency 可以理解为弧度/UV 单位，因为 Sin 的输入使用弧度。

**Speed：时间变化速度**

Speed 控制 Time 对波形相位的影响程度。Speed 越大，同样经过一段时间，波形变化的相位越多。

**Amplitude：偏移幅度**

Amplitude 控制最终 UV 坐标偏移的大小。它不会直接改变波形的疏密，而是决定波形对纹理采样位置产生多大影响。

因此，调整这三个参数时，应该分别观察空间密度、运动速度和扭曲幅度，而不是把它们当作相同类型的强度参数。

## 五、实践总结

本次实践让我从简单的 UV 平移进一步学习到了程序化波形扭曲。

Day 22 主要是理解如何使用 Time 控制 UV 动画，以及如何将 UV 位置加入 Sin 输入，让不同位置产生不同的偏移。

Day 23 则进一步将多个波形组合起来，并尝试双轴扭曲和独立参数控制。

这两天最重要的收获是：

1. **UV 动画和 UV 扭曲的区别**：整体平移通常让所有位置使用相同的偏移；波形扭曲则让偏移随空间位置变化。
2. **Sin 可以作为 UV 偏移的数值来源**：通过 UV 和 Time 控制波形分布与运动。
3. **双轴扭曲由两个偏移分量共同决定**：偏移方向由 Offset.x、Offset.y 决定，波形输入可以来自另一个 UV 分量。
4. **多个波形可以叠加**：不同频率、速度和幅度的波形组合后，可以得到更复杂的扭曲形态。
5. **参数需要分开理解**：Frequency 控制空间密度，Speed 控制时间变化速度，Amplitude 控制偏移幅度。

这些内容为下一阶段的局部 UV 扭曲和热扰动效果打下了基础。