# E1 — HLSL UV 坐标变换：平移、缩放与旋转

**对应学习内容：Day 21**  
**技术方向：UE5 Material / HLSL / UV Transform**

## 一、实践目的

本次实践主要学习如何通过 HLSL 对 UV 坐标进行基础变换，包括平移、缩放和旋转。

之前的学习中，UV 主要用于纹理采样、程序化遮罩和动态效果。这次开始进一步理解 UV 坐标本身的变化规律，以及如何通过数学运算控制纹理在模型表面上的显示位置、大小和方向。

需要注意，这些操作改变的是纹理采样所使用的 UV 坐标，而不是直接改变模型几何体的位置、大小或旋转。

## 二、UV 平移（Translation）

### 2.1 基础实现

```hlsl
float2 NewUV = UV + Offset;
return NewUV;
```

通过给原始 UV 坐标增加一个 Offset，就可以改变纹理采样位置。

- Offset.x：控制 U 方向的坐标偏移。
- Offset.y：控制 V 方向的坐标偏移。

在实践中，我观察到 U 增大时，纹理在画面中的视觉移动方向是向左；V 增大时，纹理在画面中的视觉移动方向是向上。

这里需要区分 UV 采样坐标的变化与纹理最终呈现的视觉移动方向：改变采样坐标，实际上是在纹理的另一个位置进行采样，因此最终看到的纹理移动方向可能与坐标偏移方向相反。

## 三、UV 缩放（Scaling）

### 3.1 基础实现

```hlsl
float2 NewUV = UV * Scale;
return NewUV;
```

通过乘以 Scale，可以改变 UV 坐标的变化幅度。

- Scale.x：控制 U 方向缩放。
- Scale.y：控制 V 方向缩放。
- 两个分量相同：等比例缩放。
- 两个分量不同：分别改变两个方向的采样范围。

在使用 Wrap 纹理寻址时，Scale 大于 1 会增加 UV 坐标的变化速度，因此纹理重复次数增加，视觉上表现为纹理图案变小。

Scale 小于 1 时，采样范围相对缩小，视觉上表现为纹理图案变大。

这里需要注意，UV 缩放并不等于直接缩放纹理图片本身，而是改变纹理采样坐标的分布。

### 3.2 围绕指定中心缩放

直接使用 `UV * Scale` 时，缩放是围绕 UV 原点进行的。如果希望围绕指定中心点缩放，可以先将 UV 平移到以 Center 为原点的坐标系中：

```hlsl
float2 P = UV - Center;

float2 ScaledUV = P * Scale;

float2 NewUV = ScaledUV + Center;

return NewUV;
```

计算过程：

1. `UV - Center`：将指定中心移动到坐标原点。
2. `P * Scale`：围绕原点进行缩放。
3. `+ Center`：将坐标移回原来的位置。

通过这种方式，可以控制缩放中心，而不是始终围绕 UV 的左下角原点进行变换。

## 四、UV 旋转（Rotation）

### 4.1 基础旋转公式

二维 UV 坐标旋转可以使用 Sin 和 Cos 构造旋转矩阵。

```hlsl
float2 P = UV - Center;

float SinA = sin(Angle);
float CosA = cos(Angle);

float2 RotatedUV;

RotatedUV.x = P.x * CosA - P.y * SinA;
RotatedUV.y = P.x * SinA + P.y * CosA;

float2 NewUV = RotatedUV + Center;

return NewUV;
```

这里的计算可以分成三个部分：

1. 将 UV 坐标转换为相对于 Center 的坐标。
2. 使用 Sin 和 Cos 计算旋转后的二维坐标。
3. 将旋转后的坐标加回 Center。

其中：

- `Angle`：控制旋转角度。
- `sin(Angle)` 和 `cos(Angle)`：共同参与两个方向的新坐标计算。
- `Center`：控制旋转中心。

这里需要注意，HLSL 中 Sin 和 Cos 的输入使用弧度，而不是角度。如果使用角度值，需要先转换为弧度。

### 4.2 旋转矩阵的理解

旋转后的两个分量分别为：

\[
x'=x\cos\theta-y\sin\theta
\]

\[
y'=x\sin\theta+y\cos\theta
\]

这意味着旋转并不是简单地让 X 方向使用 Cos、Y 方向使用 Sin，而是两个新坐标都由原始 X、Y 分量共同计算得到。

通过这一点，我开始理解二维旋转的本质：它是对原始坐标的两个分量进行组合，得到新的坐标位置。

另外，由于这里改变的是纹理采样坐标，最终看到的纹理旋转方向可能与采样坐标的旋转方向相反。

## 五、组合 UV 变换

在分别理解平移、缩放和旋转之后，可以将它们组合起来：

```hlsl
float2 P = UV - Center;

// Scale
P *= Scale;

// Rotate
float SinA = sin(Angle);
float CosA = cos(Angle);

float2 RotatedUV;

RotatedUV.x = P.x * CosA - P.y * SinA;
RotatedUV.y = P.x * SinA + P.y * CosA;

// Restore Center and Apply Offset
float2 NewUV = RotatedUV + Center + Offset;

return NewUV;
```

这里的执行顺序为：

1. 减去 Center，将坐标转换到以 Center 为原点的空间。
2. 进行缩放。
3. 进行旋转。
4. 加回 Center。
5. 最后增加 Offset，实现平移。

通过组合，可以在同一段 HLSL 中实现多种 UV 变换。

### 5.1 变换顺序的影响

UV 变换的执行顺序会影响最终结果。

例如：

- 先平移再旋转，与先旋转再平移，最终位置通常不同。
- 非等比缩放与旋转的顺序通常会影响最终形状和方向。
- 在相同中心下，等比缩放与旋转可以交换顺序，结果保持一致。

因此，在组合 UV 变换时，需要明确每一步操作的顺序，以及希望变换围绕哪个中心进行。

## 六、实践总结

本次实践让我进一步理解了 UV 坐标不仅可以用于纹理采样，也可以通过数学运算进行变换，从而控制纹理在模型表面上的位置、大小和方向。

这次主要掌握了三种基础操作：

- 平移：通过加法改变 UV 坐标。
- 缩放：通过乘法改变 UV 坐标的变化幅度。
- 旋转：通过 Sin、Cos 和二维旋转矩阵重新计算 UV 坐标。

同时，我也开始注意到，UV 坐标变换和模型本身的几何变换是不同的。它改变的是纹理采样位置，因此不会直接改变模型的形状。

这次实践为后续学习 UV 动画、程序化波形扭曲以及局部 UV 扰动打下了基础。