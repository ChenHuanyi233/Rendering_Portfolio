# E 模块技术总结：HLSL UV 坐标变换与程序化扭曲

## 一、模块学习目标

本模块围绕 UV 坐标变换与程序化扭曲展开，从基础的 UV 平移、缩放、旋转开始，逐步学习 UV 动画、正弦波扰动，以及利用遮罩限制扭曲范围，最终独立构造局部热扰动效果。

这一模块最重要的认识是：**UV 不只是用来读取纹理的坐标，也可以作为一组能够通过数学运算主动改变的采样坐标。**

通过改变 UV，能够控制纹理从哪里采样、以什么速度移动、如何旋转，以及如何产生动态形变。

## 二、UV 基础变换（Day 21）

### 1. UV 平移

通过给 UV 加上偏移量，可以改变纹理采样的位置：

```hlsl
float2 NewUV = UV + Offset;
```

Offset 可以是 float2，分别控制 U、V 两个方向的偏移。

需要注意的是，采样坐标的变化方向与最终看到的纹理移动方向可能相反。因为这里改变的是采样位置，而不是直接移动纹理本身。

### 2. UV 缩放

```hlsl
float2 NewUV = UV * Scale;
```

Scale 控制 UV 坐标变化的速度。

- Scale 大于 1：UV 坐标变化更快，配合 Wrap 寻址时，纹理重复次数增加，单个纹理图案看起来更小。
- Scale 小于 1：UV 坐标变化更慢，采样范围缩小，纹理图案看起来更大。

直接缩放 UV 会以坐标原点为中心。如果希望围绕指定中心缩放，需要先减去中心，再进行缩放，最后加回中心：

```hlsl
float2 P = UV - Center;
float2 ScaledUV = P * Scale;
float2 NewUV = ScaledUV + Center;
```

### 3. UV 旋转

二维旋转需要使用 Sin 和 Cos 共同计算新的 U、V 坐标：

```hlsl
float2 P = UV - Center;

float SinA = sin(Angle);
float CosA = cos(Angle);

float2 RotatedUV;
RotatedUV.x = P.x * CosA - P.y * SinA;
RotatedUV.y = P.x * SinA + P.y * CosA;

float2 NewUV = RotatedUV + Center;
```

Angle 使用弧度制。

这里需要注意，旋转不是让 U 只使用 Cos、V 只使用 Sin，而是两个新坐标都由原来的两个分量共同计算得到。

### 4. 组合变换

平移、缩放和旋转可以组合使用。一个常见的思路是：

1. 减去 Center，将坐标转换为以指定中心为参考的相对坐标。
2. 对相对坐标进行缩放。
3. 对缩放后的坐标进行旋转。
4. 加回 Center。
5. 最后添加额外的 UV Offset。

变换顺序会影响结果。尤其是非均匀缩放与旋转组合时，不能随意交换顺序。

## 三、UV 动画与程序化波形（Day 22-23）

### 1. 连续 UV 动画

将 Time 乘以 Speed，再添加到 UV 上，可以让采样坐标随时间持续变化：

```hlsl
float2 NewUV = UV + Time * Speed;
```

Speed 可以是 float2，分别控制 U、V 两个方向的移动速度。

Time 表示经过的时间，Speed 控制单位时间内坐标变化的幅度。

如果使用：

```hlsl
float2 NewUV = UV + frac(Time * Speed);
```

就可以让偏移值周期性回到 0-1 范围内。

这里需要区分两个概念：

- `frac()`：对数值取小数部分，让数值产生周期性变化。
- Texture Sampler 的 Wrap：控制 UV 超出 0-1 时如何寻址纹理。

两者都可能参与重复效果，但解决的问题并不相同。

### 2. Sin 波驱动 UV 偏移

Sin 可以产生周期性变化：

```hlsl
float Offset = sin(Time * Speed) * Amplitude;
```

Sin 的输出范围是 -1 到 1，因此乘以 Amplitude 后，偏移范围是 -Amplitude 到 +Amplitude。

如果映射到 0-1：

```hlsl
float Offset = sin(Time * Speed) * 0.5 + 0.5;
```

就会得到一个始终非负的周期性变化值。

### 3. 空间波形扭曲

除了让偏移量随时间变化，也可以让不同位置产生不同偏移：

```hlsl
float Wave = sin(UV.y * Frequency + Time * Speed);
float Offset = Wave * Amplitude;

float2 NewUV = UV + float2(Offset, 0.0);
```

这里有两个重要部分：

- `UV.y * Frequency`：控制波形在空间中的分布。
- `Time * Speed`：控制波形随时间推进的速度。

因为偏移量由 UV.y 决定，所以不同 V 坐标的位置会得到不同的 U 偏移，从而形成波浪形扭曲。

### 4. 双方向与多波形扭曲

双方向扭曲：

```hlsl
float WaveX = sin(UV.y * Frequency + Time * Speed);
float WaveY = sin(UV.x * Frequency + Time * Speed);

float2 Offset = float2(WaveX, WaveY) * Amplitude;
float2 NewUV = UV + Offset;
```

U 方向偏移由 V 坐标控制，V 方向偏移由 U 坐标控制。

也可以叠加多个不同频率和速度的波形：

```hlsl
float Wave1 = sin(UV.y * Frequency1 + Time * Speed1);
float Wave2 = sin(UV.y * Frequency2 + Time * Speed2);

float Offset = Wave1 * Amplitude1
             + Wave2 * Amplitude2;
```

不同波形叠加后，可以得到比单一正弦波更复杂的扰动。

### 5. Frequency、Speed 与 Amplitude

这三个参数需要明确区分：

- Frequency：控制波形在空间中的密度。对于 `sin(UV * Frequency)`，Frequency 的单位是每单位 UV 对应的弧度变化量。Frequency 为 2π 时，在一个 UV 单位内完成一个周期。
- Speed：控制波形随时间变化的速度，也就是时间相位的变化速度。
- Amplitude：控制 UV 偏移的幅度，决定扭曲的强弱。

## 四、局部 UV 扭曲与热扰动（Day 24）

### 1. 构造局部径向遮罩

首先计算当前 UV 与指定中心之间的相对位置和距离：

```hlsl
float2 P = UV - Center;
float Dist = length(P);

float Mask = 1.0 - smoothstep(
    Radius,
    Radius + EdgeSoftness,
    Dist
);
```

这里：

- P：当前像素 UV 相对于 Center 的偏移向量，包含相对方向和位置。
- Dist：P 的长度，是当前点到 Center 的直线距离。
- Radius：控制遮罩的主要半径。
- EdgeSoftness：控制边界过渡范围。
- `1.0 - smoothstep(...)`：让中心区域保持较高数值，向外逐渐过渡到 0。

这一步得到的是一个局部圆形遮罩，可以用来限制后续效果的作用范围。

### 2. 将波形扭曲限制在遮罩范围内

在已有的双方向波形基础上，加入 Mask：

```hlsl
float WaveX = sin(UV.y * Frequency + Time * Speed);
float WaveY = sin(UV.x * Frequency + Time * Speed);

float2 Offset = float2(
    WaveX * AmplitudeX,
    WaveY * AmplitudeY
);

float2 NewUV = UV + Offset * Mask;
```

这里最关键的是：

```hlsl
Offset * Mask
```

Mask 为 0 时，偏移量为 0，UV 不发生扭曲；Mask 为 0.5 时，偏移量变为原来的一半；Mask 为 1 时，使用完整偏移量。

因此，遮罩不仅可以决定效果出现在哪里，也可以控制效果从中心到边缘逐渐减弱的程度。

AmplitudeX 和 AmplitudeY 分别控制两个 UV 分量的偏移幅度，可以通过不同数值让两个方向的扰动强度不一样。

### 3. 独立构造局部热扰动效果

这一阶段将前面学过的内容组合起来，形成完整的局部 UV 扭曲流程：

1. 使用 UV 和 Center 计算相对位置。
2. 使用 length 计算径向距离。
3. 使用 smoothstep 构造局部遮罩。
4. 使用 Sin 根据 UV 和 Time 生成两个方向的波形。
5. 将两个方向的波形组合成 float2 Offset。
6. 使用 Offset * Mask 控制扰动范围。
7. 将偏移量添加到原始 UV，得到 NewUV。

最终效果由几组参数共同控制：

- Radius：局部效果范围。
- EdgeSoftness：边缘过渡。
- Frequency：波形空间密度。
- Speed：波形动画速度。
- AmplitudeX / AmplitudeY：两个方向的扭曲幅度。

在实践中，AmplitudeX、AmplitudeY 和 Frequency 对最终扭曲形态有比较明显的影响。

## 五、性能与实现理解

UV 扭曲主要改变的是纹理采样坐标，而不是直接改变模型几何形状。

因此，UV 扭曲和顶点位移属于不同类型的操作：

- UV 扭曲：改变纹理从什么坐标采样。
- 顶点位移：改变几何顶点的位置。

另外，局部遮罩并不意味着遮罩外的 HLSL 运算会自动跳过。即使 Mask 为 0，前面计算波形和 Offset 的指令仍然可能执行。

UV 扭曲本身也不必然增加纹理采样次数，实际性能还需要结合纹理采样数量、Shader 指令和最终编译结果判断。

## 六、模块知识串联

本模块的学习过程可以概括为：

**UV 坐标变换 → UV 动画 → 程序化波形 → 局部遮罩 → 局部 UV 扭曲。**

前面学习的平移、缩放和旋转解决的是如何改变 UV 坐标；Time、Sin 和 Frequency 让坐标变化具备动态性；局部遮罩则进一步控制这些变化在什么范围内发生。

最终的热扰动效果并不是一个完全独立的新算法，而是将前面学过的坐标变换、周期函数、波形偏移和遮罩组合起来的结果。

这一模块也让我进一步理解到，HLSL 中的很多视觉效果并不一定需要复杂的函数，而是通过明确每个变量的含义，再将简单的数学运算按照合理的顺序组合，就能够构造出具有实际用途的效果。