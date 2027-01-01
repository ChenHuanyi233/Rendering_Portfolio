# UE5 渲染性能综合分析与技术案例整理

## 一、实践目的

本次实践综合使用 `stat unit`、GPU Visualizer、Shader Complexity 和 Quad Overdraw，对 UE5 场景进行整体性能分析。

目标是理解不同性能分析工具之间的关系，尝试从整体帧时间、GPU 渲染阶段、材质计算复杂度和屏幕重复绘制等角度分析渲染开销，并初步建立从发现性能现象到定位潜在问题的分析流程。

## 二、测试环境

| 项目 | 设置 |
|---|---|
| UE 版本 | UE 5.4.4 |
| 测试关卡 | L_TestRoom1 |
| 测试方式 | PIE |
| 分辨率 | 1548×1060 |
| VSync | 关闭 |
| FPS Limit | 无限制 |
| 相机位置 | 固定 |
| 其他设置 | 无 |

## 三、整体性能分析：stat unit

| 指标 | 测试结果 |
|---|---:|
| FPS | 约 108 |
| Frame | 9.24 ms |
| Game | 7.37 ms |
| Draw | 8.70 ms |
| GPU | 8.54 ms |

### 观察与分析

- 当前整体运行情况：场景帧率约为 108 FPS，画面运行较为流畅。
- 是否存在明显帧率限制：关闭 VSync 和 FPS Limit 后，没有观察到明显的帧率上限限制。
- CPU / GPU 哪一项相对突出：Draw 线程耗时最高，其次是 GPU 耗时，两者都比较接近 Frame 时间。
- 能否判断当前瓶颈：暂时不能确认唯一瓶颈。
- 判断依据：Draw 和 GPU 的耗时都比较高，但仅凭一次 `stat unit` 数据，无法确定哪一项真正限制了当前帧率。CPU 与 GPU 的工作存在并行关系，不能将 Game、Draw 和 GPU 耗时直接相加。

## 四、GPU 渲染阶段分析：GPU Visualizer

### 1. 主要数据

| 指标 | 测试结果 |
|---|---:|
| FRDGBuilder::Execute | 14.64 ms |
| Scene 子树 | 14.33 ms |
| Base Pass | 0.51 ms |
| Shadow Depths | 0.15 ms |
| DiffuseIndirectAndAO | 3.74 ms |
| LumenSceneLighting | 2.05 ms |
| Translucency | 0.04 ms |
| Post Processing | 3.75 ms |

注：GPU Visualizer 中部分项目存在父子层级关系，不能将父级与子级耗时重复相加。以上数据用于观察各阶段的相对开销，不作为独立耗时的简单总和。

### 2. 当前开销较高的 Pass

- **DiffuseIndirectAndAO：** 间接光照与环境光遮蔽相关计算，是当前观察到的主要开销之一。
- **Post Processing：** 屏幕后处理阶段，耗时约 3.75ms。
- **LumenSceneLighting：** Lumen 场景光照相关计算，耗时约 2.05ms。
- **Base Pass：** 当前耗时约 0.51ms，相对较低。
- **Shadow Depths：** 当前耗时约 0.15ms，阴影深度阶段开销较低。
- **Translucency：** 当前耗时约 0.04ms，场景中的半透明渲染开销很小。

### 3. 耗时变化与可能原因

1. **LumenSceneLighting：** 视角变动时，Lumen 相关计算会出现耗时浮动；固定视角稳定后，耗时相对较低。可能与 Lumen 场景数据更新及光照计算状态有关。
2. **DiffuseIndirectAndAO：** 是视角变化时波动较明显的阶段。可能受到屏幕覆盖范围、场景几何信息以及间接光照和 AO 计算的共同影响。
3. **Post Processing：** 整体耗时相对稳定，但可能受到渲染分辨率、Screen Percentage 和具体后处理效果的影响。
4. **Base Pass：** 相机转动会改变视锥内的可见物体，进而影响实际需要绘制的几何体和材质数量。

### 4. 可能影响 Pass 耗时的因素

1. **视锥剔除：** 相机转动后，进入视野和被剔除的物体发生变化，可能改变 Base Pass 及相关渲染任务的开销。
2. **Lumen 光照更新：** 相机移动可能触发 Lumen 场景数据更新，产生额外的场景更新与光照计算开销。
3. **可见面积：** 物体、云层等内容在屏幕上占据的像素面积，可能影响间接光照、AO 和体积云等阶段的计算量。
4. **Virtual Shadow Maps：** 相机视角变化可能改变阴影页面的分配和更新情况，影响相关阶段的耗时。
5. **分辨率 / Screen Percentage：** 分辨率变化会影响大量屏幕空间 Pass 的处理像素数量，从而改变 AO、后处理和下采样等阶段的开销。

### 5. 仍需验证的问题

1. 区分 Lumen 主动更新与可见物体变化对耗时的影响：关闭 Lumen 后，再次转动相机进行对比。
2. 验证 Virtual Shadow Maps 的开销：固定其他参数，对比不同阴影设置下的 GPU Visualizer 数据。
3. 验证体积云的开销：对比不同相机位置下的耗时，并观察是否存在明显变化。
4. 确认 DiffuseIndirectAndAO 的波动来源：尝试分别调整 AO 和间接光照相关设置，观察对应阶段的变化。

## 五、材质复杂度与 Overdraw

### 1. Shader Complexity

- 普通材质观察结果：整体以绿色为主，颜色相对较浅。
- Triplanar 材质观察结果：同样以绿色为主，但颜色比普通材质更深。
- 两者的差异：Triplanar 材质需要进行三个方向的投影采样，并计算法线权重与混合，因此着色器计算量更高。
- 与 Day31 Shader 指令数对比的联系：

| 材质 | Base Pass Shader Instructions |
|---|---:|
| UV Mapping | 208 |
| Triplanar | 226 |

Triplanar 材质的指令数高于普通 UV Mapping 材质，与 Shader Complexity 中颜色更深的现象基本一致。

我的理解：Shader Complexity 可以直观反映像素着色器的计算复杂度，但它不是实际 GPU 耗时的直接测量结果。指令数、纹理采样、屏幕覆盖面积等因素都会影响最终开销。

### 2. Quad Overdraw

| 场景情况 | 观察结果 |
|---|---|
| 不透明物体 | 整体以蓝色、绿色为主，Quad Overdraw 较低 |
| 单层透明物体 | 以绿色和少量红色为主，存在一定程度的 Overdraw |
| 多层透明物体 | 重叠区域呈现橙红色、亮粉色，Overdraw 明显升高 |
| 细碎几何体 | 部分几何体投影到屏幕后占据的像素区域较小，可能造成 Quad 利用率下降 |

我的理解：多个透明物体重叠时，同一个屏幕区域可能需要重复执行片元着色器，造成额外的 GPU 开销。对于细碎几何体，即使实际覆盖的像素数量不多，也可能因为 Quad 执行粒度而产生一定的计算浪费。

### 3. 与 GPU Visualizer 的联系

- Shader Complexity 是否能直接说明 GPU 瓶颈：不能。它主要反映着色器本身的复杂度，不能直接说明该材质已经成为场景瓶颈。
- Quad Overdraw 是否能直接说明 GPU 瓶颈：不能。它反映重复绘制和 Quad 利用情况，但还需要结合重叠区域的屏幕占比及实际 GPU 耗时判断。
- 当前是否有足够证据确认某项开销已经影响整体性能：暂时没有。虽然 GPU Visualizer 能够观察到不同渲染阶段的耗时，但还没有通过控制变量确认具体材质或物体对整体帧时间的实际影响。

## 六、综合分析

### 1. 已确认的现象

1. 当前场景关闭 VSync 和帧率限制后，运行帧率约为 108 FPS，Frame 时间约为 9.24ms。
2. Draw 线程和 GPU 耗时比较接近，暂时无法确认唯一的性能瓶颈。
3. GPU Visualizer 中，DiffuseIndirectAndAO、Post Processing 和 LumenSceneLighting 是当前观察到的主要 GPU 开销阶段。
4. Base Pass、Shadow Depths 和 Translucency 的耗时相对较低。
5. Triplanar 材质的 Shader Complexity 颜色比普通材质更深，与 Day31 记录的 Shader 指令数较高这一结果一致。
6. 多层透明物体重叠会产生明显的 Quad Overdraw，可能增加片元着色器执行开销。

### 2. 可能的原因

1. Draw 线程耗时较高，可能与场景绘制提交、可见物体数量及渲染任务管理有关。
2. DiffuseIndirectAndAO 耗时较高，可能与 Lumen 间接光照、AO 计算及屏幕空间覆盖情况有关。
3. Post Processing 的开销可能受到渲染分辨率和屏幕后处理效果影响。
4. Triplanar 材质由于需要进行多方向纹理采样和权重混合，因此比普通 UV Mapping 材质具有更高的着色器计算复杂度。
5. 多层透明材质重叠会造成重复的片元处理，增加 Overdraw。

以上属于根据当前数据提出的解释，尚不能全部视为已经验证的原因。

### 3. 待验证的假设

1. 关闭 Lumen，对比相同视角和相机移动时的 GPU 耗时，确认 Lumen 对当前场景开销的影响。
2. 调整 Screen Percentage，对比 Post Processing 和 DiffuseIndirectAndAO 的变化，验证分辨率对屏幕空间 Pass 的影响。
3. 固定其他条件，改变 Virtual Shadow Maps 相关设置，观察阴影阶段耗时。
4. 使用普通材质和 Triplanar 材质替换同一个模型，保持屏幕占比、光照和视角一致，对比 GPU 耗时。
5. 对比单层透明与多层透明物体，结合 Quad Overdraw 和 GPU Visualizer，观察重复绘制是否造成实际性能变化。

### 4. 如果要继续优化，我会优先检查什么？

- **优先检查的渲染阶段：** DiffuseIndirectAndAO、Post Processing 和 LumenSceneLighting。
- **优先检查的材质或物体：** Triplanar 材质，以及后续场景中可能出现的玻璃、水体等多层半透明材质。
- **选择它们的原因：** 这些项目在当前观察中分别体现出较高的 GPU 阶段耗时或较高的着色器复杂度、Overdraw 风险，值得进一步分析。
- **下一步验证方式：** 通过关闭特定渲染功能、替换材质、调整分辨率等方式进行控制变量测试，并使用 `stat unit` 和 GPU Visualizer 记录变化，避免仅凭视图颜色或单次耗时判断优化效果。

## 七、实践总结

- **今天掌握的性能分析流程：** 先通过 `stat unit` 观察整体帧时间和 CPU/GPU 状态，再通过 GPU Visualizer 定位具体渲染阶段，最后结合 Shader Complexity 和 Quad Overdraw 检查材质计算复杂度及重复绘制问题。
- **对不同性能分析工具之间关系的新理解：** 不同工具观察的是不同层面的性能问题。`stat unit` 用于判断整体运行状态，GPU Visualizer 用于定位 GPU 渲染阶段，Shader Complexity 用于观察像素着色器复杂度，Quad Overdraw 用于观察屏幕区域的重复绘制。它们需要结合使用，不能相互替代。
- **目前能够独立完成的分析工作：** 能够读取基本的帧时间数据，识别 GPU Visualizer 中主要渲染 Pass，观察材质复杂度与 Overdraw，并根据数据提出可能的性能影响因素。
- **仍然需要加强的部分：** 对具体渲染 Pass 的内部实现和性能影响因素还需要进一步理解。目前能够通过工具发现异常或开销较高的阶段，但还需要加强控制变量测试和实际耗时对比，才能更准确地定位性能瓶颈。