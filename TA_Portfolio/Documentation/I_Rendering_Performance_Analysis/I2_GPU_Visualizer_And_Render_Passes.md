#  UE5 GPU Visualizer 与渲染 Pass 分析

## 一、实践目的

本次实践主要学习 UE5 中的 GPU Visualizer，观察一帧 GPU 渲染过程中不同 Pass 的耗时，以及各个渲染阶段之间的层级关系。

在 Day36 使用 `stat gpu` 观察主要 GPU 渲染阶段的基础上，进一步通过 GPU Visualizer 展开更详细的渲染事件，理解 GPU 时间在不同阶段的分配情况，并尝试分析摄像机视角变化对渲染开销的影响。

本次实践希望进一步建立从 GPU 总体耗时到具体渲染 Pass 的分析思路，为后续综合性能分析打下基础。

## 二、GPU Visualizer 的作用

GPU Visualizer 可以观察一帧 GPU 渲染过程中各个 Pass 的耗时，以及不同渲染阶段的层级关系。

与 `stat gpu` 的区别：

- 两者都能用于分析 GPU 渲染开销。
- `stat gpu` 可以快速观察 GPU 各主要渲染阶段的耗时。
- GPU Visualizer 可以展开更详细的渲染事件层级，观察不同阶段内部的耗时分布。

目前的理解：GPU Visualizer 可以帮助观察 GPU 时间在不同渲染阶段的分配情况，进一步定位值得分析的 Pass。

## 三、主要渲染 Pass

| Pass | 主要作用 | 观察到的现象 |
|---|---|---|
| Base Pass | 执行不透明、遮罩材质的相关 Shader 工作，并在延迟渲染路径下填充 GBuffer，保存基础颜色、法线、材质属性等信息 | 两个视角耗时差距不大 |
| Shadow Depths | 渲染阴影深度信息，为后续阴影计算提供数据 | 两个视角耗时都较低 |
| DiffuseIndirectAndAO | 漫反射间接光照与 AO 相关计算 | 两个视角均为较高耗时项，视角变化后耗时下降 |
| LumenSceneLighting | Lumen 场景光照相关工作 | 视角变化后耗时有所下降 |
| Translucency | 透明材质的相关渲染工作 | 当前场景半透明物体较少，开销较低 |
| Post Processing | 屏幕后处理，例如抗锯齿、色调映射、泛光等相关处理 | 两个视角的耗时较为稳定 |

### 主要 Pass 的理解

**Base Pass**

在延迟渲染路径下，Base Pass 执行相关材质 Shader，并将表面属性写入 GBuffer，为后续光照计算提供数据。

**Shadow Depths**

负责生成阴影相关的深度信息，为后续阴影计算提供基础数据。

**DiffuseIndirectAndAO**

负责漫反射间接光照与环境光遮蔽相关计算，是本次测试中耗时较高的阶段。

**LumenSceneLighting**

属于 Lumen 场景光照相关工作。本次观察到它在不同视角下存在耗时变化，但具体原因还需要进一步验证。

**Translucency**

处理透明或半透明材质的相关渲染工作。本次场景中半透明物体较少，因此开销较低。

**Post Processing**

对前面阶段得到的渲染结果进行屏幕后处理，包括抗锯齿、色调映射、泛光等相关处理。

## 四、不同视角对比

### 1. Scene 子树耗时

| 指标 | 视角 A | 视角 B |
|---|---:|---:|
| Scene | 13.49 ms | 11.08 ms |
| DiffuseIndirectAndAO | 3.31 ms | 2.57 ms |
| Base Pass | 约 0.82 ms | 约 0.77 ms |
| LumenSceneLighting | 约 1.67 ms | 约 1.31 ms |

注：Scene 是 GPU Visualizer 中的子树统计项，不等同于整帧 GPU 总耗时。独立截图中还显示了 FRDGBuilder::Execute 顶层耗时，二者属于不同层级，应分开记录。

### 2. 观察与分析

- DiffuseIndirectAndAO 的变化最明显，从 3.31ms 降至 2.57ms。
- Base Pass 变化较小，两个视角的材质基础渲染开销接近。
- LumenSceneLighting 也有所下降，但绝对耗时变化小于 DiffuseIndirectAndAO。
- Post Processing 在两组截图中的耗时较为接近。

本次对比中，视角 B 的 Scene 子树耗时低于视角 A，其中 DiffuseIndirectAndAO 的变化最明显。

### 3. 对变化原因的初步判断

视角变化可能影响可见区域、屏幕空间覆盖范围以及 Lumen 相关计算，因此不同视角下 GPU Pass 的耗时可能发生变化。

目前只能确认视角 B 下 DiffuseIndirectAndAO 和 LumenSceneLighting 的耗时较低，尚不能确定具体由相机距离、可见区域还是其他因素导致。

Base Pass 耗时接近，说明本次视角变化没有明显改变其整体开销，但不能据此认定是纹理流送或 Mip 切换造成的。

### 4. 后续验证方向

1. 关闭 Lumen 后再次对比不同视角，观察相关 Pass 的耗时变化。
2. 固定相机位置，改变场景光照或可见物体，观察间接光照相关开销。
3. 在保持其他条件一致的情况下，进一步观察纹理采样和 Mip 设置对 Base Pass 的影响。

## 五、对 GPU 渲染流程的理解

UE5 使用 RDG（Render Dependency Graph，渲染依赖图）管理渲染任务之间的资源依赖与执行关系。一帧画面会被拆分成多个渲染 Pass，由不同阶段共同完成。

在延迟渲染路径下：

1. Base Pass 主要负责执行材质 Shader 并填充 GBuffer，保存后续光照计算所需的表面信息。
2. Shadow Depths 生成阴影相关深度信息。
3. 之后执行光照、间接光照与 AO 等计算。
4. 半透明物体通常通过独立的 Translucency 阶段处理。
5. 最后执行 Post Processing，输出最终画面。

GPU Visualizer 可以展开不同渲染事件并查看其耗时，帮助分析 GPU 时间分配和定位值得进一步检查的阶段。

## 六、实践总结

今天掌握的工具是 GPU Visualizer。

通过对比两个摄像机视角，我观察到 DiffuseIndirectAndAO 和 LumenSceneLighting 的耗时都有所下降，其中 DiffuseIndirectAndAO 的变化最明显；Base Pass 耗时变化较小，Post Processing 相对稳定。

这让我认识到，摄像机视角变化不仅会改变最终画面，也可能影响 GPU 不同渲染阶段的工作量。但目前还不能仅凭这些数据确定具体原因，需要通过控制变量进一步验证。

通过本次实践，我进一步理解了 UE5 中一帧画面由多个渲染 Pass 组成的过程，也认识到 GPU Visualizer 与 `stat gpu` 的作用并不完全相同：前者能够提供更详细的事件层级，后者适合快速观察主要阶段的耗时。

目前我能够通过 GPU Visualizer 找到耗时较高的渲染阶段，并对不同视角下的耗时变化提出初步解释；但对具体 Pass 内部的实现，以及它们受到哪些场景因素影响，还需要继续学习。

## 七、截图记录

| 截图内容 | 说明 |
|---|---|
| GPU Visualizer 视角 A | 记录视角 A 的 GPU 渲染事件与耗时 |
| GPU Visualizer 视角 B | 记录视角 B 的 GPU 渲染事件与耗时 |
| GPU Visualizer Pass 详情 | 展示主要渲染阶段及其层级关系 |