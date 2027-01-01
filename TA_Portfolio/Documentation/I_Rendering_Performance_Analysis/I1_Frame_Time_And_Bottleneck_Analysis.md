# UE5 CPU / GPU Frame Time 与渲染性能瓶颈判断

## 一、实践目的

本次实践主要学习 UE5 中的基础渲染性能分析方法，理解 Frame Time、FPS、CPU Time 和 GPU Time 之间的关系，并使用 `stat unit` 和 `stat gpu` 观察运行时的性能数据。

在此基础上，通过改变摄像机视角，对比 Game Thread、Draw Thread 和 GPU 的耗时变化，初步理解 CPU 与 GPU 在渲染流程中的分工，以及 CPU Bound 和 GPU Bound 的区别。

本次实践希望建立从整帧性能数据到 GPU 渲染阶段数据的分析思路，为后续进一步使用 GPU Visualizer 分析具体渲染 Pass 打下基础。

## 二、核心概念

### 1. Frame Time 与 FPS

- **Frame Time：** 完成一帧画面所消耗的时间，通常使用毫秒（ms）作为单位。
- **FPS：** 每秒能够完成的帧数。

两者之间的关系：

\[
FPS \approx \frac{1000}{FrameTime(ms)}
\]

例如，Frame Time 为 16.67ms 时，对应的理论帧率约为 60 FPS。

实际运行中的 FPS 还可能受到 VSync、帧率限制和 CPU/GPU 同步等因素影响。

### 2. CPU Time 与 GPU Time

CPU 主要负责：

- 游戏逻辑和 Tick。
- 场景对象更新。
- 动画和物理计算。
- 渲染命令的准备与提交。
- Draw Call 等渲染相关工作。

GPU 主要负责：

- Vertex Shader。
- Pixel Shader。
- 光栅化与深度测试。
- 材质与光照计算。
- 阴影、后处理等 GPU 渲染工作。

CPU 和 GPU 可以并行处理不同帧的工作。在常见的实时渲染场景中，较慢的一侧往往会限制最终帧率，但实际情况还需要考虑同步、帧队列和帧率限制。

因此，不能简单地将 Game、Draw 和 GPU 的耗时相加，作为一帧的总耗时。

### 3. CPU Bound 与 GPU Bound

**CPU Bound：**

CPU 侧成为主要性能瓶颈，常见原因包括：

- 场景中 Actor 数量过多。
- 游戏逻辑和 Tick 开销过大。
- Draw Call 过多。
- CPU 侧渲染准备工作过于繁重。

**GPU Bound：**

GPU 成为主要性能瓶颈，常见原因包括：

- Pixel Shader 计算过于复杂。
- 大量透明物体造成 Overdraw。
- 阴影和后处理开销过大。
- 屏幕分辨率过高。
- 材质采样与纹理访问成本过高。

判断 CPU Bound 或 GPU Bound 时，需要结合 CPU 关键线程、GPU 耗时和实际帧率表现综合分析，不能仅凭 CPU 或 GPU 利用率、某个单独指标的数值作出判断。

## 三、stat unit 实践

### 1. 测试环境

- UE 版本：5.4.4
- 测试场景：L_TestRoom1
- 分辨率：1290 × 791
- 摄像机视角：俯视、仰视

### 2. 测试数据

通过 `stat unit` 观察固定视角和改变摄像机视角时的帧时间变化。

| 指标 | 固定视角 | 改变视角 |
|---|---:|---:|
| FPS | 60 | 60 |
| Frame | 16.67 ms | 16.67 ms |
| Game | 7.11 ms | 8.32 ms |
| Draw | 4.97 ms | 5.47 ms |
| GPU | 7.74 ms | 7.79 ms |

### 3. 观察与理解

固定视角与改变视角相比：

- Game 耗时从 7.11ms 增加到 8.32ms。
- Draw 耗时从 4.97ms 增加到 5.47ms。
- GPU 耗时从 7.74ms 小幅增加到 7.79ms。
- FPS 和 Frame 基本保持不变。

改变摄像机视角后，CPU 侧的 Game 和 Draw 耗时有所增加，而 GPU 耗时变化较小。

可能的原因是摄像机视角变化会影响场景可见性判断、对象更新以及渲染命令的准备和组织，从而增加部分 CPU 侧工作量。

GPU 耗时变化较小，说明本次视角变化没有明显增加 GPU 的整体工作量，但不能仅凭这一结果确定场景中的实际可见物体数量或 Shader 工作量完全没有变化。

另外，Frame 保持在 16.67ms，FPS 保持在 60，可能与当前运行环境下的帧率限制或 VSync 有关。因此，这组数据主要用于观察不同线程的耗时变化，还不足以确定场景的实际性能上限。

## 四、stat gpu 实践

### 1. 实践目的

通过 `stat gpu` 观察 GPU 各个渲染阶段的耗时，理解一帧画面由多个 GPU 渲染阶段共同组成。

### 2. 主要渲染阶段记录

| 渲染阶段 | 耗时 | 我的理解 |
|---|---:|---|
| Base Pass | 0.50 ms | 基础材质渲染阶段，通常将不透明物体的材质属性写入相应渲染目标，为后续光照提供数据 |
| Shadow Depths | 0.55 ms | 阴影深度阶段，生成阴影所需的深度信息 |
| Lighting | 0.25 ms | 光照计算阶段，根据场景光照和相关数据计算光照结果 |
| Translucency | 0.12 ms | 半透明物体渲染阶段，处理透明或半透明材质 |
| Post Processing | 0.35 ms | 后处理阶段，对渲染结果进行调色和其他画面处理 |

以上为本次实际记录到的主要项目，不代表 GPU 的全部渲染阶段。

### 3. 观察与理解

本次记录中：

- Shadow Depths：0.55ms，是记录项目中耗时较高的阶段。
- Base Pass：0.50ms，是记录项目中耗时第二高的阶段。
- Lighting：0.25ms。
- Post Processing：0.35ms。
- Translucency：0.12ms。

其中：

- Base Pass 与材质 Shader 的执行有关。
- Shadow Depths 与阴影渲染有关。
- Translucency 与透明、半透明物体的渲染有关。
- Post Processing 与后处理效果有关。
- Lighting 与场景光照计算有关。

这些数据可以帮助判断 GPU 的工作主要分布在哪些渲染阶段，但不能直接代表某一个材质的完整性能开销。

## 五、性能瓶颈初步判断

### 1. 当前场景是否存在明显性能瓶颈？

本次测试中，FPS 保持在 60，Frame Time 保持在 16.67ms，没有观察到明显的帧率下降。

因此，当前测试没有表现出明显的性能问题。

### 2. 当前更接近 CPU Bound 还是 GPU Bound？

目前还不能明确判定。

改变摄像机视角后，Game 和 Draw 耗时均有所增加，其中 Game 耗时最高；GPU 耗时变化较小。

这说明本次视角变化对 CPU 侧工作的影响相对明显，但由于帧率可能受到 60 FPS 限制，还不能确定 CPU 已经成为实际性能瓶颈。

后续需要通过解除帧率限制、改变场景负载或进一步观察 CPU/GPU 时间，才能更准确地判断性能瓶颈。

### 3. 目前还不能确定的问题

- 如果继续增加场景物体数量，CPU 侧开销是否会明显增加？
- 如果增加复杂材质和纹理采样，GPU 是否会成为主要瓶颈？
- 当前场景中的 Game、Draw 和 GPU 耗时分别受到哪些具体工作影响？

这些问题需要在后续实践中进一步验证。

## 六、与 Material Stats / Shader Instructions 的联系

此前通过 Material Stats 和 Shader Instructions，可以观察单个材质或 Shader 的指令数量、纹理采样调用次数等信息。

这些数据可以帮助理解材质 Shader 本身的计算复杂度。

而 `stat unit` 和 `stat gpu` 则从整帧和 GPU 渲染管线的角度观察整体性能。

两者之间存在联系：

- Shader Instructions 和 Texture Lookups 会影响材质 Shader 的计算工作。
- Base Pass 等渲染阶段会执行相关材质 Shader。
- 当场景中使用复杂材质的像素数量增加时，可能增加 GPU 的 Base Pass 开销。
- 如果 GPU 开销逐渐超过 CPU 侧关键线程的处理能力，场景可能从 CPU 侧受限转为 GPU 侧受限。

但 Shader 指令数量并不能直接等同于 GPU 耗时，实际性能还受到屏幕覆盖面积、材质复杂度、采样方式、硬件和其他渲染工作的影响。

因此，需要将材质级统计数据与整帧性能数据结合起来分析。

## 七、实践总结

通过本次实践，我学习了 `stat unit` 和 `stat gpu` 两种基础性能分析工具，理解了 Frame Time、FPS、CPU Time、GPU Time 以及 CPU Bound、GPU Bound 等概念。

在 `stat unit` 实践中，我通过改变摄像机视角，观察到 Game 和 Draw 耗时有所增加，而 GPU 耗时变化较小。这让我初步认识到，摄像机视角变化不仅会影响最终画面，也可能改变 CPU 侧的场景更新和渲染准备工作。

在 `stat gpu` 实践中，我观察了 Base Pass、Shadow Depths、Lighting、Translucency 和 Post Processing 等主要渲染阶段，开始理解 GPU 的整体工作是由多个阶段组成的。

结合之前的 Material Stats 和 Shader Instructions，我进一步认识到材质级别的 Shader 复杂度与整帧 GPU 性能之间存在联系，但两者不能直接画等号。

本次实践还让我意识到，性能分析不能只看单个统计数字，而需要结合测试条件、帧率限制、CPU 关键线程和 GPU 渲染阶段进行综合判断。

## 八、截图记录

| 截图文件名 | 内容 |
|---|---|
| `stat_unit_baseline` | 固定摄像机视角下的 stat unit 数据 |
| `stat_unit_view_change` | 改变摄像机视角后的 stat unit 数据 |
| `stat_gpu` | GPU 各渲染阶段的耗时统计 |