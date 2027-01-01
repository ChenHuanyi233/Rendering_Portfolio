# UE5 屏幕空间热浪扭曲效果（Heat Haze）

## 一、实践目标

本次实践使用 UE5 Post Process Material 实现屏幕空间热浪扭曲效果，并逐步增加局部控制能力，使扭曲效果能够作用于指定物体区域，而不是影响整个画面。

实践主要涉及以下内容：

- SceneTexture 与 PostProcessInput0 的屏幕空间采样
- ScreenPosition 与 ViewportUV 坐标
- Noise 驱动的 UV 偏移
- 使用 Mask 控制局部扭曲范围
- 使用 CustomStencil 识别指定物体
- Noise Tiling 与 Distortion Strength 对最终效果的影响

最终实现了基于 CustomStencil 的物体区域选择，并将其接入热浪扭曲效果。

## 二、屏幕空间 UV 扭曲基础

### 2.1 Post Process Material

首先创建 Post Process Material，将 Material Domain 设置为 Post Process，通过 SceneTexture 节点读取 `PostProcessInput0`，获取当前画面的颜色信息。

使用 ScreenPosition 获取屏幕坐标，并使用 ViewportUV 作为采样坐标。

在原始屏幕坐标的基础上增加 UV 偏移，再使用偏移后的 UV 采样场景颜色，从而产生画面扭曲效果。

基本流程：

`ScreenUV → UV Offset → FinalUV → SceneTexture(PostProcessInput0)`

### 2.2 Noise 驱动 UV 偏移

使用噪声纹理提供 UV 偏移方向和空间分布。

核心计算：

```hlsl
float2 Offset = (NoiseRG - 0.5) * 2.0 * Strength;
```

其中：

- `NoiseRG`：噪声纹理的 RG 通道。
- `0.5`：将原本 0–1 的数值范围转换为以 0 为中心的范围。
- `* 2.0`：将偏移范围扩展到 -1–1。
- `Strength`：控制 UV 偏移幅度。

最终 UV：

```hlsl
float2 FinalUV = ScreenUV + Offset;
```

使用 FinalUV 采样 PostProcessInput0，得到扭曲后的画面。

### 2.3 噪声运动

通过 Panner 节点与 Time 驱动噪声 UV，使噪声随时间变化。

这样偏移位置也会持续变化，从而形成动态热浪效果，而不是静态的画面变形。

## 三、Distortion Strength 与 Noise Tiling 参数实践

### 3.1 Distortion Strength

通过调整 Distortion Strength，观察 UV 偏移幅度对画面的影响。

| Strength | 实际观察 |
|---|---|
| 0 | 没有扭曲，画面恢复平滑 |
| 0.001 | 扭曲变化非常微弱 |
| 0.003 | 出现比较明显的扭曲起伏 |

可以看出，Strength 主要控制 UV 偏移的幅度。数值越大，采样位置偏离原始屏幕坐标越明显。

### 3.2 Noise Tiling

在保持其他参数不变的情况下，将 Noise Tiling 从 8 调整到 3，并进一步比较不同数值。

| Noise Tiling | 实际观察 |
|---|---|
| 2 | 起伏范围过于宽大 |
| 3 | 起伏比较平滑，整体效果自然 |
| 4 | 开始出现较密集的扰动 |
| 8 | 原先观察到的局部扰动比较破碎 |

降低 Tiling 后，噪声在屏幕区域内的变化尺度增大，扰动分布更加连贯；提高 Tiling 后，噪声变化更加密集，容易形成较细碎的局部变化。

本次实践中，Tiling = 3 的效果比较符合当前热浪效果的预期。

### 3.3 参数作用总结

| 参数 | 主要作用 | 对最终效果的影响 |
|---|---|---|
| Distortion Strength | 控制 UV 偏移幅度 | 决定扭曲程度 |
| Noise Tiling | 控制噪声空间频率 | 决定扰动疏密与尺度 |
| Panner Speed | 控制噪声运动速度 | 决定热浪变化速度 |

这些参数相互配合，共同决定热浪的视觉表现。

## 四、使用 Mask 控制局部扭曲

### 4.1 屏幕空间 Mask

最初的热浪效果作用于整个屏幕。为了限制扭曲区域，使用 ScreenPosition 的 ViewportUV 构建圆形 Mask。

通过屏幕坐标与圆心位置的距离，判断当前像素是否位于指定范围内。

进一步使用 Step 和 Smoothstep 对边界进行控制：

- Step：产生较明确的区域分界。
- Smoothstep：在指定范围内产生平滑过渡。

本次实践使用圆形区域作为局部 Mask 的测试对象，并观察硬边界与平滑边界的区别。

### 4.2 将 Mask 接入 UV 偏移

将原本的 UV 偏移修改为：

```hlsl
float2 FinalUV = ScreenUV + Offset * Mask;
```

其中：

- Mask = 0：不产生 UV 偏移。
- Mask = 1：完整应用 UV 偏移。
- Mask 处于 0–1 之间：按照 Mask 数值控制偏移程度。

通过这种方式，热浪效果不再必须作用于整个屏幕，而是可以由 Mask 控制具体区域。

需要注意，这一阶段的圆形 Mask 是基于屏幕坐标构建的，因此它固定在屏幕空间，并不自动跟随场景中的物体。

## 五、使用 CustomStencil 实现物体区域选择

### 5.1 CustomDepth-Stencil 设置

为了让热浪效果能够作用于指定物体，而不是屏幕上的固定区域，进一步使用 CustomStencil。

项目设置：

`Custom Depth-Stencil Pass = Enabled with Stencil`

测试场景中使用两个球体：

- 左侧球体：Render CustomDepth Pass 开启，Stencil Value = 1。
- 右侧球体：Render CustomDepth Pass 开启，Stencil Value = 2。
- 背景：没有写入 CustomStencil，值为 0。

通过可视化 CustomStencil，确认两个球体能够正确写入不同的 Stencil Value。

### 5.2 读取与判断 Stencil 值

使用 SceneTexture 读取 CustomStencil，并获取 R 通道。

最初直接将采样值与整数 1 比较，没有得到预期的 Mask。

随后通过将采样值乘以 255，并使用 Step 进行阈值判断，逐步确认了当前项目中的有效判断范围。

最终使用：

```hlsl
float S = CustomStencil * 255.0;

float Mask = Step(127.5, S)
           * (1.0 - Step(382.5, S));
```

其中：

- `Step(127.5, S)`：筛选达到第一个阈值的像素。
- `Step(382.5, S)`：筛选达到第二个阈值的像素。
- `1.0 - Step(382.5, S)`：排除达到第二个阈值的像素。
- 两部分相乘后，得到目标区域的 Mask。

本次测试中，最终 Mask 成功选择了 Stencil Value = 1 的左侧球体，同时排除了 Stencil Value = 2 的右侧球体和背景。

**注意：127.5 和 382.5 是本次 UE5.4.4 实践中验证有效的阈值，不应直接视为所有项目和所有 CustomStencil 读取情况下的通用固定数值。** 更换设置或采样方式时，应重新检查实际读取结果。

## 六、CustomStencil 与 Heat Haze 效果整合

将 CustomStencil 得到的 Mask 接入之前的 UV 偏移计算：

```hlsl
float2 Offset = (NoiseRG - 0.5) * 2.0 * Strength;

float2 FinalUV = ScreenUV + Offset * Mask;
```

再使用 FinalUV 采样 PostProcessInput0。

整合后：

- 左侧球体：Stencil Value = 1，应用热浪扭曲。
- 右侧球体：Stencil Value = 2，不应用热浪扭曲。
- 背景：Stencil Value = 0，不应用热浪扭曲。

至此，热浪效果从全屏扭曲转变为基于 CustomStencil 的指定物体区域扭曲。

## 七、实践总结与当前认识

本次实践让我进一步理解了屏幕空间后处理效果的实现方式。

之前的 UV 变化主要通过直接修改采样坐标实现，而这次进一步加入了 Noise、Mask 和 CustomStencil，使扭曲效果不仅可以动态变化，还可以控制具体作用区域。

其中几个部分的作用有所区别：

- Noise：提供偏移的空间分布。
- Distortion Strength：控制偏移幅度。
- Noise Tiling：控制噪声的空间频率。
- Panner：控制噪声随时间运动。
- Mask：控制扭曲作用范围。
- CustomStencil：提供基于场景物体的区域选择依据。

本次还观察到，Distortion Strength 较大时，物体轮廓附近可能出现比较明显的破碎或不连续现象。结合 UV 偏移的采样方式，推测这与偏移后的采样位置跨越物体轮廓、采样到周围场景颜色有关。

调整 Noise Tiling 后，最终画面的起伏变得更加平滑，说明噪声空间频率同样会影响扭曲效果的观感。

目前已经完成指定物体区域的热浪扭曲。物体边界处的采样问题仍然可以作为后续优化方向。

## 八、技术成果与归档内容

本次实践形成的主要成果：

1. 基于 Post Process Material 的全屏 Heat Haze 效果。
2. 使用 Noise 和 Panner 实现动态 UV 扭曲。
3. 使用屏幕空间 Mask 控制局部扭曲。
4. 使用 CustomStencil 实现指定物体区域选择。
5. 完成 CustomStencil Mask 与 Heat Haze UV 偏移的整合。
6. 对 Distortion Strength 和 Noise Tiling 进行参数对照。

建议保留以下展示资料：

- Heat Haze 最终效果与原始画面对比。
- Post Process Material 的核心节点结构。
- CustomStencil 的项目设置及物体 Stencil Value 设置。
- 左侧球体受影响、右侧球体和背景不受影响的最终效果。
- Noise Tiling 不同数值的参数对照。

