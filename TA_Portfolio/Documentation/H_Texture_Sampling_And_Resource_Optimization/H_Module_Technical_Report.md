# UE5 纹理采样、过滤与资源管理

**模块范围：Day32–Day35**

## 一、模块概述

本模块围绕 UE5 中的纹理采样机制与纹理资源管理展开，依次学习 Texture Sampling、MipMap、Texture Filtering、Address Mode、Texture Compression、Channel Packing 和 Texture Streaming 等内容。

此前的材质实践主要集中在 HLSL 遮罩构造、UV 变换、程序化纹理以及 Triplanar Mapping 等方面。本模块进一步从纹理资源本身出发，理解纹理如何被 Shader 读取、如何影响材质表现，以及引擎如何在运行时管理纹理分辨率和显存预算。

本模块的主要学习目标包括：

- 理解 Texture Object、Sampler、UV 坐标与 Texture2DSample 之间的关系。
- 理解 UV 变化、纹理采样调用次数和实际纹理访问成本之间的区别。
- 掌握常见纹理过滤方式和 Address Mode 的基本原理。
- 了解 BC 纹理压缩格式及其适用场景。
- 理解 Channel Packing 对纹理资源数量和采样方式的影响。
- 理解 MipMap、Texture Streaming、Mip Bias 和 Texture LOD Group 在纹理资源管理中的作用。

---

## 二、Texture Sampling 与 MipMap

### 1. Texture Sampling 基础

纹理采样主要涉及三个部分：

- **Texture Object**：提供纹理资源，包含纹理图像及其相关数据。
- **Sampler**：提供纹理采样状态，例如过滤方式和寻址方式。
- **UV 坐标**：决定从纹理的哪个位置进行采样。

通过 HLSL 的 `Texture2DSample()`，可以根据纹理资源、采样器和 UV 坐标获取纹理颜色。

```hlsl
float4 Color = Texture2DSample(
    MyTexture,
    MyTextureSampler,
    UV
);

return Color;
```

`Texture2DSample()` 返回 `float4`，包含 RGBA 四个通道的采样结果。

这三个部分分别决定了采样的数据来源、采样规则以及采样位置，共同构成一次纹理采样操作。

### 2. UV Scale 实践

本次创建 `M_TextureSamplingLab`，通过调整 UV Scale 观察纹理在模型表面上的变化。

测试值分别为 1、2、4、8。

| UV Scale | 纹理表现 |
|---|---|
| 1 | 按照原始 UV 范围采样 |
| 2 | U、V 两个方向的纹理重复频率分别变为原来的 2 倍 |
| 4 | 两个方向的重复频率分别变为原来的 4 倍 |
| 8 | 两个方向的重复频率分别变为原来的 8 倍 |

UV Scale 增大后，单个纹理图案在模型表面覆盖的范围变小，单位表面区域内的重复数量增加。

### 3. Material Stats 观察

本次四组 UV Scale 测试得到相同的 Material Stats：

| 指标 | 统计结果 |
|---|---:|
| Base Pass Shader Instructions | 209 |
| Base Pass Vertex Shader | 135 |
| Texture Lookups（VS） | 0 |
| Texture Lookups（PS） | 3 |
| Texture Samplers | 3/16 |

从结果可以看出，改变 UV Scale 并没有改变本次 Shader 的纹理采样调用次数和指令统计。

这是因为 UV Scale 只是改变传入纹理采样函数的坐标，并没有增加 `Texture2DSample()` 的调用。

不过，UV Scale 会改变采样坐标及其梯度，进而可能影响 Mip 层级选择和实际纹理访问行为。因此，采样调用次数不变，并不代表所有底层纹理访问成本都完全相同。

### 4. MipMap 基础

MipMap 是从同一张原始纹理预先生成的一系列不同分辨率版本。

每一级 Mip 都经过过滤处理，分辨率逐级降低，高频细节逐渐融合。

例如，一张 1024×1024 的纹理，其 Mip 层级可以依次为：

| Mip 层级 | 分辨率 |
|---|---:|
| Mip 0 | 1024×1024 |
| Mip 1 | 512×512 |
| Mip 2 | 256×256 |
| Mip 3 | 128×128 |
| Mip 4 | 64×64 |

随着 Mip 层级提高，纹理分辨率越来越低，图像细节逐渐减少。

当物体在屏幕上占据的像素越来越少时，直接使用原始高分辨率纹理可能无法正确表达其中的高频细节，从而产生纹理闪烁、摩尔纹和走样等问题。

MipMap 通过预先生成不同分辨率的纹理版本，使 GPU 可以根据纹理在屏幕上的覆盖情况以及 UV 导数等信息，选择合适的 Mip 层级进行采样。

使用 Trilinear Filtering 时，还可以在相邻 Mip 层级之间进行插值。

MipMap 的主要作用包括：

- 改善远距离纹理采样质量。
- 减少高频细节造成的闪烁、摩尔纹和走样。
- 让远距离纹理使用更适合当前屏幕分辨率的图像版本。
- 通常有助于降低纹理访问的带宽压力。

在 UE5 中，可以通过纹理资源 Details 面板的 Level of Detail 下的 Mip Gen Settings 查看相关设置，并在纹理编辑器预览窗口观察不同 Mip 层级。

本次通过对比 Mip 0 和 Mip 3，可以看到随着 Mip 层级提高，纹理分辨率降低，画面逐渐模糊，高频细节减少。

### 5. 纹理采样与性能的关系

本次实践进一步区分了三个容易混淆的概念：

**纹理采样调用次数**

表示 Shader 中执行纹理采样操作的次数，主要由 Shader 中的采样指令决定。

**纹理分辨率**

表示纹理资源本身的尺寸，影响纹理资源占用、Mip 链以及显存需求。

**实际纹理访问成本**

除了 Shader 中的采样调用次数，还会受到过滤方式、Mip 层级、采样坐标梯度、纹理格式和硬件缓存等因素影响。

因此，不能把高分辨率纹理和高采样次数视为同一个问题。

MipMap 不会直接减少 Shader 中的纹理采样调用次数。例如，一次 `Texture2DSample()` 调用在使用不同 Mip 层级时，仍然是一次 Shader 纹理采样操作。

### 6. 与 Triplanar Mapping 的联系

Triplanar Mapping 不依赖模型原有 UV，而是使用世界坐标分别向 X、Y、Z 三个方向的平面投影采样。

三个方向分别获取纹理颜色，再通过法线权重进行混合，以减少单一方向投影造成的纹理拉伸。

因此，三平面映射需要多个方向的纹理采样。

结合 Day31 的性能对比，可以进一步理解多方向采样对 Shader 复杂度和 GPU 开销的影响。

---

## 三、Texture Filtering 与 Address Mode

### 1. Texture Filtering 基础

Texture Filtering 决定 GPU 如何根据采样坐标获取和组合纹素，影响纹理放大、缩小以及倾斜观察时的画面质量。

本次学习了四种常见过滤方式。

**Nearest Filtering**

直接取 UV 坐标最近的纹素，不进行插值。

放大纹理时容易出现明显的像素块，能够保留像素之间的离散边界。

**Bilinear Filtering**

取 UV 周围的 4 个纹素进行双线性插值，使纹理放大时的过渡更加平滑。

Bilinear 只在同一个 Mip 层级内部进行插值。如果 Mip 层级采用离散切换，切换时仍可能出现明显变化。

**Trilinear Filtering**

先在相邻两个 Mip 层级中分别进行双线性采样，再对两个层级的采样结果进行插值。

相比只在单个 Mip 层级内部插值的 Bilinear，Trilinear 可以改善不同 Mip 层级之间切换时的突变。

**Anisotropic Filtering**

各向异性过滤会根据纹理在屏幕上的投影形状，对采样区域和采样方式进行调整，改善倾斜表面上纹理细节的保留情况。

它通常结合 Mip 过滤使用，但并不是简单地比 Trilinear 多做一次 Mip 插值。两者解决的问题侧重点不同：

- Trilinear 主要改善相邻 Mip 层级之间的过渡。
- Anisotropic 主要改善倾斜观察时，由于纹理投影产生的各向异性缩小问题。

### 2. 过滤方式实践

本次通过比较不同过滤方式，观察到以下结果：

| 观察项目 | 实践结果 |
|---|---|
| 哪种过滤方式更容易出现像素块？ | Nearest |
| 哪些方式在 Mip 切换时更容易出现跳变？ | Nearest、Bilinear |
| 哪些方式能够平滑过渡 Mip 层级？ | Trilinear、Anisotropic |
| 倾斜观察时哪种方式效果更好？ | Anisotropic |

通过实践可以发现，不同过滤方式并不是简单的画面质量等级关系，而是针对不同采样条件解决不同问题。

### 3. Address Mode 基础

Address Mode 决定当 UV 坐标超出纹理原本的 0–1 范围时，采样器如何处理这些坐标。

本次通过修改采样 UV 进行测试：

```hlsl
float2 SampleUV = UV * 3.0 - 1.0;

float4 Color = Texture2DSample(
    MyTexture,
    MyTextureSampler,
    SampleUV
);

return Color;
```

主要观察了三种寻址方式：

**Wrap**

当 UV 超出 0–1 范围时，纹理不断重复平铺。

适合需要连续重复的表面纹理。

**Clamp**

当 UV 超出 0–1 范围时，采样结果固定在纹理边界，向外延伸边缘纹素，不会重复平铺。

本次观察中，边界颜色向外延伸，产生了类似画面被固定在边缘的效果。

**Mirror**

当 UV 超出 0–1 范围时，纹理以镜像方式重复，相邻区域交替翻转。

本次观察到纹理在相邻区域中上下左右镜像翻转。

### 4. Address Mode 与 frac() 的区别

`frac()` 是 HLSL 中用于提取小数部分的函数，可以将输入坐标转换为 0–1 范围内的周期性数值。

例如：

```hlsl
float2 RepeatUV = frac(UV);
```

在很多简单场景下，`frac(UV)` 与 Wrap 都能得到相似的重复效果，但两者并不完全等价：

- `frac()` 在采样前主动修改 UV 坐标。
- Wrap 是采样器处理超出纹理范围的坐标。
- `frac()` 在整数边界处会产生坐标不连续，可能影响 GPU 根据 UV 导数计算 Mip 层级以及各向异性采样。

因此，正常纹理平铺优先考虑 Wrap；只有需要在 Shader 中主动控制 UV 周期时，再考虑使用 `frac()`。

### 5. 过滤与寻址方式的性能关系

本次进一步确认：

- Filter 改变不一定改变 `Texture2DSample()` 调用次数。
- Address Mode 不会直接增加 Shader 中的纹理采样调用次数。
- 不同过滤方式可能改变采样硬件的实际工作量。
- Shader 中的采样调用次数不等于底层实际纹素读取数量。

因此，在分析纹理采样性能时，不能只通过 HLSL 采样函数的数量判断实际开销，还需要结合过滤方式和硬件采样行为理解。

---

## 四、Texture Compression 与 Channel Packing

### 1. Texture Compression 基础

Texture Compression 的主要作用是减小纹理资源占用，并降低 GPU 纹理访问时的显存带宽压力。

GPU 可以直接读取压缩纹理块进行采样，不需要先将整张纹理完整解压成普通未压缩格式再使用。

本次学习了常见的 BC 压缩格式：

| 格式 | 特点 | 常见用途 |
|---|---|---|
| BC1（DXT1） | 4bpp，不支持独立 Alpha 通道 | 不透明 LDR 颜色贴图 |
| BC3（DXT5） | 8bpp，支持 RGB 与独立 Alpha | 带 Alpha 的 LDR 纹理 |
| BC4 | 单通道，4bpp | 灰度数据贴图，如 Roughness |
| BC5 | 双通道，8bpp | 常用于 RG 法线贴图 |
| BC6H | 面向 HDR 数据的压缩格式 | HDR 环境、光照等数据 |
| BC7 | 高质量 LDR 压缩，8bpp，可支持 Alpha | 对颜色质量要求较高的 LDR 纹理 |

不同格式在压缩率、通道支持、数据类型和视觉质量方面存在差异，不能简单地认为某一种格式适用于所有纹理。

例如，BC5 适合存储双通道法线数据，而 BC6H 主要面向 HDR 纹理，不适合作为普通 LDR 颜色贴图的通用替代格式。

### 2. Texture Size 与 Resource Size

两者代表不同的概念：

- **Texture Size**：纹理的像素尺寸，例如 1024×1024。
- **Resource Size**：纹理在当前资源设置下所占用的资源大小，通常受到压缩格式、MipMap 等因素影响。

纹理分辨率相同，并不意味着使用的显存资源大小也相同。

### 3. sRGB

sRGB 用于标记颜色纹理的颜色空间。

启用 sRGB 后，纹理采样得到的颜色数据会进行 sRGB 到线性空间的转换，以便参与光照和颜色计算。

通常：

- Base Color、Diffuse 等颜色贴图需要根据用途启用 sRGB。
- Roughness、Metallic、AO、Normal 等存储数值信息的数据贴图通常应关闭 sRGB。

如果将数据贴图错误地作为颜色纹理处理，可能导致采样数值与预期不一致。

### 4. 纹理压缩实践

本次使用 `cracked_concrete_wall_diff` 进行压缩格式对比。

| 项目 | 测试结果 |
|---|---|
| 原始压缩设置 | DXT1 |
| 修改后的压缩设置 | BC6H |
| Resource Size | 2731 → 5461 |
| 画面变化 | 泛白、对比度降低 |

本次还测试了其他压缩格式，观察到不同格式可能带来颜色、对比度和视觉细节上的变化。

需要注意，BC6H 主要面向 HDR 数据，并不适合直接作为普通 LDR 颜色贴图的通用替代格式。本次观察到的颜色变化还需要结合 sRGB、纹理数据类型和实际压缩设置进一步判断，不能仅凭这一组对比就将变化完全归因于压缩算法本身。

### 5. Channel Packing 基础

Channel Packing 是将多张独立灰度数据贴图分别存储到一张纹理的不同颜色通道中。

例如，可以将三张数据贴图分别存储到 RGB 三个通道：

| 纹理通道 | 存储的数据 |
|---|---|
| R | Roughness |
| G | Metallic |
| B | AO |

采样时，通过 ComponentMask 提取对应通道：

- Mask R：读取粗糙度。
- Mask G：读取金属度。
- Mask B：读取环境遮蔽。

这样就可以通过一次纹理采样获取多个通道的数据，而不需要分别采样三张独立纹理。

### 6. Channel Packing 对资源与性能的影响

Channel Packing 的主要优势包括：

- 将多张灰度贴图合并为一张纹理，减少独立纹理资源数量。
- 可以通过一次纹理采样获取多个通道的数据。
- 有机会减少纹理采样指令和像素着色器中的采样开销。

但需要注意：

- 最终显存节省量取决于纹理分辨率、压缩格式、MipMap 和资源设置。
- 通道打包本身并不保证数据完全无损，实际精度还受到纹理格式和压缩方式影响。
- 减少采样调用次数不意味着整体 GPU 耗时必然按相同比例下降。

本次实践中使用 R、G、B 分别存储 Roughness、Metallic 和 AO，配合 ComponentMask 读取对应通道，理解了通道打包的基本实现方式。

---

## 五、Texture Streaming 与纹理资源管理

### 1. Texture Streaming 基础

Texture Streaming 用于根据场景中的实际纹理需求，动态管理纹理 Mip 层级的驻留状态。

它并不需要让场景中的所有纹理始终以最高分辨率驻留在显存中，而是根据纹理在屏幕上的投影需求等因素，决定当前需要使用哪些 Mip 层级。

当物体距离摄像机较远、屏幕占比较小时，通常可以使用较低分辨率的 Mip；当摄像机靠近物体时，系统可以请求更高分辨率的 Mip。

### 2. Streaming Pool

Streaming Pool 是纹理流送系统使用的显存预算，用于管理流式纹理 Mip 的资源分配。

相关统计项：

| 指标 | 含义 |
|---|---|
| Pool Size | 纹理流送池的预算容量 |
| Used | 当前已经驻留的流式纹理 Mip 所占用的内存 |
| Wanted | 根据当前场景需求，系统希望达到的纹理 Mip 驻留状态所需要的内存 |
| Over Budget | 纹理流送需求超出预算的情况或超出量 |

当纹理需求超过预算时，系统可能无法及时加载所有期望的高分辨率 Mip，导致部分纹理暂时以较低分辨率显示，或者出现高清纹理加载延迟。

需要注意，Streaming Pool 主要约束流式纹理，不代表项目中的所有纹理资源都由这个池统一管理。

### 3. Streaming Pool 实践

本次通过调整 Pool Size，观察不同显存预算下纹理流送的表现。

**测试记录**

| Pool Size | Used | Wanted | 观察结果 |
|---:|---:|---:|---|
| 1000 MB | 0.47 MB | 10.20 MB | 预算充足 |
| 200 MB | 0.47 MB | 10.20 MB | 预算充足 |
| 50 MB | 0.47 MB | 10.20 MB | 未观察到预算溢出 |
| 8 MB | 0.47 MB | 10.20 MB | 出现 Over Budget 警告 |

以上为本次测试中的统计记录。

在 8 MB 的情况下，面板显示 Safety Pool 约为 5 MB，扣除后剩余预算不足以满足当前纹理需求。

**画面观察**

- Pool 为 1000、200、50 MB 时，相机靠近贴图后可以正常加载高清 Mip，条纹细节清晰。
- Pool 为 8 MB 时，靠近贴图后无法及时达到最高分辨率的纹理状态，画面细节偏模糊，存在纹理加载压力。

**实践理解**

Streaming Pool 预算不足时，纹理流送系统可能无法满足所有纹理的理想 Mip 需求。此时部分纹理可能无法及时加载更高分辨率的 Mip，造成画面细节下降。

本次测试也说明，显存预算不仅影响资源占用，还会影响运行时的纹理清晰度。

### 4. Mip Bias

Mip Bias 用于影响纹理采样时的 Mip 层级选择。

- **正 Bias**：倾向于选择更低分辨率的 Mip，画面通常更加模糊。
- **负 Bias**：倾向于选择更高分辨率的 Mip，画面通常更加清晰。
- **Mip Bias 不会直接修改源纹理的原始分辨率。**

本次通过调整纹理的 LOD Bias 观察不同 Bias 对纹理清晰度的影响。

观察结果：

- 正 Bias：纹理倾向于使用更低分辨率的 Mip，画面更加模糊、柔和。
- 负 Bias：纹理倾向于使用更高分辨率的 Mip，但本次测试中的视觉差异不明显。

负 Bias 的效果受到源纹理分辨率和可用 Mip 层级的限制，因此并不一定会产生明显的清晰度提升。

### 5. Texture LOD Group

Texture LOD Group 用于按照纹理用途应用不同的默认纹理设置。

不同用途的纹理具有不同的视觉重要性和使用场景，因此可以采用不同的最大纹理尺寸、Mip 和流送策略。

例如，重要的近景纹理可能需要保留较高分辨率，而远景或次要纹理可以采用更积极的资源控制策略。

通过合理设置 Texture LOD Group，可以让不同类型的纹理采用更适合其用途的资源管理方式。

---

## 六、纹理资源优化机制之间的关系

本模块涉及的几种技术分别解决纹理资源的不同问题：

| 技术 | 主要解决的问题 | 核心作用 |
|---|---|---|
| MipMap | 不同观察距离下的采样质量 | 提供不同分辨率的纹理层级 |
| Texture Filtering | 纹理采样与插值质量 | 决定如何组合纹素和 Mip 采样结果 |
| Address Mode | UV 超出纹理范围后的处理 | 决定纹理如何重复或延伸 |
| Texture Compression | 纹理数据存储成本 | 减小纹理资源占用与带宽压力 |
| Channel Packing | 多张数据贴图的组织方式 | 将多组数据存储在同一张纹理的不同通道 |
| Texture Streaming | 运行时纹理资源驻留 | 根据实际需求动态管理 Mip |
| Mip Bias | 采样时的细节等级 | 调整 Mip 选择倾向 |
| Texture LOD Group | 不同用途纹理的资源策略 | 按照纹理类型应用不同的默认设置 |

这些技术可以共同参与纹理资源优化，但不能相互替代。

例如：

- MipMap 负责提供不同分辨率的纹理版本，Texture Streaming 则负责运行时管理这些 Mip 的驻留。
- Texture Compression 改变纹理数据的存储格式，而 Channel Packing 改变多组纹理数据的组织方式。
- Texture Filtering 影响采样质量，而 Address Mode 决定超出纹理范围时的坐标处理方式。
- Mip Bias 可以影响 Mip 选择，但不会改变源纹理的原始分辨率。

通过区分这些技术的作用，可以避免将纹理分辨率、采样次数、显存占用和 GPU 耗时混为一谈。

---

## 七、模块实践总结

通过 Day32–Day35 的实践，我从纹理采样的基础机制逐步学习了纹理过滤、寻址、压缩、通道打包以及运行时资源管理。

在 Day32 中，我理解了 Texture Object、Sampler、UV 坐标和 Texture2DSample 之间的关系，并通过调整 UV Scale 观察纹理重复频率的变化。Material Stats 显示 UV Scale 从 1 增加到 8 后，Shader Instructions、Texture Lookups 和 Texture Samplers 均保持不变。这让我进一步认识到，改变 UV 坐标并不意味着增加纹理采样调用次数。

在 MipMap 实践中，我观察了不同 Mip 层级下纹理分辨率和细节的变化，理解了 MipMap 对远距离纹理采样质量以及高频细节走样问题的改善作用。

在 Day33 中，我学习了 Nearest、Bilinear、Trilinear 和 Anisotropic 等过滤方式，并通过实际观察理解它们在像素插值、Mip 过渡和倾斜表面采样方面的区别。同时，通过 Wrap、Clamp 和 Mirror 的测试，理解了 Address Mode 与 HLSL `frac()` 在纹理寻址上的区别。

在 Day34 中，我学习了 BC1、BC3、BC4、BC5、BC6H 和 BC7 等压缩格式，理解了不同格式在通道支持、压缩率和数据类型方面的差异。同时，通过 Channel Packing 将 Roughness、Metallic 和 AO 分别存储在 RGB 通道中，理解了如何通过一次采样获取多组数据。

在 Day35 中，我进一步学习了 Texture Streaming、Streaming Pool、Mip Bias 和 Texture LOD Group。通过调整 Pool Size，我观察到显存预算不足时，纹理可能无法及时加载更高分辨率的 Mip；通过调整 Mip Bias，也进一步理解了纹理清晰度与 Mip 选择之间的关系。

本模块让我逐渐建立起对纹理资源完整生命周期的认识：纹理资源不仅需要被正确采样，还需要考虑过滤质量、数据存储方式、显存占用和运行时资源调度。

这些知识也为后续的 Shader 性能分析提供了基础。尤其是在 Triplanar Mapping 等需要多方向纹理采样的材质中，除了关注 Shader 采样调用次数，还需要结合纹理格式、Mip 层级、过滤方式和实际 GPU 表现综合判断性能。

---

## 八、相关截图与文件记录

### Day32 — Texture Sampling 与 MipMap

| 截图文件名 | 内容 |
|---|---|
| `mip_level_0` | 原始 Mip 层级纹理预览 |
| `mip_level_3` | Mip 3 层级纹理预览 |
| `UVScale=1` | UV Scale 为 1 时的材质表现 |
| `UVScale=4` | UV Scale 为 4 时的材质表现 |

### Day33 — Texture Filtering 与 Address Mode

| 截图文件名 | 内容 |
|---|---|
| `Anisotropic斜面.jpg` | 倾斜表面上的 Anisotropic 过滤表现 |
| `mirror.jpg` | Mirror 寻址方式 |
| `clamp.jpg` | Clamp 寻址方式 |
| `wrap.jpg` | Wrap 寻址方式 |

### Day34 — Texture Compression 与 Channel Packing

| 截图文件名 | 内容 |
|---|---|
| `channel_packing.jpg` | RGB 通道打包与读取实践 |

### Day35 — Texture Streaming 与资源管理

| 截图文件名 | 内容 |
|---|---|
| `streamingpoolsize_test.jpg` | 不同 Streaming Pool 预算下的测试 |
| `streamingbias_test.jpg` | 不同 Mip Bias 下的纹理表现 |

