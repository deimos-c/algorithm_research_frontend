# 第61组：音频水印算法复现

> 项目英文名称：Audio Watermarking System
> 小组编号：第61组（N061）
> GitHub：deimos-c
> 项目类型：音频数字水印算法复现与统一平台接入

## 1. 小组与项目

### 1.1 项目简介

本项目围绕音频数字水印技术，实现 WAV 音频水印嵌入、水印提取和提取结果分析，并将算法接入算法研究平台。

系统提供两个独立方法：

| 方法 | 方法 ID | 功能 |
|---|---|---|
| 水印嵌入 | `group_n061_audio_embed` | 将指定二进制水印序列嵌入 WAV 音频 |
| 水印提取 | `group_n061_audio_extract` | 从含水印音频中提取水印并计算 BER |

项目采用 Python 实现音频处理和水印算法，通过 Flask 提供 HTTP 接口，统一平台前端负责文件上传、参数配置、结果展示和下载。

### 1.2 成员与分工

| 成员 | GitHub 用户名 | 分工 |
|---|---|---|
| 第61组成员 | `deimos-c` | 独立完成论文调研、算法复现、前后端开发、平台接入、云端部署、实验验证及文档编写 |

本组为单人小组。

### 1.3 方法信息

- 水印嵌入方法 ID：`group_n061_audio_embed`
- 水印提取方法 ID：`group_n061_audio_extract`
- 方法版本：`1.0.0`
- 运行环境：Python · CPU
- 输入格式：WAV 音频
- 输入大小限制：50 MB

### 1.4 代码仓库

- 平台接入仓库：[algorithm_research_frontend（第61组提交分支）](https://github.com/deimos-c/algorithm_research_frontend/tree/group_N061_submission)
- 算法后端仓库：[AudioWatermarkSystem_New](https://github.com/deimos-c/AudioWatermarkSystem_New)
- 后端本次接入版本：[b589cb15c264ac637bf132db4cd31cf2495b7ec7](https://github.com/deimos-c/AudioWatermarkSystem_New/commit/b589cb15c264ac637bf132db4cd31cf2495b7ec7)

---

## 2. 论文与代码来源

### 2.1 论文来源

项目参考论文：

Carlos Jair Santin-Cruz, Gordana Jovanovic Dolecek.
**Audio Watermarking System in Real-Time Applications.**
*Informatics*, 2025, 12(1), Article 1.

- DOI：[https://doi.org/10.3390/informatics12010001](https://doi.org/10.3390/informatics12010001)
- 论文页面：[MDPI Informatics](https://www.mdpi.com/2227-9709/12/1/1)

### 2.2 算法源码

本组算法实现与平台适配代码位于：

- 源码仓库：[AudioWatermarkSystem_New](https://github.com/deimos-c/AudioWatermarkSystem_New)
- 固定版本：[b589cb15c264ac637bf132db4cd31cf2495b7ec7](https://github.com/deimos-c/AudioWatermarkSystem_New/commit/b589cb15c264ac637bf132db4cd31cf2495b7ec7)
- 平台适配器：`backend/platform_adapter.py`
- 平台启动入口：`backend/platform_app.py`

本项目属于基于论文思路的工程化复现与扩展实现。具体实现与论文方法之间的差异及实验情况，以源码仓库 README 中的说明为准，不将工程实现表述为对论文全部细节的完全复现。

### 2.3 许可证与使用说明

论文及代码的使用应遵循各自来源所规定的许可条件。使用或二次分发时，请保留论文引用和源码来源信息。

---

## 3. 本组实现内容

### 3.1 水印嵌入

用户上传 WAV 音频，设置二进制水印序列和嵌入强度。服务端执行水印嵌入，返回含水印音频文件和任务信息 JSON。

任务信息 JSON 包含后续提取需要的 `job_id`。

主要实现位置：

- `backend/platform_adapter.py`
- 原始音频水印处理模块见后端源码仓库。

### 3.2 水印提取

用户上传含水印 WAV 音频，并提供嵌入阶段生成的 `job_id`。服务端根据任务记录恢复相关参数和原始水印信息，执行水印提取。

返回结果包括：

- 提取出的二进制水印序列；
- 提取比特数组；
- 正确比特数；
- 错误比特数；
- 比特错误率（BER）。

主要实现位置：

- `backend/platform_adapter.py`
- 原始水印提取模块见后端源码仓库。

### 3.3 平台接入

本组完成以下平台接入内容：

- 新增水印嵌入和水印提取两个方法配置；
- 更新平台方法索引；
- 接入统一平台 HTTP API；
- 支持 WAV 文件上传；
- 支持参数 JSON 解析；
- 支持音频和 JSON 结果下载；
- 为平台结果预览补充 JSON 和文本类型支持。

方法配置文件：

- [水印嵌入配置](public/methods/group_n061_audio_embed.json)
- [水印提取配置](public/methods/group_n061_audio_extract.json)
- [方法索引](public/methods/index.json)

### 3.4 实现状态

| 功能 | 状态 |
|---|---|
| 水印嵌入算法 | 已实现 |
| 水印提取算法 | 已实现 |
| BER 计算 | 已实现 |
| Flask 平台接口 | 已实现 |
| 统一平台方法配置 | 已完成 |
| 样例输入输出 | 已提供 |
| 华为云 HTTP 部署 | 已完成 |
| 公网嵌入与提取联调 | 已通过 |

---

## 4. 输入输出参数

### 4.1 水印嵌入方法

方法 ID：`group_n061_audio_embed`

接口：

`POST http://114.116.245.147/api/platform/embed`

输入：

| 字段 | 类型 | 说明 |
|---|---|---|
| `audio` | WAV 文件 | 待嵌入水印的音频，必填，最大 50 MB |
| `method_id` | 字符串 | 固定为 `group_n061_audio_embed` |
| `parameters` | JSON 字符串 | 嵌入参数 |

参数：

| 参数 | 类型 | 默认值 | 范围 |
|---|---|---|---|
| `bits` | 字符串 | `10110010101100101011001010110010` | 仅允许 0 和 1，最多 1000 位 |
| `strength` | 数值 | `0.05` | 大于 0 且不超过 0.1，步长 0.005 |

输出：

- 含水印 WAV 音频；
- 任务信息 JSON，其中包含 `job_id`。

### 4.2 水印提取方法

方法 ID：`group_n061_audio_extract`

接口：

`POST http://114.116.245.147/api/platform/extract`

输入：

| 字段 | 类型 | 说明 |
|---|---|---|
| `audio` | WAV 文件 | 含水印音频，必填，最大 50 MB |
| `method_id` | 字符串 | 固定为 `group_n061_audio_extract` |
| `parameters` | JSON 字符串 | 提取参数 |

参数：

| 参数 | 类型 | 说明 |
|---|---|---|
| `job_id` | 字符串 | 水印嵌入阶段返回的任务 ID，必填 |

输出 JSON 包含：

| 字段 | 说明 |
|---|---|
| `recovered_bits` | 提取出的二进制水印 |
| `recovered_bit_array` | 提取比特数组 |
| `total_bits` | 总比特数（以接口实际返回为准） |
| `correct_bits` | 正确比特数 |
| `error_bits` | 错误比特数 |
| `ber` | 比特错误率 |

BER 用于衡量提取水印与原始水印之间的差异，数值越低表示提取结果越准确。

---

## 5. 环境安装

### 5.1 环境要求

| 环境 | 要求 |
|---|---|
| 操作系统 | Windows / Linux |
| Python | 以源码仓库依赖文件为准 |
| Node.js | 建议使用 Node.js 22 |
| 运行设备 | CPU |
| 音频格式 | WAV |

本项目采用传统数字信号处理和音频水印算法，不依赖单独的预训练神经网络模型权重文件。

因此，无需额外下载 `.pt`、`.pth`、`.onnx` 等独立模型权重，也没有额外的模型权重网盘下载要求。

### 5.2 获取后端源码

```bash
git clone https://github.com/deimos-c/AudioWatermarkSystem_New.git
cd AudioWatermarkSystem_New
```

### 5.3 安装后端依赖

建议使用 Python 虚拟环境：

```bash
python -m venv venv
```

Windows：

```powershell
.\venv\Scripts\Activate.ps1
```

Linux：

```bash
source venv/bin/activate
```

安装依赖：

```bash
pip install -r requirements.txt
```

如需使用 FFmpeg，请先安装 FFmpeg 并将其加入系统 PATH。

具体依赖版本及其他环境说明请参考：[后端源码 README](https://github.com/deimos-c/AudioWatermarkSystem_New/blob/master/README.md)。

### 5.4 安装平台前端依赖

```bash
git clone -b group_N061_submission https://github.com/deimos-c/algorithm_research_frontend.git
cd algorithm_research_frontend
npm install
```

---

## 6. 启动与运行

### 6.1 启动算法服务

进入后端源码仓库根目录，激活 Python 虚拟环境后运行：

```bash
python -m backend.platform_app
```

本地平台适配服务地址：

`http://127.0.0.1:5001`

该启动入口默认监听本机回环地址，适合本机联调。

### 6.2 启动统一平台前端

进入平台前端仓库：

```bash
npm run dev
```

按照终端提示打开本地开发地址。

本地开发时，应保证前端请求地址与后端服务地址匹配，并正确处理跨域配置。

### 6.3 云端部署

本组已将算法服务部署到华为云 ECS，使用 Flask/Gunicorn 提供服务，并由 Nginx 代理 HTTP 请求。

公网访问地址：

`http://114.116.245.147`

健康检查接口：

`http://114.116.245.147/api/health`

平台算法接口：

- 嵌入：`http://114.116.245.147/api/platform/embed`
- 提取：`http://114.116.245.147/api/platform/extract`

当前部署使用 HTTP，未配置 HTTPS。请使用 HTTP 页面访问，避免浏览器因 HTTPS 页面请求 HTTP 接口而阻止混合内容请求。

域名访问可能受到网络或中间设备影响，建议优先使用上述公网 IP。

### 6.4 第一次处理流程

1. 打开统一算法研究平台。
2. 选择“基于音频水印算法的水印嵌入”。
3. 上传 WAV 音频。
4. 输入二进制水印序列并设置嵌入强度。
5. 提交处理任务。
6. 下载含水印音频和任务信息 JSON。
7. 从任务信息 JSON 中复制 `job_id`。
8. 选择“基于音频水印算法的水印提取”。
9. 上传刚才生成的含水印音频。
10. 填写对应的 `job_id`。
11. 提交提取任务并查看提取结果 JSON。

**注意：** 提取阶段依赖嵌入阶段保存在服务端的任务记录。不能仅凭一个历史 `job_id` 保证在全新服务器实例或任务记录已丢失后仍可提取。若历史任务不可用，请重新执行嵌入，并使用本次返回的音频和 `job_id` 完成提取。

### 6.5 结果文件与清理

平台适配器生成的结果文件保存在后端：

`outputs/platform_artifacts/`

当前部署没有配置自动清理策略。服务器磁盘空间需要定期检查，确认不再需要后再人工清理历史结果文件。

---

## 7. 样例与实际结果

### 7.1 水印嵌入样例

- [原始输入音频](public/samples/group_n061_audio_embed/input.wav)
- [含水印输出音频](public/samples/group_n061_audio_embed/output.wav)
- [嵌入任务信息](public/samples/group_n061_audio_embed/job_metadata.json)

样例参数：

```json
{
  "bits": "10110010101100101011001010110010",
  "strength": 0.05
}
```

### 7.2 水印提取样例

- [含水印输入音频](public/samples/group_n061_audio_extract/input.wav)
- [水印提取输出 JSON](public/samples/group_n061_audio_extract/output.json)

样例提取结果：

- 水印长度：32 位；
- 正确比特数：32；
- 错误比特数：0；
- BER：0.0。

两个样例目录中的音频文件经过 SHA256 校验，嵌入输出音频与提取输入音频内容一致。

样例中的 `job_id` 是生成该组静态样例时的任务标识。在线运行时，建议按照第 6.4 节重新执行嵌入并使用当次返回的任务 ID。

### 7.3 公网端到端验证

本组已在华为云公网环境执行实际嵌入和提取联调：

| 验证项目 | 结果 |
|---|---|
| 公网嵌入接口 | HTTP 200 |
| 含水印音频下载 | 成功 |
| 任务信息 JSON 下载 | 成功 |
| 公网提取接口 | HTTP 200 |
| 提取比特数 | 32 |
| 正确比特数 | 32 |
| 错误比特数 | 0 |
| BER | 0.0 |

本次测试中，原始水印与提取水印一致：

`10110010101100101011001010110010`

上述结果仅代表本次测试音频和参数条件下的验证结果，不代表所有音频、强度或攻击条件下 BER 都为 0。

---

## 8. 验证与已知限制

### 8.1 自动化测试

后端测试：

- 测试命令：`python -m pytest tests -v`
- 已完成测试：160 passed。

前端测试：

- 测试命令：`npm test`
- 已完成测试：6 passed。

前端生产构建：

- 测试命令：`npm run build`
- 已完成构建。

公网联调：

- 已完成一次真实公网嵌入和提取闭环；
- 嵌入、提取接口均返回 HTTP 200；
- 本次测试 32 位水印全部正确，BER 为 0.0。

### 8.2 已知实现差异与限制

1. 项目包含 Gold 序列相关模块，但当前端到端流程实际使用固定随机种子生成的 PN 序列。
2. 心理声学部分采用简化 Bark 模型，并非对完整心理声学模型的全部细节实现。
3. Wiener 滤波默认关闭。
4. 尚未完成完整 PEAQ/ODG 主观音质评价。
5. 尚未完成严格实时性能验证。
6. 水印提取需要对应的服务端任务记录，不能只凭历史 `job_id` 在任意新实例中恢复任务。
7. 当前公网服务使用 HTTP，不提供传输层加密，不建议上传敏感音频。
8. 结果文件目前没有自动过期清理机制。
9. 实验结果受到音频内容、嵌入强度、压缩和其他信号处理操作影响，不能将单次 BER=0 推广为所有场景下的保证。

### 8.3 错误处理

接口使用非成功 HTTP 状态码返回错误，并以 JSON 格式提供错误信息。

常见问题包括：

- 上传文件不是有效 WAV；
- 音频文件超过大小限制；
- `method_id` 不匹配；
- `parameters` 不是合法 JSON；
- 水印比特序列格式不合法；
- 嵌入任务 ID 不存在或无法恢复；
- 音频处理过程发生异常。

---

## 9. 附加文档

### 9.1 本组源码与实现说明

- [后端源码仓库](https://github.com/deimos-c/AudioWatermarkSystem_New)
- [后端固定提交版本](https://github.com/deimos-c/AudioWatermarkSystem_New/commit/b589cb15c264ac637bf132db4cd31cf2495b7ec7)
- [后端项目 README](https://github.com/deimos-c/AudioWatermarkSystem_New/blob/master/README.md)

### 9.2 平台接入文件

- [水印嵌入方法 JSON](public/methods/group_n061_audio_embed.json)
- [水印提取方法 JSON](public/methods/group_n061_audio_extract.json)
- [平台方法索引](public/methods/index.json)

### 9.3 课程平台规范

- [小组 README 模板](https://github.com/lym-lab/algorithm_research_frontend/blob/main/docs/小组README模板.md)
- [算法接入规范](https://github.com/lym-lab/algorithm_research_frontend/blob/main/docs/算法接入规范.md)
- [接入自查清单](https://github.com/lym-lab/algorithm_research_frontend/blob/main/docs/接入自查清单.md)

---

**第61组（N061）**
**GitHub：deimos-c**

