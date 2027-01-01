# UV Mapping 与 Triplanar Mapping 性能对比

## 一、实践目的

本次实践对比传统 UV Mapping 与 World Space Triplanar Mapping 两种纹理映射方式的 Shader 开销和运行时 GPU 表现。

此前已经完成三平面投影、法线权重计算、纹理采样与参数化材质的实现。本次不再增加新的材质功能，而是通过 Material Stats、Shader Complexity 和运行时 GPU 数据，观察 Triplanar Mapping 相较于 UV Mapping 增加了哪些计算，以及这些额外计算在本次测试中的表现。

## 二、测试环境与条件

- 引擎版本：UE5.4.4
- 测试方式：UE5 编辑器 PIE 预览
- 测试分辨率：1280 × 720
- 测试场景：使用统一测试模型、光照、后期处理和阴影设置
- 对比对象：UV Mapping 材质与 Triplanar Mapping 材质

本次测试尽量保持两种材质的场景条件一致，以减少其他因素对观察结果的影响。

## 三、Shader Stats 对比

### 1. Material Stats 数据

| 指标 | UV Mapping | Triplanar Mapping |
|---|---:|---:|
| Texture Samplers | 4/16 | 4/16 |
| Texture Lookups（VS） | 3 | 0 |
| Texture Lookups（PS） | 1 | 3 |
| Base Pass Shader Instructions | 208 | 226 |

### 2. 数据观察

**Texture Samplers**

两种材质的 Texture Samplers 都是 4/16，说明本次编译结果中，两者使用的纹理采样器数量相同。

需要区分 Texture Samplers 和 Texture Lookups：前者反映使用的采样器资源数量，后者反映纹理采样操作。采样器数量相同，并不代表纹理采样开销相同。

**Texture Lookups**

UV Mapping 的记录为 VS 3、PS 1；Triplanar Mapping 的记录为 VS 0、PS 3。

两种材质的采样操作在不同 Shader 阶段中的分布有所不同。Triplanar Mapping 在 Pixel Shader 阶段有 3 次纹理采样，与三个方向分别采样纹理的实现方式相对应。

**Base Pass Shader Instructions**

UV Mapping 为 208，Triplanar Mapping 为 226。

Triplanar Mapping 增加了 18 条 Shader Instructions，约比 UV Mapping 高 8.7%。

这部分额外开销与三方向投影坐标计算、法线权重计算、多个方向的纹理采样和颜色混合等操作有关。

## 四、运行时性能观察

### 1. stat gpu 数据

根据 `statgpu_UV` 和 `statgpu_Tri` 截图中的 GPU `[TOTAL]` Average：

| 测试对象 | Average | Max | Min |
|---|---:|---:|---:|
| UV Mapping | 4.08 ms | 5.82 ms | 3.21 ms |
| Triplanar Mapping | 4.37 ms | 6.57 ms | 3.34 ms |

按照这组截图数据，Triplanar Mapping 的 `[TOTAL]` Average 比 UV Mapping 高 0.29 ms，约高出 7.1%。

### 2. stat unit 数据

根据 `statunit_UV` 和 `statunit_Tri` 截图右上角的 GPU Time：

| 测试对象 | GPU Time |
|---|---:|
| UV Mapping | 3.85 ms |
| Triplanar Mapping | 4.39 ms |
| 差值 | 0.54 ms |

按照这组截图数据，Triplanar Mapping 的 GPU Time 比 UV Mapping 高 0.54 ms，约高出 14.0%。

### 3. 两组数据的区别

两组截图来自不同的统计界面：

- `stat gpu`：展示 GPU 统计组中的各项计时数据，本次记录了 `[TOTAL]` 的 Average、Max 和 Min。
- `stat unit`：展示 Frame、Game、Draw、RHIT 和 GPU Time 等整体帧时间指标。

两组 GPU 读数并不完全相同，因此应分别保留，不应将其中一组替换另一组，也不应把它们当作同一组测试数据。

本次截图可以支持一个初步观察：在当前测试条件下，Triplanar Mapping 的 GPU 相关读数高于 UV Mapping。

但目前只有截图中的单次观察结果，尚不足以确定稳定的性能差距。后续可以在相同条件下多次交替测试，记录多组数据并比较平均值，同时尽量减少编辑器后台任务和场景波动的影响。

### 4. stat gpu 阶段数据观察

`statgpu_UV` 和 `statgpu_Tri` 中还展示了 Lumen、Post Processing、Distance Fields、HZB 等 GPU 计时项目。

截图中的 Basepass 行没有显示有效的计时数值，因此本次不能从这两张截图得出 Base Pass 的具体 GPU 耗时。

### 5. Shader Complexity

本次两种材质在 Shader Complexity 视图中都呈现绿色，但 Triplanar Mapping 的颜色略深。

这说明在当前视图下，三平面材质呈现出更高一些的 Shader 复杂度趋势，与其增加了投影、采样和权重混合计算的实现相符。

不过，Shader Complexity 是辅助性的复杂度可视化，并不是实际 GPU 毫秒数。不能仅凭颜色深浅直接推算出具体性能差距。

## 五、Triplanar Mapping 的额外计算分析

与传统 UV Mapping 相比，本次 Triplanar Mapping 主要增加了以下计算：

### 1. 三方向投影坐标

分别使用世界坐标构造三个方向的投影 UV：

- X 方向投影：使用 World Position 的 YZ 分量。
- Y 方向投影：使用 World Position 的 XZ 分量。
- Z 方向投影：使用 World Position 的 XY 分量。

三个投影方向分别提供一组纹理采样坐标。

### 2. 法线权重计算

根据世界空间法线计算三个方向的混合权重，主要包括：

- 使用 `abs()` 取得法线分量的绝对值，使正负方向获得相同的权重判断。
- 使用 `pow()` 和 BlendSharpness 调整权重集中程度。
- 对权重进行归一化，使三个方向的权重总和接近 1。
- 使用 `max()` 保护归一化过程中的分母，避免除零问题。

### 3. 三方向纹理采样与颜色混合

分别对 X、Y、Z 三个方向的投影坐标进行纹理采样，再根据对应的法线权重混合三个方向的采样结果。

因此，Triplanar Mapping 不仅增加了坐标计算和权重计算，还需要处理三个方向的纹理采样与颜色混合。

## 六、性能分析与优化思路

### 1. 为什么 Shader Stats 不等于实际 GPU 时间？

Shader Instructions 统计的是 Shader 指令数量，但指令数量不能直接等价为 GPU 执行时间。

现代 GPU 可以通过并行执行、指令调度等方式处理工作。不同指令的执行成本也不完全相同，纹理采样、内存访问、寄存器压力以及 GPU 当前负载等因素，都可能影响最终耗时。

因此，Shader Stats 可以帮助我们分析 Shader 结构和潜在开销，但不能单独作为实际运行性能的结论。需要结合 `stat unit`、`stat gpu` 等运行时工具进行判断。

### 2. 如果需要优化，优先检查什么？

**纹理采样方面：**

- 检查是否确实需要三个方向都进行纹理采样。
- 检查纹理分辨率和纹理资源本身是否合理。
- 检查是否存在不必要的重复采样。
- 结合实际画面需求判断能否减少采样次数。

**算术运算方面：**

- 检查投影坐标、法线权重计算中是否存在不必要的重复运算。
- 检查权重计算和颜色混合是否存在可以复用的中间结果。
- 在保证视觉效果的前提下，评估是否需要调整权重计算方式。

优化时不能只追求减少 Shader Instructions，还需要重新测试实际 GPU 时间，确认优化是否真正有效，以及是否影响材质效果。

## 七、实践总结

通过本次对比，我观察到 Triplanar Mapping 相比传统 UV Mapping 增加了三方向投影、法线权重计算、纹理采样和颜色混合等操作。

在本次 Material Stats 中，Triplanar Mapping 的 Base Pass Shader Instructions 从 208 增加到 226；Pixel Shader Texture Lookups 从 1 增加到 3。两者 Texture Samplers 数量相同。

运行时数据方面，`stat gpu` 截图中的 `[TOTAL] Average` 分别为 4.08 ms 和 4.37 ms；`stat unit` 截图中的 GPU Time 分别为 3.85 ms 和 4.39 ms。两组数据均显示 Triplanar Mapping 的 GPU 相关读数更高，但差值并不相同，因此还需要更多重复测试才能得出更稳定的结论。

这次实践让我认识到，不能只根据 Shader 指令数量判断材质性能，也不能只凭 Shader Complexity 的颜色判断实际耗时。需要结合 Shader 结构、纹理采样情况和运行时 GPU 数据进行综合分析。

Triplanar Mapping 通过额外计算换取了不依赖模型 UV 的三方向纹理映射能力。在实际项目中，应根据模型、材质需求和性能预算决定是否使用，而不是简单地认为它一定优于或劣于传统 UV Mapping。

## 八、相关截图

本报告对应以下四张性能截图：

| 文件名 | 内容 |
|---|---|
| `statgpu_UV.png` | UV Mapping 的 GPU 统计组数据 |
| `statgpu_Tri.png` | Triplanar Mapping 的 GPU 统计组数据 |
| `statunit_UV.png` | UV Mapping 的整体帧时间及 GPU Time |
| `statunit_Tri.png` | Triplanar Mapping 的整体帧时间及 GPU Time |

另有 `Triplanar` 效果展示图，用于说明本次对比所使用的材质效果。

建议保留四张原始截图，不要只保留裁剪后的数字，以便后续复查测试条件和具体数值。