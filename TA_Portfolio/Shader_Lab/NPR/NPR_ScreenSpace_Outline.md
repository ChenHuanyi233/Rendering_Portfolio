# NPR_ScreenSpace_Outline

## 一、实践目的

本次实践主要学习 UE5 中屏幕空间描边（Screen Space Outline）的实现方式，尝试使用 Custom Stencil、Scene Depth 和 World Normal 三种数据进行边缘检测，并将不同检测方式组合起来，观察它们在物体轮廓和表面细节上的表现。

屏幕空间描边不需要修改模型本身的几何结构，而是在后处理阶段读取屏幕空间中的像素信息，通过比较相邻像素的数据差异提取边缘，再将描边颜色混合到原始画面中。

本次实践主要完成了以下内容：

- 使用 Custom Stencil 区分不同物体，并提取物体轮廓。
- 使用 Scene Depth 检测深度不连续区域。
- 使用 World Normal 检测表面法线变化。
- 将 Depth Edge 和 Normal Edge 封装为 Material Function，并组合到主后处理材质中。

## 二、Custom Stencil Outline

### 1. 实现原理

Custom Stencil 可以为不同物体设置独立的标记值，后处理材质通过读取这些值，判断当前像素与周围像素是否属于不同的物体或区域。

本次实践使用四邻域采样方式，分别读取中心像素以及上下左右四个方向的 Custom Stencil 值，通过比较它们之间的差异提取边缘。

### 2. 节点实现

**Stencil 配置：**

- 在需要描边的物体上开启 Render CustomDepth Pass。
- Sphere 的 Custom Stencil Value 设置为 1。
- Cube 的 Custom Stencil Value 设置为 2。
- 背景保持默认值 0。
- 在 Project Settings 中启用 Custom Depth-Stencil Pass。

**数据读取与边缘检测：**

1. 使用 SceneTexture 节点读取 CustomStencil，关闭 Filtered，使用 R 通道获取 Stencil 数值。
2. 使用 ScreenPosition 获取屏幕 UV。
3. 使用 ViewSize 节点的 InvSize 获取单个像素对应的 UV 尺寸。
4. 将 InvSize 与 Width 相乘，分别构造上下左右四个方向的 UV 偏移。
5. 使用 SceneTexture 分别读取四个邻域位置的 Stencil 值。
6. 将中心值与邻域值相减，经过 Abs 计算绝对差异。
7. 使用 Max 合并四个方向的差异，再通过 Step 和阈值生成 Edge Mask。

**描边输出：**

- 使用 PostProcessInput0 读取原始画面。
- 使用 Lerp 混合原始画面与描边颜色。
- A 输入连接原始画面，B 输入连接描边颜色，Alpha 输入连接 Edge Mask。
- 最后连接到 Emissive Color。

### 3. 实践观察

**Width 参数影响：**

- Width = 1：描边较细，但部分边缘容易出现锯齿。
- Width = 2：描边范围变宽，整体更加明显。

**描边颜色：**

测试了黑色和深蓝灰色等颜色。不同颜色会影响描边与原始画面的视觉对比。

**检测效果：**

Custom Stencil 能够检测物体与背景之间的轮廓，也能检测不同 Stencil 值物体之间的交界。

但它依赖人为设置的 Stencil 标签，无法直接检测同一个物体表面内部的几何转折。

### 4. 性能观察

Custom Stencil Outline 实践中的 Shader 统计数据：

| 项目 | 数据 |
|---|---:|
| Base Pass Shader Instructions（不含 Light Map） | 84 |
| Base Pass Vertex Shader Instructions | 129 |
| Texture Samplers | 1 / 16 |
| Texture Lookups VS | 0 |
| Texture Lookups PS | 9 |

以上数据仅对应当时记录的 Custom Stencil 实践，不代表后续 Depth Edge、Normal Edge 组合后的整体性能。

## 三、Depth Edge

### 1. 实现原理

Depth Edge 通过读取 Scene Depth，比较中心像素与周围像素的深度差异。当相邻像素之间存在较明显的深度变化时，就可以将其视为潜在的物体边缘。

与 Custom Stencil 不同，Depth Edge 不需要为物体手动设置标签，而是根据场景中的深度信息进行检测。

### 2. 节点实现

1. 使用 SceneTexture 节点读取 SceneDepth。
2. 使用 ScreenPosition 获取屏幕 UV。
3. 使用 ViewSize 的 InvSize 与 Width 相乘，构造上下左右四个方向的 UV 偏移。
4. 分别读取中心像素和四个邻域像素的深度值。
5. 使用 Subtract 计算中心与邻域之间的深度差异。
6. 使用 Abs 获取差异的绝对值。
7. 使用 Max 合并四个方向的结果。
8. 通过 Step 与 DepthThreshold 比较，生成 Depth Edge Mask。

### 3. Width 参数影响

实践中发现，Width 设置为 1 时，检测结果不太理想，部分轮廓和拐角线表现异常。

将 Width 调整为 0.1 后，物体外部轮廓和部分拐角线重新出现，整体检测结果有所改善。

这说明采样偏移距离会影响深度边缘检测的结果。Width 不仅影响描边的视觉宽度，也会改变邻域采样位置，因此会影响最终提取到的边缘区域。

### 4. 深度边缘归属问题

在进一步测试时，发现 Depth Edge 仍然存在一个尚未解决的问题：

- 当两个物体存在前后遮挡关系时，前景物体与背景之间的交界处，后方背景也可能出现描边。
- 前景物体与背景重合的部分区域，有时会出现描边缺失，无法保持完整的物体轮廓。

针对这个问题，尝试了两种深度差计算方式：

**方案一：绝对深度差**

使用：

`Abs(NeighborDepth - CenterDepth)`

该方式只判断两个采样位置之间是否存在深度差异，不区分深度变化的方向。

**方案二：单方向深度差**

使用：

`Max(NeighborDepth - CenterDepth, 0)`

尝试只保留一个方向的深度变化，以限制边缘检测的响应方向。

同时也测试了交换 Subtract 的输入顺序，但两种计算方向得到的整体问题仍然相同，没有实现预期的前景与背景描边区分。

因此，目前还不能确定单方向深度差是否能够解决边缘归属问题，也不能将其作为有效的修复方案。

### 5. 当前结论与待解决问题

Depth Edge 已经能够提取部分深度不连续区域，但目前还不能稳定控制描边应该落在前景物体还是后方背景一侧。

可能需要进一步研究：

- UE5 中 SceneDepth 的实际数值关系及其深度编码方式。
- 不同深度采样方向与前景、背景边缘响应之间的关系。
- 如何结合深度比较和边缘位置判断，避免背景侧产生多余描边。
- 如何在抑制背景侧描边的同时，保留前景物体完整的轮廓。

目前将这一问题保留为后续研究内容，不将 Depth Edge 视为已经完成前景描边约束的方案。

## 四、Normal Edge

### 1. 实现原理

Normal Edge 通过比较相邻像素的世界空间法线差异，检测物体表面法线发生明显变化的位置。

当两个相邻像素的法线方向差异较大时，通常意味着它们位于不同朝向的表面，因此可以将其作为潜在的几何边缘。

与 Depth Edge 主要检测深度不连续不同，Normal Edge 更关注表面朝向的变化。

### 2. 节点实现

1. 使用 SceneTexture 节点读取 WorldNormal。
2. 分别读取中心像素和上下左右四个邻域像素的法线。
3. 使用 `RGB * 2 - 1` 将读取到的法线数据转换到 -1 至 1 的范围。
4. 使用 Subtract 计算中心法线与邻域法线之间的差异。
5. 使用 Length 计算法线差异的大小。
6. 使用 Max 合并四个方向的差异。
7. 通过 Step 与 NormalThreshold 比较，生成 Normal Edge Mask。

### 3. NormalThreshold 参数影响

本次实践测试了 0.05、0.1 和 0.2 三组参数。

- **0.05：** 检测更加敏感，能够提取更多表面细节，但也会出现较多内部网格线。
- **0.1：** 仍然保留一定的表面细节，在正常观察距离下，物体边界表现相对合适。
- **0.2：** 检测结果更加干净，内部细节减少，但部分较小的法线变化也会被过滤。

由此可以看出，NormalThreshold 控制法线差异达到什么程度时才会被识别为边缘。阈值越低，检测越敏感；阈值越高，结果越简洁。

Width 则控制邻域采样间距。两者作用不同，需要结合实际画面调整。

## 五、多种边缘检测方式组合

### 1. Material Function 封装

为了方便后续调整和复用，将 Depth Edge 和 Normal Edge 分别封装为 Material Function：

- `MF_NPR_DepthEdge`
- `MF_NPR_NormalEdge`

两个 Function 均只输出对应的边缘 Mask，由主后处理材质负责合并和最终画面混合。

### 2. 主材质输入与连接

**Depth Edge 输入：**

- Width1：控制 Depth Edge 的采样间距。
- DepthThreshold：控制深度差异的检测阈值。
- ScreenUV：由 ScreenPosition 转换得到的 ViewportUV。

**Normal Edge 输入：**

- Width2：控制 Normal Edge 的采样间距。
- NormalThreshold：控制法线差异的检测阈值。
- ScreenUV：与 Depth Edge 使用相同的屏幕 UV。

**边缘合并与最终输出：**

1. Depth Edge Result 连接 Max 的 A 输入。
2. Normal Edge Result 连接 Max 的 B 输入。
3. Max 输出作为 Lerp 的 Alpha。
4. PostProcessInput0 Color 连接 Lerp 的 A 输入。
5. 描边颜色连接 Lerp 的 B 输入。
6. Lerp 输出连接 Emissive Color。

通过 Max 合并两种检测方式，可以保留任意一种方式检测到的边缘区域。

### 3. 组合效果观察

两种方式检测的内容有所不同：

- Depth Edge 主要检测物体与背景之间的深度不连续区域。
- Normal Edge 主要检测物体表面朝向发生变化的位置。

将两者组合后，可以同时保留物体轮廓和部分表面几何细节，使描边信息更加丰富。

不过，组合并不会自动解决 Depth Edge 的前景与背景归属问题。当前 Depth Edge 仍可能在后方背景产生多余描边，也可能在前景与背景交界处出现局部描边缺失。

因此，最终组合效果虽然能够展示两种边缘检测方式的互补性，但深度边缘的稳定性仍有待改进。

## 六、实践总结

本次实践学习并实现了三种屏幕空间边缘检测方式：Custom Stencil、Depth Edge 和 Normal Edge。

Custom Stencil 通过人为设置的标签值识别物体边界，能够区分不同物体，但无法直接检测同一物体表面的几何转折。

Depth Edge 通过比较相邻像素的深度差异提取边缘，不依赖物体标签，能够检测深度不连续区域。但在实际测试中，发现它存在前景与背景边缘归属不稳定的问题。尝试绝对深度差和单方向深度差后，仍未解决背景侧多余描边和前景轮廓局部缺失的问题。

Normal Edge 通过比较相邻像素的世界空间法线差异提取边缘，可以补充物体表面的几何细节。通过调整 NormalThreshold，可以控制检测结果的敏感程度。

最后，将 Depth Edge 和 Normal Edge 分别封装为 Material Function，并在主材质中合并输出，实现了多种边缘检测方式的组合。

这次实践让我理解了不同屏幕空间数据在边缘检测中的作用，也发现了不同检测方式各自的限制。当前已经完成基础检测与组合，但 Depth Edge 的边缘归属问题仍需进一步研究，后续可以继续围绕深度判断和边缘定位进行改进。