# ai-tools-zh

AI 开源工具中文精选：按使用场景分类整理常用开源 AI 工具，帮助中文开发者快速选型。每个工具标注上游许可证；具体条款以各项目仓库中的 LICENSE 文件为准，商用前请务必复核。

> 本清单共收录 **4410 个工具**，分为 630 个分类，每类 7 个。更新于 2026-12-28。

## 工具分类

### 1. 大语言模型与推理

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Ollama | 本地运行大语言模型，一条命令拉取与运行模型 | MIT |
| llama.cpp | 高效的 LLM 推理引擎，支持 CPU/GPU 与量化 | MIT |
| vLLM | 高吞吐 LLM 推理与服务引擎 | Apache-2.0 |
| SGLang | 高性能 LLM 推理框架，支持结构化生成 | Apache-2.0 |
| TensorRT-LLM | NVIDIA GPU 上的 LLM 推理优化库 | Apache-2.0 |
| GPT4All | 本地运行开源大模型的桌面应用与 SDK | MIT |
| LocalAI | 本地自托管的 OpenAI 兼容 API 服务 | MIT |

### 2. 应用开发框架

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| LangChain | 构建 LLM 应用、链与智能体的开发框架 | MIT |
| LlamaIndex | 面向 RAG 的数据连接与索引框架 | MIT |
| Haystack | 构建搜索、问答与 RAG 管线的框架 | Apache-2.0 |
| Semantic Kernel | 微软的 LLM 应用编排 SDK | MIT |
| CrewAI | 多智能体协作编排框架 | MIT |
| AutoGen | 多智能体对话与协作框架 | MIT（代码） |
| Dify | LLM 应用开发平台，含工作流与知识库 | Apache-2.0（附附加条件，见上游） |

### 3. 深度学习与机器学习

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| PyTorch | 深度学习框架，训练与部署 | BSD-3-Clause |
| TensorFlow | 机器学习平台 | Apache-2.0 |
| JAX | 高性能数值计算与自动微分库 | Apache-2.0 |
| Keras | 高层神经网络 API | Apache-2.0 |
| scikit-learn | 传统机器学习算法库 | BSD-3-Clause |
| XGBoost | 梯度提升树算法库 | Apache-2.0 |
| LightGBM | 高效梯度提升框架 | MIT |

### 4. 模型库与微调

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Transformers | 预训练模型加载、推理与微调 | Apache-2.0 |
| PEFT | LoRA 等参数高效微调方法库 | Apache-2.0 |
| TRL | RLHF、DPO 等后训练工具库 | Apache-2.0 |
| Axolotl | 大模型微调工具，配置驱动 | Apache-2.0 |
| LLaMA-Factory | 统一的大模型微调框架与 Web UI | Apache-2.0 |
| Unsloth | 加速大模型微调并降低显存占用 | Apache-2.0 |
| Diffusers | 扩散模型推理与训练库 | Apache-2.0 |

### 5. 图像生成与视觉

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| ComfyUI | 节点式扩散模型工作流界面 | GPL-3.0 |
| Stable Diffusion WebUI | 文生图 Web 界面 | AGPL-3.0 |
| InvokeAI | 扩散模型创作工作台 | Apache-2.0 |
| Fooocus | 简化参数的文生图界面 | GPL-3.0 |
| OpenCV | 计算机视觉库 | Apache-2.0 |
| Ultralytics | YOLO 目标检测与分割框架 | AGPL-3.0 |
| SAM 2 | 图像与视频通用分割模型 | Apache-2.0 |

### 6. 语音与多模态

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Whisper | 语音识别（ASR） | MIT |
| faster-whisper | 基于 CTranslate2 的快速 Whisper 推理 | MIT |
| Coqui TTS | 语音合成（TTS）工具库 | MPL-2.0 |
| Kokoro | 轻量级语音合成模型与推理库 | Apache-2.0 |
| Bark | 生成式文本转语音模型 | MIT |
| RVC | 检索式语音转换（变声）Web UI | MIT |
| FunASR | 中文语音识别与语音处理工具包 | MIT |

### 7. 向量数据库与检索

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Milvus | 云原生向量数据库 | Apache-2.0 |
| Qdrant | 向量相似度搜索数据库 | Apache-2.0 |
| Weaviate | 向量数据库，支持混合检索 | BSD-3-Clause |
| Chroma | 面向 LLM 应用的嵌入数据库 | Apache-2.0 |
| pgvector | PostgreSQL 向量检索扩展 | PostgreSQL License |
| FAISS | 高效向量相似度搜索库 | MIT |
| LanceDB | 嵌入式向量数据库 | Apache-2.0 |

### 8. MLOps 与实验管理

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| MLflow | 实验跟踪、模型管理与部署 | Apache-2.0 |
| DVC | 数据与模型版本控制 | Apache-2.0 |
| Kubeflow | Kubernetes 上的机器学习平台 | Apache-2.0 |
| Apache Airflow | 工作流调度与编排 | Apache-2.0 |
| Prefect | 数据与 ML 工作流编排 | Apache-2.0 |
| ZenML | MLOps 管线框架 | Apache-2.0 |
| BentoML | 模型打包与在线服务框架 | Apache-2.0 |

### 9. 数据处理与标注

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| pandas | 表格数据处理与分析库 | BSD-3-Clause |
| Polars | 高性能 DataFrame 库 | MIT |
| DuckDB | 嵌入式分析型数据库 | MIT |
| Label Studio | 多类型数据标注平台 | Apache-2.0 |
| CVAT | 计算机视觉数据标注工具 | MIT |
| Argilla | 数据集构建与人工反馈平台 | Apache-2.0 |
| Datasets | 数据集加载与处理库 | Apache-2.0 |

### 10. AI 编程助手

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Continue | 开源 AI 代码助手（IDE 插件） | Apache-2.0 |
| Aider | 终端中的 AI 结对编程工具 | Apache-2.0 |
| OpenHands | 自主软件开发智能体平台 | MIT |
| Cline | VS Code 中的自主编程智能体 | Apache-2.0 |
| Roo Code | VS Code AI 编程智能体插件 | Apache-2.0 |
| Tabby | 自托管 AI 代码补全服务 | Apache-2.0 |
| GPT Engineer | 由提示生成代码库的工具 | MIT |

### 11. 智能体与工作流

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| LangGraph | 有状态智能体工作流编排 | MIT |
| n8n | 工作流自动化平台 | Sustainable Use License（源码可用，非 OSI 开源） |
| Flowise | 可视化构建 LLM 流程与智能体 | Apache-2.0 |
| Langflow | 可视化构建 AI 应用与智能体 | MIT |
| MetaGPT | 多智能体软件开发框架 | MIT |
| AgentScope | 多智能体应用开发框架 | Apache-2.0 |
| OpenAI Agents SDK | 构建智能体与多智能体交接的 SDK | MIT |

### 12. 模型部署与服务

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| ONNX | 模型交换格式与运行时生态 | Apache-2.0 |
| Triton Inference Server | 多框架模型推理服务 | BSD-3-Clause |
| TorchServe | PyTorch 模型服务框架 | Apache-2.0 |
| Ray | 分布式计算与 Ray Serve 模型服务 | Apache-2.0 |
| KServe | Kubernetes 模型推理平台 | Apache-2.0 |
| Text Generation Inference | Hugging Face 大模型推理服务 | Apache-2.0 |
| Xinference | 分布式模型推理与服务平台 | Apache-2.0 |

### 13. 文档解析与 OCR

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| MinerU | 将 PDF 与 Office 文档转成 LLM 可用的 Markdown/JSON | MinerU Open Source License（基于 Apache-2.0，附附加条款） |
| PaddleOCR | 多语言 OCR 与文档结构识别工具包 | Apache-2.0 |
| Tesseract | 经典开源 OCR 引擎，支持多语言文字识别 | Apache-2.0 |
| Docling | IBM 的文档解析库，输出结构化文档表示 | MIT |
| Marker | 将 PDF 高质量转换为 Markdown/JSON | GPL-3.0 |
| Unstructured | 为 RAG 预处理 PDF、HTML 等非结构化文档 | Apache-2.0 |
| RapidOCR | 基于 ONNX 的轻量跨平台 OCR 工具 | Apache-2.0 |

### 14. 浏览器与网页智能体

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Agent-Reach | 让 AI 智能体读取与搜索 X、Reddit、YouTube、B站、小红书等平台 | MIT |
| Browser Use | 让 AI 智能体通过浏览器完成网页任务 | MIT |
| Stagehand | 面向 AI 智能体的浏览器自动化框架 | MIT |
| Playwright | 微软的浏览器自动化与端到端测试框架 | Apache-2.0 |
| Selenium | 经典浏览器自动化与 Web 测试框架 | Apache-2.0 |
| Crawlee | Node.js 网页抓取与浏览器自动化库 | Apache-2.0 |
| Firecrawl | 将网站抓取并转换为 LLM 可用的 Markdown | AGPL-3.0 |

### 15. 评测与可观测性

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Langfuse | LLM 应用的追踪、评测与提示词管理平台 | MIT（核心，企业功能另有条款） |
| Phoenix | LLM 可观测性与评测工具，支持追踪分析 | Elastic License 2.0 |
| Ragas | RAG 系统的自动化评测框架 | Apache-2.0 |
| DeepEval | LLM 评测框架，类似单元测试的写法 | Apache-2.0 |
| Promptfoo | 提示词与 LLM 应用的评测和红队测试工具 | MIT |
| lm-evaluation-harness | 大语言模型基准评测框架 | MIT |
| HELM | 斯坦福的语言模型整体评测框架 | Apache-2.0 |

### 16. 视频生成与处理

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Wan2.1 | 阿里开源的文生视频与图生视频模型 | Apache-2.0 |
| CogVideoX | 智谱开源的文生视频扩散模型 | Apache-2.0 |
| Open-Sora | 开源视频生成模型与训练框架 | Apache-2.0 |
| HunyuanVideo | 腾讯混元开源视频生成模型 | Tencent Hunyuan Community License |
| FFmpeg | 音视频编解码、转码与流处理工具 | LGPL-2.1+（部分组件为 GPL） |
| MoviePy | Python 视频剪辑与合成库 | MIT |
| PySceneDetect | 视频场景切分与镜头检测工具 | BSD-3-Clause |

### 17. 图像理解与多模态模型

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Qwen2.5-VL | 通义千问视觉语言模型，理解图像与文档 | Apache-2.0 |
| LLaVA | 视觉指令微调的多模态大模型 | Apache-2.0 |
| InternVL | 书生万象多模态大模型系列 | MIT |
| Florence-2 | 微软的多任务视觉基础模型 | MIT |
| Grounding DINO | 以文本提示进行开放词汇目标检测 | Apache-2.0 |
| Moondream | 轻量视觉语言模型，可本地运行 | Apache-2.0 |
| BLIP-2 | 图像描述与视觉问答多模态模型 | BSD-3-Clause |

### 18. 本地 AI 界面与知识管理

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Horizon | AI 新闻雷达，生成中英文每日简报 | MIT |
| Open WebUI | 自托管的 LLM 聊天 Web 界面 | BSD-3-Clause（附品牌条款） |
| AnythingLLM | 本地文档问答与智能体桌面应用 | MIT |
| LibreChat | 可自托管的多模型 AI 聊天平台 | MIT |
| Jan | 离线运行开源大模型的桌面应用 | AGPL-3.0 |
| Cherry Studio | 多模型 AI 桌面客户端，支持知识库 | AGPL-3.0 |
| Khoj | 个人 AI 助手，可索引本地文档与笔记 | AGPL-3.0 |

### 19. 强化学习与机器人

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Gymnasium | 强化学习环境标准接口与基准环境库 | MIT |
| Stable-Baselines3 | 基于 PyTorch 的强化学习算法实现库 | MIT |
| CleanRL | 单文件实现的深度强化学习算法库 | MIT |
| MuJoCo | 高性能物理仿真引擎，常用于机器人与强化学习 | Apache-2.0 |
| Isaac Lab | NVIDIA 机器人学习与仿真训练框架 | BSD-3-Clause |
| LeRobot | Hugging Face 的机器人学习模型与数据集工具 | Apache-2.0 |
| ROS 2 | 机器人操作系统中间件与工具链 | Apache-2.0 |

### 20. 自然语言处理与文本挖掘

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| spaCy | 工业级自然语言处理流水线库 | MIT |
| NLTK | 经典自然语言处理工具包与语料接口 | Apache-2.0 |
| HanLP | 面向中文的多任务自然语言处理库 | Apache-2.0 |
| jieba | 中文分词工具，支持自定义词典 | MIT |
| Stanza | 斯坦福多语言自然语言处理流水线 | Apache-2.0 |
| Gensim | 主题建模与词向量训练库 | LGPL-2.1 |
| PaddleNLP | 百度飞桨自然语言处理开发库 | Apache-2.0 |

### 21. 推荐系统与搜索排序

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| RecBole | 统一的推荐系统算法与评测框架 | MIT |
| LightFM | 混合推荐算法库，结合协同过滤与内容特征 | Apache-2.0 |
| implicit | 隐式反馈协同过滤算法库 | MIT |
| Stork | 极速的静态站点搜索库 | Apache-2.0 |
| Vespa | 大规模实时搜索、推荐与排序引擎 | Apache-2.0 |
| Meilisearch | 轻量快速的全文搜索引擎 | MIT |
| Typesense | 面向开发者的容错全文搜索引擎 | GPL-3.0 |

### 22. 隐私计算与联邦学习

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Flower | 联邦学习框架，支持多种机器学习框架 | Apache-2.0 |
| FATE | 微众银行的联邦学习工业级框架 | Apache-2.0 |
| OpenFL | Intel 的联邦学习框架 | Apache-2.0 |
| PySyft | 隐私保护机器学习与数据治理库 | Apache-2.0 |
| TenSEAL | 基于同态加密的加密张量运算库 | Apache-2.0 |
| Opacus | PyTorch 差分隐私训练库 | Apache-2.0 |
| CrypTen | 安全多方计算的机器学习框架 | MIT |

### 23. AI 安全与红队测试

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| garak | 大语言模型漏洞扫描与红队测试工具 | Apache-2.0 |
| PyRIT | 微软的生成式 AI 红队测试框架 | MIT |
| HarmBench | 大语言模型有害行为评测基准 | MIT |
| NeMo Guardrails | 为 LLM 应用添加对话护栏与规则 | Apache-2.0 |
| Guardrails AI | LLM 输出校验与结构化约束框架 | Apache-2.0 |
| Detoxify | 毒性评论与有害文本分类模型 | Apache-2.0 |
| Llama Guard | Meta 的大语言模型输入输出安全分类模型 | Llama Community License |

### 24. 图机器学习与时序预测

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| PyTorch Geometric | 基于 PyTorch 的图神经网络库 | MIT |
| DGL | Deep Graph Library 图深度学习框架 | Apache-2.0 |
| StellarGraph | 图机器学习算法与模型库 | Apache-2.0 |
| NeuralForecast | 神经网络时间序列预测模型库 | Apache-2.0 |
| Darts | 时间序列预测与异常检测库 | Apache-2.0 |
| Prophet | Meta 的可解释时间序列预测工具 | MIT |
| Chronos | 亚马逊的时间序列基础预测模型 | Apache-2.0 |

### 25. 边缘 AI 与模型压缩

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| NCNN | 腾讯的移动端高性能神经网络推理框架 | BSD-3-Clause |
| MNN | 阿里的端侧深度学习推理引擎 | Apache-2.0 |
| OpenVINO | Intel 的模型优化与边缘推理工具包 | Apache-2.0 |
| ExecuTorch | PyTorch 的端侧推理运行时 | BSD-3-Clause |
| TensorFlow Lite | 移动与嵌入式设备上的模型推理框架 | Apache-2.0 |
| Core ML Tools | 将模型转换到 Apple Core ML 格式的工具 | BSD-3-Clause |
| GGML | 面向机器学习的张量库，llama.cpp 的基础 | MIT |

### 26. 3D 生成与空间智能

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| TRELLIS | 微软的文本/图像生成 3D 资产模型 | MIT |
| TripoSR | 单张图像快速重建 3D 模型 | MIT |
| InstantMesh | 单图生成带纹理的 3D 网格 | Apache-2.0 |
| Nerfstudio | 神经辐射场 NeRF 的训练与可视化框架 | Apache-2.0 |
| COLMAP | 运动恢复结构与多视图立体三维重建 | BSD-3-Clause |
| Open3D | 3D 数据处理与可视化库 | MIT |
| PyTorch3D | 基于 PyTorch 的 3D 深度学习库 | BSD-3-Clause |

### 27. 音乐与音频生成

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| AudioCraft | Meta 的音乐与音效生成框架，含 MusicGen | MIT |
| ACE-Step | 开源音乐生成基础模型，支持文本生成完整歌曲 | Apache-2.0 |
| Tortoise TTS | 高质量多声音文本转语音模型 | Apache-2.0 |
| YuE | 开源歌曲生成模型，由歌词生成完整歌曲 | Apache-2.0 |
| Demucs | Meta 的音乐音源分离模型 | MIT |
| Basic Pitch | Spotify 的音频转 MIDI 旋律转录工具 | Apache-2.0 |
| Riffusion | 基于扩散模型的音乐生成工具 | MIT |

### 28. 数据集与数据合成

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| FineWeb | Hugging Face 的高质量网页预训练数据集 | ODC-By 1.0 |
| SlimPajama | 清洗去重的开源预训练语料集 | Apache-2.0 |
| RedPajama | 开源的 LLaMA 风格预训练数据集 | Apache-2.0 |
| Dolma | AI2 的开放预训练语料与工具 | ODC-By 1.0 |
| distilabel | 合成数据与 AI 反馈数据生成框架 | Apache-2.0 |
| DataDreamer | 合成数据生成与可复现工作流工具 | Apache-2.0 |
| Self-Instruct | 用模型自举生成指令微调数据的方法与代码 | Apache-2.0 |

### 29. 数学推理与科学 AI

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Lean 4 | 定理证明器与编程语言，用于形式化数学 | Apache-2.0 |
| AlphaFold 2 | DeepMind 的蛋白质结构预测模型 | Apache-2.0 |
| ESM | Meta 的蛋白质语言模型系列 | MIT |
| RoseTTAFold | 蛋白质结构预测深度学习方法 | BSD-3-Clause |
| DeepChem | 分子机器学习与药物发现工具库 | MIT |
| RDKit | 化学信息学与分子处理工具包 | BSD-3-Clause |
| MACE | 材料与分子势函数的机器学习框架 | MIT |

### 30. 自动驾驶与感知

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| MMDetection | OpenMMLab 目标检测工具箱 | Apache-2.0 |
| Detectron2 | Meta 的目标检测与分割平台 | Apache-2.0 |
| OpenPCDet | 点云 3D 目标检测工具箱 | Apache-2.0 |
| Apollo | 百度的开源自动驾驶平台 | Apache-2.0 |
| Autoware | 开源自动驾驶软件栈 | Apache-2.0 |
| CARLA | 开源自动驾驶仿真模拟器 | MIT |
| Waymo Open Dataset | Waymo 自动驾驶感知数据集 | Waymo Dataset License（非商业） |

### 31. 提示词与结构化生成

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| DSPy | 以程序化方式编写与优化提示词的框架 | MIT |
| Outlines | 约束大模型生成结构化文本与 JSON | Apache-2.0 |
| Instructor | 用 Pydantic 模型提取结构化输出 | MIT |
| Pydantic AI | 类型安全的智能体框架，强调结构化结果校验 | MIT |
| Mirascope | 以函数装饰器组织提示词与工具调用 | MIT |
| Marvin | 面向结构化提取、分类与生成的 AI 工具库 | Apache-2.0 |
| TypeChat | 微软的类型化自然语言接口与结构化响应库 | MIT |

### 32. 嵌入与重排序

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Sentence Transformers | 文本与多模态嵌入模型训练和推理框架 | Apache-2.0 |
| FlagEmbedding | BGE 系列嵌入与重排序模型的官方工具库 | MIT |
| FastEmbed | 轻量快速的本地文本嵌入推理库 | Apache-2.0 |
| Text Embeddings Inference | Hugging Face 的高性能嵌入模型推理服务 | Apache-2.0 |
| Infinity | 高吞吐的嵌入与重排序模型推理服务 | MIT |
| ColBERT | 基于后期交互的高效神经检索模型 | MIT |
| ColPali | 面向文档页面图像的多模态检索模型 | MIT |

### 33. AI 网关与模型路由

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| LiteLLM | 以统一接口调用多家大模型并做路由与计费 | MIT |
| Portkey AI Gateway | 多模型路由、回退与可观测性网关 | MIT |
| Helicone | 大模型请求日志、缓存与成本分析平台 | Apache-2.0 |
| Bifrost | 高性能多模型网关与负载均衡工具 | Apache-2.0 |
| TensorZero | 大模型网关、评估与反馈优化平台 | Apache-2.0 |
| Envoy AI Gateway | 基于 Envoy 的生成式 AI 流量网关 | Apache-2.0 |
| Apache APISIX | 可扩展的 API 网关，支持 AI 代理插件 | Apache-2.0 |

### 34. 机器翻译与本地化

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Argos Translate | 可离线运行的开源神经机器翻译库 | MIT |
| LibreTranslate | 自托管的机器翻译 API 服务 | AGPL-3.0 |
| OpenNMT | 神经机器翻译与序列建模工具包 | MIT |
| Marian | 高效的神经机器翻译训练与推理框架 | MIT |
| MADLAD-400 | 谷歌的多语言机器翻译模型系列 | Apache-2.0 |
| SeamlessM4T | Meta 的多语言语音与文本翻译模型 | CC-BY-NC 4.0 |
| NLLB-200 | Meta 的 200 种语言机器翻译模型 | CC-BY-NC 4.0 |

### 35. 图像修复与增强

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| IOPaint | AI 图像修复、擦除与扩图工具 | Apache-2.0 |
| rembg | 自动去除图片背景的工具与模型库 | MIT |
| backgroundremover | 命令行与服务化的图片去背景工具 | MIT |
| GFPGAN | 人脸照片修复与增强模型 | Apache-2.0 |
| CodeFormer | 面向人脸复原的码本先验模型 | S-Lab License 1.0 |
| Real-ESRGAN | 通用图像超分辨率与画质增强模型 | BSD-3-Clause |
| Upscayl | 跨平台 AI 图片放大桌面应用 | AGPL-3.0 |

### 36. 知识图谱与 GraphRAG

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Microsoft GraphRAG | 基于知识图谱的检索增强生成系统 | MIT |
| LightRAG | 轻量快速的图结构检索增强生成框架 | MIT |
| nano-graphrag | 简洁易读的 GraphRAG 参考实现 | MIT |
| Neo4j | 主流图数据库，适合构建知识图谱 | GPL-3.0 |
| Kuzu | 嵌入式图数据库，支持 Cypher 查询 | MIT |
| Memgraph | 内存图数据库，面向实时图分析 | BSL 1.1 |
| Apache AGE | 为 PostgreSQL 增加图查询能力的扩展 | Apache-2.0 |

### 37. 智能体技能与插件生态

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| linkedin-skills | Claude/Codex 的 LinkedIn 内容技能包，含写作、评论与发布节奏 | MIT |
| Gemini DemoLab | 复现 Gemini 模型演示的技能、提示词与脚本 | Apache-2.0 |
| Anthropic Skills | Anthropic 官方技能示例与规范 | Apache-2.0（部分技能另有条款） |
| Superpowers | 面向编码智能体的技能与工作流集合 | MIT |
| OpenClaw | 个人 AI 助手与多渠道智能体网关 | MIT |
| MCP Servers | Model Context Protocol 官方参考服务器集合 | MIT |
| A2A | Agent2Agent 智能体互操作协议与 SDK | Apache-2.0 |

### 38. 运筹优化与决策智能

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| OR-Tools | Google 运筹优化套件，含 CP-SAT、路径与线性规划 | Apache-2.0 |
| PuLP | Python 线性规划建模库 | MIT |
| CVXPY | 凸优化建模语言与求解接口 | Apache-2.0 |
| SciPy | 科学计算库，含优化、统计与信号处理 | BSD-3-Clause |
| Pyomo | Python 代数建模与优化框架 | BSD-3-Clause |
| HiGHS | 高性能线性规划与混合整数规划求解器 | MIT |
| Z3 | SMT 约束求解器 | MIT |

### 39. AI 演示与数据可视化

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Gradio | 快速为机器学习模型构建 Web 演示界面 | Apache-2.0 |
| Streamlit | 用 Python 构建数据与 AI 应用 | Apache-2.0 |
| Plotly.py | 交互式图表与仪表盘库 | MIT |
| Apache ECharts | 浏览器端交互式可视化图表库 | Apache-2.0 |
| D3.js | 数据驱动文档与定制可视化库 | ISC |
| Vega | 声明式可视化语法与渲染工具 | BSD-3-Clause |
| Manim | 数学动画与讲解视频生成引擎 | MIT |

### 40. 代码理解与仓库智能

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| tree-sitter | 增量式代码解析器生成工具 | MIT |
| ast-grep | 基于语法树的代码搜索与重写工具 | MIT |
| Semgrep | 静态分析与代码安全扫描工具 | LGPL-2.1 |
| Zoekt | 快速的代码搜索索引与检索服务 | Apache-2.0 |
| Universal Ctags | 生成代码符号索引的标签工具 | GPL-2.0 |
| Gitingest | 将 Git 仓库转换为适合 LLM 的文本摘要 | MIT |
| Repomix | 打包代码仓库为 AI 可读文件的工具 | MIT |

### 41. 文档生成与办公自动化

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Pandoc | 通用文档格式转换工具 | GPL-2.0-or-later |
| Typst | 现代排版系统与标记语言 | Apache-2.0 |
| python-docx | 创建与修改 Word 文档的 Python 库 | MIT |
| openpyxl | 读写 Excel 文件的 Python 库 | MIT |
| ReportLab | Python PDF 生成库 | BSD-3-Clause |
| Marp | 用 Markdown 制作演示文稿 | MIT |
| reveal.js | HTML 演示文稿框架 | MIT |

### 42. 游戏 AI 与交互内容

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Godot | 开源 2D/3D 游戏引擎 | MIT |
| Unity ML-Agents | 在 Unity 中训练强化学习智能体 | Apache-2.0 |
| PettingZoo | 多智能体强化学习环境 API | MIT |
| OpenSpiel | 博弈与强化学习研究框架 | Apache-2.0 |
| pygame | Python 游戏开发库 | LGPL-2.1 |
| Ren'Py | 视觉小说与叙事游戏引擎 | MIT |
| Ink | 交互叙事脚本语言与运行时 | MIT |

### 43. 移动与桌面智能体

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Lusor | 云端真机 iPhone/Android 机群，面向移动智能体的技能与 MCP 服务 | MIT（部分组件 AGPL-3.0/BSD-3-Clause，见上游） |
| Appium | 跨平台移动应用自动化测试框架 | Apache-2.0 |
| Maestro | 声明式移动与 Web UI 自动化测试工具 | Apache-2.0 |
| Midscene | 基于视觉模型的 UI 自动化与智能体操作框架 | MIT |
| OSWorld | 桌面操作系统多模态智能体基准与环境 | Apache-2.0 |
| AndroidWorld | Android 智能体任务基准与环境 | Apache-2.0 |
| scrcpy | Android 设备屏幕镜像与键鼠控制工具 | Apache-2.0 | 

### 44. 编程智能体界面与终端

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Pi Web | pi 编程智能体的本地 Web 界面，支持会话续聊与分支 | MIT |
| OpenCode | 终端 AI 编程智能体 | MIT |
| Codex CLI | OpenAI 的终端编程智能体 | Apache-2.0 |
| Gemini CLI | Google 的终端 AI 编程助手 | Apache-2.0 |
| Goose | 本地可扩展的 AI 编程智能体 | Apache-2.0 |
| SWE-agent | 面向软件工程任务的智能体框架 | MIT |
| mini-SWE-agent | 极简的软件工程智能体实现 | MIT | 

### 45. 游戏素材与互动创作

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| agent-sprite-forge | 智能体技能：由参考图生成 2D 游戏角色、动作、地图与可玩游戏 | MIT |
| LDtk | 2D 关卡编辑器，导出 JSON | MIT |
| Tiled | 通用 2D 地图编辑器 | GPL-2.0/BSD-2-Clause（双许可，见上游） |
| Phaser | HTML5 2D 游戏开发框架 | MIT |
| PixiJS | Web 2D 渲染引擎 | MIT |
| three.js | Web 3D 渲染库 | MIT |
| Krita | 数字绘画与逐帧动画软件 | GPL-3.0 | 

### 46. 仿真与物理引擎

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| NVIDIA Warp | GPU 加速的仿真与图形计算框架，支持自动微分 | Apache-2.0 |
| Genesis | 通用物理仿真平台，面向机器人与具身智能 | Apache-2.0 |
| PyBullet | Bullet 物理引擎的 Python 接口 | zlib |
| ManiSkill | 机器人操作技能仿真与基准 | Apache-2.0 |
| Brax | JAX 上的可微物理仿真引擎 | Apache-2.0 |
| Drake | 机器人动力学与控制工具箱 | BSD-3-Clause |
| SAPIEN | 机器人仿真平台，支持物理、渲染与传感器模拟 | Apache-2.0 | 

### 47. 工作流调度与数据管道

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Dagster | 数据资产编排与管道平台 | Apache-2.0 |
| ElasticJob | 分布式弹性任务调度框架 | Apache-2.0 |
| Temporal | 持久化工作流编排平台 | MIT |
| Flyte | 机器学习与数据管道编排平台 | Apache-2.0 |
| Kestra | 声明式数据与 AI 工作流编排平台 | Apache-2.0 |
| Luigi | Spotify 开源的批处理管道框架 | Apache-2.0 |
| dbt Core | 数据仓库中的 SQL 转换与建模工具 | Apache-2.0 | 

### 48. 实时音视频与流媒体

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| LiveKit | 实时音视频基础设施与智能体框架 | Apache-2.0 |
| mediasoup | WebRTC SFU 媒体服务器库 | ISC |
| Janus | 通用 WebRTC 服务器 | GPL-3.0 |
| coturn | TURN/STUN 服务器 | BSD-3-Clause |
| SRS | 实时流媒体服务器，支持 RTMP/WebRTC 等协议 | MIT |
| OBS Studio | 直播与录屏软件 | GPL-2.0 |
| GStreamer | 多媒体管线框架 | LGPL-2.1 | 

### 49. 智能体记忆与上下文管理

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Mem0 | 为智能体提供长期记忆层，支持记忆的增删与检索 | Apache-2.0 |
| Letta | 有状态智能体平台，支持长期记忆与上下文管理 | Apache-2.0 |
| Zep | 面向智能体的长期记忆与知识图谱服务 | Apache-2.0 |
| Graphiti | 构建时序知识图谱，为智能体提供动态记忆 | Apache-2.0 |
| Cognee | 将数据转为知识图谱与向量记忆的框架 | Apache-2.0 |
| LangMem | LangChain 生态的智能体长期记忆工具库 | MIT |
| Memobase | 用户画像与长期记忆后端服务 | Apache-2.0 |

### 50. 模型量化与压缩

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| AutoGPTQ | GPTQ 量化模型的加载与推理工具 | MIT |
| AutoAWQ | AWQ 激活感知权重量化工具 | MIT |
| bitsandbytes | 8 位与 4 位量化及优化器库 | MIT |
| HQQ | 无校准数据的半二次量化方法库 | Apache-2.0 |
| torchao | PyTorch 官方的量化与稀疏化优化库 | BSD-3-Clause |
| Optimum | Hugging Face 的模型加速与量化工具集 | Apache-2.0 |
| SmoothQuant | 平滑激活分布以实现 W8A8 量化的方法与代码 | MIT |

### 51. 大模型训练基础设施

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| DeepSpeed | 微软的分布式训练优化库，含 ZeRO 与流水线并行 | Apache-2.0 |
| Megatron-LM | NVIDIA 的大规模 Transformer 训练框架 | BSD-3-Clause（见上游） |
| Colossal-AI | 大模型并行训练系统，支持多种并行策略 | Apache-2.0 |
| FairScale | PyTorch 的分布式训练与模型并行扩展库 | MIT |
| Accelerate | Hugging Face 的分布式训练简化库 | Apache-2.0 |
| torchtune | PyTorch 官方的大模型微调库 | BSD-3-Clause |
| SWIFT | 魔搭社区的大模型训练与微调框架 | Apache-2.0 |

### 52. 语音克隆与实时对话

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| GPT-SoVITS | 少样本语音克隆与文本转语音工具 | MIT |
| CosyVoice | 阿里的多语言语音合成与克隆模型 | Apache-2.0 |
| Fish Speech | 零样本语音克隆与合成模型 | CC BY-NC-SA 4.0 |
| ChatTTS | 面向对话场景的生成式语音合成模型 | CC BY-NC 4.0 |
| OpenVoice | 跨语言即时语音克隆工具 | MIT |
| RealtimeTTS | 低延迟流式文本转语音库 | MIT |
| Pipecat | 构建实时语音与多模态智能体的框架 | BSD-2-Clause |

### 53. AI 搜索与深度研究

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Perplexica | 开源 AI 搜索引擎，聚合网络检索与大模型回答 | MIT |
| SearXNG | 可自托管的元搜索引擎，注重隐私 | AGPL-3.0 |
| GPT Researcher | 自主网络调研并生成研究报告的智能体 | Apache-2.0 |
| STORM | 斯坦福的长文研究与大纲生成系统 | MIT |
| MindSearch | 多智能体协作的深度网络搜索框架 | Apache-2.0 |
| Open Deep Research | LangChain 的开源深度研究智能体 | MIT |
| Jina Reader | 将网页转换为大模型可读文本的阅读器 | Apache-2.0 |

### 54. 模型评测与基准

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| OpenCompass | 上海人工智能实验室的大模型评测平台 | Apache-2.0 |
| VLMEvalKit | 多模态大模型评测工具包 | Apache-2.0 |
| EvalScope | 魔搭社区的模型评测与性能测试框架 | Apache-2.0 |
| lighteval | Hugging Face 的大模型评测框架 | MIT |
| Inspect AI | 英国 AI 安全研究所的模型评测框架 | MIT |
| SWE-bench | 以真实 GitHub 问题评测代码修复能力的基准 | MIT |
| LiveCodeBench | 持续更新的代码生成评测基准 | MIT |



### 55. 数据库与数据基础设施

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| PostgreSQL | 功能强大的开源关系型数据库 | PostgreSQL License |
| MySQL | 广泛使用的开源关系型数据库 | GPL-2.0 |
| Redis | 内存键值数据库，常作缓存与消息队列 | RSALv2 / SSPL（源码可用） |
| MongoDB | 文档型 NoSQL 数据库 | SSPL（源码可用） |
| Apache Kafka | 分布式事件流与消息平台 | Apache-2.0 |
| Apache Spark | 大规模数据处理与分析引擎 | Apache-2.0 |
| ClickHouse | 面向分析场景的列式数据库 | Apache-2.0 |

### 56. Web 开发与 API 框架

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| FastAPI | 高性能 Python API 框架，自带交互式文档 | MIT |
| Django | Python 全栈 Web 框架，含 ORM 与后台 | BSD-3-Clause |
| Flask | 轻量 Python Web 微框架 | BSD-3-Clause |
| React | 构建用户界面的 JavaScript 库 | MIT |
| Vue.js | 渐进式前端 JavaScript 框架 | MIT |
| Next.js | 基于 React 的全栈 Web 框架 | MIT |
| Express | Node.js 的极简 Web 框架 | MIT |

### 57. DevOps 与云原生

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Kubernetes | 容器编排平台，自动化部署与扩缩容 | Apache-2.0 |
| Docker | 容器化打包与运行应用的平台 | Apache-2.0 |
| Prometheus | 云原生监控与告警系统 | Apache-2.0 |
| Grafana | 数据可视化与监控仪表盘平台 | AGPL-3.0 |
| Helm | Kubernetes 的包管理器 | Apache-2.0 |
| Ansible | 无代理的自动化配置与部署工具 | GPL-3.0 |
| Terraform | 基础设施即代码工具 | BUSL-1.1（源码可用） |

### 58. 网络安全与渗透测试

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Metasploit | 渗透测试框架 | BSD-3-Clause |
| Nmap | 网络发现与端口扫描工具 | NPSL |
| Wireshark | 网络协议分析与抓包工具 | GPL-2.0 |
| OWASP ZAP | Web 应用安全扫描代理 | Apache-2.0 |
| sqlmap | SQL 注入自动检测与利用工具 | GPL-2.0 |
| Hashcat | 高速密码哈希恢复工具 | MIT |
| John the Ripper | 密码强度审计与破解工具 | GPL-2.0 |

### 59. 终端与开发效率

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| ripgrep | 极速的递归文本搜索工具 | MIT / Unlicense |
| fd | 简单快速的文件查找工具 | MIT / Apache-2.0 |
| fzf | 命令行模糊查找工具 | MIT |
| tmux | 终端复用器，支持分屏与会话保持 | ISC |
| Neovim | 高度可扩展的终端文本编辑器 | Apache-2.0（部分 Vim 许可证） |
| Git | 分布式版本控制系统 | GPL-2.0 |
| jq | 命令行 JSON 处理工具 | MIT |

### 60. 静态站点与文档站

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Hugo | 极速的静态站点生成器 | Apache-2.0 |
| Jekyll | 简单的静态站点与博客生成器 | MIT |
| Astro | 面向内容站点的现代 Web 框架 | MIT |
| Docusaurus | Meta 的文档站生成器 | MIT |
| MkDocs | 以 Markdown 构建项目文档的工具 | BSD-2-Clause |
| VitePress | Vue 生态的静态站点生成器 | MIT |
| Hexo | 快速简洁的博客框架 | MIT |

### 61. 移动应用开发

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Flutter | Google 的跨平台 UI 框架，一套代码多端运行 | BSD-3-Clause |
| React Native | 用 React 构建原生移动应用的框架 | MIT |
| Kotlin | 现代编程语言，Android 官方开发语言 | Apache-2.0 |
| Swift | Apple 平台的现代编程语言 | Apache-2.0 |
| Ionic | 基于 Web 技术的跨平台移动应用框架 | MIT |
| Capacitor | 将 Web 应用打包为原生移动应用的运行时 | MIT |
| Tauri | 用 Web 前端构建轻量桌面与移动应用的框架 | MIT / Apache-2.0 |

### 62. 桌面应用开发

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Electron | 用 Web 技术构建跨平台桌面应用的框架 | MIT |
| Qt | 跨平台 C++ GUI 与应用开发框架 | LGPL-3.0 / GPL-3.0（开源版） |
| wxWidgets | 跨平台 C++ GUI 工具包 | wxWindows Library Licence |
| GTK | 跨平台 GUI 工具包，GNOME 的基础库 | LGPL-2.1+ |
| Avalonia | .NET 跨平台 UI 框架 | MIT |
| Neutralinojs | 轻量级跨平台桌面应用框架 | MIT |
| NW.js | 以 Web 技术构建桌面应用的运行时 | MIT |

### 63. 游戏引擎与框架

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Bevy | Rust 的数据驱动游戏引擎 | MIT / Apache-2.0 |
| raylib | 简单易用的 C 语言游戏编程库 | zlib |
| LÖVE | 以 Lua 编写 2D 游戏的框架 | zlib |
| MonoGame | 跨平台 .NET 游戏框架 | MS-PL |
| Panda3D | Python 与 C++ 的 3D 游戏引擎 | BSD-3-Clause |
| OpenRA | 开源即时战略游戏引擎 | GPL-3.0 |
| Defold | 轻量跨平台游戏引擎 | Defold License（源码可用） |

### 64. 数据可视化与 BI

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Chart.js | 简单灵活的 JavaScript 图表库 | MIT |
| Bokeh | Python 交互式可视化库 | BSD-3-Clause |
| Altair | Python 声明式统计可视化库 | BSD-3-Clause |
| Apache Superset | 现代数据探索与可视化平台 | Apache-2.0 |
| Metabase | 开源商业智能与数据分析平台 | AGPL-3.0 |
| Redash | 以 SQL 查询构建仪表盘的工具 | BSD-2-Clause |
| Vega-Lite | 声明式交互可视化语法库 | BSD-3-Clause |

### 65. 任务调度与工作流

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Quartz | Java 企业级任务调度框架 | Apache-2.0 |
| Celery | Python 分布式任务队列 | BSD-3-Clause |
| Hangfire | .NET 后台任务调度库 | LGPL-3.0 |
| XXL-JOB | 分布式任务调度平台 | GPL-3.0 |
| Apache DolphinScheduler | 分布式可视化工作流调度平台 | Apache-2.0 |
| Azkaban | 批处理工作流调度器 | Apache-2.0 |
| ElasticJob | 分布式弹性任务调度框架 | Apache-2.0 |

### 66. API 网关与微服务

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Kong | 云原生 API 网关 | Apache-2.0 |
| Nginx | 高性能反向代理与 Web 服务器 | BSD-2-Clause |
| Traefik | 云原生反向代理与负载均衡器 | MIT |
| Envoy | 云原生高性能边缘与服务代理 | Apache-2.0 |
| Istio | Kubernetes 服务网格平台 | Apache-2.0 |
| Linkerd | 轻量级 Kubernetes 服务网格 | Apache-2.0 |
| gRPC | 高性能远程过程调用框架 | Apache-2.0 |

### 67. 搜索引擎与全文检索

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Stork | 极速的静态站点搜索库 | Apache-2.0 |
| Sonic | 轻量快速的搜索后端 | MPL-2.0 |
| Quickwit | 云原生日志与全文搜索引擎 | AGPL-3.0 |
| Apache Solr | 企业级全文搜索平台 | Apache-2.0 |
| Manticore Search | 高性能全文搜索引擎 | GPL-3.0 |
| Tantivy | Rust 的全文搜索引擎库 | MIT |
| Whoosh | 纯 Python 全文搜索库 | BSD-2-Clause |

### 68. 对象存储与文件同步

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| MinIO | 兼容 S3 的高性能对象存储 | AGPL-3.0 |
| Ceph | 分布式存储系统，含对象、块与文件存储 | LGPL-2.1 |
| SeaweedFS | 简单快速的分布式文件与对象存储 | Apache-2.0 |
| JuiceFS | 云原生分布式文件系统 | Apache-2.0 |
| Garage | 轻量级分布式对象存储 | AGPL-3.0 |
| rclone | 在云存储间同步与传输文件的工具 | MIT |
| Syncthing | 去中心化的连续文件同步工具 | MPL-2.0 |

### 69. 身份认证与授权

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Keycloak | 开源身份与访问管理平台 | Apache-2.0 |
| Zitadel | 云原生身份管理平台 | Apache-2.0 |
| Ory Kratos | 无头身份与用户管理服务 | Apache-2.0 |
| Authelia | 单点登录与双因素认证门户 | Apache-2.0 |
| Casbin | 多模型访问控制授权库 | Apache-2.0 |
| OpenFGA | 细粒度授权系统 | Apache-2.0 |
| SuperTokens | 可自托管的用户认证服务 | Apache-2.0 |

### 70. 测试工具与质量保障

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| TestCafe | 无需 WebDriver 的端到端测试框架 | MIT |
| Cypress | 前端端到端测试框架 | MIT |
| Jest | JavaScript 测试框架 | MIT |
| pytest | Python 测试框架 | MIT |
| Vitest | Vite 生态的单元测试框架 | MIT |
| k6 | 开发者友好的负载测试工具 | AGPL-3.0 |
| Locust | Python 编写的分布式负载测试工具 | MIT |

### 71. 代码质量与静态分析

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| ESLint | JavaScript 与 TypeScript 代码检查工具 | MIT |
| Prettier | 多语言代码格式化工具 | MIT |
| Ruff | 极速的 Python 代码检查与格式化工具 | MIT |
| SonarQube | 代码质量与安全持续检查平台 | LGPL-3.0 |
| Bandit | Python 代码安全问题检查工具 | Apache-2.0 |
| Pylint | Python 静态代码分析工具 | GPL-2.0 |
| RuboCop | Ruby 代码风格检查与格式化工具 | MIT |

### 72. 构建工具与包管理

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Vite | 现代前端构建工具与开发服务器 | MIT |
| Webpack | JavaScript 模块打包工具 | MIT |
| Rollup | JavaScript 模块打包器 | MIT |
| esbuild | 极速的 JavaScript 与 TypeScript 打包工具 | MIT |
| Bazel | 可扩展的构建与测试工具 | Apache-2.0 |
| CMake | 跨平台构建系统生成器 | BSD-3-Clause |
| pnpm | 快速节省磁盘空间的包管理器 | MIT |

### 73. 容器与虚拟化

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Podman | 无守护进程的容器引擎 | Apache-2.0 |
| containerd | 行业标准的容器运行时 | Apache-2.0 |
| runc | OCI 容器运行时 | Apache-2.0 |
| CRI-O | 面向 Kubernetes 的轻量容器运行时 | Apache-2.0 |
| QEMU | 通用机器模拟器与虚拟化工具 | GPL-2.0 |
| VirtualBox | 跨平台虚拟机软件 | GPL-3.0 |
| Proxmox VE | 开源虚拟化管理平台 | AGPL-3.0 |

### 74. 日志与可观测性

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Grafana Loki | 高效的日志聚合系统 | AGPL-3.0 |
| Fluent Bit | 轻量日志与指标采集处理器 | Apache-2.0 |
| Vector | 高性能可观测性数据管道 | MPL-2.0 |
| OpenTelemetry | 遥测数据采集的厂商中立标准与工具集 | Apache-2.0 |
| Jaeger | 分布式链路追踪系统 | Apache-2.0 |
| Zipkin | 分布式链路追踪系统 | Apache-2.0 |
| Graylog | 日志管理与分析平台 | SSPL（源码可用） |

### 75. 配置管理与基础设施

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| etcd | 分布式键值存储，Kubernetes 的数据后端 | Apache-2.0 |
| OpenTofu | Terraform 的开源分支，基础设施即代码工具 | MPL-2.0 |
| Pulumi | 以通用编程语言定义云基础设施 | Apache-2.0 |
| Crossplane | 以 Kubernetes 方式管理云资源的框架 | Apache-2.0 |
| Argo CD | Kubernetes 的声明式 GitOps 持续交付工具 | Apache-2.0 |
| Consul | 服务发现与服务网格工具 | BUSL-1.1（源码可用） |
| Vault | 密钥与敏感数据管理工具 | BUSL-1.1（源码可用） |

### 76. 持续集成与交付

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Jenkins | 老牌自动化服务器，支持 CI/CD 流水线 | MIT |
| Drone | 容器原生持续集成平台 | Apache-2.0 |
| Woodpecker CI | 简单的容器原生持续集成引擎 | Apache-2.0 |
| Concourse | 基于资源的持续集成系统 | Apache-2.0 |
| Spinnaker | 多云持续交付平台 | Apache-2.0 |
| Tekton | Kubernetes 原生 CI/CD 框架 | Apache-2.0 |
| Dagger | 可编程的 CI/CD 引擎 | Apache-2.0 |

### 77. 邮件与通信工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Postfix | 高性能邮件传输代理 | EPL-2.0 / IPL-1.0 |
| Dovecot | 安全的 IMAP 与 POP3 邮件服务器 | LGPL-2.1 / MIT |
| mailcow | 容器化的邮件服务器套件 | GPL-3.0 |
| Rocket.Chat | 可自托管的团队聊天平台 | MIT |
| Mattermost | 开源团队协作与消息平台 | MIT |
| Matrix Synapse | Matrix 协议的参考服务器实现 | AGPL-3.0 |
| Zulip | 以话题组织讨论的团队聊天工具 | Apache-2.0 |

### 78. 地理信息与地图

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| QGIS | 桌面地理信息系统 | GPL-2.0 |
| PostGIS | PostgreSQL 的空间数据库扩展 | GPL-2.0 |
| Leaflet | 轻量交互式地图 JavaScript 库 | BSD-2-Clause |
| OpenLayers | 高性能 Web 地图库 | BSD-2-Clause |
| MapLibre GL JS | 开源 Web 地图渲染库 | BSD-3-Clause |
| GeoServer | 发布地理空间数据的服务器 | GPL-2.0 |
| TileServer GL | 矢量与栅格地图瓦片服务器 | BSD-3-Clause |

### 79. 备份与灾难恢复

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Restic | 快速安全的增量备份工具 | BSD-2-Clause |
| BorgBackup | 去重压缩的备份工具 | BSD-3-Clause |
| Duplicati | 加密增量备份到云存储的工具 | LGPL-2.1 |
| Kopia | 快速安全的备份与恢复工具 | Apache-2.0 |
| Velero | Kubernetes 集群备份与迁移工具 | Apache-2.0 |
| Bacula | 企业级网络备份系统 | AGPL-3.0 |
| Duplicity | 加密增量备份工具 | GPL-2.0 |

### 80. 网络工具与代理

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| WireGuard | 现代高效的 VPN 协议与工具 | GPL-2.0 |
| OpenVPN | 开源 VPN 解决方案 | GPL-2.0 |
| Tailscale | 基于 WireGuard 的零配置组网工具 | BSD-3-Clause |
| frp | 快速反向代理与内网穿透工具 | Apache-2.0 |
| Caddy | 自动 HTTPS 的 Web 服务器 | Apache-2.0 |
| HAProxy | 高可用负载均衡与代理服务器 | GPL-2.0 |
| Squid | Web 代理缓存服务器 | GPL-2.0 |

### 81. 媒体服务器与流媒体

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Jellyfin | 自托管媒体服务器 | GPL-2.0 |
| Kodi | 跨平台媒体中心软件 | GPL-2.0 |
| Navidrome | 自托管音乐服务器 | GPL-3.0 |
| Owncast | 自托管直播服务器 | MIT |
| PeerTube | 去中心化视频平台 | AGPL-3.0 |
| Immich | 自托管照片与视频管理平台 | AGPL-3.0 |
| PhotoPrism | AI 驱动的照片管理应用 | AGPL-3.0 |

### 82. 智能家居与物联网

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Home Assistant | 开源智能家居自动化平台 | Apache-2.0 |
| openHAB | 厂商中立的智能家居平台 | EPL-2.0 |
| ESPHome | 以配置生成 ESP 设备固件的工具 | GPL-3.0 |
| Eclipse Mosquitto | 轻量 MQTT 消息代理 | EPL-2.0 / EDL-1.0 |
| Zigbee2MQTT | 将 Zigbee 设备桥接到 MQTT 的工具 | GPL-3.0 |
| Node-RED | 可视化流程编程工具 | Apache-2.0 |
| ThingsBoard | 开源物联网平台 | Apache-2.0 |

### 83. 财务与记账

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| GnuCash | 个人与小企业财务软件 | GPL-2.0 |
| Firefly III | 自托管个人财务管理工具 | AGPL-3.0 |
| Actual Budget | 本地优先的预算管理工具 | MIT |
| Beancount | 纯文本复式记账工具 | GPL-2.0 |
| Ledger | 命令行复式记账工具 | BSD-3-Clause |
| ERPNext | 开源企业资源计划系统 | GPL-3.0 |
| Akaunting | 在线会计软件 | GPL-3.0 |

### 84. 内容管理与建站

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| WordPress | 全球广泛使用的内容管理系统 | GPL-2.0 |
| Ghost | 面向出版与博客的内容平台 | MIT |
| Strapi | 无头内容管理系统 | MIT |
| Payload | TypeScript 无头 CMS 与应用框架 | MIT |
| Keystone | 面向开发者的无头 CMS | MIT |
| Wagtail | 基于 Django 的内容管理系统 | BSD-3-Clause |
| Directus | 开源数据平台与无头 CMS | MSCL（源码可用） |

### 85. 协作办公与云盘

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| LibreOffice | 开源办公套件 | MPL-2.0 |
| ONLYOFFICE | 在线文档协作套件 | AGPL-3.0 |
| Nextcloud | 自托管文件同步与协作平台 | AGPL-3.0 |
| Seafile | 企业级文件同步与共享平台 | GPL-3.0 |
| Collabora Online | 基于 LibreOffice 的在线办公套件 | MPL-2.0 |
| Etherpad | 实时协作编辑器 | Apache-2.0 |
| HedgeDoc | 实时协作 Markdown 编辑器 | AGPL-3.0 |

### 86. 笔记与知识库

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Joplin | 开源笔记与待办应用 | AGPL-3.0 |
| Logseq | 本地优先的知识管理工具 | AGPL-3.0 |
| Trilium Notes | 层级笔记应用 | AGPL-3.0 |
| Outline | 团队知识库 | BSD-3-Clause |
| BookStack | 简单的自托管 Wiki 平台 | MIT |
| Wiki.js | 现代 Wiki 软件 | AGPL-3.0 |
| DokuWiki | 无需数据库的 Wiki 引擎 | GPL-2.0 |

### 87. 项目管理与工单

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Redmine | 项目管理与问题跟踪工具 | GPL-2.0 |
| OpenProject | 开源项目管理软件 | GPL-3.0 |
| Plane | 开源项目管理工具 | AGPL-3.0 |
| Taiga | 敏捷项目管理平台 | MPL-2.0 / AGPL-3.0 |
| Focalboard | 开源看板项目管理工具 | MIT / AGPL-3.0 |
| Vikunja | 自托管待办与项目管理工具 | AGPL-3.0 |
| Leantime | 面向非项目经理的项目管理工具 | AGPL-3.0 |

### 88. 密码管理与加密工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Bitwarden | 开源密码管理器 | GPL-3.0 / AGPL-3.0 |
| KeePassXC | 跨平台密码管理器 | GPL-2.0 |
| Vaultwarden | 轻量级 Bitwarden 兼容服务器 | AGPL-3.0 |
| Passbolt | 团队密码管理器 | AGPL-3.0 |
| age | 简单现代的文件加密工具 | BSD-3-Clause |
| GnuPG | OpenPGP 加密与签名工具 | GPL-3.0 |
| OpenSSL | TLS 与加密工具库 | Apache-2.0 |

### 89. 文件传输与下载

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| aria2 | 轻量多协议下载工具 | GPL-2.0 |
| qBittorrent | 开源 BitTorrent 客户端 | GPL-2.0 |
| Transmission | 轻量 BitTorrent 客户端 | GPL-2.0 |
| FileZilla | FTP 与 SFTP 客户端 | GPL-2.0 |
| WinSCP | Windows 的 SFTP 与 FTP 客户端 | GPL-3.0 |
| LocalSend | 跨平台局域网文件分享工具 | Apache-2.0 |
| croc | 安全简单的文件传输工具 | MIT |

### 90. 远程桌面与访问

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| RustDesk | 开源远程桌面软件 | AGPL-3.0 |
| Apache Guacamole | 无客户端远程桌面网关 | Apache-2.0 |
| MeshCentral | 自托管远程设备管理平台 | Apache-2.0 |
| Sunshine | 自托管游戏串流服务器 | GPL-3.0 |
| Moonlight | 开源游戏串流客户端 | GPL-3.0 |
| TigerVNC | 高性能 VNC 远程桌面实现 | GPL-2.0 |
| Remmina | Linux 远程桌面客户端 | GPL-2.0 |

### 91. 图像编辑与设计

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| GIMP | 开源图像编辑软件 | GPL-3.0 |
| Inkscape | 矢量图形编辑器 | GPL-2.0 |
| Blender | 3D 建模、动画与渲染套件 | GPL-3.0 |
| darktable | 摄影后期与 RAW 处理软件 | GPL-3.0 |
| RawTherapee | RAW 照片处理软件 | GPL-3.0 |
| Penpot | 开源设计与原型工具 | MPL-2.0 |
| Scribus | 开源桌面出版软件 | GPL-2.0 |

### 92. 音频编辑与制作

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Audacity | 多轨音频编辑软件 | GPL-2.0 |
| Ardour | 专业数字音频工作站 | GPL-2.0 |
| LMMS | 数字音频工作站与音乐制作工具 | GPL-2.0 |
| MuseScore | 乐谱制作软件 | GPL-3.0 |
| Mixxx | DJ 混音软件 | GPL-2.0 |
| Tenacity | Audacity 的社区分支音频编辑器 | GPL-2.0 |
| SoX | 命令行音频处理工具 | GPL-2.0 / LGPL-2.1 |

### 93. 视频编辑与制作

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Kdenlive | 开源视频编辑软件 | GPL-3.0 |
| Shotcut | 跨平台视频编辑软件 | GPL-3.0 |
| OpenShot | 易用的视频编辑软件 | GPL-3.0 |
| Pitivi | Linux 视频编辑软件 | LGPL-2.1 |
| HandBrake | 视频转码工具 | GPL-2.0 |
| Avidemux | 简单的视频编辑与转码工具 | GPL-2.0 |
| LosslessCut | 无损视频剪切工具 | GPL-2.0 |

### 94. 3D 建模与 CAD

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| FreeCAD | 参数化 3D CAD 建模软件 | LGPL-2.1 |
| OpenSCAD | 以代码建模的 3D CAD 工具 | GPL-2.0 |
| SolveSpace | 参数化 2D 与 3D CAD 软件 | GPL-3.0 |
| LibreCAD | 2D CAD 制图软件 | GPL-2.0 |
| QCAD | 跨平台 2D CAD 软件 | GPL-3.0 |
| Sweet Home 3D | 室内设计软件 | GPL-2.0 |
| MeshLab | 3D 网格处理软件 | GPL-3.0 |

### 95. 电子书与阅读

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Calibre | 电子书管理与转换工具 | GPL-3.0 |
| KOReader | 电子墨水设备阅读软件 | AGPL-3.0 |
| Kavita | 自托管电子书与漫画服务器 | GPL-3.0 |
| Komga | 漫画与电子书媒体服务器 | MIT |
| Audiobookshelf | 自托管有声书与播客服务器 | GPL-3.0 |
| Foliate | Linux 电子书阅读器 | GPL-3.0 |
| Readest | 现代电子书阅读器 | AGPL-3.0 |

### 96. RSS 与资讯聚合

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| FreshRSS | 自托管 RSS 阅读器 | AGPL-3.0 |
| Miniflux | 极简 RSS 阅读器 | Apache-2.0 |
| Tiny Tiny RSS | 自托管 RSS 聚合阅读器 | GPL-3.0 |
| NewsBlur | 个人新闻阅读器 | MIT |
| Huginn | 自托管网络自动化代理系统 | MIT |
| Wallabag | 稍后阅读与网页收藏工具 | MIT |
| Karakeep | 自托管书签与稍后阅读工具 | AGPL-3.0 |

### 97. 编程语言与运行时

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Python | 广泛使用的通用编程语言 | PSF License |
| Go | Google 开发的静态类型编程语言 | BSD-3-Clause |
| Rust | 注重安全与性能的系统编程语言 | MIT / Apache-2.0 |
| Node.js | JavaScript 运行时环境 | MIT |
| Deno | 安全的 JavaScript 与 TypeScript 运行时 | MIT |
| Bun | 极速的 JavaScript 运行时与工具链 | MIT |
| Ruby | 动态面向对象编程语言 | BSD-2-Clause |

### 98. 数据库客户端与管理

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| DBeaver | 通用数据库管理工具 | GPL-2.0 |
| pgAdmin | PostgreSQL 管理工具 | PostgreSQL License |
| Adminer | 单文件数据库管理工具 | Apache-2.0 / GPL-2.0 |
| Beekeeper Studio | 跨平台 SQL 编辑器与数据库管理工具 | MIT |
| HeidiSQL | Windows 数据库管理工具 | GPL-2.0 |
| DB Browser for SQLite | SQLite 数据库可视化管理工具 | GPL-3.0 |
| DbGate | 跨平台数据库管理工具 | GPL-3.0 |

### 99. API 开发与调试

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Insomnia | API 设计与调试客户端 | MIT |
| Hoppscotch | 开源 API 开发与测试工具 | MIT |
| Bruno | 以文件存储集合的 API 客户端 | MIT |
| HTTPie | 命令行 HTTP 客户端 | BSD-3-Clause |
| curl | 命令行数据传输工具 | curl License |
| Swagger UI | OpenAPI 文档交互式界面 | Apache-2.0 |
| Redoc | OpenAPI 文档生成工具 | MIT |

### 100. 版本控制与代码托管

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| GitLab | 一体化 DevOps 与代码托管平台 | MIT（社区版） |
| Gitea | 轻量自托管 Git 服务 | MIT |
| Forgejo | Gitea 的社区分支代码托管平台 | GPL-3.0 |
| Gerrit | 代码审查与仓库管理工具 | Apache-2.0 |
| Phabricator | 代码审查与项目管理套件 | Apache-2.0 |
| Gogs | 极易搭建的自托管 Git 服务 | MIT |
| GitBucket | 基于 Scala 的 Git 平台 | Apache-2.0 |

### 101. 监控告警与状态页

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Uptime Kuma | 自托管可用性监控工具 | MIT |
| Gatus | 开发者友好的健康检查与状态页工具 | Apache-2.0 |
| Statping | 服务状态页与监控工具 | GPL-3.0 |
| Cachet | 开源状态页系统 | BSD-3-Clause |
| Healthchecks | 定时任务监控与告警服务 | BSD-3-Clause |
| Alertmanager | Prometheus 的告警管理组件 | Apache-2.0 |
| Netdata | 实时基础设施监控平台 | GPL-3.0 |

### 102. 浏览器与隐私工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Firefox | 开源网页浏览器 | MPL-2.0 |
| Chromium | 开源浏览器项目 | BSD-3-Clause |
| Brave | 注重隐私的浏览器 | MPL-2.0 |
| Tor Browser | 通过 Tor 网络匿名浏览的浏览器 | MPL-2.0 |
| Mullvad Browser | 注重隐私的浏览器 | MPL-2.0 |
| LibreWolf | Firefox 的隐私强化分支 | MPL-2.0 |
| Ungoogled Chromium | 去除 Google 服务的 Chromium 分支 | BSD-3-Clause |

### 103. 操作系统与发行版

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Debian | 稳定的通用 Linux 发行版 | 多种自由许可证 |
| Ubuntu | 面向桌面与服务器的 Linux 发行版 | 多种自由许可证 |
| Fedora | 社区驱动的 Linux 发行版 | 多种自由许可证 |
| Arch Linux | 滚动更新的轻量 Linux 发行版 | 多种自由许可证 |
| NixOS | 基于 Nix 的声明式 Linux 发行版 | MIT |
| Alpine Linux | 面向安全与轻量的 Linux 发行版 | 多种自由许可证 |
| openSUSE | 社区 Linux 发行版 | 多种自由许可证 |

### 104. 终端模拟器与 Shell

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Alacritty | GPU 加速的终端模拟器 | Apache-2.0 |
| Kitty | 功能丰富的 GPU 终端模拟器 | GPL-3.0 |
| WezTerm | 跨平台终端模拟器 | MIT |
| Ghostty | 快速原生的终端模拟器 | MIT |
| Fish | 用户友好的命令行 Shell | GPL-2.0 |
| Zsh | 功能强大的 Shell | MIT-like |
| Nushell | 以结构化数据为核心的 Shell | MIT |

### 105. 文本编辑器与 IDE

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Visual Studio Code | 微软的开源代码编辑器 | MIT |
| Vim | 高度可配置的文本编辑器 | Vim License |
| GNU Emacs | 可扩展的文本编辑器 | GPL-3.0 |
| Helix | 后模态终端文本编辑器 | MPL-2.0 |
| Zed | 高性能多人协作代码编辑器 | GPL-3.0 / Apache-2.0 |
| Lapce | 极速的 Rust 代码编辑器 | Apache-2.0 |
| Kate | KDE 高级文本编辑器 | GPL-2.0 / LGPL-2.0 |

### 106. 包管理器与环境管理

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Homebrew | macOS 与 Linux 的包管理器 | BSD-2-Clause |
| Nix | 函数式包管理器 | LGPL-2.1 |
| Conda | 跨语言包与环境管理器 | BSD-3-Clause |
| uv | 极速的 Python 包与项目管理器 | MIT / Apache-2.0 |
| Poetry | Python 依赖管理与打包工具 | MIT |
| npm | JavaScript 包管理器 | Artistic-2.0 |
| Yarn | JavaScript 包管理器 | BSD-2-Clause |

### 107. 系统监控与性能分析

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| htop | 交互式进程查看器 | GPL-2.0 |
| btop | 资源监控工具 | Apache-2.0 |
| Glances | 跨平台系统监控工具 | LGPL-3.0 |
| bottom | 跨平台系统监视器 | MIT |
| bpytop | Python 资源监控工具 | Apache-2.0 |
| nmon | 系统性能监控工具 | GPL-3.0 |
| atop | 高级系统与进程监控工具 | GPL-2.0 |

### 108. 剪贴板与效率启动器

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Albert | Linux 快速启动器 | GPL-3.0 |
| Ulauncher | Linux 应用启动器 | GPL-3.0 |
| PowerToys | Windows 效率工具集 | MIT |
| Espanso | 跨平台文本扩展工具 | GPL-3.0 |
| CopyQ | 高级剪贴板管理器 | GPL-3.0 |
| Ditto | Windows 剪贴板扩展工具 | GPL-3.0 |
| Flameshot | 功能强大的截图工具 | GPL-3.0 |

### 109. 前端 UI 组件库

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Material UI | React 的 Material Design 组件库 | MIT |
| Ant Design | 企业级 React UI 组件库 | MIT |
| Chakra UI | 模块化 React 组件库 | MIT |
| shadcn/ui | 可复制的 React 组件集合 | MIT |
| Radix UI | 无样式可访问 React 组件库 | MIT |
| Vuetify | Vue 的 Material Design 组件框架 | MIT |
| PrimeVue | Vue UI 组件库 | MIT |

### 110. CSS 框架与工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Tailwind CSS | 实用优先的 CSS 框架 | MIT |
| Bootstrap | 流行的前端 CSS 框架 | MIT |
| Bulma | 基于 Flexbox 的 CSS 框架 | MIT |
| UnoCSS | 即时原子化 CSS 引擎 | MIT |
| Sass | 成熟的 CSS 预处理器 | MIT |
| Less | CSS 预处理器 | Apache-2.0 |
| PostCSS | 以插件转换 CSS 的工具 | MIT |

### 111. 后端 Web 框架

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Spring Boot | Java 应用开发框架 | Apache-2.0 |
| Laravel | PHP Web 应用框架 | MIT |
| Ruby on Rails | Ruby Web 应用框架 | MIT |
| ASP.NET Core | 跨平台 .NET Web 框架 | MIT |
| Gin | Go 高性能 Web 框架 | MIT |
| Fiber | 受 Express 启发的 Go Web 框架 | MIT |
| Phoenix | Elixir Web 框架 | MIT |

### 112. ORM 与数据库工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Prisma | TypeScript ORM | Apache-2.0 |
| Drizzle ORM | TypeScript SQL ORM | Apache-2.0 |
| TypeORM | TypeScript ORM | MIT |
| SQLAlchemy | Python SQL 工具包与 ORM | MIT |
| Hibernate | Java ORM 框架 | LGPL-2.1 |
| GORM | Go ORM 库 | MIT |
| Sequelize | Node.js ORM | MIT |

### 113. 消息队列与事件流

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| RabbitMQ | 消息代理 | MPL-2.0 |
| Apache Pulsar | 云原生消息与事件流平台 | Apache-2.0 |
| NATS | 云原生消息系统 | Apache-2.0 |
| Apache RocketMQ | 分布式消息中间件 | Apache-2.0 |
| ZeroMQ | 高性能异步消息库 | MPL-2.0 |
| Apache ActiveMQ | 消息代理 | Apache-2.0 |
| Redpanda | Kafka 兼容的事件流平台 | BSL-1.1（源码可用） |

### 114. 缓存与键值存储

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Memcached | 分布式内存缓存系统 | BSD-3-Clause |
| Dragonfly | 现代内存数据存储 | BSL-1.1（源码可用） |
| KeyDB | 高性能键值数据库 | BSD-3-Clause |
| Hazelcast | 分布式内存数据网格 | Apache-2.0 |
| Ehcache | Java 缓存库 | Apache-2.0 |
| Caffeine | 高性能 Java 缓存库 | Apache-2.0 |
| Garnet | 微软的远程缓存存储 | MIT |

### 115. 图数据库与时序数据库

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| InfluxDB | 时序数据库 | MIT |
| TimescaleDB | PostgreSQL 时序扩展数据库 | Apache-2.0 / TSL |
| QuestDB | 高性能时序数据库 | Apache-2.0 |
| TDengine | 面向物联网的时序数据库 | AGPL-3.0 |
| Apache IoTDB | 物联网时序数据库 | Apache-2.0 |
| ArangoDB | 多模型数据库 | Apache-2.0 |
| JanusGraph | 分布式图数据库 | Apache-2.0 |

### 116. 数据仓库与湖仓

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Apache Hive | 数据仓库软件 | Apache-2.0 |
| Apache Iceberg | 开放表格式 | Apache-2.0 |
| Delta Lake | 开放存储框架 | Apache-2.0 |
| Apache Hudi | 数据湖表格式 | Apache-2.0 |
| Trino | 分布式 SQL 查询引擎 | Apache-2.0 |
| Presto | 分布式 SQL 查询引擎 | Apache-2.0 |
| Apache Doris | 实时分析数据库 | Apache-2.0 |

### 117. ETL 与数据集成

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Apache NiFi | 数据流自动化系统 | Apache-2.0 |
| Airbyte | 数据集成平台 | ELv2（源码可用） |
| Meltano | 开源 ELT 平台 | MIT |
| Debezium | 变更数据捕获平台 | Apache-2.0 |
| Apache SeaTunnel | 数据集成工具 | Apache-2.0 |
| DataX | 异构数据源同步工具 | Apache-2.0 |
| Apache Flink CDC | 流式数据集成框架 | Apache-2.0 |

### 118. 流处理引擎

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Apache Flink | 流批一体处理框架 | Apache-2.0 |
| Apache Storm | 分布式实时计算系统 | Apache-2.0 |
| Apache Samza | 分布式流处理框架 | Apache-2.0 |
| ksqlDB | Kafka 流式 SQL 数据库 | Confluent Community License（源码可用） |
| Materialize | 实时数据仓库 | BSL-1.1（源码可用） |
| RisingWave | 云原生流数据库 | Apache-2.0 |
| Bytewax | Python 流处理框架 | MIT |

### 119. 任务队列与后台作业

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Sidekiq | Ruby 后台作业框架 | LGPL-3.0 |
| BullMQ | Node.js 任务队列 | MIT |
| RQ | Python 任务队列 | BSD-3-Clause |
| Huey | 轻量 Python 任务队列 | MIT |
| Dramatiq | Python 后台任务处理库 | LGPL-3.0 |
| Asynq | Go 分布式任务队列 | MIT |
| Faktory | 后台作业服务器 | AGPL-3.0 |

### 120. Web 服务器与应用服务器

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Apache HTTP Server | 广泛使用的 Web 服务器 | Apache-2.0 |
| Apache Tomcat | Java Servlet 容器 | Apache-2.0 |
| Eclipse Jetty | Java Web 服务器与 Servlet 容器 | Apache-2.0 / EPL-2.0 |
| Undertow | 高性能 Java Web 服务器 | Apache-2.0 |
| WildFly | Java 应用服务器 | LGPL-2.1 |
| Eclipse GlassFish | Jakarta EE 应用服务器 | EPL-2.0 / GPL-2.0 |
| Lighttpd | 轻量 Web 服务器 | BSD-3-Clause |

### 121. 容器镜像与注册表

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Harbor | 云原生容器镜像注册表 | Apache-2.0 |
| Quay | 容器镜像注册表 | Apache-2.0 |
| Distribution | OCI 镜像分发与注册表实现 | Apache-2.0 |
| BuildKit | 高效的容器镜像构建工具包 | Apache-2.0 |
| Kaniko | 在 Kubernetes 中构建镜像的工具 | Apache-2.0 |
| Buildah | OCI 容器镜像构建工具 | Apache-2.0 |
| Skopeo | 容器镜像复制与检查工具 | Apache-2.0 |

### 122. 服务发现与配置中心

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Nacos | 服务发现与配置管理平台 | Apache-2.0 |
| Apollo | 分布式配置中心 | Apache-2.0 |
| Eureka | 服务发现组件 | Apache-2.0 |
| Apache ZooKeeper | 分布式协调服务 | Apache-2.0 |
| CoreDNS | 云原生 DNS 服务器 | Apache-2.0 |
| Spring Cloud Config | 分布式配置服务 | Apache-2.0 |
| Polaris | 服务发现与治理平台 | Apache-2.0 |

### 123. 限流熔断与系统韧性

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Resilience4j | Java 容错库 | Apache-2.0 |
| Sentinel | 流量控制与熔断组件 | Apache-2.0 |
| Hystrix | 延迟与容错库 | Apache-2.0 |
| Polly | .NET 弹性与瞬时故障处理库 | BSD-3-Clause |
| Failsafe | Java 故障处理库 | Apache-2.0 |
| go-resiliency | Go 弹性模式库 | MIT |
| Bucket4j | Java 令牌桶限流库 | Apache-2.0 |

### 124. 分布式事务与数据库中间件

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Seata | 分布式事务解决方案 | Apache-2.0 |
| DTM | 分布式事务管理器 | MIT |
| Apache ShardingSphere | 分布式数据库中间件 | Apache-2.0 |
| Vitess | MySQL 集群扩展系统 | Apache-2.0 |
| TiDB | 分布式 SQL 数据库 | Apache-2.0 |
| CockroachDB | 分布式 SQL 数据库 | BSL-1.1（源码可用） |
| YugabyteDB | 分布式 SQL 数据库 | Apache-2.0 |

### 125. 规则引擎与流程引擎

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Drools | 业务规则管理系统 | Apache-2.0 |
| Easy Rules | 简单的 Java 规则引擎 | MIT |
| Flowable | 业务流程引擎 | Apache-2.0 |
| Camunda | 流程自动化平台 | Apache-2.0 |
| Activiti | 工作流引擎 | Apache-2.0 |
| jBPM | 业务流程管理套件 | Apache-2.0 |
| LiteFlow | 轻量规则引擎框架 | Apache-2.0 |

### 126. 网络爬虫框架

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Scrapy | Python 网络爬虫框架 | BSD-3-Clause |
| Colly | Go 爬虫框架 | Apache-2.0 |
| Apache Nutch | 可扩展的网络爬虫 | Apache-2.0 |
| Heritrix | 网络归档爬虫 | AGPL-3.0 |
| StormCrawler | 分布式爬虫框架 | Apache-2.0 |
| WebMagic | Java 爬虫框架 | Apache-2.0 |
| Apache ManifoldCF | 内容连接框架 | Apache-2.0 |

### 127. 代码生成与脚手架

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Yeoman | Web 项目脚手架工具 | BSD-2-Clause |
| Cookiecutter | 项目模板生成工具 | BSD-3-Clause |
| Plop | 微生成器框架 | MIT |
| Hygen | 可扩展代码生成器 | MIT |
| Nx | 单体仓库构建系统 | MIT |
| Turborepo | 高性能单体仓库构建系统 | MIT |
| Lerna | JavaScript 单体仓库管理工具 | MIT |

### 128. 文档站点与知识发布

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| VuePress | Vue 驱动的静态站点生成器 | MIT |
| Sphinx | Python 文档生成工具 | BSD-2-Clause |
| Read the Docs | 文档托管平台 | MIT |
| Starlight | Astro 文档主题框架 | MIT |
| Nextra | Next.js 文档框架 | MIT |
| Docsify | 动态文档站点生成器 | MIT |
| Slate | API 文档生成工具 | Apache-2.0 |

### 129. 性能测试与压测

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Apache JMeter | 负载与性能测试工具 | Apache-2.0 |
| Gatling | 负载测试工具 | Apache-2.0 |
| wrk | HTTP 基准测试工具 | Apache-2.0 |
| hey | HTTP 负载生成工具 | Apache-2.0 |
| Vegeta | HTTP 负载测试工具 | MIT |
| Artillery | 负载与冒烟测试工具 | MPL-2.0 |
| autocannon | HTTP 基准测试工具 | MIT |

### 130. 安全监测与事件响应

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Wazuh | 安全监测平台 | GPL-2.0 |
| OSSEC | 主机入侵检测系统 | GPL-2.0 |
| TheHive | 安全事件响应平台 | AGPL-3.0 |
| MISP | 威胁情报共享平台 | AGPL-3.0 |
| Velociraptor | 端点可见性与取证工具 | AGPL-3.0 |
| Suricata | 网络入侵检测引擎 | GPL-2.0 |
| Zeek | 网络安全监控框架 | BSD-3-Clause |

### 131. 漏洞扫描与软件供应链

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| OpenVAS | 漏洞扫描器 | GPL-2.0 |
| Trivy | 容器与文件系统漏洞扫描器 | Apache-2.0 |
| Grype | 容器镜像漏洞扫描器 | Apache-2.0 |
| Syft | 软件物料清单生成工具 | Apache-2.0 |
| OWASP Dependency-Check | 依赖漏洞检查工具 | Apache-2.0 |
| Nuclei | 基于模板的漏洞扫描器 | MIT |
| Nikto | Web 服务器扫描器 | GPL-2.0 |

### 132. 密钥与证书管理

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| cert-manager | Kubernetes 证书管理控制器 | Apache-2.0 |
| step-ca | 在线证书颁发机构 | Apache-2.0 |
| CFSSL | Cloudflare 的 PKI 工具包 | BSD-2-Clause |
| SOPS | 加密文件编辑工具 | MPL-2.0 |
| git-crypt | Git 仓库透明加密工具 | GPL-3.0 |
| Sealed Secrets | Kubernetes 加密密钥控制器 | Apache-2.0 |
| External Secrets Operator | 外部密钥同步到 Kubernetes 的控制器 | Apache-2.0 |

### 133. 移动端跨平台框架

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Expo | React Native 应用开发平台 | MIT |
| NativeScript | 原生移动应用框架 | Apache-2.0 |
| .NET MAUI | 跨平台应用开发框架 | MIT |
| Uno Platform | 跨平台 .NET 应用框架 | Apache-2.0 |
| Kivy | Python 跨平台应用框架 | MIT |
| BeeWare | Python 原生应用工具集 | BSD-3-Clause |
| Apache Cordova | 移动应用开发框架 | Apache-2.0 |

### 134. 跨平台图形与 GUI

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Dear ImGui | 即时模式 GUI 库 | MIT |
| egui | Rust 即时模式 GUI 库 | MIT / Apache-2.0 |
| Slint | 跨平台 GUI 工具包 | GPL-3.0 / 商业许可 |
| Fyne | Go 跨平台 GUI 工具包 | BSD-3-Clause |
| Gio | Go 即时模式 GUI 库 | MIT / Unlicense |
| Wails | Go 与 Web 技术桌面应用框架 | MIT |
| Nuklear | 单头文件即时模式 GUI 库 | MIT |

### 135. 数据科学笔记本

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Jupyter Notebook | 交互式笔记本 | BSD-3-Clause |
| JupyterLab | 下一代笔记本界面 | BSD-3-Clause |
| marimo | 反应式 Python 笔记本 | Apache-2.0 |
| Pluto.jl | Julia 反应式笔记本 | MIT |
| Apache Zeppelin | 数据分析笔记本 | Apache-2.0 |
| Polynote | 多语言笔记本 | Apache-2.0 |
| Voilà | 将笔记本转为 Web 应用的工具 | BSD-3-Clause |

### 136. 统计与数值计算

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| NumPy | Python 数值计算基础库 | BSD-3-Clause |
| Julia | 高性能科学计算语言 | MIT |
| R | 统计计算与图形语言 | GPL-2.0 |
| GNU Octave | 数值计算语言与环境 | GPL-3.0 |
| SymPy | Python 符号计算库 | BSD-3-Clause |
| statsmodels | Python 统计建模库 | BSD-3-Clause |
| Armadillo | C++ 线性代数库 | Apache-2.0 |

### 137. 地理空间数据处理

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| GDAL | 地理空间数据抽象库 | MIT |
| GeoPandas | Python 地理空间数据分析库 | BSD-3-Clause |
| Shapely | Python 平面几何库 | BSD-3-Clause |
| Fiona | Python 地理空间文件读写库 | BSD-3-Clause |
| Rasterio | Python 栅格数据处理库 | BSD-3-Clause |
| Turf.js | JavaScript 地理空间分析库 | MIT |
| Osmium | OpenStreetMap 数据处理工具 | BSD-2-Clause / GPL-3.0 |

### 138. 天文与科学计算

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Astropy | Python 天文学库 | BSD-3-Clause |
| SunPy | 太阳物理 Python 库 | BSD-2-Clause |
| yt | 体积数据分析与可视化工具 | BSD-3-Clause |
| ParaView | 科学数据可视化应用 | BSD-3-Clause |
| VTK | 可视化工具包 | BSD-3-Clause |
| ROOT | 高能物理数据分析框架 | LGPL-2.1 |
| Geant4 | 粒子输运模拟工具包 | Geant4 License |

### 139. 生物信息学

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Biopython | Python 生物信息学库 | Biopython License |
| BioJava | Java 生物信息学库 | LGPL-2.1 |
| Galaxy | 生物医学数据分析平台 | AFL-3.0 |
| Nextflow | 科学工作流系统 | Apache-2.0 |
| Snakemake | 工作流管理系统 | MIT |
| SAMtools | 序列比对数据处理工具 | MIT |
| BWA | 序列比对工具 | GPL-3.0 |

### 140. 化学与材料科学

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| ASE | 原子模拟环境 | LGPL-2.1 |
| pymatgen | 材料分析 Python 库 | MIT |
| Open Babel | 化学文件格式转换工具 | GPL-2.0 |
| Avogadro | 分子编辑器 | GPL-2.0 |
| LAMMPS | 分子动力学模拟器 | GPL-2.0 |
| GROMACS | 分子动力学模拟软件 | LGPL-2.1 |
| Quantum ESPRESSO | 电子结构计算软件 | GPL-2.0 |

### 141. 气候与地球科学

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| xarray | 多维数组数据分析库 | Apache-2.0 |
| MetPy | 气象学 Python 工具包 | BSD-3-Clause |
| Cartopy | 地图投影与地理空间可视化库 | LGPL-3.0 |
| Iris | 气象海洋数据分析库 | LGPL-3.0 |
| CDO | 气候数据算子工具 | GPL-2.0 |
| NCO | netCDF 数据处理工具集 | GPL-3.0 |
| Pangeo | 地球科学数据分析平台 | BSD-3-Clause |

### 142. 机器人中间件与仿真

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| MoveIt | 机器人运动规划框架 | BSD-3-Clause |
| Nav2 | ROS 2 导航框架 | Apache-2.0 |
| Gazebo | 机器人仿真器 | Apache-2.0 |
| Webots | 机器人仿真软件 | Apache-2.0 |
| CoppeliaSim | 机器人仿真平台 | GPL-3.0 |
| rosbridge | ROS 与非 ROS 系统的桥梁 | BSD-3-Clause |
| Foxglove | 机器人数据可视化平台 | MPL-2.0 |

### 143. 嵌入式与硬件开发

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Arduino | 开源电子原型平台 | LGPL-2.1 / GPL-2.0 |
| PlatformIO | 嵌入式开发平台 | Apache-2.0 |
| Zephyr | 实时操作系统 | Apache-2.0 |
| FreeRTOS | 实时操作系统内核 | MIT |
| ESP-IDF | 乐鑫物联网开发框架 | Apache-2.0 |
| KiCad | 电子设计自动化软件 | GPL-3.0 |
| OpenOCD | 片上调试工具 | GPL-2.0 |

### 144. 区块链与 Web3

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| go-ethereum | 以太坊 Go 客户端 | LGPL-3.0 / GPL-3.0 |
| Hardhat | 以太坊开发环境 | MIT |
| Foundry | 以太坊开发工具链 | MIT / Apache-2.0 |
| Truffle | 智能合约开发框架 | MIT |
| ethers.js | 以太坊 JavaScript 库 | MIT |
| web3.py | 以太坊 Python 库 | MIT |
| Hyperledger Fabric | 企业级区块链平台 | Apache-2.0 |

### 145. 医学影像与健康信息

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| 3D Slicer | 医学影像可视化与分析平台 | BSD-3-Clause |
| ITK | 医学图像配准与分割工具包 | Apache-2.0 |
| MONAI | 医疗影像深度学习框架 | Apache-2.0 |
| OHIF Viewer | Web 医学影像查看器 | MIT |
| Orthanc | 轻量 DICOM 服务器 | GPL-3.0 |
| OpenMRS | 开源电子病历系统 | MPL-2.0 |
| GNU Health | 医院与健康信息系统 | GPL-3.0 |

### 146. 教育与学习平台

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Moodle | 开源学习管理系统 | GPL-3.0 |
| Canvas LMS | 学习管理系统 | AGPL-3.0 |
| Open edX | 在线课程平台 | AGPL-3.0 |
| Kolibri | 离线学习平台 | MIT |
| H5P | 交互式学习内容框架 | GPL-3.0 |
| Oppia | 交互式学习平台 | Apache-2.0 |
| Anki | 间隔重复记忆卡片软件 | AGPL-3.0 |

### 147. 电商与在线商店

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| WooCommerce | WordPress 电商插件 | GPL-3.0 |
| Medusa | 无头电商平台 | MIT |
| Saleor | 无头电商平台 | BSD-3-Clause |
| PrestaShop | 开源电商平台 | OSL-3.0 |
| OpenCart | 开源购物车系统 | GPL-3.0 |
| Sylius | Symfony 电商框架 | MIT |
| Bagisto | Laravel 电商平台 | MIT |

### 148. 客户关系与营销自动化

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| SuiteCRM | 开源客户关系管理 | AGPL-3.0 |
| EspoCRM | 开源客户关系管理 | GPL-3.0 |
| Mautic | 营销自动化平台 | GPL-3.0 |
| Listmonk | 邮件列表与简报管理 | AGPL-3.0 |
| Chatwoot | 全渠道客户支持平台 | MIT |
| Zammad | 客服工单系统 | AGPL-3.0 |
| FreeScout | 共享收件箱与客服台 | AGPL-3.0 |

### 149. 低代码与内部工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Appsmith | 内部工具低代码平台 | Apache-2.0 |
| Budibase | 内部工具低代码平台 | GPL-3.0 |
| ToolJet | 内部工具低代码平台 | AGPL-3.0 |
| NocoDB | 数据库转电子表格界面 | AGPL-3.0 |
| Baserow | 开源无代码数据库 | MIT |
| Formbricks | 开源问卷与体验管理 | AGPL-3.0 |
| Typebot | 对话式表单构建器 | AGPL-3.0 |

### 150. 自托管与运维面板

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Portainer | 容器管理界面 | Zlib |
| CasaOS | 个人云与家庭服务器系统 | Apache-2.0 |
| Umbrel | 个人服务器操作系统 | PolyForm Noncommercial（源码可用） |
| Coolify | 自托管 PaaS 平台 | Apache-2.0 |
| Dokku | Docker 驱动的迷你 PaaS | MIT |
| CapRover | 自托管 PaaS 平台 | Apache-2.0 |
| YunoHost | 自托管服务器系统 | GPL-3.0 |

### 151. 企业管理与人力资源

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Odoo | 企业资源规划套件 | LGPL-3.0 |
| Dolibarr | 企业资源规划与客户管理 | GPL-3.0 |
| OrangeHRM | 人力资源管理系统 | GPL-3.0 |
| Kimai | 工时记录与计费 | AGPL-3.0 |
| Invoice Ninja | 发票与账单管理 | Elastic License 2.0（源码可用） |
| Crater | 发票管理应用 | AGPL-3.0 |
| IceHrm | 人力资源管理软件 | GPL-3.0 |

### 152. 物流与供应链

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| OpenBoxes | 库存与供应链管理 | EPL-1.0 |
| Tryton | 企业资源规划平台 | GPL-3.0 |
| metasfresh | 企业资源规划系统 | GPL-3.0 |
| iDempiere | 企业资源规划与客户管理 | GPL-2.0 |
| ADempiere | 企业资源规划系统 | GPL-2.0 |
| Apache OFBiz | 企业自动化框架 | Apache-2.0 |
| xTuple | 企业资源规划系统 | CPAL-1.0 |

### 153. 能源与电力系统

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| OpenEMS | 能源管理系统 | EPL-2.0 |
| GridLAB-D | 配电网仿真 | BSD-3-Clause |
| pandapower | 电力系统分析 | BSD-3-Clause |
| PyPSA | 电力系统优化建模 | MIT |
| OpenDSS | 配电系统仿真器 | BSD-3-Clause |
| HELICS | 能源系统联合仿真 | BSD-3-Clause |
| EnergyPlus | 建筑能耗模拟 | BSD-3-Clause |

### 154. 交通与出行规划

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| OpenTripPlanner | 多模式出行规划 | LGPL-3.0 |
| Valhalla | 路径规划引擎 | MIT |
| OSRM | 开源路径规划机 | BSD-2-Clause |
| GraphHopper | 路径规划引擎 | Apache-2.0 |
| openrouteservice | 路径规划服务 | GPL-3.0 |
| SUMO | 城市交通仿真 | EPL-2.0 |
| MATSim | 多智能体交通仿真 | GPL-2.0 |

### 155. 农业与环境监测

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| farmOS | 农场管理与记录 | GPL-3.0 |
| LiteFarm | 农场管理应用 | GPL-3.0 |
| Tania | 农场管理软件 | MIT |
| Mycodo | 环境监测与调控 | GPL-3.0 |
| OpenSprinkler | 开源灌溉控制器 | GPL-3.0 |
| OpenWeedLocator | 杂草检测系统 | MIT |
| AgOpenGPS | 农业自动导航 | GPL-3.0 |

### 156. 法律与政策建模

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Docassemble | 法律访谈与文档组装 | MIT |
| OpenFisca | 税收福利规则建模 | AGPL-3.0 |
| Catala | 法律条文编程语言 | Apache-2.0 |
| Blawx | 法律规则推理工具 | Apache-2.0 |
| OpenContracts | 合同文档分析平台 | MIT |
| LexNLP | 法律文本自然语言处理 | AGPL-3.0 |
| CourtListener | 判例检索平台 | AGPL-3.0 |

### 157. 建筑信息与 BIM

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| IfcOpenShell | IFC 建筑信息模型处理库 | LGPL-3.0 |
| BIMserver | BIM 模型服务器 | GPL-3.0 |
| OpenStudio | 建筑能耗建模平台 | BSD-3-Clause |
| Ladybug Tools | 环境设计分析工具集 | GPL-3.0 |
| Bonsai | Blender 中的 BIM 工具 | GPL-3.0 |
| Speckle | 建筑数据协作平台 | Apache-2.0 |
| xeokit | Web BIM 可视化 SDK | AGPL-3.0 |

### 158. 工业控制与 SCADA

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| OpenPLC | 开源可编程逻辑控制器 | GPL-3.0 |
| ScadaBR | SCADA 监控系统 | GPL-3.0 |
| FUXA | Web SCADA 与 HMI | MIT |
| Rapid SCADA | 工业监控平台 | Apache-2.0 |
| Eclipse 4diac | IEC 61499 工业自动化 | EPL-2.0 |
| Beremiz | IEC 61131-3 编程环境 | GPL-2.0 |
| LinuxCNC | 数控机床控制软件 | GPL-2.0 |

### 159. 航空航天与流体仿真

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| JSBSim | 飞行器动力学模型 | LGPL-2.1 |
| FlightGear | 开源飞行模拟器 | GPL-2.0 |
| OpenVSP | 飞行器参数化建模 | NOSA-1.3 |
| SU2 | 计算流体动力学求解器 | LGPL-2.1 |
| OpenFOAM | 计算流体动力学工具箱 | GPL-3.0 |
| Basilisk | 航天器动力学仿真 | ISC |
| GMAT | 任务分析与轨道设计 | Apache-2.0 |

### 160. 海洋与水文模拟

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Delft3D | 水动力与水质模拟 | GPL-3.0 |
| SWAT | 流域水文模型 | GPL-3.0 |
| EPANET | 供水管网模拟 | MIT |
| WNTR | 供水管网韧性分析 | BSD-3-Clause |
| SCHISM | 海洋环流模型 | Apache-2.0 |
| GOTM | 海洋湍流模型 | GPL-2.0 |
| TELEMAC | 水动力模拟系统 | GPL-3.0 |

### 161. 字体设计与排版

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| FontForge | 字体编辑器 | GPL-3.0 |
| Birdfont | 字体编辑器 | GPL-3.0 |
| Glyphr Studio | Web 字体设计工具 | GPL-3.0 |
| Fontsource | 开源字体分发 | MIT |
| Noto Fonts | 多语言字体家族 | OFL-1.1 |
| Fira Code | 编程连字字体 | OFL-1.1 |
| JetBrains Mono | 编程字体 | OFL-1.1 |

### 162. 图标库与设计素材

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Lucide | 开源图标库 | ISC |
| Feather Icons | 简洁开源图标 | MIT |
| Heroicons | Tailwind 官方图标 | MIT |
| Tabler Icons | 开源 SVG 图标 | MIT |
| Phosphor Icons | 灵活图标家族 | MIT |
| Iconify | 图标框架与集合 | MIT |
| Simple Icons | 品牌图标库 | CC0-1.0 |

### 163. 无障碍与辅助技术

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| NVDA | Windows 屏幕阅读器 | GPL-2.0 |
| Orca | GNOME 屏幕阅读器 | LGPL-2.1 |
| axe-core | Web 无障碍检测引擎 | MPL-2.0 |
| Pa11y | 无障碍自动测试工具 | LGPL-3.0 |
| Accessibility Insights | 无障碍检测工具集 | MIT |
| eSpeak NG | 文本转语音合成器 | GPL-3.0 |
| MaryTTS | 文本转语音系统 | LGPL-3.0 |

### 164. 本地化与翻译管理

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Weblate | 持续本地化平台 | GPL-3.0 |
| Pontoon | Mozilla 本地化平台 | BSD-3-Clause |
| Tolgee | 开源本地化平台 | Apache-2.0 |
| Translate Toolkit | 本地化文件工具集 | GPL-2.0 |
| OmegaT | 计算机辅助翻译工具 | GPL-3.0 |
| Poedit | gettext 翻译编辑器 | MIT |
| Lokalise CLI | 本地化命令行工具 | Apache-2.0 |

### 165. 代码格式化与 Lint 补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Biome | 前端格式化与 Lint 工具链 | MIT |
| Oxlint | 高性能 JavaScript Linter | MIT |
| Stylelint | CSS 样式检查工具 | MIT |
| markdownlint | Markdown 规范检查 | MIT |
| ShellCheck | Shell 脚本静态分析 | GPL-3.0 |
| Hadolint | Dockerfile 检查工具 | GPL-3.0 |
| TFLint | Terraform 检查工具 | MPL-2.0 |

### 166. 依赖更新与仓库自动化

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Renovate | 自动化依赖更新 | AGPL-3.0 |
| pre-commit | Git 钩子管理框架 | MIT |
| Husky | Git 钩子工具 | MIT |
| lint-staged | 暂存文件 Lint 工具 | MIT |
| semantic-release | 自动化版本发布 | MIT |
| Release Please | 自动化发布 PR 生成 | Apache-2.0 |
| Changesets | 多包版本管理 | MIT |

### 167. 特征开关与实验平台

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Unleash | 特征开关管理平台 | Apache-2.0 |
| Flagsmith | 特征开关与远程配置 | BSD-3-Clause |
| GrowthBook | 特征开关与 A/B 测试 | MIT |
| OpenFeature | 特征开关开放标准 SDK | Apache-2.0 |
| Flipt | 自托管特征开关服务 | GPL-3.0 |
| Flagr | 特征开关与 A/B 测试服务 | Apache-2.0 |
| GoFeatureFlag | 特征开关工具 | MIT |

### 168. 通知与消息推送

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Novu | 通知基础设施平台 | MIT |
| Apprise | 多渠道通知库 | BSD-2-Clause |
| ntfy | 推送通知服务 | Apache-2.0 |
| Gotify | 自托管推送服务器 | MIT |
| UnifiedPush | 去中心化推送协议 | Apache-2.0 |
| Pushsafer | 推送通知服务客户端 | MIT |
| Matterbridge | 聊天平台消息桥接 | Apache-2.0 |

### 169. 产品分析与用户行为

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Plausible | 隐私友好的网站分析 | AGPL-3.0 |
| Umami | 隐私友好的网站分析 | MIT |
| Matomo | 开源网站分析平台 | GPL-3.0 |
| PostHog | 产品分析平台 | MIT |
| OpenReplay | 会话回放与分析 | Elastic License 2.0（源码可用） |
| Rybbit | 开源网站分析 | AGPL-3.0 |
| Ackee | 自托管网站分析 | MIT |

### 170. 客服与对话机器人

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Papercups | 开源在线客服聊天 | MIT |
| Tiledesk | 客服与聊天机器人平台 | GPL-3.0 |
| Botpress | 对话机器人平台 | AGPL-3.0 |
| Rasa | 对话式 AI 框架 | Apache-2.0 |
| ChatterBot | 聊天机器人库 | BSD-3-Clause |
| Live Helper Chat | 在线客服系统 | Apache-2.0 |
| Microsoft Bot Framework | 对话机器人开发框架 | MIT |

### 171. 预约与日程管理

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Cal.com | 开源日程预约平台 | AGPL-3.0 |
| Easy!Appointments | 预约管理系统 | GPL-3.0 |
| Rallly | 活动时间投票工具 | AGPL-3.0 |
| Framadate | 日期投票工具 | GPL-3.0 |
| Radicale | CalDAV 与 CardDAV 服务器 | GPL-3.0 |
| Baïkal | CalDAV 与 CardDAV 服务器 | GPL-3.0 |
| AgenDAV | CalDAV 网页客户端 | GPL-3.0 |

### 172. 论坛与社区平台

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Discourse | 现代论坛平台 | GPL-2.0 |
| Flarum | 轻量论坛软件 | MIT |
| NodeBB | Node.js 论坛平台 | GPL-3.0 |
| Lemmy | 联邦式链接聚合社区 | AGPL-3.0 |
| Mastodon | 联邦式社交网络 | AGPL-3.0 |
| Misskey | 联邦式社交平台 | AGPL-3.0 |
| Pleroma | 联邦式社交服务器 | AGPL-3.0 |

### 173. 维基与问答平台

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| MediaWiki | 维基软件平台 | GPL-2.0 |
| XWiki | 企业维基平台 | LGPL-2.1 |
| Question2Answer | 问答平台软件 | GPL-2.0 |
| Apache Answer | 问答社区软件 | Apache-2.0 |
| Scoold | 问答与知识共享平台 | Apache-2.0 |
| Gollum | Git 驱动的维基引擎 | MIT |
| TiddlyWiki | 单文件维基笔记本 | BSD-3-Clause |

### 174. 博客与出版平台补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| WriteFreely | 联邦式博客平台 | AGPL-3.0 |
| Plume | 联邦式博客平台 | AGPL-3.0 |
| Zola | 静态站点生成器 | MIT |
| Pelican | Python 静态站点生成器 | AGPL-3.0 |
| Nikola | 静态站点与博客生成器 | MIT |
| Grav | 扁平文件内容管理系统 | MIT |
| October CMS | Laravel 内容管理系统 | MIT |

### 175. 摄影与照片管理补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| digiKam | 专业照片管理软件 | GPL-2.0 |
| Shotwell | 照片管理器 | LGPL-2.1 |
| Geeqie | 图像浏览与管理 | GPL-2.0 |
| Rapid Photo Downloader | 照片批量导入工具 | GPL-3.0 |
| LightZone | 照片编辑软件 | BSD-3-Clause |
| PhotoFlow | 非破坏性照片编辑 | GPL-3.0 |
| ART | Raw 照片处理软件 | GPL-3.0 |

### 176. 音乐播放与播客

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Amberol | 简洁音乐播放器 | GPL-3.0 |
| Lollypop | 音乐播放与管理 | GPL-3.0 |
| Rhythmbox | 音乐播放与管理 | GPL-2.0 |
| Clementine | 音乐播放器 | GPL-3.0 |
| Strawberry | 音乐收藏播放器 | GPL-3.0 |
| Elisa | KDE 音乐播放器 | LGPL-3.0 |
| gPodder | 播客客户端 | GPL-3.0 |

### 177. 动画与小说创作

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| OpenToonz | 二维动画制作软件 | BSD-3-Clause |
| Pencil2D | 手绘二维动画软件 | GPL-2.0 |
| Synfig Studio | 二维矢量动画软件 | GPL-2.0 |
| Storyboarder | 分镜创作工具 | MIT |
| Manuskript | 小说写作软件 | GPL-3.0 |
| bibisco | 小说写作软件 | GPL-3.0 |
| novelWriter | 小说写作编辑器 | GPL-3.0 |

### 178. 健身与健康追踪

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| wger | 健身与营养管理 | AGPL-3.0 |
| OpenTracks | 运动轨迹记录 | Apache-2.0 |
| Gadgetbridge | 智能手环伴侣应用 | AGPL-3.0 |
| Waistline | 饮食与热量记录 | GPL-3.0 |
| openScale | 体重记录应用 | GPL-3.0 |
| FitoTrack | 健身活动追踪 | GPL-3.0 |
| RunnerUp | 跑步记录应用 | GPL-3.0 |

### 179. 旅行与位置记录

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| OsmAnd | 离线地图与导航 | GPL-3.0 |
| Organic Maps | 离线地图应用 | Apache-2.0 |
| CoMaps | 社区离线地图 | Apache-2.0 |
| Wanderer | 徒步路线管理 | AGPL-3.0 |
| AdventureLog | 旅行记录应用 | GPL-3.0 |
| Dawarich | 位置历史记录 | AGPL-3.0 |
| Traccar | GPS 追踪平台 | Apache-2.0 |

### 180. 智能合约安全与审计

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Slither | Solidity 静态分析 | AGPL-3.0 |
| Mythril | 以太坊合约安全分析 | MIT |
| Echidna | 智能合约模糊测试 | AGPL-3.0 |
| Aderyn | Solidity 静态分析器 | GPL-3.0 |
| Wake | Solidity 开发与测试框架 | ISC |
| Solhint | Solidity 代码规范检查 | MIT |
| Manticore | 符号执行工具 | AGPL-3.0 |

### 181. 3D 打印与制造工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| OctoPrint | 3D 打印机 Web 控制 | AGPL-3.0 |
| Klipper | 3D 打印机固件 | GPL-3.0 |
| PrusaSlicer | 3D 打印切片软件 | AGPL-3.0 |
| UltiMaker Cura | 3D 打印切片软件 | LGPL-3.0 |
| OrcaSlicer | 3D 打印切片软件 | AGPL-3.0 |
| Marlin | 3D 打印机固件 | GPL-3.0 |
| Slic3r | 3D 打印切片软件 | AGPL-3.0 |

### 182. 无人机与飞行控制

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| ArduPilot | 自动驾驶仪软件 | GPL-3.0 |
| PX4 Autopilot | 飞行控制软件 | BSD-3-Clause |
| Betaflight | 穿越机飞行控制固件 | GPL-3.0 |
| INAV | 飞行控制固件 | GPL-3.0 |
| QGroundControl | 无人机地面站 | Apache-2.0 |
| MAVLink | 无人机通信协议库 | MIT |
| DroneKit | 无人机开发工具包 | Apache-2.0 |

### 183. 车辆与车载系统

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| openpilot | 驾驶辅助系统 | MIT |
| Automotive Grade Linux | 车载 Linux 平台 | GPL-2.0 |
| OVMS | 车辆监控系统 | MIT |
| SavvyCAN | CAN 总线分析工具 | MIT |
| cantools | CAN 数据库工具 | MIT |
| Open Vehicle Monitoring System | 电动车监控 | MIT |
| Eclipse Kuksa | 车辆信号抽象平台 | Apache-2.0 |

### 184. 零售收银与库存

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Open Source POS | 销售时点系统 | MIT |
| uniCenta oPOS | 销售时点系统 | GPL-3.0 |
| Floreant POS | 餐厅销售时点系统 | GPL-3.0 |
| PartKeepr | 电子元件库存管理 | GPL-3.0 |
| InvenTree | 库存管理系统 | MIT |
| Snipe-IT | 资产管理软件 | AGPL-3.0 |
| HomeBox | 家庭物品库存管理 | AGPL-3.0 |

### 185. 图书馆与档案管理

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Koha | 图书馆集成系统 | GPL-3.0 |
| Evergreen | 图书馆系统 | GPL-2.0 |
| ArchivesSpace | 档案信息管理 | ECL-2.0 |
| AtoM | 档案描述软件 | AGPL-3.0 |
| Archivematica | 数字保存系统 | AGPL-3.0 |
| Omeka | 数字收藏发布平台 | GPL-3.0 |
| CollectiveAccess | 收藏品管理软件 | GPL-3.0 |

### 186. 博物馆与文化遗产

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Arches | 文化遗产数据平台 | AGPL-3.0 |
| CollectionSpace | 博物馆收藏管理 | ECL-2.0 |
| Tainacan | 数字收藏平台 | GPL-3.0 |
| Mukurtu CMS | 原住民文化遗产平台 | GPL-3.0 |
| Islandora | 数字仓储框架 | GPL-3.0 |
| Hyrax | 数字仓储应用 | Apache-2.0 |
| DSpace | 机构知识库系统 | BSD-3-Clause |

### 187. 气象数据与天气工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Open-Meteo | 开源天气预报 API | AGPL-3.0 |
| wttr.in | 终端天气预报服务 | Apache-2.0 |
| Meteostat | 历史气象数据工具 | MIT |
| Herbie | 气象模式数据获取 | MIT |
| cfgrib | GRIB 气象数据读取 | Apache-2.0 |
| Py-ART | 天气雷达数据处理 | BSD-3-Clause |
| wgrib2 | GRIB2 数据处理工具 | GPL-2.0 |

### 188. 地震与地质科学

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| ObsPy | 地震学数据处理框架 | LGPL-3.0 |
| SeisComP | 地震监测系统 | AGPL-3.0 |
| GMT | 地球科学绘图工具 | LGPL-3.0 |
| GemPy | 三维地质建模 | EUPL-1.2 |
| LoopStructural | 地质结构建模 | MIT |
| SimPEG | 地球物理模拟与反演 | MIT |
| Madagascar | 地球物理数据处理 | GPL-2.0 |

### 189. 化学工程与过程模拟

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| DWSIM | 化工过程模拟器 | GPL-3.0 |
| Cantera | 化学动力学与热力学 | BSD-3-Clause |
| CoolProp | 热物理性质计算库 | MIT |
| OpenModelica | 系统建模与仿真 | OSMC-PL |
| IDAES | 过程系统工程平台 | BSD-3-Clause |
| BioSTEAM | 生物精炼过程模拟 | UIUC |
| Thermo | 热力学性质计算库 | MIT |

### 190. 土木与结构工程

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| OpenSees | 地震工程模拟框架 | BSD-3-Clause |
| Code_Aster | 结构力学有限元软件 | GPL-3.0 |
| CalculiX | 有限元分析软件 | GPL-2.0 |
| Elmer FEM | 多物理场有限元软件 | GPL-2.0 |
| FEniCS | 有限元计算平台 | LGPL-3.0 |
| deal.II | 有限元计算库 | LGPL-2.1 |
| MFEM | 有限元方法库 | BSD-3-Clause |

### 191. 机械工程与网格生成

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Salome | 仿真前后处理平台 | LGPL-2.1 |
| Netgen | 网格生成软件 | LGPL-2.1 |
| Gmsh | 网格生成软件 | GPL-2.0 |
| OpenCascade | CAD 内核 | LGPL-2.1 |
| FEBio | 生物力学有限元软件 | MIT |
| Code_Saturne | 计算流体动力学软件 | GPL-2.0 |
| preCICE | 多物理场耦合库 | LGPL-3.0 |

### 192. 电子设计与电路仿真

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| ngspice | 电路仿真器 | BSD-3-Clause |
| Qucs-S | 电路仿真软件 | GPL-2.0 |
| Fritzing | 电子原型设计工具 | GPL-3.0 |
| gEDA | 电子设计自动化套件 | GPL-2.0 |
| Xschem | 电路原理图编辑器 | GPL-2.0 |
| Magic VLSI | 集成电路版图工具 | MIT |
| OpenROAD | 芯片物理设计工具 | BSD-3-Clause |

### 193. 数学与符号计算补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| SageMath | 开源数学软件系统 | GPL-3.0 |
| Maxima | 计算机代数系统 | GPL-2.0 |
| GAP | 计算离散代数系统 | GPL-2.0 |
| PARI/GP | 数论计算系统 | GPL-2.0 |
| Singular | 交换代数计算系统 | GPL-2.0 |
| Macaulay2 | 代数几何计算系统 | GPL-2.0 |
| Rocq | 定理证明助手 | LGPL-2.1 |

### 194. 形式验证与定理证明

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Isabelle | 定理证明助手 | BSD-3-Clause |
| Agda | 依赖类型编程语言 | MIT |
| Idris 2 | 依赖类型编程语言 | BSD-3-Clause |
| Dafny | 验证感知编程语言 | MIT |
| TLA+ | 系统规约语言 | MIT |
| Alloy | 轻量形式建模工具 | MIT |
| K Framework | 语言语义框架 | BSD-3-Clause |

### 195. 编译器与语言工具链

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| LLVM | 编译器基础设施 | Apache-2.0 |
| GCC | GNU 编译器集合 | GPL-3.0 |
| Clang | C 语言家族前端 | Apache-2.0 |
| Babel | JavaScript 编译器 | MIT |
| SWC | 高性能 JavaScript 编译器 | Apache-2.0 |
| Oxc | JavaScript 工具链 | MIT |
| TypeScript | 类型化 JavaScript 语言 | Apache-2.0 |

### 196. WebAssembly 工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Wasmtime | WebAssembly 运行时 | Apache-2.0 |
| Wasmer | WebAssembly 运行时 | MIT |
| WasmEdge | WebAssembly 运行时 | Apache-2.0 |
| WABT | WebAssembly 工具包 | Apache-2.0 |
| wasm-pack | Rust 到 Wasm 构建工具 | MIT |
| Binaryen | WebAssembly 编译器工具链 | Apache-2.0 |
| AssemblyScript | TypeScript 到 Wasm 编译器 | Apache-2.0 |

### 197. 数据库代理与连接池

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| PgBouncer | PostgreSQL 连接池 | ISC |
| Pgpool-II | PostgreSQL 中间件 | BSD-3-Clause |
| ProxySQL | MySQL 代理 | GPL-3.0 |
| HikariCP | JDBC 连接池 | Apache-2.0 |
| SQLx | Rust 异步 SQL 工具包 | MIT |
| Diesel | Rust ORM 框架 | MIT |
| Odyssey | PostgreSQL 连接池 | BSD-3-Clause |

### 198. 搜索引擎内核补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Elasticsearch | 分布式搜索引擎 | Elastic License 2.0（源码可用） |
| OpenSearch | 分布式搜索引擎 | Apache-2.0 |
| Apache Lucene | 全文检索库 | Apache-2.0 |
| Bleve | Go 全文检索库 | Apache-2.0 |
| ZincSearch | 轻量搜索引擎 | Apache-2.0 |
| ParadeDB | PostgreSQL 搜索扩展 | AGPL-3.0 |
| Xapian | 开源搜索库 | GPL-2.0 |

### 199. 云原生网络与服务网格补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Cilium | eBPF 网络与安全平台 | Apache-2.0 |
| Calico | 容器网络与安全 | Apache-2.0 |
| Flannel | Kubernetes 网络插件 | Apache-2.0 |
| Weave Net | 容器网络插件 | Apache-2.0 |
| Kuma | 服务网格控制平面 | Apache-2.0 |
| Open Service Mesh | 轻量服务网格 | MIT |
| Antrea | Kubernetes 网络插件 | Apache-2.0 |

### 200. 云原生存储

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Longhorn | Kubernetes 分布式存储 | Apache-2.0 |
| Rook | Kubernetes 存储编排 | Apache-2.0 |
| OpenEBS | Kubernetes 存储平台 | Apache-2.0 |
| LINSTOR | 软件定义存储管理 | GPL-3.0 |
| Mayastor | Kubernetes 存储引擎 | Apache-2.0 |
| TopoLVM | Kubernetes 本地存储插件 | Apache-2.0 |
| Piraeus Datastore | Kubernetes 存储平台 | Apache-2.0 |

### 201. GitOps 与渐进交付

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Flux | GitOps 持续交付工具 | Apache-2.0 |
| Argo Rollouts | 渐进式交付控制器 | Apache-2.0 |
| Flagger | 渐进式交付工具 | Apache-2.0 |
| Keptn | 云原生应用生命周期管理 | Apache-2.0 |
| Kargo | 持续交付编排工具 | Apache-2.0 |
| Kratix | 平台工程框架 | Apache-2.0 |
| werf | GitOps 交付工具 | Apache-2.0 |

### 202. 混沌工程与韧性测试

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Chaos Mesh | Kubernetes 混沌工程平台 | Apache-2.0 |
| LitmusChaos | 云原生混沌工程平台 | Apache-2.0 |
| Chaos Toolkit | 混沌工程实验工具 | Apache-2.0 |
| Toxiproxy | 网络故障模拟代理 | MIT |
| Pumba | 容器混沌测试工具 | MIT |
| PowerfulSeal | Kubernetes 混沌测试 | Apache-2.0 |
| ChaosBlade | 混沌工程实验工具 | Apache-2.0 |

### 203. 云成本与资源管理

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| OpenCost | Kubernetes 成本监控 | Apache-2.0 |
| Infracost | 基础设施成本估算 | Apache-2.0 |
| Cloud Custodian | 云资源治理引擎 | Apache-2.0 |
| Komiser | 云资源管理工具 | Elastic License 2.0（源码可用） |
| Steampipe | 云资源 SQL 查询工具 | AGPL-3.0 |
| CloudQuery | 云资产数据平台 | MPL-2.0 |
| OpenInfraQuote | 基础设施成本估算 | Apache-2.0 |

### 204. 内部开发者平台

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Backstage | 开发者门户平台 | Apache-2.0 |
| KubeVela | 应用交付平台 | Apache-2.0 |
| Score | 工作负载规约工具 | Apache-2.0 |
| Radius | 云原生应用平台 | Apache-2.0 |
| idpbuilder | 内部开发者平台构建工具 | Apache-2.0 |
| Scaffolder | Backstage 脚手架插件 | Apache-2.0 |
| Mia-Platform | 内部开发者平台 | Apache-2.0 |

### 205. 数据质量与数据目录

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Great Expectations | 数据质量验证框架 | Apache-2.0 |
| Soda Core | 数据质量检查工具 | Apache-2.0 |
| DataHub | 数据目录与元数据平台 | Apache-2.0 |
| OpenMetadata | 元数据管理平台 | Apache-2.0 |
| Amundsen | 数据发现与目录平台 | Apache-2.0 |
| Marquez | 数据血缘收集服务 | Apache-2.0 |
| Data Contract CLI | 数据契约工具 | MIT |

### 206. 数据版本与特征存储

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| lakeFS | 数据湖版本管理 | Apache-2.0 |
| Pachyderm | 数据版本与流水线 | Apache-2.0 |
| Feast | 特征存储平台 | Apache-2.0 |
| Hopsworks | 特征存储与机器学习平台 | AGPL-3.0 |
| Featureform | 虚拟特征存储 | MPL-2.0 |
| Feathr | 特征存储平台 | MIT |
| ByteHub | 特征存储平台 | Apache-2.0 |

### 207. 机器学习平台补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| ClearML | 机器学习运维平台 | Apache-2.0 |
| Determined AI | 深度学习训练平台 | Apache-2.0 |
| SkyPilot | 多云 AI 任务调度 | Apache-2.0 |
| OpenML | 机器学习数据集平台 | BSD-3-Clause |
| Aim | 实验跟踪工具 | Apache-2.0 |
| Guild AI | 机器学习实验管理 | Apache-2.0 |
| Polyaxon | 机器学习运维平台 | Apache-2.0 |

### 208. 向量检索算法库

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| txtai | 语义搜索框架 | Apache-2.0 |
| Marqo | 向量搜索引擎 | Apache-2.0 |
| Vald | 分布式向量搜索引擎 | Apache-2.0 |
| ScaNN | 向量相似度搜索库 | Apache-2.0 |
| Annoy | 近似最近邻搜索库 | Apache-2.0 |
| hnswlib | HNSW 向量搜索库 | Apache-2.0 |
| DiskANN | 磁盘向量搜索算法 | MIT |

### 209. 大模型推理优化补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| ExLlamaV2 | 本地大模型推理库 | MIT |
| Aphrodite Engine | 大模型推理引擎 | AGPL-3.0 |
| MLC LLM | 跨平台大模型部署 | Apache-2.0 |
| PowerInfer | 消费级 GPU 推理引擎 | MIT |
| FlexGen | 大模型推理优化 | Apache-2.0 |
| DeepSpeed-FastGen | 大模型推理加速 | MIT |
| LMDeploy | 大模型部署工具包 | Apache-2.0 |

### 210. AI 智能体框架补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| smolagents | 轻量智能体框架 | Apache-2.0 |
| Agno | 智能体框架 | MPL-2.0 |
| AutoGPT | 自主智能体平台 | MIT |
| BabyAGI | 任务驱动智能体框架 | MIT |
| CAMEL-AI | 多智能体框架 | Apache-2.0 |
| Swarm | 轻量多智能体框架 | MIT |
| Microsoft Agent Framework | 智能体开发框架 | MIT |

### 211. 语音识别补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| WhisperX | 语音识别与说话人分离 | BSD-2-Clause |
| whisper.cpp | Whisper 本地推理实现 | MIT |
| Vosk | 离线语音识别工具包 | Apache-2.0 |
| DeepSpeech | 语音转文字引擎 | MPL-2.0 |
| SpeechBrain | 语音处理工具包 | Apache-2.0 |
| WeNet | 端到端语音识别工具包 | Apache-2.0 |
| sherpa-onnx | 跨平台语音处理框架 | Apache-2.0 |

### 212. 图像检测与分割补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Mask2Former | 通用图像分割模型 | MIT |
| DETR | Transformer 目标检测 | Apache-2.0 |
| YOLOv9 | 实时目标检测模型 | GPL-3.0 |
| EfficientDet | 高效目标检测模型 | Apache-2.0 |
| RetinaNet | 目标检测模型 | MIT |
| YOLOv10 | 实时目标检测模型 | AGPL-3.0 |
| RF-DETR | 实时检测 Transformer | Apache-2.0 |

### 213. 三维重建与高斯溅射

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| gsplat | 高斯溅射 CUDA 库 | Apache-2.0 |
| Instant-NGP | 快速神经图形基元 | NVIDIA Source Code License（源码可用） |
| SuGaR | 高斯溅射网格提取 | MIT |
| 2D Gaussian Splatting | 二维高斯溅射重建 | MIT |
| Gaussian Splatting | 三维高斯溅射实现 | Gaussian-Splatting License（源码可用） |
| Brush | 高斯溅射训练工具 | Apache-2.0 |
| LichtFeld Studio | 高斯溅射编辑工具 | GPL-3.0 |

### 214. 模型压缩与量化补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Pruna | 模型优化框架 | Apache-2.0 |
| Intel Neural Compressor | 模型量化压缩工具 | Apache-2.0 |
| NVIDIA Model Optimizer | 模型优化工具包 | Apache-2.0 |
| LLM Compressor | 大模型压缩工具 | Apache-2.0 |
| GPTQModel | GPTQ 量化工具 | Apache-2.0 |
| QuIP | 大模型量化方法 | MIT |
| SpinQuant | 大模型量化方法 | MIT |

### 215. RAG 知识库平台补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| RAGFlow | RAG 引擎与知识库 | Apache-2.0 |
| MaxKB | 知识库问答系统 | GPL-3.0 |
| FastGPT | 知识库问答平台 | Apache-2.0 |
| Kotaemon | 文档问答工具 | Apache-2.0 |
| Verba | RAG 应用框架 | BSD-3-Clause |
| Cognita | RAG 框架 | MIT |
| DB-GPT | 数据库智能体框架 | MIT |

### 216. AI 绘画工作流补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| SD.Next | Stable Diffusion Web 界面 | AGPL-3.0 |
| Stable Diffusion Forge | Stable Diffusion 界面 | AGPL-3.0 |
| SwarmUI | 图像生成界面 | MIT |
| Kohya GUI | LoRA 训练界面 | Apache-2.0 |
| OneTrainer | 扩散模型训练工具 | Apache-2.0 |
| SimpleTuner | 扩散模型微调工具 | GPL-3.0 |
| ai-toolkit | 扩散模型训练工具包 | MIT |

### 217. 视频理解模型工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Video-LLaVA | 视频多模态模型 | Apache-2.0 |
| LLaVA-NeXT-Video | 视频理解模型 | Apache-2.0 |
| InternVideo | 视频理解模型 | MIT |
| VideoChat | 视频对话模型 | Apache-2.0 |
| TimeChat | 时间感知视频对话模型 | Apache-2.0 |
| PLLaVA | 视频理解模型 | Apache-2.0 |
| VTimeLLM | 视频时间定位模型 | Apache-2.0 |

### 218. 音频理解与生成补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Qwen2-Audio | 音频理解模型 | Apache-2.0 |
| SALMONN | 音频语言模型 | MIT |
| AudioGPT | 音频生成与理解系统 | MIT |
| Stable Audio Tools | 音频生成工具 | MIT |
| AudioLDM | 文本到音频生成模型 | MIT |
| Tango | 文本到音频生成模型 | MIT |
| Make-An-Audio | 文本到音频生成模型 | Apache-2.0 |

### 219. 代码生成模型工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| StarCoder | 代码生成模型 | BigCode OpenRAIL-M（源码可用） |
| Code Llama | 代码生成模型 | Llama Community License（源码可用） |
| DeepSeek-Coder | 代码生成模型 | MIT |
| Qwen2.5-Coder | 代码生成模型 | Apache-2.0 |
| Magicoder | 代码生成模型 | MIT |
| WizardCoder | 代码生成模型 | Apache-2.0 |
| OpenCoder | 代码生成模型 | Apache-2.0 |

### 220. 数学与推理模型工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| DeepSeek-Math | 数学推理模型 | MIT |
| Qwen2.5-Math | 数学推理模型 | Apache-2.0 |
| InternLM2-Math | 数学推理模型 | Apache-2.0 |
| MathCoder | 数学代码推理模型 | MIT |
| ToRA | 工具集成推理模型 | MIT |
| MAmmoTH | 数学推理模型 | Apache-2.0 |
| OpenMathInstruct | 数学指令数据集工具 | CC-BY-4.0 |

### 221. 多模态文档理解

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Nougat | 学术文档 OCR 模型 | MIT |
| Donut | 文档理解模型 | MIT |
| Pix2Struct | 截图到结构化文本模型 | Apache-2.0 |
| LayoutLMv3 | 文档版面理解模型 | CC-BY-NC-SA-4.0 |
| UDOP | 通用文档处理模型 | MIT |
| mPLUG-DocOwl | 文档多模态模型 | Apache-2.0 |
| MonkeyOCR | 文档解析模型 | Apache-2.0 |

### 222. 具身智能与 VLA 模型

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| OpenVLA | 视觉语言动作模型 | MIT |
| Octo | 机器人策略模型 | MIT |
| openpi | 机器人基础模型工具 | Apache-2.0 |
| Isaac GR00T | 人形机器人基础模型 | NVIDIA Open Model License（源码可用） |
| RDT-1B | 机器人扩散模型 | MIT |
| CogACT | 认知动作模型 | MIT |
| RoboMamba | 机器人多模态模型 | Apache-2.0 |

### 223. 医疗 AI 模型工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| BioGPT | 生物医学语言模型 | MIT |
| BioBERT | 生物医学预训练模型 | Apache-2.0 |
| ClinicalBERT | 临床文本预训练模型 | MIT |
| LLaVA-Med | 医疗多模态模型 | Apache-2.0 |
| HuatuoGPT | 中文医疗大模型 | Apache-2.0 |
| DoctorGLM | 中文医疗对话模型 | Apache-2.0 |
| OpenBioLLM | 生物医学大模型 | Apache-2.0 |

### 224. 金融 AI 模型工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| FinGPT | 金融大语言模型 | MIT |
| FinBERT | 金融情感分析模型 | Apache-2.0 |
| FinRL | 金融强化学习框架 | MIT |
| FinNLP | 金融自然语言处理工具 | MIT |
| PIXIU | 金融大模型与基准 | MIT |
| FinanceBench | 金融问答基准工具 | MIT |
| FinMA | 金融大模型 | Apache-2.0 |

### 225. 法律 AI 模型工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| ChatLaw | 中文法律大模型 | Apache-2.0 |
| LawGPT | 中文法律大模型 | Apache-2.0 |
| DISC-LawLLM | 法律大模型 | Apache-2.0 |
| LexiLaw | 中文法律大模型 | Apache-2.0 |
| SaulLM | 法律语言模型 | Apache-2.0 |
| Lawyer LLaMA | 法律大模型 | Apache-2.0 |
| Legal-BERT | 法律预训练模型 | CC-BY-4.0 |

### 226. 教育 AI 模型工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| EduChat | 教育对话模型 | Apache-2.0 |
| SocraticLM | 苏格拉底式教学模型 | Apache-2.0 |
| MathTutor | 数学辅导模型 | MIT |
| DeepTutor | 智能辅导系统 | Apache-2.0 |
| Tutor-GPT | 辅导智能体工具 | MIT |
| SchoolGPT | 教育问答模型 | MIT |
| OpenTutorAI | 开源辅导系统 | MIT |

### 227. 农业 AI 工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| FarmVibes.AI | 农业 AI 工具集 | MIT |
| PlantVillage | 植物病害数据集与模型 | CC-BY-4.0 |
| DeepWeeds | 杂草识别数据集与模型 | Apache-2.0 |
| AgML | 农业机器学习工具 | Apache-2.0 |
| OpenAg | 开放农业技术平台 | MIT |
| CropDeep | 作物识别模型工具 | Apache-2.0 |
| AgriGPT | 农业大模型 | Apache-2.0 |

### 228. 气候与天气预报 AI

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| ClimaX | 气候基础模型 | MIT |
| GraphCast | 天气预报模型 | Apache-2.0 |
| Pangu-Weather | 天气预报模型 | BSD-3-Clause |
| FourCastNet | 天气预报模型 | MIT |
| WeatherNext | 天气预报图神经网络模型 | Apache-2.0 |
| WeatherBench | 天气预报基准工具 | Apache-2.0 |
| NeuralGCM | 神经大气环流模型 | Apache-2.0 |

### 229. 能源预测与电网 AI

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| pvlib | 光伏系统建模库 | BSD-3-Clause |
| Grid2Op | 电网运行强化学习平台 | MPL-2.0 |
| Solar Forecast Arbiter | 太阳能预测评估框架 | Apache-2.0 |
| OpenSTEF | 短期能源预测工具 | MPL-2.0 |
| Electricity Maps | 电力碳强度地图 | AGPL-3.0 |
| OpenGridGym | 电网强化学习环境 | MIT |
| PowerSimulations | 电力系统仿真工具 | BSD-3-Clause |

### 230. 智能交通信号控制

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| CityFlow | 交通仿真与信号控制 | Apache-2.0 |
| Flow | 交通强化学习框架 | MIT |
| LibSignal | 交通信号控制库 | Apache-2.0 |
| TLight | 交通信号控制研究工具 | MIT |
| PressLight | 压力驱动信号控制 | MIT |
| CoLight | 协作信号控制模型 | MIT |
| MPLight | 交通信号控制模型 | MIT |

### 231. 边缘计算与工业物联网

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| NASA Open MCT | 任务控制数据可视化 | Apache-2.0 |
| KubeEdge | 边缘容器编排平台 | Apache-2.0 |
| EdgeX Foundry | 边缘物联网平台 | Apache-2.0 |
| Eclipse Ditto | 数字孪生平台 | EPL-2.0 |
| Azure IoT Edge | 边缘物联网运行时 | MIT |
| AWS IoT Greengrass | 边缘物联网运行时 | Apache-2.0 |
| Eclipse Hono | 物联网设备连接平台 | EPL-2.0 |

### 232. 推荐系统框架补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| RecTools | 推荐系统工具库 | Apache-2.0 |
| Elliot | 推荐系统评估框架 | MIT |
| Recommenders | 推荐系统最佳实践库 | MIT |
| NVIDIA Merlin | 推荐系统框架 | Apache-2.0 |
| TensorFlow Recommenders | 推荐模型构建库 | Apache-2.0 |
| TorchRec | 推荐系统训练库 | BSD-3-Clause |
| DeepCTR | 点击率预测模型库 | Apache-2.0 |

### 233. 广告投放与变现工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Prebid.js | 头部竞价库 | Apache-2.0 |
| Prebid Server | 头部竞价服务器 | Apache-2.0 |
| Revive Adserver | 开源广告服务器 | GPL-2.0 |
| OpenRTB | 实时竞价协议规范 | Apache-2.0 |
| AdCP | 广告上下文协议 | Apache-2.0 |
| FLEDGE | 隐私广告 API 实现 | Apache-2.0 |
| Topics API | 隐私兴趣分类 API | Apache-2.0 |

### 234. 体育数据分析工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| socceraction | 足球事件数据分析 | MIT |
| kloppy | 足球追踪数据处理 | MIT |
| floodlight | 体育运动数据分析 | MIT |
| Roboflow Sports | 体育计算机视觉工具 | MIT |
| DataBall | 足球数据分析工具 | MIT |
| statsbombpy | StatsBomb 数据接口 | Apache-2.0 |
| mplsoccer | 足球数据可视化 | MIT |

### 235. 自然灾害监测与应急

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| OpenQuake Engine | 地震风险评估引擎 | AGPL-3.0 |
| CLIMADA | 气候灾害风险建模 | GPL-3.0 |
 | InaSAFE | 灾害影响评估工具 | GPL-3.0 |
| GeoNode | 地理空间数据平台 | GPL-3.0 |
| Sahana Eden | 人道主义应急管理平台 | MIT |
| Ushahidi | 危机信息众包平台 | AGPL-3.0 |
| OpenMapKit | 移动地图采集工具 | BSD-2-Clause |

### 236. 水资源与水利工程

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| EPA SWMM | 暴雨洪水管理模型 | 公共领域 |
| SUTRA | 地下水流与溶质运移模型 | 公共领域 |
| FloPy | MODFLOW Python 接口 | MIT |
| HydroMT | 水文模型构建工具 | MIT |
| pywatershed | 流域水文模拟框架 | BSD-3-Clause |
| Raven | 水文建模框架 | GPL-3.0 |
| mizuRoute | 河流汇流模型 | GPL-3.0 |

### 237. 遥感影像处理

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Orfeo ToolBox | 遥感影像处理库 | Apache-2.0 |
| ESA SNAP | 哨兵卫星数据处理平台 | GPL-3.0 |
| Raster Vision | 遥感影像深度学习框架 | Apache-2.0 |
| TorchGeo | 地理空间深度学习库 | MIT |
| Satpy | 卫星数据读取与处理库 | GPL-3.0 |
| FORCE | 陆地卫星数据处理引擎 | GPL-3.0 |
| ARCSI | 大气校正与云掩膜工具 | GPL-3.0 |

### 238. 极地与冰川科学

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| PISM | 平行冰盖模型 | GPL-3.0 |
| ISSM | 冰盖系统模型 | GPL-3.0 |
| OGGM | 开放全球冰川模型 | GPL-3.0 |
| icepack | 冰川有限元模拟库 | GPL-3.0 |
| GlaDS | 冰下水文模型 | GPL-3.0 |
| SICOPOLIS | 冰盖多热力学模型 | GPL-3.0 |
| Elmer/Ice | 冰流有限元求解器 | GPL-2.0 |

### 239. 音乐信息检索

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| librosa | 音频与音乐分析库 | ISC |
| Essentia | 音频分析与特征提取库 | AGPL-3.0 |
| aubio | 音频标注与节拍检测库 | GPL-3.0 |
| madmom | 音乐信号处理库 | BSD-2-Clause |
| pretty_midi | MIDI 数据处理库 | MIT |
| mir_eval | 音乐信息检索评估库 | MIT |
| CREPE | 单音高估计模型 | MIT |

### 240. 人体姿态估计

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| MediaPipe | 跨平台感知与姿态追踪框架 | Apache-2.0 |
| OpenPose | 人体姿态估计库 | GPL-3.0（源码可用） |
| MMPose | 姿态估计工具箱 | Apache-2.0 |
| AlphaPose | 多人姿态估计系统 | GPL-3.0 |
| ViTPose | 视觉变换器姿态模型 | Apache-2.0 |
| RTMPose | 实时姿态估计模型 | Apache-2.0 |
| DWPose | 全身姿态蒸馏模型 | Apache-2.0 |

### 241. 量子计算框架

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Qiskit | 量子电路开发框架 | Apache-2.0 |
| Cirq | 量子电路编程框架 | Apache-2.0 |
| PennyLane | 量子机器学习框架 | Apache-2.0 |
| Q# | 量子编程语言 | MIT |
| QuTiP | 量子系统模拟库 | BSD-3-Clause |
| Strawberry Fields | 光量子计算框架 | Apache-2.0 |
| ProjectQ | 量子编译框架 | Apache-2.0 |

### 242. 零知识证明工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| libsnark | zk-SNARK 证明库 | MIT |
| circom | 零知识电路语言 | GPL-3.0 |
| snarkjs | 零知识证明 JavaScript 库 | GPL-3.0 |
| halo2 | 递归零知识证明系统 | MIT/Apache-2.0 |
| arkworks | 零知识密码学 Rust 生态 | MIT/Apache-2.0 |
| gnark | Go 零知识证明库 | Apache-2.0 |
| bellman | zk-SNARK 电路库 | MIT/Apache-2.0 |

### 243. 生物医学信号处理

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| NeuroKit2 | 生理信号处理工具箱 | MIT |
| MNE-Python | 脑电与脑磁信号分析 | BSD-3-Clause |
| WFDB | 生理信号数据库工具 | MIT |
| BioSPPy | 生物信号处理库 | GPL-3.0 |
| HeartPy | 心率变异性分析库 | GPL-3.0 |
| pyHRV | 心率变异性工具箱 | GPL-3.0 |
| EEG-Pype | 脑电预处理流水线 | GPL-3.0 |

### 244. 脑机接口工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| BrainFlow | 生物信号采集库 | MIT |
| OpenBCI GUI | 脑电采集可视化界面 | MIT |
| LabStreamingLayer | 实验数据流同步系统 | MIT |
| MOABB | 脑机接口基准评测框架 | BSD-3-Clause |
| pyriemann | 黎曼几何脑信号分类库 | BSD-3-Clause |
| Timeflux | 实时生物信号处理框架 | MIT |
| BCI2000 | 脑机接口研究平台 | GPL-3.0 |

### 245. 射电天文与空间探测

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| CASA | 射电干涉数据处理软件 | GPL-2.0 |
| pyuvdata | 射电天文数据接口库 | BSD-3-Clause |
| AOFlagger | 射电干扰标记工具 | GPL-3.0 |
| WSClean | 射电干涉成像工具 | GPL-3.0 |
| SAOImage DS9 | 天文影像查看工具 | GPL-2.0 |
| Aladin | 天文巡天数据浏览器 | GPL-3.0 |
| TOPCAT | 天文表格分析工具 | GPL-2.0 |

### 246. 粒子加速器模拟

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Xsuite | 加速器束流动力学套件 | Apache-2.0 |
| pyAT | 加速器工具箱 Python 接口 | LGPL-3.0 |
| OCELOT | 自由电子激光模拟框架 | GPL-3.0 |
| MAD-NG | 加速器光学设计工具 | GPL-3.0 |
| SixTrack | 粒子跟踪模拟程序 | GPL-3.0 |
| RF-Track | 射频结构束流跟踪代码 | GPL-3.0 |
| elegant | 加速器模拟程序 | 源码可用 |

### 247. 核能与辐射模拟

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| OpenMC | 蒙特卡洛中子输运代码 | MIT |
| DagMC | CAD 几何蒙特卡洛工具 | BSD-3-Clause |
| OpenMOC | 中子输运特征线求解器 | MIT |
| Cardinal | 多物理场核工程模拟框架 | LGPL-2.1 |
| PHITS | 粒子与重离子输运代码 | 源码可用 |
| FLUKA | 粒子输运蒙特卡洛代码 | 源码可用 |
| Serpent | 反应堆物理蒙特卡洛代码 | 源码可用 |

### 248. 等离子体与聚变模拟

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| BOUT++ | 等离子体流体模拟框架 | LGPL-3.0 |
| Gkeyll | 动理学等离子体模拟框架 | MIT |
| WarpX | 粒子网格等离子体模拟代码 | BSD-3-Clause |
| PIConGPU | GPU 粒子网格模拟代码 | GPL-3.0 |
| Smilei | 粒子网格等离子体模拟代码 | GPL-3.0 |
| PlasmaPy | 等离子体物理 Python 库 | BSD-3-Clause |
| FreeGS | 托卡马克平衡求解器 | LGPL-3.0 |

### 249. 分子动力学模拟补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| OpenMM | 分子动力学模拟工具包 | MIT |
| HOOMD-blue | 粒子模拟工具包 | BSD-3-Clause |
| MDAnalysis | 分子动力学轨迹分析库 | GPL-2.0 |
| MDTraj | 分子轨迹分析库 | LGPL-2.1 |
| ParmEd | 分子拓扑参数处理库 | LGPL-3.0 |
| VMD | 分子可视化与分析程序 | 源码可用 |
| NAMD | 分子动力学模拟程序 | 源码可用 |

### 250. 基因组学分析补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| GATK | 基因组变异分析工具包 | BSD-3-Clause |
| BCFtools | 变异文件处理工具 | MIT |
| FreeBayes | 单倍型变异检测工具 | MIT |
| DeepVariant | 深度学习变异检测工具 | BSD-3-Clause |
| STAR | RNA 测序比对工具 | GPL-3.0 |
| HISAT2 | 基因组比对工具 | GPL-3.0 |
| Salmon | 转录本定量工具 | GPL-3.0 |

### 251. 蛋白质结构预测补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| ColabFold | 蛋白质结构预测流水线 | MIT |
| ESMFold | 蛋白质语言模型折叠工具 | MIT |
| OmegaFold | 单序列结构预测模型 | Apache-2.0 |
| RFdiffusion | 蛋白质扩散设计模型 | BSD-3-Clause |
| ProteinMPNN | 蛋白质序列设计模型 | MIT |
| Boltz | 生物分子结构预测模型 | MIT |
| Chai-1 | 分子结构预测模型 | Apache-2.0 |

### 252. 药物发现工具补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| AutoDock Vina | 分子对接程序 | Apache-2.0 |
| EquiBind | 等变图分子对接模型 | MIT |
| DiffDock | 扩散模型分子对接工具 | MIT |
| Pocket2Mol | 口袋条件分子生成模型 | MIT |
| REINVENT | 分子生成强化学习框架 | Apache-2.0 |
| GuacaMol | 分子生成基准框架 | MIT |
| DeepPurpose | 药物靶点相互作用预测库 | GPL-3.0 |

### 253. 单细胞组学分析

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Scanpy | 单细胞数据分析工具包 | BSD-3-Clause |
| Seurat | 单细胞基因组学工具包 | GPL-3.0 |
| scvi-tools | 单细胞深度生成模型库 | BSD-3-Clause |
| STARsolo | 单细胞转录组比对工具 | GPL-3.0 |
| kallisto | 伪比对转录定量工具 | BSD-2-Clause |
| alevin-fry | 单细胞定量处理工具 | GPL-3.0 |
| scran | 单细胞差异分析包 | GPL-3.0 |

### 254. 空间转录组学

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Squidpy | 空间单细胞分析框架 | BSD-3-Clause |
| SpatialData | 空间组学数据框架 | BSD-3-Clause |
| cell2location | 空间细胞类型定位模型 | MIT |
| Tangram | 空间转录组映射工具 | GPL-3.0 |
| RCTD | 空间转录组细胞类型分解 | GPL-3.0 |
| Stereoscope | 空间转录组概率模型 | MIT |
| BANKSY | 空间组学聚类算法 | GPL-3.0 |

### 255. 宏基因组学分析

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| QIIME 2 | 微生物组分析平台 | BSD-3-Clause |
| Kraken2 | 宏基因组分类工具 | MIT |
| MetaPhlAn | 微生物群落谱分析工具 | MIT |
| HUMAnN | 微生物功能谱分析工具 | MIT |
| MEGAHIT | 宏基因组组装工具 | GPL-3.0 |
| metaSPAdes | 宏基因组组装工具 | GPL-2.0 |
| CheckM | 基因组质量评估工具 | GPL-3.0 |

### 256. 系统生物学建模

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| COPASI | 生化网络模拟工具 | Artistic-2.0 |
| CellDesigner | 生物通路建模工具 | GPL-2.0 |
| Tellurium | 系统生物学建模环境 | Apache-2.0 |
| BioNetGen | 规则型生化建模工具 | GPL-3.0 |
| VCell | 细胞建模与模拟平台 | MIT |
| Morpheus | 多细胞系统建模环境 | BSD-3-Clause |
| PhysiCell | 多细胞物理模拟框架 | BSD-3-Clause |

### 257. 神经科学模拟

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| NEURON | 神经元模拟环境 | GPL-2.0 |
| Brian2 | 脉冲神经网络模拟器 | CeCILL |
| NEST | 神经网络模拟器 | GPL-2.0 |
| NetPyNE | 神经网络建模工具 | GPL-2.0 |
| Arbor | 多尺度神经模拟库 | BSD-3-Clause |
| GENESIS | 神经系统模拟器 | GPL-2.0 |
| TVB | 全脑模拟平台 | GPL-3.0 |

### 258. 演化与系统发育

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| IQ-TREE | 最大似然系统发育推断 | GPL-2.0 |
| RAxML-NG | 系统发育树推断工具 | AGPL-3.0 |
| BEAST2 | 贝叶斯演化分析平台 | LGPL-3.0 |
| MrBayes | 贝叶斯系统发育推断 | GPL-2.0 |
| MAFFT | 多序列比对程序 | BSD-3-Clause |
| MUSCLE | 多序列比对程序 | GPL-3.0 |
| PhyloPhlAn | 系统发育谱分析工具 | MIT |

### 259. 生态学与物种分布

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Wallace | 物种分布建模平台 | GPL-3.0 |
| biomod2 | 生物多样性建模包 | GPL-3.0 |
| dismo | 物种分布建模包 | GPL-3.0 |
| ENMeval | 生态位模型评估包 | GPL-3.0 |
| sdm | 物种分布建模框架 | GPL-3.0 |
| ecospat | 生态位分析工具包 | GPL-2.0 |
| RangeShiftR | 物种范围动态模拟包 | GPL-3.0 |

### 260. 流行病学建模

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| EpiModel | 传染病网络建模包 | GPL-3.0 |
| EpiNow2 | 疫情实时估计工具 | MIT |
| EpiEstim | 传染数估计工具 | GPL-2.0 |
| Covasim | 新冠疫情模拟模型 | MIT |
| Starsim | 疾病模拟框架 | MIT |
| EMOD | 流行病建模软件 | MIT |
| OpenABM-Covid19 | 智能体疫情模拟模型 | MIT |

### 261. 气候影响与能源系统模型

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| FaIR | 简化气候模式 | Apache-2.0 |
| Hector | 简化气候碳循环模型 | EPL-2.0 |
| GCAM | 全球变化评估模型 | ECL-2.0 |
| MESSAGEix | 能源系统优化框架 | Apache-2.0 |
| OSeMOSYS | 能源系统建模工具 | Apache-2.0 |
| Calliope | 能源系统建模框架 | Apache-2.0 |
| PyPSA-Eur | 欧洲能源系统模型 | GPL-3.0 |

### 262. 城市模拟与土地利用

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| UrbanSim | 城市土地利用模拟平台 | BSD-3-Clause |
| SLEUTH | 城市增长模拟模型 | GPL-3.0 |
| Dinamica EGO | 环境建模平台 | GPL-3.0 |
| MOLUSCE | 土地利用变化模拟插件 | GPL-2.0 |
| Landlab | 地表过程建模工具包 | MIT |
| City Energy Analyst | 城市能源分析工具 | MIT |
| urbs | 城市能源系统优化模型 | GPL-3.0 |

### 263. 洪水模拟工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| ANUGA | 洪水与海啸模拟模型 | GPL-2.0 |
| SFINCS | 快速洪水模拟模型 | GPL-3.0 |
| FloodAdapt | 洪水适应评估工具 | GPL-3.0 |
| CityCAT | 城市洪水模拟模型 | 源码可用 |
| LISFLOOD-FP | 洪泛区水力模型 | 源码可用 |
| HEC-RAS | 河流分析系统 | 源码可用 |
| iRIC | 河流模拟软件平台 | 源码可用 |

### 264. 野火模拟与管理

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Cell2Fire | 野火蔓延模拟模型 | MIT |
| WRF-Fire | 大气野火耦合模型 | 公共领域 |
| QUIC-Fire | 快速野火模拟模型 | 源码可用 |
| FlamMap | 火行为分析系统 | 源码可用 |
| FARSITE | 野火蔓延模拟系统 | 源码可用 |
| BehavePlus | 火行为预测系统 | 源码可用 |
| FireStation | 野火模拟平台 | MIT |

### 265. 空气质量与大气化学

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| CMAQ | 空气质量建模系统 | GPL-3.0 |
| WRF-Chem | 气象化学耦合模型 | 公共领域 |
| GEOS-Chem | 大气化学输运模型 | MIT |
| SMOKE | 排放处理系统 | GPL-3.0 |
| VERDI | 环境数据可视化工具 | GPL-3.0 |
| OpenAQ | 空气质量数据平台 | MIT |
| pyaerocom | 气溶胶模型评估工具 | GPL-3.0 |

### 266. 海洋生态与渔业模型

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Atlantis | 海洋生态系统模型 | GPL-3.0 |
| OSMOSE | 海洋生态系统模拟模型 | GPL-3.0 |
| Ichthyop | 鱼卵仔鱼输运模拟工具 | GPL-3.0 |
| OceanParcels | 海洋粒子追踪框架 | MIT |
| Stock Synthesis | 渔业资源评估模型 | GPL-3.0 |
| Ecopath with Ecosim | 生态系统建模软件 | 源码可用 |
| SEAPODYM | 金枪鱼种群动力学模型 | GPL-3.0 |

### 267. 土壤与地下水污染模拟

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| MT3D-USGS | 地下水溶质输运模型 | 公共领域 |
| RT3D | 地下水反应输运模型 | 公共领域 |
| PHT3D | 地下水反应输运模型 | GPL-3.0 |
| MIN3P | 多组分反应输运模型 | GPL-3.0 |
| CrunchFlow | 地球化学反应输运代码 | GPL-3.0 |
| TOUGH | 多相流与热输运模拟器 | 源码可用 |
| HYDRUS | 非饱和带水流模拟软件 | 源码可用 |

### 268. 噪声与声学模拟

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| NoiseModelling | 环境噪声建模工具 | GPL-3.0 |
| I-Simpa | 声学模拟平台 | GPL-3.0 |
| pyroomacoustics | 房间声学模拟库 | MIT |
| NoiseCapture | 噪声测量应用 | GPL-3.0 |
| AcouSTO | 声学边界元求解器 | GPL-3.0 |
| OpenPulse | 脉动噪声分析工具 | GPL-3.0 |
| Odeon | 房间声学模拟软件 | 源码可用 |

### 269. 照明设计与光环境

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Radiance | 建筑照明模拟系统 | 源码可用 |
| Honeybee | 建筑环境模拟插件 | AGPL-3.0 |
| Daysim | 日光模拟软件 | GPL-3.0 |
| LuxPy | 光度与色度计算库 | GPL-3.0 |
| Colour | 色彩科学 Python 库 | BSD-3-Clause |
| DIALux | 照明设计软件 | 源码可用 |
| Relux | 照明规划软件 | 源码可用 |

### 270. 废物管理与生命周期评估

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| openLCA | 生命周期评估软件 | MPL-2.0 |
| Brightway | 生命周期评估框架 | BSD-3-Clause |
| Activity Browser | 生命周期评估界面 | GPL-3.0 |
| premise | 前瞻生命周期数据库工具 | BSD-3-Clause |
| SwolfPy | 固体废物生命周期模型 | MIT |
| LandGEM | 填埋气排放模型 | 公共领域 |
| STAN | 物质流分析软件 | 源码可用 |

### 271. 食品数据与营养分析

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Open Food Facts | 食品产品数据库 | ODbL |
| FoodData Central | 食品成分数据库 | 公共领域 |
| TheMealDB | 食谱数据库 | 源码可用 |
| Cronometer | 营养追踪应用 | 源码可用 |
| Nutritionix | 营养数据接口 | 源码可用 |
| Edamam | 食谱与营养接口 | 源码可用 |
| Spoonacular | 食谱数据接口 | 源码可用 |

### 272. 食谱与厨房管理

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Tandoor Recipes | 食谱管理应用 | AGPL-3.0 |
| Mealie | 自托管食谱管理器 | AGPL-3.0 |
| Grocy | 家庭库存与食谱管理 | MIT |
| KitchenOwl | 购物清单与食谱应用 | GPL-3.0 |
| RecipeSage | 食谱管理应用 | AGPL-3.0 |
| Cooklang | 食谱标记语言 | MIT |
| Paprika | 食谱管理应用 | 源码可用 |

### 273. 园艺与植物养护

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Plant-it | 植物养护提醒应用 | GPL-3.0 |
| HortusFox | 植物管理应用 | MIT |
| Growstuff | 园艺社区与作物数据库 | AGPL-3.0 |
| Permapeople | 植物数据库与园艺规划 | GPL-3.0 |
| OpenPlant | 植物养护数据平台 | MIT |
| Garden Planner | 花园规划软件 | 源码可用 |
| Planta | 植物养护应用 | 源码可用 |

### 274. 宠物与兽医工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Animal Shelter Manager | 动物收容所管理系统 | GPL-3.0 |
| OpenVPMS | 兽医诊所管理系统 | GPL-3.0 |
| ShelterBuddy | 收容所管理软件 | 源码可用 |
| PetPoint | 动物收容管理软件 | 源码可用 |
| Vetspire | 兽医诊所软件 | 源码可用 |
| ezyVet | 兽医管理软件 | 源码可用 |
| PawTrack | 宠物追踪应用 | MIT |

### 275. 会议与活动管理

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Indico | 会议与活动管理平台 | MIT |
| Open Event | 活动管理平台 | GPL-3.0 |
| Eventyay | 活动管理平台 | GPL-3.0 |
| Alf.io | 活动票务系统 | GPL-3.0 |
| Hi.Events | 活动管理与票务平台 | AGPL-3.0 |
| Attendize | 活动票务平台 | MIT |
| Mobilizon | 联邦活动平台 | AGPL-3.0 |

### 276. 票务与场馆管理

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| pretix | 活动票务系统 | AGPL-3.0 |
| Quicket | 活动票务平台 | 源码可用 |
| Ticket Tailor | 票务平台 | 源码可用 |
| Fienta | 活动票务平台 | 源码可用 |
| SeatLayer | 选座票务系统 | 源码可用 |
| OpenTicket | 开源票务系统 | MIT |
| LibreBooking | 资源预约系统 | GPL-3.0 |

### 277. 酒店与民宿管理

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| QloApps | 酒店预订与管理系统 | OSL-3.0 |
| HotelDruid | 酒店管理软件 | AGPL-3.0 |
| Jomres | 住宿预订系统 | 源码可用 |
| Solidres | 酒店预订系统 | 源码可用 |
| VikBooking | 酒店预订系统 | 源码可用 |
| KWHotel | 酒店管理软件 | 源码可用 |
| Cloudbeds | 酒店管理平台 | 源码可用 |

### 278. 餐厅点单与外卖

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| TastyIgniter | 餐厅点单平台 | MIT |
| RestroPress | 餐厅点单插件 | GPL-3.0 |
| GloriaFood | 餐厅在线点单系统 | 源码可用 |
| UpMenu | 餐厅点单平台 | 源码可用 |
| Foodomaa | 外卖点单平台 | 源码可用 |
| MenuDrive | 餐厅点单系统 | 源码可用 |
| ChowNow | 餐厅点单平台 | 源码可用 |

### 279. 房地产与物业管理

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| OpenProperty | 房产管理工具 | MIT |
| PropertyMe | 物业管理软件 | 源码可用 |
| AppFolio | 物业管理平台 | 源码可用 |
| Buildium | 物业管理软件 | 源码可用 |
| Rent Manager | 租赁管理软件 | 源码可用 |
| DoorLoop | 物业管理软件 | 源码可用 |
| TenantCloud | 租赁管理平台 | 源码可用 |

### 280. 汽车与车队管理

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Fleetbase | 物流与车队管理平台 | AGPL-3.0 |
| LubeLogger | 车辆维护记录工具 | MIT |
| Fleetio | 车队管理软件 | 源码可用 |
| Samsara | 车队运营平台 | 源码可用 |
| Geotab | 车队远程信息平台 | 源码可用 |
| Verizon Connect | 车队管理平台 | 源码可用 |
| Simply Auto | 车辆保养记录应用 | 源码可用 |

### 281. 航空与航班数据

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| OpenSky Network | 航班监视数据网络 | 源码可用 |
| pyModeS | ADS-B 报文解码库 | GPL-3.0 |
| traffic | 航空交通数据分析库 | MIT |
| BlueSky | 空中交通模拟器 | GPL-3.0 |
| dump1090 | ADS-B 信号解码工具 | GPL-2.0 |
| tar1090 | ADS-B 地图界面 | GPL-3.0 |
| Flightradar24 | 航班追踪服务 | 源码可用 |

### 282. 船舶与海事工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| OpenCPN | 海图导航软件 | GPL-2.0 |
| Signal K | 船舶数据交换标准 | Apache-2.0 |
| AIS-catcher | AIS 信号接收工具 | GPL-3.0 |
| pyais | AIS 报文解码库 | MIT |
| OpenSeaMap | 开放海图项目 | ODbL |
| Freeboard-SK | 船舶仪表盘应用 | Apache-2.0 |
| AvNav | 船舶导航软件 | GPL-3.0 |

### 283. 铁路与轨道交通

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| OSRD | 铁路基础设施模拟工具 | LGPL-3.0 |
| OpenRailwayMap | 开放铁路地图 | ODbL |
| OpenTTD | 运输模拟游戏 | GPL-2.0 |
| Simutrans | 运输模拟游戏 | Artistic-1.0 |
| OpenBVE | 列车模拟器 | GPL-2.0 |
| SimRail | 列车模拟游戏 | 源码可用 |
| BVE Trainsim | 列车模拟器 | 源码可用 |

### 284. 公交与客运调度

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| OneBusAway | 公交实时信息平台 | Apache-2.0 |
| TransitClock | 公交到站预测系统 | GPL-3.0 |
| Conveyal Analysis | 交通可达性分析工具 | MIT |
| R5 | 多模式交通路由引擎 | MIT |
| GTFS Editor | GTFS 数据编辑工具 | MIT |
| OpenTransit | 公交数据平台 | MIT |
| TransSee | 公交追踪服务 | 源码可用 |

### 285. 充电桩与电动出行

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Open Charge Map | 充电站地图数据库 | ODbL |
| SteVe | 充电站管理系统 | GPL-3.0 |
| CitrineOS | 充电站管理平台 | Apache-2.0 |
| EVerest | 电动汽车充电软件栈 | Apache-2.0 |
| OCPI | 充电漫游协议 | CC-BY-4.0 |
| Monta | 电动汽车充电平台 | 源码可用 |
| ChargePoint | 充电网络平台 | 源码可用 |

### 286. 配送路径优化

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| VROOM | 车辆路径优化引擎 | BSD-2-Clause |
| jsprit | 车辆路径问题求解库 | LGPL-3.0 |
| OptaPlanner | 约束优化求解器 | Apache-2.0 |
| Timefold | 约束优化求解器 | Apache-2.0 |
| ALNS | 大邻域搜索框架 | MIT |
| PyVRP | 车辆路径问题求解器 | MIT |
| OR-Tools Routing | 路径优化模块 | Apache-2.0 |

### 287. 制造执行与生产计划

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| frePPLe | 生产计划与排程工具 | AGPL-3.0 |
| ERP5 | 企业资源计划系统 | GPL-3.0 |
| OpenMES | 制造执行系统 | GPL-3.0 |
| MRPeasy | 制造资源计划软件 | 源码可用 |
| Katana | 制造库存管理软件 | 源码可用 |
| Prodsmart | 制造执行平台 | 源码可用 |
| MachineMetrics | 制造数据平台 | 源码可用 |

### 288. 实验室信息管理

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| SENAITE | 实验室信息管理系统 | GPL-2.0 |
| OpenELIS | 实验室信息系统 | MPL-2.0 |
| Bika LIMS | 实验室信息管理系统 | GPL-2.0 |
| LabKey Server | 研究数据管理平台 | Apache-2.0 |
| openBIS | 实验室数据管理平台 | Apache-2.0 |
| Benchling | 生命科学研发平台 | 源码可用 |
| LabWare | 实验室信息管理系统 | 源码可用 |

### 289. 临床试验与研究数据

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| OpenClinica | 临床试验数据管理平台 | LGPL-2.1 |
| LibreClinica | 临床试验数据管理平台 | LGPL-2.1 |
| OpenEDC | 电子数据采集系统 | MIT |
| REDCap | 研究数据采集平台 | 源码可用 |
| Castor EDC | 临床试验数据平台 | 源码可用 |
| Medidata | 临床试验平台 | 源码可用 |
| Veeva Vault | 生命科学内容平台 | 源码可用 |

### 290. 放射治疗计划工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| matRad | 放射治疗计划工具包 | GPL-3.0 |
| OpenTPS | 质子治疗计划系统 | GPL-3.0 |
| Plastimatch | 医学影像配准工具 | BSD-3-Clause |
| SlicerRT | 放射治疗研究工具包 | BSD-3-Clause |
| TOPAS | 质子治疗蒙特卡洛模拟 | 源码可用 |
| GATE | 医学成像蒙特卡洛模拟 | LGPL-3.0 |
| RayStation | 放射治疗计划系统 | 源码可用 |

### 291. 基因变异注释与解读

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Ensembl VEP | 变异效应预测工具 | Apache-2.0 |
| SnpEff | 基因变异注释工具 | MIT |
| InterVar | 变异临床解读工具 | MIT |
| ClinVar | 临床变异数据库 | 公共领域 |
| ANNOVAR | 变异注释工具 | 源码可用 |
| VarSome | 变异解读平台 | 源码可用 |
| Franklin | 基因变异分析平台 | 源码可用 |

### 292. 蛋白质组学分析

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| FragPipe | 蛋白质组学分析平台 | MIT |
| DIA-NN | 数据非依赖采集分析工具 | 源码可用 |
| Skyline | 靶向蛋白质组学工具 | Apache-2.0 |
| OpenSWATH | 数据非依赖采集分析工具 | BSD-3-Clause |
| MaxQuant | 定量蛋白质组学软件 | 源码可用 |
| MSFragger | 质谱数据库搜索工具 | 源码可用 |
| Perseus | 蛋白质组学统计平台 | 源码可用 |

### 293. 代谢组学分析

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| MZmine | 质谱数据处理软件 | GPL-3.0 |
| XCMS | 代谢组学数据处理包 | GPL-2.0 |
| OpenMS | 质谱数据分析框架 | BSD-3-Clause |
| MetaboAnalyst | 代谢组学分析平台 | GPL-2.0 |
| GNPS | 分子网络分析平台 | MIT |
| MS-DIAL | 代谢组学数据分析软件 | LGPL-3.0 |
| El-MAVEN | 代谢组学分析软件 | GPL-3.0 |

### 294. 显微成像分析

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Fiji | 生物影像分析平台 | GPL-3.0 |
| CellProfiler | 细胞影像分析软件 | BSD-3-Clause |
| QuPath | 数字病理影像分析软件 | GPL-3.0 |
| napari | 多维影像查看器 | BSD-3-Clause |
| ilastik | 交互式影像分割工具 | GPL-2.0 |
| StarDist | 细胞核分割模型 | BSD-3-Clause |
| Cellpose | 细胞分割算法 | BSD-3-Clause |

### 295. 流式细胞分析

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| FlowKit | 流式细胞数据分析工具包 | MIT |
| Cytoflow | 流式细胞数据分析工具 | GPL-3.0 |
| FlowCal | 流式细胞校准工具 | MIT |
| flowCore | 流式细胞数据处理包 | Artistic-2.0 |
| openCyto | 流式细胞自动门控工具 | Artistic-2.0 |
| FCSalyzer | 流式细胞数据分析软件 | GPL-3.0 |
| FlowJo | 流式细胞分析软件 | 源码可用 |

### 296. 质谱成像分析

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| MSIClean | 质谱成像预处理包 | MIT |
| METASPACE | 质谱成像注释平台 | Apache-2.0 |
| pyimzML | 质谱成像数据解析库 | MIT |
| SpectralAnalysis | 质谱成像分析软件 | GPL-3.0 |
| SCiLS Lab | 质谱成像分析软件 | 源码可用 |
| Lipostar | 质谱成像分析软件 | 源码可用 |
| MSIReader | 质谱成像查看工具 | 源码可用 |

### 297. 核磁共振分析

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| nmrglue | 核磁共振数据处理库 | BSD-3-Clause |
| CCPNmr Analysis | 核磁共振分析软件 | LGPL-3.0 |
| NMRPy | 核磁共振数据处理库 | MIT |
| NMRPipe | 核磁共振数据处理系统 | 源码可用 |
| TopSpin | 核磁共振控制软件 | 源码可用 |
| Sparky | 核磁共振谱图分析软件 | 源码可用 |
| MestreNova | 核磁共振分析软件 | 源码可用 |

### 298. 晶体学与衍射分析

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| DIALS | 衍射数据处理工具包 | BSD-3-Clause |
| xia2 | 衍射数据自动处理系统 | BSD-3-Clause |
| pyFAI | 快速方位角积分库 | MIT |
| GSAS-II | 晶体结构精修软件 | 源码可用 |
| Phenix | 大分子晶体学软件 | 源码可用 |
| CCP4 | 蛋白质晶体学软件套件 | 源码可用 |
| FullProf | 粉末衍射精修软件 | 源码可用 |

### 299. 冷冻电镜处理

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| RELION | 冷冻电镜单颗粒分析软件 | GPL-2.0 |
| EMAN2 | 电镜图像处理软件 | BSD-3-Clause |
| cisTEM | 冷冻电镜处理软件 | Janelia |
| Scipion | 电镜图像处理框架 | GPL-3.0 |
| Warp | 冷冻电镜数据处理软件 | GPL-3.0 |
| Dynamo | 冷冻电镜断层分析软件 | 源码可用 |
| cryoSPARC | 冷冻电镜处理平台 | 源码可用 |

### 300. 仪器控制与实验自动化

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Micro-Manager | 显微镜控制软件 | BSD-3-Clause |
| OpenFlexure | 开源显微镜平台 | GPL-3.0 |
| ImSwitch | 显微镜控制框架 | GPL-3.0 |
| PyMoDAQ | 数据采集模块化框架 | MIT |
| Tango Controls | 分布式控制系统 | LGPL-3.0 |
| EPICS | 实验物理控制系统 | EPICS |
| Bluesky (NSLS-II) | 实验数据采集框架 | BSD-3-Clause |

### 301. 色谱分析

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| OpenChrom | 色谱数据分析软件 | EPL-1.0 |
| chromConverter | 色谱数据格式转换包 | MIT |
| eRah | 气相色谱质谱分析包 | GPL-3.0 |
| TargetSearch | 气相色谱质谱靶向分析包 | GPL-3.0 |
| ADAP | 色谱质谱峰检测工具 | MIT |
| Chromeleon | 色谱数据系统 | 源码可用 |
| Empower | 色谱数据软件 | 源码可用 |

### 302. 测序数据质控

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| FastQC | 测序数据质量评估工具 | GPL-3.0 |
| MultiQC | 生物信息报告聚合工具 | GPL-3.0 |
| fastp | 测序数据预处理工具 | MIT |
| Trim Galore | 测序接头修剪工具 | GPL-3.0 |
| Cutadapt | 测序接头去除工具 | MIT |
| Trimmomatic | 测序数据修剪工具 | GPL-3.0 |
| Qualimap | 比对数据质量评估工具 | GPL-3.0 |

### 303. 转录组定量

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| RSEM | 转录本丰度估计工具 | GPL-3.0 |
| HTSeq | 高通量测序计数框架 | GPL-3.0 |
| featureCounts | 基因读段计数工具 | GPL-3.0 |
| StringTie | 转录本组装与定量工具 | MIT |
| Cufflinks | 转录本组装工具 | BSL-1.0 |
| Sailfish | 转录本定量工具 | GPL-3.0 |
| tximport | 转录本定量导入包 | Artistic-2.0 |

### 304. 蛋白质结构可视化

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| PyMOL | 分子结构可视化软件 | 源码可用 |
| ChimeraX | 分子结构可视化软件 | 源码可用 |
| Mol* | 网页分子查看器 | MIT |
| NGL Viewer | 网页分子查看器 | MIT |
| Jmol | 分子结构查看器 | LGPL-2.0 |
| RasMol | 分子图形查看器 | GPL-2.0 |
| Coot | 大分子模型构建软件 | GPL-3.0 |

### 305. 分子对接补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| smina | 分子对接与打分工具 | Apache-2.0 |
| QuickVina | 快速分子对接工具 | Apache-2.0 |
| rDock | 分子对接程序 | LGPL-3.0 |
| PLANTS | 分子对接软件 | 源码可用 |
| GOLD | 分子对接软件 | 源码可用 |
| Glide | 分子对接软件 | 源码可用 |
| MOE | 分子建模环境 | 源码可用 |

### 306. 生物图像分析补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| ImageJ | 生物图像处理软件 | Public Domain |
| Icy | 生物图像分析平台 | GPL-3.0 |
| BioImageXD | 生物图像可视化软件 | GPL-2.0 |
| TrackMate | 细胞追踪插件 | GPL-3.0 |
| Mastodon (Fiji) | 大规模细胞追踪框架 | BSD-3-Clause |
| CellProfiler Analyst | 细胞表型分析工具 | BSD-3-Clause |
| QuPath Image Analysis | 病理图像分析扩展 | GPL-3.0 |

### 307. 差异表达分析

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| DESeq2 | RNA 测序差异表达包 | GPL-3.0 |
| edgeR | 差异表达分析包 | GPL-3.0 |
| limma | 微阵列与测序分析包 | GPL-3.0 |
| sleuth | 转录本差异分析工具 | MIT |
| Ballgown | 转录本差异表达包 | Artistic-2.0 |
| NOISeq | 差异表达分析包 | GPL-3.0 |
| EBSeq | 差异表达分析包 | Artistic-2.0 |

### 308. 单细胞分析补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Monocle3 | 单细胞轨迹分析包 | MIT |
| Slingshot | 单细胞谱系推断包 | Artistic-2.0 |
| tradeSeq | 单细胞轨迹差异表达包 | MIT |
| SoupX | 单细胞环境 RNA 去除包 | GPL-3.0 |
| DoubletFinder | 单细胞双细胞检测包 | GPL-3.0 |
| scDblFinder | 单细胞双细胞检测包 | MIT |
| CellChat | 细胞通讯分析包 | GPL-3.0 |

### 309. 基因组浏览器

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| IGV | 整合基因组查看器 | MIT |
| UCSC Genome Browser | 基因组浏览器 | 源码可用 |
| JBrowse | 网页基因组浏览器 | MIT |
| WashU Epigenome Browser | 表观基因组浏览器 | MIT |
| Dalliance | 网页基因组浏览器 | MIT |
| igv.js | 网页基因组查看器组件 | MIT |
| Gosling | 基因组可视化语法库 | MIT |

### 310. 表观基因组分析

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| MACS2 | ChIP 测序峰检测工具 | BSD-3-Clause |
| HOMER | 基序发现与 ChIP 分析工具 | GPL-3.0 |
| deepTools | 高通量测序可视化工具 | GPL-3.0 |
| ChIPseeker | ChIP 峰注释包 | Artistic-2.0 |
| DiffBind | ChIP 差异结合分析包 | Artistic-2.0 |
| methylKit | DNA 甲基化分析包 | Artistic-2.0 |
| Bismark | 亚硫酸氢盐测序比对工具 | GPL-3.0 |

### 311. 群体遗传学

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| PLINK | 全基因组关联分析工具 | GPL-3.0 |
| VCFtools | 变异文件处理工具 | LGPL-3.0 |
| ADMIXTURE | 群体结构分析工具 | 源码可用 |
| STRUCTURE | 群体结构分析软件 | 源码可用 |
| TreeMix | 群体分化与基因流推断工具 | GPL-3.0 |
| msprime | 祖先重组图模拟库 | GPL-3.0 |
| SLiM | 进化模拟框架 | GPL-3.0 |

### 312. 结构变异检测

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Manta | 结构变异检测工具 | GPL-3.0 |
| Delly | 结构变异检测工具 | GPL-3.0 |
| LUMPY | 结构变异检测框架 | MIT |
| GRIDSS | 结构变异检测工具 | GPL-3.0 |
| SvABA | 结构变异检测工具 | GPL-3.0 |
| Sniffles | 长读长结构变异检测工具 | MIT |
| cuteSV | 长读长结构变异检测工具 | MIT |

### 313. 基因组组装

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| SPAdes | 基因组组装工具 | GPL-2.0 |
| Canu | 长读长组装工具 | GPL-2.0 |
| Flye | 长读长组装工具 | GPL-2.0 |
| Hifiasm | HiFi 读长组装工具 | MIT |
| Velvet | 序列组装工具 | GPL-2.0 |
| ABySS | 基因组组装工具 | GPL-3.0 |
| SOAPdenovo | 基因组组装工具 | GPL-3.0 |

### 314. 序列比对工具补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Bowtie2 | 测序读段比对工具 | GPL-3.0 |
| minimap2 | 序列比对工具 | MIT |
| Subread | 读段比对与计数工具 | GPL-3.0 |
| TopHat | RNA 测序比对工具 | BSL-1.0 |
| BBMap | 序列比对工具集 | BSD-3-Clause |
| LAST | 序列比对工具 | GPL-3.0 |
| BLAT | 序列比对工具 | 源码可用 |

### 315. 宏基因组补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Centrifuge | 宏基因组分类工具 | GPL-3.0 |
| Kaiju | 宏基因组分类工具 | GPL-3.0 |
| CLARK | 宏基因组分类工具 | GPL-3.0 |
| MetaBAT2 | 宏基因组分箱工具 | BSD-3-Clause |
| MaxBin2 | 宏基因组分箱工具 | GPL-3.0 |
| CONCOCT | 宏基因组分箱工具 | BSD-3-Clause |
| DAS Tool | 分箱结果整合工具 | GPL-3.0 |

### 316. 基因注释工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Prokka | 原核基因组注释工具 | GPL-3.0 |
| Bakta | 细菌基因组注释工具 | GPL-3.0 |
| AUGUSTUS | 基因预测工具 | Artistic-2.0 |
| MAKER | 基因组注释流水线 | Artistic-2.0 |
| BRAKER | 基因组注释工具 | Artistic-2.0 |
| GeneMark | 基因预测工具 | 源码可用 |
| SNAP | 基因预测工具 | 源码可用 |

### 317. RNA 结构分析

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| ViennaRNA Package | RNA 二级结构预测包 | 源码可用 |
| RNAstructure | RNA 结构预测软件 | 源码可用 |
| CONTRAfold | RNA 二级结构预测工具 | GPL-3.0 |
| LinearFold | 线性时间 RNA 折叠工具 | MIT |
| EternaFold | RNA 二级结构预测工具 | MIT |
| RNAComposer | RNA 三维结构建模工具 | 源码可用 |
| SimRNA | RNA 结构模拟工具 | 源码可用 |

### 318. 蛋白质相互作用网络

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| STRING | 蛋白质相互作用数据库 | CC BY 4.0 |
| BioGRID | 蛋白质相互作用数据库 | MIT |
| IntAct | 分子相互作用数据库 | CC BY 4.0 |
| Cytoscape | 生物网络可视化平台 | LGPL-2.1 |
| igraph | 网络分析库 | GPL-2.0 |
| graph-tool | 网络分析库 | LGPL-3.0 |
| Gephi | 网络可视化软件 | CDDL-1.0 |

### 319. 代谢网络建模

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| COBRApy | 代谢约束建模库 | GPL-2.0 |
| Cameo | 代谢工程设计库 | Apache-2.0 |
| Escher | 代谢通路可视化工具 | MIT |
| MEMOTE | 代谢模型测试套件 | Apache-2.0 |
| CarveMe | 代谢模型重构工具 | GPL-3.0 |
| gapseq | 代谢通路预测工具 | GPL-3.0 |
| RAVEN (代谢模型) | 代谢模型重构工具箱 | GPL-3.0 |

### 320. 基因调控网络推断

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| SCENIC | 单细胞调控网络推断包 | GPL-3.0 |
| pySCENIC | 单细胞调控网络推断工具 | GPL-3.0 |
| GENIE3 | 基因调控网络推断包 | GPL-3.0 |
| GRNBoost2 | 基因调控网络推断工具 | GPL-3.0 |
| CellOracle | 基因调控网络模拟工具 | MIT |
| SCODE | 调控网络推断工具 | MIT |
| BEELINE | 调控网络推断基准框架 | MIT |

### 321. 免疫组库分析

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| MiXCR | 免疫组库测序分析工具 | 源码可用 |
| IgBLAST | 免疫球蛋白序列分析工具 | Public Domain |
| IMGT/V-QUEST | 免疫球蛋白序列分析工具 | 源码可用 |
| TRUST4 | T 细胞受体组装工具 | MIT |
| VDJPuzzle | B 细胞受体分析工具 | GPL-3.0 |
| pRESTO | 免疫组库数据处理工具集 | AGPL-3.0 |
| Change-O | 免疫组库谱系分析工具集 | AGPL-3.0 |

### 322. 病毒基因组分析

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Nextstrain | 病原体演化追踪平台 | AGPL-3.0 |
| Augur | 病原体系统发育分析工具集 | AGPL-3.0 |
| Pangolin | 新冠谱系判定工具 | GPL-3.0 |
| Nextclade | 病毒基因组质控与分型工具 | AGPL-3.0 |
| UShER | 病毒系统发育放置工具 | GPL-3.0 |
| TreeTime | 系统发育时间推断工具 | MIT |
| iVar | 病毒扩增子测序分析工具 | GPL-3.0 |

### 323. 抗菌耐药分析

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| AMRFinderPlus | 抗菌耐药基因检测工具 | Public Domain |
| ResFinder | 抗菌耐药基因检测工具 | Apache-2.0 |
| CARD | 抗菌耐药数据库 | 源码可用 |
| ABRicate | 耐药基因筛查工具 | GPL-3.0 |
| PointFinder | 耐药点突变检测工具 | Apache-2.0 |
| Mykrobe | 结核耐药预测工具 | MIT |
| TB-Profiler | 结核耐药谱分析工具 | GPL-3.0 |

### 324. 系统发育补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| FastTree | 近似最大似然系统发育工具 | GPL-2.0 |
| PhyML | 最大似然系统发育工具 | GPL-2.0 |
| ExaBayes | 贝叶斯系统发育工具 | GPL-3.0 |
| PhyloBayes | 贝叶斯系统发育工具 | GPL-3.0 |
| PAML | 分子演化分析包 | GPL-3.0 |
| HyPhy | 分子演化假设检验包 | MIT |
| RevBayes | 贝叶斯系统发育推断工具 | GPL-3.0 |

### 325. 基因编辑设计

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| CRISPick | CRISPR 向导 RNA 设计工具 | 源码可用 |
| CHOPCHOP | CRISPR 向导 RNA 设计工具 | MIT |
| CRISPOR | CRISPR 向导 RNA 设计工具 | GPL-3.0 |
| GuideScan | CRISPR 向导 RNA 设计工具 | GPL-3.0 |
| Cas-OFFinder | CRISPR 脱靶位点搜索工具 | GPL-3.0 |
| CRISPRitz | CRISPR 脱靶分析工具 | MIT |
| DeepCRISPR | CRISPR 活性预测框架 | MIT |

### 326. 合成生物学工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| SBOL | 合成生物学开放语言标准 | CC BY 4.0 |
| libSBOLj | SBOL Java 库 | Apache-2.0 |
| SynBioHub | 合成生物学设计仓库 | MIT |
| ICE | 生物部件注册平台 | BSD-3-Clause |
| Antha | 生物协议编程语言 | Apache-2.0 |
| TeselaGen | DNA 设计平台 | 源码可用 |
| Geneious | 序列分析软件 | 源码可用 |

### 327. 生物铸造厂自动化

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Opentrons | 液体处理机器人平台 | Apache-2.0 |
| PyLabRobot | 实验室自动化库 | MIT |
| SiLA2 | 实验室自动化标准 | MIT |
| LabOP | 实验室协议表示库 | Apache-2.0 |
| Aquarium | 实验室协议管理平台 | MIT |
| Strateos | 云实验室平台 | 源码可用 |
| Emerald Cloud Lab | 云实验室平台 | 源码可用 |

### 328. 蛋白质设计工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| ESM-IF | 逆折叠序列设计模型 | MIT |
| Chroma (Generate Biomedicines) | 蛋白质生成模型 | 源码可用 |
| ProteinGenerator | 蛋白质序列结构生成工具 | MIT |
| FrameDiff | 蛋白质骨架扩散模型 | MIT |
| DiffAb | 抗体序列结构设计模型 | MIT |
| AbDiffuser | 抗体设计扩散模型 | MIT |
| IgFold | 抗体结构预测模型 | MIT |

### 329. 抗体工程工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| ANARCI | 抗体序列编号工具 | BSD-3-Clause |
| AbNumber | 抗体序列编号库 | MIT |
| TAP | 抗体可开发性分析工具 | GPL-3.0 |
| CamSol | 蛋白质溶解度预测工具 | GPL-3.0 |
| NanoBodyBuilder2 | 纳米抗体结构预测工具 | GPL-3.0 |
| ImmuneBuilder | 免疫受体结构预测工具 | GPL-3.0 |
| DeepAb | 抗体结构预测模型 | MIT |

### 330. 酶工程工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| EnzymeML | 酶催化数据交换格式 | MIT |
| BRENDA | 酶信息数据库 | 源码可用 |
| SABIO-RK | 生化反应动力学数据库 | 源码可用 |
| EC-BLAST | 酶反应相似性搜索工具 | 源码可用 |
| ProSAR | 蛋白质序列活性分析工具 | 源码可用 |
| FireProt | 蛋白质稳定性设计工具 | GPL-3.0 |
| HotSpot Wizard | 酶工程设计工具 | 源码可用 |

### 331. 药物重定位与药物知识库

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| RepoDB | 药物重定位数据库 | CC BY 4.0 |
| DrugBank | 药物知识库 | 源码可用 |
| Open Targets | 药物靶点关联平台 | Apache-2.0 |
| ChEMBL | 生物活性分子数据库 | CC BY-SA 3.0 |
| DrugCentral | 药物信息资源 | CC BY 4.0 |
| SIDER | 药物副作用数据库 | 源码可用 |
| TWOSIDES | 药物相互作用副作用数据库 | 源码可用 |

### 332. 临床表型分析

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| HPO | 人类表型本体 | CC BY 4.0 |
| Monarch Initiative | 表型与疾病知识平台 | BSD-3-Clause |
| LIRICAL | 表型驱动变异优先级工具 | GPL-3.0 |
| Phenomizer | 表型疾病匹配工具 | GPL-3.0 |
| Orphanet | 罕见病知识库 | 源码可用 |
| DECIPHER | 基因组变异临床数据库 | 源码可用 |
| ClinGen | 临床基因组资源 | CC BY 4.0 |

### 333. 罕见病基因诊断

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Exomiser | 外显子组变异优先级工具 | GPL-3.0 |
| AMELIE | 罕见病候选基因工具 | 源码可用 |
| VarFish | 变异分析平台 | MIT |
| seqr | 罕见病变异分析平台 | MIT |
| Genomiser | 非编码变异优先级工具 | GPL-3.0 |
| Fabric Genomics | 基因组解读平台 | 源码可用 |
| Congenica | 临床基因组解读平台 | 源码可用 |

### 334. 癌症基因组学

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| cBioPortal | 癌症基因组数据平台 | AGPL-3.0 |
| OncoKB | 肿瘤变异知识库 | 源码可用 |
| CIViC | 癌症变异临床证据库 | CC0 |
| COSMIC | 体细胞突变数据库 | 源码可用 |
| Cancer Genome Interpreter | 癌症变异解读工具 | GPL-3.0 |
| PCGR | 个人癌症基因组报告工具 | MIT |
| OpenCRAVAT | 变异注释工具 | Apache-2.0 |

### 335. 肿瘤免疫微环境分析

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| MSIsensor | 微卫星不稳定性检测工具 | GPL-3.0 |
| MANTIS | 微卫星不稳定性检测工具 | GPL-3.0 |
| OptiType | HLA 分型工具 | BSD-3-Clause |
| Polysolver | HLA 分型工具 | 源码可用 |
| xCell | 细胞类型富集分析工具 | GPL-3.0 |
| CIBERSORTx | 免疫细胞反卷积工具 | 源码可用 |
| ESTIMATE | 肿瘤纯度估计包 | GPL-3.0 |

### 336. 液体活检与拷贝数分析

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| ichorCNA | 循环肿瘤 DNA 拷贝数工具 | MIT |
| Facets | 拷贝数与杂合性缺失工具 | GPL-3.0 |
| PureCN | 肿瘤纯度与拷贝数工具 | MIT |
| ASCAT | 等位基因特异拷贝数工具 | GPL-3.0 |
| ABSOLUTE | 肿瘤纯度与倍性工具 | 源码可用 |
| TITAN | 拷贝数克隆分析工具 | GPL-3.0 |
| HMMcopy | 拷贝数分析工具集 | GPL-3.0 |

### 337. 医学影像分割补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| nnU-Net | 自适应医学影像分割框架 | Apache-2.0 |
| TotalSegmentator | 全身 CT 分割工具 | Apache-2.0 |
| MedSAM | 医学影像基础分割模型 | Apache-2.0 |
| SAM-Med2D | 医学影像分割模型 | Apache-2.0 |
| MONAI Label | 医学影像交互标注工具 | Apache-2.0 |
| ITK-SNAP | 医学影像分割软件 | GPL-3.0 |
| MITK | 医学影像交互工具包 | BSD-3-Clause |

### 338. 放射组学

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| PyRadiomics | 放射组学特征提取库 | BSD-3-Clause |
| MIRP | 放射组学特征提取工具 | GPL-3.0 |
| SERA | 放射组学分析工具 | GPL-3.0 |
| RadCloud | 放射组学平台 | 源码可用 |
| LIFEx | 放射组学软件 | 源码可用 |
| IBEX | 放射组学软件 | 源码可用 |
| RaCaT | 放射组学特征工具 | MIT |

### 339. 病理图像分析补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| TIAToolbox | 病理图像分析工具箱 | MIT |
| HistomicsTK | 组织病理图像分析工具包 | Apache-2.0 |
| HoverNet | 细胞核分割分类模型 | MIT |
| CellViT | 细胞分割模型 | GPL-3.0 |
| PathML | 病理机器学习工具包 | GPL-3.0 |
| Slideflow | 病理深度学习框架 | GPL-3.0 |
| CLAM | 弱监督病理分类框架 | GPL-3.0 |

### 340. 医学自然语言处理

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| MedCAT | 医学概念标注工具 | MIT |
| cTAKES | 临床文本分析工具集 | Apache-2.0 |
| CLAMP | 临床语言标注工具 | 源码可用 |
| MedSpaCy | 临床自然语言处理库 | Apache-2.0 |
| scispaCy | 科学文本处理库 | Apache-2.0 |
| QuickUMLS | 医学概念匹配工具 | MIT |
| MetaMap | 医学概念映射工具 | 源码可用 |

### 341. 临床数据标准与互操作

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| FHIR | 医疗数据交换标准 | CC BY 4.0 |
| HAPI FHIR | FHIR Java 实现 | Apache-2.0 |
| HL7 FHIR Validator | FHIR 资源验证工具 | Apache-2.0 |
| SMART on FHIR | 医疗应用互操作框架 | Apache-2.0 |
| OMOP CDM | 观察性医疗数据模型 | Apache-2.0 |
| OHDSI | 观察性健康数据科学工具集 | Apache-2.0 |
| i2b2 | 临床数据仓库平台 | GPL-3.0 |

### 342. 数字健康与可穿戴

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Open mHealth | 移动健康数据标准 | Apache-2.0 |
| RADAR-base | 远程健康监测平台 | Apache-2.0 |
| Beiwe | 数字表型研究平台 | MIT |
| Empatica | 可穿戴生理监测平台 | 源码可用 |
| Apple HealthKit | 健康数据框架 | 源码可用 |
| Google Fit | 健康数据平台 | 源码可用 |
| OpenAPS | 人工胰腺系统 | MIT |

### 343. 脑影像分析

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| FSL | 脑影像分析库 | 源码可用 |
| FreeSurfer | 脑结构分析软件 | 源码可用 |
| SPM | 统计参数映射工具箱 | GPL-2.0 |
| AFNI | 功能神经影像分析软件 | GPL-2.0 |
| ANTs | 医学影像配准工具 | Apache-2.0 |
| MRtrix3 | 扩散磁共振分析工具 | MPL-2.0 |
| BrainSuite | 脑影像分析软件 | GPL-2.0 |

### 344. 睡眠与生理信号分析

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| YASA | 睡眠分析工具箱 | BSD-3-Clause |
| Luna | 睡眠脑电分析工具 | GPL-3.0 |
| Visbrain | 脑信号可视化工具 | BSD-3-Clause |
| EDFbrowser | 生理信号查看器 | GPL-3.0 |
| SigViewer | 生物信号查看器 | GPL-3.0 |
| Brainstorm | 脑电分析平台 | GPL-3.0 |
| EEGLAB | 脑电分析工具箱 | BSD-2-Clause |

### 345. 康复与运动分析

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| OpenSim | 肌肉骨骼建模仿真软件 | Apache-2.0 |
| OpenCap | 无标记运动捕捉平台 | MIT |
| Pose2Sim | 姿态估计运动学工具 | BSD-3-Clause |
| Sports2D | 二维运动分析工具 | BSD-3-Clause |
| pyCGM2 | 步态分析库 | GPL-3.0 |
| BTK | 生物力学工具包 | LGPL-3.0 |
| Mokka | 运动捕捉数据查看器 | GPL-3.0 |

### 346. 医学机器人

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| da Vinci Research Kit | 手术机器人研究平台 | MIT |
| AMBF | 异步多体仿真框架 | MIT |
| SOFA Framework | 医学仿真框架 | LGPL-2.1 |
| iMSTK | 交互式医学仿真工具包 | Apache-2.0 |
| CHAI3D | 力触觉渲染框架 | BSD-3-Clause |
| Raven II | 手术机器人平台 | GPL-3.0 |
| SurRoL | 手术机器人强化学习平台 | MIT |

### 347. 牙科与口腔医学

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| DentalSegmentator | 牙科影像分割工具 | MIT |
| SlicerDental | 牙科影像分析扩展 | BSD-3-Clause |
| Open Dental | 牙科诊所管理软件 | GPL-2.0 |
| Dentrix | 牙科诊所管理软件 | 源码可用 |
| Curve Dental | 云牙科管理平台 | 源码可用 |
| Planmeca Romexis | 牙科影像软件 | 源码可用 |
| exocad | 牙科 CAD 软件 | 源码可用 |

### 348. 眼科影像分析

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| AutoMorph | 视网膜血管分析工具 | MIT |
| OCTolyzer | 眼科 OCT 分析工具 | MIT |
| Eye2Gene | 眼病基因诊断工具 | MIT |
| DeepEye | 眼科影像分析工具 | MIT |
| FundusScope | 眼底影像分析工具 | MIT |
| RetiZero | 视网膜基础模型 | MIT |
| OphthaNet | 眼科影像模型 | MIT |

### 349. 心血管影像分析

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Segment | 心脏磁共振分析软件 | 源码可用 |
| Circle CVI | 心脏磁共振分析软件 | 源码可用 |
| QAngio | 冠脉造影定量分析软件 | 源码可用 |
| Medis Suite | 心血管影像分析平台 | 源码可用 |
| cvi42 | 心脏磁共振分析软件 | 源码可用 |
| VMTK | 血管建模工具包 | BSD-3-Clause |
| SimVascular | 心血管建模仿真平台 | BSD-3-Clause |

### 350. 骨科与生物力学补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| AnyBody Modeling System | 肌肉骨骼建模软件 | 源码可用 |
| ArtiSynth | 生物力学建模平台 | GPL-3.0 |
| FEBio Studio | 有限元建模软件 | MIT |
| OpenSim Creator | 肌肉骨骼模型编辑器 | Apache-2.0 |
| SCONE | 预测仿真优化工具 | Apache-2.0 |
| Hyfydy | 肌肉骨骼仿真引擎 | 源码可用 |
| CEINMS | 神经肌肉骨骼建模工具箱 | GPL-3.0 |

### 351. 皮肤科影像分析

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| ISIC Archive | 皮肤镜影像档案 | CC BY 4.0 |
| DermEngine | 皮肤科影像平台 | 源码可用 |
| DermaVision | 皮肤病变分析工具 | MIT |
| SkinVision | 皮肤病变筛查应用 | 源码可用 |
| MoleMapper | 痣监测研究应用 | MIT |
| HAM10000 | 皮肤镜影像数据集 | CC BY-NC 4.0 |
| Derm7pt | 皮肤病变数据集 | CC BY 4.0 |

### 352. 内窥镜与手术视频分析

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| EndoVis | 内窥镜视觉挑战平台 | CC BY 4.0 |
| Cholec80 | 腹腔镜手术视频数据集 | 源码可用 |
| HeiChole | 手术视频数据集 | CC BY 4.0 |
| SurgicalDataScience | 手术数据科学平台 | MIT |
| EndoSLAM | 内窥镜同步定位数据集 | CC BY 4.0 |
| ColonSegNet | 结肠镜息肉分割模型 | MIT |
| Kvasir-SEG | 息肉分割数据集 | CC BY 4.0 |

### 353. 超声影像分析

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| UltraSound ToolKit | 超声影像处理库 | GPL-3.0 |
| PLUS Toolkit | 影像引导干预工具包 | BSD-3-Clause |
| SlicerIGT | 影像引导治疗扩展 | BSD-3-Clause |
| OpenIGTLink | 影像引导治疗通信协议 | BSD-3-Clause |
| MUST | 超声仿真工具箱 | GPL-3.0 |
| Field II | 超声场仿真程序 | 源码可用 |
| k-Wave | 声波仿真工具箱 | LGPL-3.0 |

### 354. 麻醉与重症监护数据

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| VitalDB | 手术生命体征数据集 | CC BY 4.0 |
| MIMIC-IV | 重症监护数据库 | 源码可用 |
| eICU Collaborative Research Database | 重症监护数据库 | 源码可用 |
| OpenICE | 医疗设备互操作平台 | Apache-2.0 |
| MD PnP | 医疗设备即插即用框架 | Apache-2.0 |
| VitalRecorder | 生命体征记录软件 | MIT |
| PhysioNet | 生理信号资源平台 | ODbL |

### 355. 儿科与新生儿工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| PediTools | 儿科临床计算工具 | MIT |
| WHO Anthro | 儿童生长评估软件 | 源码可用 |
| CDC Growth Charts | 儿童生长曲线工具 | Public Domain |
| NeoFax | 新生儿药物参考 | 源码可用 |
| Lexicomp | 药物信息参考 | 源码可用 |
| Harriet Lane Handbook | 儿科临床手册 | 源码可用 |
| CHOP Clinical Pathways | 儿科临床路径 | CC BY 4.0 |

### 356. 精神健康数字工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Woebot | 心理健康对话机器人 | 源码可用 |
| Wysa | 心理健康对话应用 | 源码可用 |
| MindDoc | 情绪追踪应用 | 源码可用 |
| Daylio | 情绪日记应用 | 源码可用 |
| Bearable | 症状与情绪追踪应用 | 源码可用 |
| PTSD Coach | 创伤后应激自助应用 | Public Domain |
| CBT-i Coach | 失眠认知行为治疗应用 | Public Domain |

### 357. 营养与饮食管理补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| MyFitnessPal | 饮食与运动记录应用 | 源码可用 |
| Lose It! | 热量记录应用 | 源码可用 |
| Yazio | 饮食记录应用 | 源码可用 |
| FatSecret | 营养数据库平台 | 源码可用 |
| Nutrium | 营养师管理软件 | 源码可用 |
| Eat This Much | 膳食计划工具 | 源码可用 |
| Fooducate | 食品营养评分应用 | 源码可用 |

### 358. 听力与言语康复

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Praat | 语音分析软件 | GPL-3.0 |
| VoiceLab | 语音分析工具 | MIT |
| VoiceSauce | 语音声学分析工具 | GPL-3.0 |
| Snack Sound Toolkit | 语音处理工具包 | BSD-3-Clause |
| Auditory Modelling Toolbox | 听觉模型工具箱 | GPL-3.0 |
| LARYNX | 喉部影像分析工具 | MIT |
| Speech Filing System | 言语处理系统 | 源码可用 |

### 359. 辅助沟通与无障碍补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Cboard | 辅助沟通应用 | GPL-3.0 |
| AsTeRICS | 辅助技术框架 | GPL-3.0 |
| Grid 3 | 辅助沟通软件 | 源码可用 |
| Tobii Dynavox | 眼动辅助沟通平台 | 源码可用 |
| Proloquo2Go | 辅助沟通应用 | 源码可用 |
| Talkitt | 言语障碍沟通应用 | 源码可用 |
| Verbally | 文字转语音沟通应用 | 源码可用 |

### 360. 远程医疗平台

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| OpenTeleHealth | 远程健康平台 | Apache-2.0 |
| Doxy.me | 远程医疗视频平台 | 源码可用 |
| Teladoc | 远程医疗平台 | 源码可用 |
| Amwell | 远程医疗平台 | 源码可用 |
| SimplePractice | 诊所管理与远程医疗平台 | 源码可用 |
| Doctolib | 医疗预约平台 | 源码可用 |
| Zocdoc | 医疗预约平台 | 源码可用 |

### 361. 在线课程创作

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Teachable | 在线课程平台 | 源码可用 |
| Thinkific | 在线课程平台 | 源码可用 |
| Kajabi | 在线课程与营销平台 | 源码可用 |
| LearnDash | WordPress 学习管理插件 | 源码可用 |
| Tutor LMS | WordPress 学习管理插件 | GPL-3.0 |
| LifterLMS | WordPress 学习管理插件 | GPL-3.0 |
| Sensei LMS | WordPress 学习管理插件 | GPL-2.0 |

### 362. 语言学习应用

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Duolingo | 语言学习应用 | 源码可用 |
| Memrise | 语言学习应用 | 源码可用 |
| Babbel | 语言学习应用 | 源码可用 |
| Busuu | 语言学习应用 | 源码可用 |
| HelloTalk | 语言交换应用 | 源码可用 |
| Tandem | 语言交换应用 | 源码可用 |
| LingQ | 语言学习平台 | 源码可用 |

### 363. 数学教育工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| GeoGebra | 动态数学软件 | 源码可用 |
| Desmos | 在线图形计算器 | 源码可用 |
| Wolfram Alpha | 计算知识引擎 | 源码可用 |
| Khan Academy | 在线学习平台 | MIT |
| Photomath | 数学解题应用 | 源码可用 |
| Symbolab | 数学求解工具 | 源码可用 |
| Brilliant | 互动学习平台 | 源码可用 |

### 364. 编程教育平台

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| freeCodeCamp | 编程学习平台 | BSD-3-Clause |
| Codecademy | 编程学习平台 | 源码可用 |
| LeetCode | 编程刷题平台 | 源码可用 |
| HackerRank | 编程测评平台 | 源码可用 |
| Exercism | 编程练习平台 | AGPL-3.0 |
| Codewars | 编程挑战平台 | 源码可用 |
| Scratch | 图形化编程平台 | GPL-2.0 |

### 365. 考试与测评系统

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| TAO Testing | 测评平台 | GPL-2.0 |
| Inspera | 数字考试平台 | 源码可用 |
| Proctorio | 在线监考软件 | 源码可用 |
| Honorlock | 在线监考软件 | 源码可用 |
| ExamSoft | 数字考试平台 | 源码可用 |
| Gradescope | 作业评分平台 | 源码可用 |
| PrairieLearn | 在线测评学习平台 | MIT |

### 366. 图书馆与学术资源

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Open Library | 开放图书目录 | AGPL-3.0 |
| Project Gutenberg | 公版电子书库 | Public Domain |
| Internet Archive | 数字档案馆 | AGPL-3.0 |
| HathiTrust | 数字图书馆 | CC BY 4.0 |
| WorldCat | 全球图书馆目录 | 源码可用 |
| JSTOR | 学术期刊档案 | 源码可用 |
| Semantic Scholar | 学术搜索引擎 | ODC-BY |

### 367. 学术写作与引用管理

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Zotero | 文献管理工具 | AGPL-3.0 |
| Mendeley | 文献管理工具 | 源码可用 |
| EndNote | 文献管理软件 | 源码可用 |
| JabRef | BibTeX 文献管理工具 | MIT |
| Paperpile | 文献管理工具 | 源码可用 |
| Citavi | 文献管理软件 | 源码可用 |
| BibDesk | BibTeX 文献管理工具 | BSD-3-Clause |

### 368. 科研数据管理

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Dataverse | 科研数据仓库平台 | Apache-2.0 |
| CKAN | 开放数据门户平台 | AGPL-3.0 |
| Figshare | 科研数据共享平台 | 源码可用 |
| Zenodo | 科研数据仓库 | GPL-3.0 |
| Dryad | 科研数据仓库 | CC0 |
| OSF | 开放科学项目平台 | Apache-2.0 |
| DataONE | 地球科学数据网络 | Apache-2.0 |

### 369. 实验室电子记录本

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| eLabFTW | 电子实验记录本 | AGPL-3.0 |
| LabArchives | 电子实验记录本 | 源码可用 |
| RSpace | 电子实验记录本 | 源码可用 |
| SciNote | 电子实验记录本 | MPL-2.0 |
| LabCollector | 实验室信息管理软件 | 源码可用 |
| Labfolder | 电子实验记录本 | 源码可用 |
| Benchling Notebook | 电子实验记录本 | 源码可用 |

### 370. 科研写作协作平台

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Overleaf | 在线 LaTeX 编辑器 | AGPL-3.0 |
| Authorea | 学术写作平台 | 源码可用 |
| Manubot | 学术稿件自动化工具 | BSD-3-Clause |
| Jupyter Book | 计算型书籍工具 | BSD-3-Clause |
| Quarto | 科学出版系统 | MIT |
| R Markdown | 动态文档工具 | GPL-3.0 |
| Curvenote | 科学写作平台 | MIT |

### 371. 文献计量分析

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| bibliometrix | 文献计量分析包 | GPL-3.0 |
| VOSviewer | 文献计量可视化工具 | GPL-3.0 |
| CiteSpace | 科学计量可视化工具 | 源码可用 |
| Litmaps | 文献地图工具 | 源码可用 |
| Connected Papers | 文献关联图工具 | 源码可用 |
| Research Rabbit | 文献发现工具 | 源码可用 |
| OpenAlex | 学术知识图谱 | CC0 |

### 372. 开放科学基础设施

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| OpenAIRE | 开放科学基础设施 | Apache-2.0 |
| CORE | 开放获取文献聚合平台 | Apache-2.0 |
| Unpaywall | 开放获取文献查找工具 | MIT |
| Crossref | 学术元数据注册机构 | CC0 |
| ORCID | 研究者标识系统 | CC0 |
| ROR | 研究机构注册系统 | CC0 |
| DOAJ | 开放获取期刊目录 | CC BY-SA 4.0 |

### 373. 科研预印本平台

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| arXiv | 预印本服务器 | CC BY 4.0 |
| bioRxiv | 生物学预印本服务器 | CC BY 4.0 |
| medRxiv | 医学预印本服务器 | CC BY 4.0 |
| ChemRxiv | 化学预印本服务器 | CC BY 4.0 |
| PsyArXiv | 心理学预印本服务器 | CC BY 4.0 |
| SocArXiv | 社会科学预印本服务器 | CC BY 4.0 |
| SSRN | 社会科学研究网络 | 源码可用 |

### 374. 同行评审工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| OpenReview | 开放同行评审平台 | Apache-2.0 |
| Peer Community In | 同行评审推荐平台 | CC BY 4.0 |
| PREreview | 预印本评审平台 | MIT |
| Hypothesis | 网页标注工具 | BSD-2-Clause |
| PubPeer | 出版后同行评审平台 | 源码可用 |
| Review Commons | 期刊无关同行评审平台 | CC BY 4.0 |
| Sciety | 预印本评审聚合平台 | MIT |

### 375. 科研基金与项目管理

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| GrantForward | 基金机会搜索平台 | 源码可用 |
| Pivot-RP | 基金机会数据库 | 源码可用 |
| InfoEd | 科研管理软件 | 源码可用 |
| Cayuse | 科研管理软件 | 源码可用 |
| Researchfish | 科研影响追踪平台 | 源码可用 |
| Dimensions | 科研信息平台 | 源码可用 |
| Lens.org | 专利与学术文献平台 | CC BY 4.0 |

### 376. 研究伦理与合规

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| CITI Program | 研究伦理培训平台 | 源码可用 |
| IRBManager | 伦理审查管理软件 | 源码可用 |
| Kuali Research | 科研管理软件 | 源码可用 |
| Huron Research Suite | 科研管理软件 | 源码可用 |
| TOP Guidelines | 开放科学透明度指南 | CC BY 4.0 |
| COPE | 出版伦理委员会资源 | CC BY 4.0 |
| STM Integrity Hub | 出版诚信工具平台 | 源码可用 |

### 377. 科研可重复性工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| ReproZip | 可重复性打包工具 | MIT |
| Code Ocean | 可重复计算平台 | 源码可用 |
| Binder | 代码仓库交互环境工具 | BSD-3-Clause |
| Whole Tale | 可重复研究平台 | Apache-2.0 |
| Renku | 可重复数据科学平台 | Apache-2.0 |
| Gigantum | 可重复研究平台 | 源码可用 |
| Codecheck | 代码复现核查流程 | CC BY 4.0 |

### 378. 学术会议管理

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| HotCRP | 会议投稿评审系统 | MIT |
| EasyChair | 会议管理系统 | 源码可用 |
| Microsoft CMT | 会议管理系统 | 源码可用 |
| ConfTool | 会议管理系统 | 源码可用 |
| pretalx | 会议日程管理工具 | Apache-2.0 |
| Sched | 活动日程平台 | 源码可用 |
| Whova | 会议活动平台 | 源码可用 |

### 379. 学术期刊出版系统

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Open Journal Systems | 开源期刊出版管理系统 | GPL-3.0 |
| Janeway | 开源期刊出版平台 | AGPL-3.0 |
| Kotahi | 开源出版与评审平台 | MIT |
| Scholastica | 期刊投稿与出版平台 | 源码可用 |
| Editorial Manager | 期刊投稿评审系统 | 源码可用 |
| ScholarOne | 期刊投稿评审系统 | 源码可用 |
| BenchPress | 期刊投稿评审系统 | 源码可用 |

### 380. 学术搜索引擎补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Elicit | AI 学术文献搜索助手 | 源码可用 |
| Consensus | AI 学术问答搜索引擎 | 源码可用 |
| scite | 引文上下文分析平台 | 源码可用 |
| Scinapse | 学术论文搜索引擎 | 源码可用 |
| BASE | 学术资源聚合搜索引擎 | 源码可用 |
| Paperity | 开放获取论文聚合平台 | 源码可用 |
| AMiner | 学者与论文数据挖掘平台 | 源码可用 |

### 381. 研究数据仓储补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Mendeley Data | 研究数据仓储平台 | CC BY 4.0 |
| PANGAEA | 地球环境数据仓储 | CC BY 4.0 |
| European Nucleotide Archive | 核酸序列数据仓储 | CC BY 4.0 |
| Gene Expression Omnibus | 基因表达数据仓储 | CC BY 4.0 |
| ArrayExpress | 功能基因组学数据仓储 | CC BY 4.0 |
| Protein Data Bank | 蛋白质结构数据仓储 | CC0-1.0 |
| ICPSR | 社会科学数据仓储 | 源码可用 |

### 382. 实验室协作管理补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| protocols.io | 实验方案共享平台 | 源码可用 |
| Labstep | 实验室电子记录本平台 | 源码可用 |
| Hivebench | 实验室管理平台 | 源码可用 |
| Quartzy | 实验室库存管理平台 | 源码可用 |
| Labguru | 实验室管理平台 | 源码可用 |
| SciNote Premium | 实验室电子记录本平台 | 源码可用 |
| eLabJournal | 实验室电子记录本平台 | 源码可用 |

### 383. 统计软件补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| SPSS | 统计分析软件 | 源码可用 |
| Stata | 统计分析软件 | 源码可用 |
| SAS | 统计分析软件 | 源码可用 |
| Minitab | 统计分析软件 | 源码可用 |
| JMP | 统计分析软件 | 源码可用 |
| OriginPro | 数据分析与绘图软件 | 源码可用 |
| GraphPad Prism | 统计分析与绘图软件 | 源码可用 |

### 384. 质性研究工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| NVivo | 质性数据分析软件 | 源码可用 |
| ATLAS.ti | 质性数据分析软件 | 源码可用 |
| MAXQDA | 质性数据分析软件 | 源码可用 |
| Dedoose | 质性与混合方法分析平台 | 源码可用 |
| Taguette | 开源质性标注工具 | BSD-3-Clause |
| QualCoder | 开源质性数据分析工具 | GPL-3.0 |
| RQDA | R 质性数据分析包 | GPL-3.0 |

### 385. 问卷调查工具补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| LimeSurvey | 开源在线问卷调查工具 | GPL-2.0 |
| Qualtrics | 在线问卷调查平台 | 源码可用 |
| SurveyMonkey | 在线问卷调查平台 | 源码可用 |
| Typeform | 在线表单与问卷平台 | 源码可用 |
| Google Forms | 在线表单与问卷工具 | 源码可用 |
| Microsoft Forms | 在线表单与问卷工具 | 源码可用 |
| KoboToolbox | 人道主义数据收集工具 | AGPL-3.0 |

### 386. 社会科学数据分析

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| PSPP | 开源统计分析软件 | GPL-3.0 |
| JASP | 开源统计分析软件 | AGPL-3.0 |
| jamovi | 开源统计分析软件 | AGPL-3.0 |
| Gretl | 开源计量经济学软件 | GPL-3.0 |
| EViews | 计量经济学分析软件 | 源码可用 |
| SPSS Amos | 结构方程建模软件 | 源码可用 |
| Mplus | 潜变量建模软件 | 源码可用 |

### 387. 结构方程与心理测量

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| lavaan | R 结构方程建模包 | GPL-2.0 |
| OpenMx | 结构方程建模框架 | Apache-2.0 |
| semTools | R 结构方程工具包 | GPL-3.0 |
| mirt | R 项目反应理论包 | GPL-3.0 |
| psych (R) | R 心理测量分析包 | GPL-2.0 |
| TAM | R 项目反应理论包 | GPL-2.0 |
| ltm | R 潜特质建模包 | GPL-3.0 |

### 388. 文本挖掘与内容分析补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| KH Coder | 文本挖掘与内容分析工具 | GPL-3.0 |
| Voyant Tools | 在线文本分析工具 | GPL-3.0 |
| Leximancer | 文本分析软件 | 源码可用 |
| LIWC | 语言心理分析软件 | 源码可用 |
| AntConc | 语料库分析工具 | 源码可用 |
| WordStat | 文本分析软件 | 源码可用 |
| InfraNodus | 文本网络分析平台 | 源码可用 |

### 389. 社会网络分析补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| NodeXL | 社会网络分析工具 | 源码可用 |
| Pajek | 大型网络分析工具 | 源码可用 |
| UCINET | 社会网络分析软件 | 源码可用 |
| ORA | 组织风险分析工具 | 源码可用 |
| Visone | 社会网络可视化工具 | 源码可用 |
| Tulip | 图可视化与分析框架 | LGPL-3.0 |
| SocNetV | 社会网络分析工具 | GPL-3.0 |

### 390. 地理统计与空间分析补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| GeoDa | 空间数据分析工具 | GPL-3.0 |
| ArcGIS Pro | 地理信息系统软件 | 源码可用 |
| CrimeStat | 犯罪空间统计工具 | 源码可用 |
| SaTScan | 空间扫描统计工具 | 源码可用 |
| spdep | R 空间依赖分析包 | GPL-2.0 |
| GWmodel | R 地理加权模型包 | GPL-3.0 |
| gstat | R 地统计分析包 | GPL-2.0 |

### 391. 人口与社会调查数据

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| IPUMS | 人口普查微观数据平台 | 源码可用 |
| NHANES | 美国健康营养调查数据 | CC BY 4.0 |
| UK Biobank | 英国生物样本库数据 | 源码可用 |
| CHARLS | 中国健康与养老追踪调查 | 源码可用 |
| CFPS | 中国家庭追踪调查数据 | 源码可用 |
| General Social Survey | 美国综合社会调查数据 | CC BY 4.0 |
| World Values Survey | 世界价值观调查数据 | CC BY 4.0 |

### 392. 经济数据与指标

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| FRED | 美联储经济数据库 | CC BY 4.0 |
| World Bank Data | 世界银行开放数据 | CC BY 4.0 |
| IMF Data | 国际货币基金组织数据 | CC BY 4.0 |
| OECD Data | 经合组织数据平台 | CC BY 4.0 |
| Penn World Table | 宾大世界表经济数据 | CC BY 4.0 |
| Maddison Project Database | 历史经济增长数据库 | CC BY 4.0 |
| DBnomics | 经济时间序列数据聚合平台 | AGPL-3.0 |

### 393. 政策文本与立法数据

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Congress.gov | 美国国会立法数据平台 | CC BY 4.0 |
| GovTrack | 美国国会法案追踪平台 | CC BY 4.0 |
| OpenStates | 美国州立法数据平台 | MIT |
| ParlParse | 英国议会数据解析工具 | GPL-3.0 |
| Comparative Agendas Project | 政策议程比较数据库 | CC BY 4.0 |
| Manifesto Project | 政党竞选纲领数据库 | CC BY 4.0 |
| ParlGov | 议会与政府数据库 | CC BY 4.0 |

### 394. 新闻与媒体数据

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| GDELT | 全球事件与新闻数据库 | CC BY 4.0 |
| Media Cloud | 媒体生态分析平台 | MIT |
| Common Crawl News | 新闻网页爬取数据集 | CC BY 4.0 |
| LexisNexis | 新闻与法律数据库 | 源码可用 |
| Factiva | 全球新闻数据库 | 源码可用 |
| NewsAPI | 新闻数据接口服务 | 源码可用 |
| Event Registry | 全球新闻事件平台 | 源码可用 |

### 395. 社交媒体数据工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| twarc | 社交媒体数据采集工具 | MIT |
| snscrape | 社交媒体抓取工具 | GPL-3.0 |
| Instaloader | Instagram 数据下载工具 | MIT |
| YouTube Data Tools | YouTube 数据分析工具 | MIT |
| 4CAT | 社交媒体数据分析工具 | GPL-3.0 |
| Zeeschuimer | 浏览器社交数据采集工具 | GPL-3.0 |
| Facepager | 社交媒体数据采集工具 | MIT |

### 396. 数字人文工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Neatline | 数字人文叙事地图工具 | GPL-3.0 |
| Palladio | 历史数据可视化工具 | MIT |
| TimelineJS | 交互式时间线工具 | MPL-2.0 |
| StoryMapJS | 交互式故事地图工具 | MPL-2.0 |
| Recogito | 数字人文地理标注平台 | Apache-2.0 |
| nodegoat | 数字人文数据管理平台 | GPL-3.0 |
| Transkribus | 历史文献转录平台 | 源码可用 |

### 397. 语言资源与语料库

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Universal Dependencies | 多语言依存句法树库 | CC BY-SA 4.0 |
| Penn Treebank | 英语句法树库 | 源码可用 |
| British National Corpus | 英国国家语料库 | 源码可用 |
| Corpus of Contemporary American English | 当代美国英语语料库 | 源码可用 |
| OpenSubtitles | 电影字幕平行语料库 | CC BY 4.0 |
| Tatoeba | 多语言例句数据库 | CC BY 2.0 |
| Leipzig Corpora Collection | 莱比锡语料库集 | CC BY 4.0 |

### 398. 词典与词汇资源

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| WordNet | 英语词汇语义网络 | CC BY 4.0 |
| FrameNet | 框架语义词汇资源 | CC BY 4.0 |
| ConceptNet | 常识知识图谱 | CC BY-SA 4.0 |
| BabelNet | 多语言语义网络 | CC BY-NC-SA 4.0 |
| Wiktionary | 多语言维基词典 | CC BY-SA 4.0 |
| Open Multilingual Wordnet | 开放多语言 WordNet | CC BY 4.0 |
| VerbNet | 英语动词词汇资源 | CC BY-SA 4.0 |

### 399. 语音语料与数据集

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| LibriSpeech | 英语语音识别语料库 | CC BY 4.0 |
| Common Voice | 多语言语音数据集 | CC0-1.0 |
| VoxCeleb | 说话人识别数据集 | CC BY 4.0 |
| TED-LIUM | TED 演讲语音语料库 | CC BY-NC-ND 3.0 |
| AISHELL | 中文语音语料库 | Apache-2.0 |
| THCHS-30 | 中文语音语料库 | 源码可用 |
| People's Speech | 大规模英语语音数据集 | CC BY 4.0 |

### 400. 计算机视觉数据集

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| ImageNet | 图像分类数据集 | 源码可用 |
| COCO | 目标检测与分割数据集 | CC BY 4.0 |
| Open Images | 大规模图像标注数据集 | CC BY 4.0 |
| CIFAR-10 | 图像分类数据集 | CC BY 4.0 |
| MNIST | 手写数字数据集 | CC BY-SA 3.0 |
| Kinetics | 人体动作视频数据集 | CC BY 4.0 |
| Something-Something | 人与物体交互视频数据集 | 源码可用 |

### 401. 自然语言处理数据集

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| GLUE | 自然语言理解基准 | CC BY 4.0 |
| SuperGLUE | 自然语言理解基准 | CC BY 4.0 |
| SQuAD | 阅读理解问答数据集 | CC BY-SA 4.0 |
| Natural Questions | 自然问题问答数据集 | CC BY-SA 3.0 |
| HotpotQA | 多跳问答数据集 | CC BY-SA 4.0 |
| MMLU | 多任务语言理解基准 | MIT |
| GSM8K | 小学数学推理数据集 | MIT |

### 402. 多模态数据集

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| LAION-5B | 图文对数据集 | CC BY 4.0 |
| Conceptual Captions | 图文描述数据集 | CC BY 4.0 |
| Flickr30k | 图像描述数据集 | 源码可用 |
| MSR-VTT | 视频描述数据集 | 源码可用 |
| VATEX | 视频描述数据集 | CC BY 4.0 |
| AudioCaps | 音频描述数据集 | CC BY 4.0 |
| Clotho | 音频描述数据集 | CC BY 4.0 |

### 403. 代码数据集与基准

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| HumanEval | 代码生成评测基准 | MIT |
| MBPP | Python 编程问题数据集 | CC BY 4.0 |
| CodeXGLUE | 代码智能基准集 | MIT |
| The Stack | 开源代码数据集 | 源码可用 |
| StarCoderData | 代码训练数据集 | 源码可用 |
| SWE-Gym | 软件工程智能体数据集 | MIT |
| CommitPackFT | 代码提交指令数据集 | Apache-2.0 |

### 404. 数学数据集补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| MATH | 竞赛数学题数据集 | MIT |
| AQuA-RAT | 代数问答数据集 | Apache-2.0 |
| MathQA | 数学问答数据集 | Apache-2.0 |
| MetaMathQA | 数学指令微调数据集 | MIT |
| NuminaMath | 数学推理数据集 | Apache-2.0 |
| Orca-Math | 数学应用题数据集 | MIT |
| ASDiv | 小学数学应用题数据集 | CC BY 4.0 |

### 405. 指令微调数据集

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Alpaca | 指令微调数据集 | CC BY-NC 4.0 |
| Dolly | 指令微调数据集 | CC BY-SA 3.0 |
| OpenAssistant | 对话指令数据集 | Apache-2.0 |
| ShareGPT | 对话分享数据集 | 源码可用 |
| UltraChat | 多轮对话数据集 | MIT |
| Tulu | 指令微调数据混合集 | ODC-BY |
| WildChat | 真实用户对话数据集 | CC BY 4.0 |

### 406. 偏好与对齐数据集

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Anthropic HH-RLHF | 人类偏好对齐数据集 | MIT |
| UltraFeedback | 偏好反馈数据集 | MIT |
| Nectar | 偏好排序数据集 | CC BY-NC 4.0 |
| Orca DPO Pairs | 偏好优化数据集 | MIT |
| Argilla DPO Mix | 偏好优化数据集 | Apache-2.0 |
| Skywork Reward | 奖励模型数据集 | 源码可用 |
| HelpSteer | 帮助性标注数据集 | CC BY 4.0 |

### 407. 检索与问答数据集补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| MS MARCO | 机器阅读理解数据集 | 源码可用 |
| BEIR | 信息检索基准集 | CC BY-SA 4.0 |
| TriviaQA |  trivia 问答数据集 | Apache-2.0 |
| SearchQA | 搜索问答数据集 | 源码可用 |
| WikiQA | 维基问答数据集 | 源码可用 |
| FEVER | 事实核查数据集 | CC BY-SA 3.0 |
| SciQ | 科学问答数据集 | CC BY-NC 4.0 |

### 408. 对话数据集

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| DailyDialog | 日常对话数据集 | CC BY-NC-SA 4.0 |
| MultiWOZ | 任务型对话数据集 | Apache-2.0 |
| Persona-Chat | 个性化对话数据集 | CC BY 4.0 |
| Blended Skill Talk | 混合技能对话数据集 | CC BY 4.0 |
| Wizard of Wikipedia | 知识型对话数据集 | CC BY 4.0 |
| EmpatheticDialogues | 共情对话数据集 | CC BY 4.0 |
| DSTC | 对话系统技术挑战赛 | 源码可用 |

### 409. 推理与逻辑基准

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| ARC (AI2) | 科学推理基准 | CC BY-SA 4.0 |
| HellaSwag | 常识推理基准 | MIT |
| Winogrande | 常识推理基准 | CC BY 4.0 |
| PIQA | 物理常识推理基准 | 源码可用 |
| OpenBookQA | 科学问答基准 | Apache-2.0 |
| CommonsenseQA | 常识问答基准 | MIT |
| StrategyQA | 策略推理问答基准 | MIT |

### 410. 多语言评测基准

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| XNLI | 跨语言推理基准 | CC BY-NC 4.0 |
| MLQA | 多语言问答基准 | CC BY-SA 3.0 |
| TyDi QA | 多语言问答基准 | Apache-2.0 |
| XQuAD | 跨语言问答基准 | CC BY-SA 4.0 |
| Belebele | 多语言阅读理解基准 | CC BY-SA 4.0 |
| FLORES-200 | 多语言翻译基准 | CC BY-SA 4.0 |
| MasakhaNER | 非洲语言命名实体基准 | CC BY 4.0 |

### 411. 长上下文基准

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| LongBench | 长上下文理解基准 | MIT |
| Needle In A Haystack | 长上下文检索测试 | MIT |
| RULER | 长上下文评测基准 | Apache-2.0 |
| InfiniteBench | 超长上下文基准 | Apache-2.0 |
| L-Eval | 长上下文评测基准 | MIT |
| BABILong | 长上下文推理基准 | Apache-2.0 |
| ZeroSCROLLS | 长文本零样本基准 | Apache-2.0 |

### 412. 智能体基准补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| AgentBench | 智能体评测基准 | Apache-2.0 |
| WebArena | 网页智能体基准 | Apache-2.0 |
| GAIA | 通用智能体基准 | CC BY 4.0 |
| WorkArena | 企业任务智能体基准 | Apache-2.0 |
| VisualWebArena | 视觉网页智能体基准 | Apache-2.0 |
| TAU-bench | 工具智能体基准 | MIT |
| Mind2Web | 网页智能体基准 | MIT |

### 413. 安全评测基准

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| AdvBench | 对抗性安全基准 | MIT |
| JailbreakBench | 越狱安全基准 | MIT |
| ToxiGen | 毒性生成基准 | 源码可用 |
| RealToxicityPrompts | 毒性提示基准 | Apache-2.0 |
| XSTest | 夸大安全评测基准 | CC BY 4.0 |
| Do-Not-Answer | 安全拒绝基准 | Apache-2.0 |
| BeaverTails | 安全对齐数据集 | CC BY-NC 4.0 |

### 414. 事实性与幻觉评测

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| TruthfulQA | 真实性问答基准 | Apache-2.0 |
| HaluEval | 幻觉评测基准 | MIT |
| FActScore | 事实性评测工具 | MIT |
| SelfCheckGPT | 幻觉检测工具 | MIT |
| Hallucination Leaderboard | 幻觉评测排行榜 | Apache-2.0 |
| FaithDial | 对话忠实性数据集 | MIT |
| SummEval | 摘要评测基准 | MIT |

### 415. 模型排行榜与竞技场

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| LMSYS Chatbot Arena | 大模型竞技场排行榜 | Apache-2.0 |
| Open LLM Leaderboard | 开源大模型排行榜 | Apache-2.0 |
| AlpacaEval | 指令模型自动评测 | Apache-2.0 |
| MT-Bench | 多轮对话评测基准 | Apache-2.0 |
| Arena-Hard | 模型竞技场评测基准 | Apache-2.0 |
| WildBench | 真实任务评测基准 | MIT |
| LiveBench | 动态污染-free 评测基准 | MIT |

### 416. 提示词工程工具补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| PromptPerfect | 提示词优化平台 | 源码可用 |
| PromptLayer | 提示词管理平台 | 源码可用 |
| PromptHub | 提示词管理平台 | 源码可用 |
| Vellum | 提示词工程平台 | 源码可用 |
| Humanloop | 提示词工程平台 | 源码可用 |
| Agenta | 开源提示词工程平台 | MIT |
| Prompt Engineering Guide | 提示词工程指南 | MIT |

### 417. 合成数据生成补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Gretel | 合成数据生成平台 | 源码可用 |
| Mostly AI | 合成数据生成平台 | 源码可用 |
| SDV | 合成数据生成库 | BSL-1.1（源码可用） |
| Synthcity | 合成数据生成库 | Apache-2.0 |
| DataSynthesizer | 差分隐私合成数据工具 | MIT |
| YData Synthetic | 合成数据生成库 | MIT |
| Hazy | 合成数据生成平台 | 源码可用 |

### 418. 数据标注平台补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Scale AI | 数据标注平台 | 源码可用 |
| Labelbox | 数据标注平台 | 源码可用 |
| Doccano | 开源文本标注工具 | MIT |
| Prodigy | 数据标注工具 | 源码可用 |
| Supervisely | 计算机视觉标注平台 | 源码可用 |
| V7 | 数据标注平台 | 源码可用 |
| Encord | 数据标注平台 | 源码可用 |

### 419. 主动学习与弱监督

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| modAL | 主动学习框架 | MIT |
| ALiPy | 主动学习库 | MIT |
| Snorkel | 弱监督学习框架 | Apache-2.0 |
| Wrench | 弱监督基准库 | MIT |
| Skweak | 弱监督标注工具 | MIT |
| small-text | 主动学习库 | MIT |
| Baal | 主动学习库 | Apache-2.0 |

### 420. 模型解释与可解释性

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| SHAP | 模型解释工具 | MIT |
| LIME | 模型解释工具 | BSD-2-Clause |
| Captum | PyTorch 模型解释库 | BSD-3-Clause |
| Alibi | 模型解释库 | Apache-2.0 |
| InterpretML | 可解释机器学习工具 | MIT |
| DiCE | 反事实解释工具 | MIT |
| ELI5 | 模型调试与解释工具 | MIT |

### 421. 公平性与偏差检测

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Fairlearn | 公平性评估与缓解工具 | MIT |
| AIF360 | AI 公平性工具包 | Apache-2.0 |
| Aequitas | 偏差审计工具包 | MIT |
| Fairness Indicators | 公平性指标工具 | Apache-2.0 |
| What-If Tool | 模型公平性可视化工具 | Apache-2.0 |
| Themis-ML | 公平性机器学习工具 | MIT |
| FairBench | 公平性基准工具 | MIT |

### 422. 差分隐私工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| OpenDP | 差分隐私库 | MIT |
| Google Differential Privacy | 差分隐私库 | Apache-2.0 |
| Diffprivlib | 差分隐私机器学习库 | MIT |
| Tumult Analytics | 差分隐私分析平台 | Apache-2.0 |
| PipelineDP | 差分隐私数据管道 | Apache-2.0 |
| SmartNoise | 差分隐私工具 | MIT |
| Chorus | 差分隐私框架 | MIT |

### 423. 联邦学习补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| FedML | 联邦学习框架 | Apache-2.0 |
| OpenFed | 联邦学习框架 | Apache-2.0 |
| FedScope | 联邦学习平台 | Apache-2.0 |
| APPFL | 联邦学习框架 | Apache-2.0 |
| FLEX | 联邦学习框架 | MIT |
| Fed-BioMed | 生物医学联邦学习框架 | Apache-2.0 |
| NVFlare | 联邦学习框架 | Apache-2.0 |

### 424. 对抗鲁棒性工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Adversarial Robustness Toolbox | 对抗鲁棒性工具箱 | MIT |
| Foolbox | 对抗攻击工具箱 | MIT |
| CleverHans | 对抗样本库 | MIT |
| RobustBench | 对抗鲁棒性基准 | MIT |
| TextAttack | 文本对抗攻击框架 | MIT |
| OpenAttack | 文本对抗攻击工具 | MIT |
| AutoAttack | 对抗攻击评测工具 | MIT |

### 425. 模型水印与溯源

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| MarkLLM | 大模型水印工具 | Apache-2.0 |
| AudioSeal | 音频水印工具 | MIT |
| Stable Signature | 图像水印工具 | CC BY-NC 4.0 |
| Tree-Ring Watermarks | 扩散模型水印工具 | MIT |
| SynthID | AI 内容水印技术 | 源码可用 |
| Invisible Watermark | 隐形水印工具 | MIT |
| C2PA | 内容溯源标准 | CC BY 4.0 |

### 426. AI 内容检测

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| GPTZero | AI 文本检测平台 | 源码可用 |
| Originality.ai | AI 内容检测平台 | 源码可用 |
| Turnitin AI Detection | AI 写作检测服务 | 源码可用 |
| Winston AI | AI 内容检测平台 | 源码可用 |
| Sapling AI Detector | AI 文本检测工具 | 源码可用 |
| ZeroGPT | AI 文本检测平台 | 源码可用 |
| Pangram | AI 文本检测平台 | 源码可用 |

### 427. 深度伪造检测

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| FaceForensics++ | 人脸伪造检测数据集 | 源码可用 |
| DeepfakeBench | 深度伪造检测基准 | MIT |
| SBI | 自混合图像伪造检测 | MIT |
| AltFreezing | 视频伪造检测工具 | MIT |
| GenConViT | 生成内容检测工具 | MIT |
| FakeCatcher | 深度伪造检测工具 | 源码可用 |
| Reality Defender | 深度伪造检测平台 | 源码可用 |

### 428. 模型剪枝与稀疏化

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Torch-Pruning | 模型剪枝工具 | MIT |
| SparseML | 稀疏模型训练工具 | Apache-2.0 |
| DeepSparse | 稀疏模型推理引擎 | Apache-2.0 |
| LLM-Pruner | 大模型剪枝工具 | MIT |
| Wanda | 大模型剪枝工具 | MIT |
| Neural Compressor | 模型压缩工具 | Apache-2.0 |
| NNCF | 神经网络压缩框架 | Apache-2.0 |

### 429. 知识蒸馏工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| KD-Lib | 知识蒸馏库 | MIT |
| DistillKit | 大模型蒸馏工具 | Apache-2.0 |
| TextBrewer | 文本知识蒸馏工具 | Apache-2.0 |
| OpenDistillation | 知识蒸馏框架 | MIT |
| Distiller | 模型压缩与蒸馏工具 | Apache-2.0 |
| TinyBERT | 轻量语言模型蒸馏 | Apache-2.0 |
| DistilBERT | 蒸馏语言模型 | Apache-2.0 |

### 430. 神经架构搜索

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| AutoGluon | 自动机器学习框架 | Apache-2.0 |
| AutoKeras | 自动机器学习框架 | Apache-2.0 |
| NNI | 神经网络智能工具 | MIT |
| NASLib | 神经架构搜索库 | Apache-2.0 |
| Archai | 神经架构搜索平台 | MIT |
| Auto-PyTorch | 自动深度学习工具 | Apache-2.0 |
| FLAML | 自动机器学习库 | MIT |

### 431. 超参数优化补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Optuna | 超参数优化框架 | MIT |
| Hyperopt | 超参数优化库 | BSD-3-Clause |
| Ray Tune | 超参数调优库 | Apache-2.0 |
| Katib | Kubernetes 超参数调优 | Apache-2.0 |
| SMAC3 | 超参数优化工具 | BSD-3-Clause |
| Nevergrad | 无梯度优化平台 | MIT |
| Ax | 自适应实验平台 | MIT |

### 432. 自动机器学习补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| H2O AutoML | 自动机器学习平台 | Apache-2.0 |
| TPOT | 自动机器学习工具 | LGPL-3.0 |
| auto-sklearn | 自动机器学习工具 | BSD-3-Clause |
| PyCaret | 低代码机器学习库 | MIT |
| Ludwig | 低代码深度学习工具 | Apache-2.0 |
| Auto-WEKA | 自动机器学习工具 | GPL-3.0 |
| MLBox | 自动机器学习库 | BSD-3-Clause |

### 433. 特征工程工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Featuretools | 自动化特征工程库 | BSD-3-Clause |
| tsfresh | 时间序列特征提取库 | MIT |
| Feature-engine | 特征工程库 | BSD-3-Clause |
| Category Encoders | 类别编码工具 | BSD-3-Clause |
| FeatureHub | 特征工程平台 | MIT |
| Tecton | 特征平台 | 源码可用 |
| Butterfree | 特征存储工具 | Apache-2.0 |

### 434. 模型监控与漂移检测

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Evidently | 模型监控与漂移检测 | Apache-2.0 |
| NannyML | 模型性能监控工具 | Apache-2.0 |
| WhyLogs | 数据与模型监控工具 | Apache-2.0 |
| Fiddler | 模型监控平台 | 源码可用 |
| Arize | 模型可观测平台 | 源码可用 |
| Arthur | 模型监控平台 | 源码可用 |
| Alibi Detect | 漂移与异常检测库 | Apache-2.0 |

### 435. 数据质量补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| DataProfiler | 数据分析与质量工具 | Apache-2.0 |
| Soda | 数据质量平台 | Apache-2.0 |
| Deequ | 数据质量验证库 | Apache-2.0 |
| Pandera | 数据验证库 | MIT |
| Datafold | 数据质量平台 | 源码可用 |
| Monte Carlo | 数据可观测平台 | 源码可用 |
| Atlan | 数据目录平台 | 源码可用 |

### 436. 实验跟踪补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Weights & Biases | 实验跟踪平台 | MIT |
| Neptune | 实验跟踪平台 | 源码可用 |
| Comet | 实验跟踪平台 | 源码可用 |
| Valohai | 实验管理平台 | 源码可用 |
| LabML | 实验跟踪工具 | MIT |
| MLRun | 机器学习运维平台 | Apache-2.0 |
| Sacred | 实验配置工具 | MIT |

### 437. 模型服务与部署补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Seldon Core | 模型部署平台 | Apache-2.0 |
| Cortex | 模型部署平台 | Apache-2.0 |
| Clipper | 模型服务系统 | Apache-2.0 |
| TensorFlow Serving | 模型服务系统 | Apache-2.0 |
| OpenVINO Model Server | 模型服务系统 | Apache-2.0 |
| DeepDetect | 模型服务平台 | LGPL-3.0 |
| PredictionIO | 机器学习服务平台 | Apache-2.0 |

### 438. 边缘推理补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| ONNX Runtime | 跨平台推理引擎 | MIT |
| TensorRT | GPU 推理优化库 | Apache-2.0 |
| Apache TVM | 深度学习编译器 | Apache-2.0 |
| IREE | 机器学习编译器 | Apache-2.0 |
| XNNPACK | 神经网络推理库 | BSD-3-Clause |
| QNNPACK | 量化推理库 | BSD-2-Clause |
| Arm NN | 边缘推理引擎 | MIT |

### 439. 移动端推理补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| ONNX Runtime Mobile | 移动端推理引擎 | MIT |
| Paddle Lite | 移动端推理引擎 | Apache-2.0 |
| TFLite Micro | 微控制器推理框架 | Apache-2.0 |
| Arm Ethos-U | 边缘 AI 处理器软件 | Apache-2.0 |
| Snapdragon SNPE | 高通神经处理引擎 | 源码可用 |
| ML Kit | 移动端机器学习工具包 | 源码可用 |
| Apple Neural Engine Tools | 苹果神经引擎工具 | 源码可用 |

### 440. 浏览器端推理

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| TensorFlow.js | 浏览器机器学习库 | Apache-2.0 |
| ONNX Runtime Web | 浏览器推理引擎 | MIT |
| Transformers.js | 浏览器模型推理库 | Apache-2.0 |
| WebLLM | 浏览器大模型推理 | Apache-2.0 |
| ML5.js | 浏览器机器学习库 | MIT |
| Brain.js | JavaScript 神经网络库 | MIT |
| ConvNetJS | JavaScript 深度学习库 | MIT |

### 441. GPU 计算库

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| CUDA | GPU 并行计算平台 | 源码可用 |
| cuDNN | GPU 深度学习库 | 源码可用 |
| ROCm | AMD GPU 计算平台 | MIT |
| oneAPI | 跨架构计算平台 | Apache-2.0 |
| OpenCL | 异构并行计算标准 | Apache-2.0 |
| SYCL | 异构计算编程模型 | Apache-2.0 |
| Metal Performance Shaders | 苹果 GPU 计算框架 | 源码可用 |

### 442. 分布式训练补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Horovod | 分布式深度学习框架 | Apache-2.0 |
| BytePS | 分布式训练通信框架 | Apache-2.0 |
| Bagua | 分布式训练框架 | Apache-2.0 |
| Alpa | 分布式训练系统 | Apache-2.0 |
| FlexFlow | 分布式深度学习框架 | Apache-2.0 |
| GSPMD | 分布式编译器 | Apache-2.0 |
| Mesh TensorFlow | 分布式训练库 | Apache-2.0 |

### 443. 模型格式与转换

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| GGUF | 大模型文件格式 | MIT |
| Safetensors | 模型权重文件格式 | Apache-2.0 |
| CoreML Format | 苹果模型格式 | 源码可用 |
| TensorFlow SavedModel | 模型保存格式 | Apache-2.0 |
| TorchScript | PyTorch 模型格式 | BSD-3-Clause |
| OpenVINO IR | 模型中间表示格式 | Apache-2.0 |
| TFLite Format | 移动模型格式 | Apache-2.0 |

### 444. 量化工具补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| GPTQ | 大模型量化工具 | Apache-2.0 |
| AWQ | 大模型量化工具 | MIT |
| SpQR | 稀疏量化工具 | MIT |
| SqueezeLLM | 大模型量化工具 | MIT |
| OWQ | 大模型量化工具 | MIT |
| HAWQ | 混合精度量化工具 | MIT |
| LLM.int8 | 大模型量化工具 | MIT |

### 445. 参数高效微调补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| LoRA | 低秩适配微调技术 | MIT |
| QLoRA | 量化低秩适配微调 | MIT |
| DoRA | 权重分解低秩适配 | Apache-2.0 |
| VeRA | 向量随机矩阵适配 | MIT |
| IA3 | 激活缩放微调技术 | MIT |
| Prompt Tuning | 提示微调技术 | Apache-2.0 |
| Prefix Tuning | 前缀微调技术 | MIT |

### 446. 强化学习后训练方法

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| PPO | 近端策略优化算法 | MIT |
| DPO | 直接偏好优化算法 | MIT |
| GRPO | 组相对策略优化算法 | Apache-2.0 |
| ORPO | 赔率比偏好优化算法 | Apache-2.0 |
| KTO | 卡尼曼-特沃斯基优化 | Apache-2.0 |
| SimPO | 简单偏好优化算法 | MIT |
| RLOO | 留一法强化学习算法 | MIT |

### 447. 模型合并工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| mergekit | 模型合并工具 | LGPL-3.0 |
| Model Stock | 模型合并技术 | MIT |
| TIES-Merging | 模型合并技术 | MIT |
| DARE | 模型合并技术 | MIT |
| Task Arithmetic | 任务向量编辑技术 | MIT |
| Git Re-Basin | 模型合并技术 | MIT |
| Model Breadcrumbs | 模型合并技术 | MIT |

### 448. 长上下文技术

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| RoPE | 旋转位置编码技术 | MIT |
| ALiBi | 线性偏置注意力技术 | MIT |
| YaRN | 长上下文扩展技术 | MIT |
| LongRoPE | 长上下文扩展技术 | MIT |
| PoSE | 位置跳跃训练技术 | MIT |
| Ring Attention | 环形注意力技术 | MIT |
| FlashAttention | 高效注意力技术 | BSD-3-Clause |

### 449. 注意力优化技术

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| PagedAttention | 分页注意力技术 | Apache-2.0 |
| Multi-Query Attention | 多查询注意力技术 | Apache-2.0 |
| Grouped-Query Attention | 分组查询注意力技术 | Apache-2.0 |
| Sliding Window Attention | 滑动窗口注意力技术 | Apache-2.0 |
| Sparse Attention | 稀疏注意力技术 | MIT |
| Linear Attention | 线性注意力技术 | MIT |
| Multi-Head Latent Attention | 多头潜在注意力技术 | MIT |

### 450. 推理加速技术

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Speculative Decoding | 投机解码技术 | Apache-2.0 |
| Medusa | 多头投机解码技术 | Apache-2.0 |
| EAGLE | 投机解码技术 | Apache-2.0 |
| Lookahead Decoding | 前瞻解码技术 | MIT |
| Continuous Batching | 连续批处理技术 | Apache-2.0 |
| Chunked Prefill | 分块预填充技术 | Apache-2.0 |
| Prefix Caching | 前缀缓存技术 | Apache-2.0 |

### 451. 混合专家模型技术

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Mixtral | 混合专家语言模型 | Apache-2.0 |
| DeepSeekMoE | 混合专家架构 | MIT |
| Switch Transformer | 稀疏混合专家模型 | Apache-2.0 |
| GShard | 混合专家模型框架 | Apache-2.0 |
| Tutel | 混合专家优化库 | MIT |
| Fairseq MoE | 混合专家训练工具 | MIT |
| MegaBlocks | 稀疏混合专家系统 | Apache-2.0 |

### 452. 状态空间模型

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Mamba | 状态空间语言模型 | Apache-2.0 |
| Mamba-2 | 状态空间语言模型 | Apache-2.0 |
| S4 | 结构化状态空间模型 | Apache-2.0 |
| Hyena | 长卷积序列模型 | Apache-2.0 |
| RWKV | 线性注意力语言模型 | Apache-2.0 |
| RetNet | 保留网络架构 | MIT |
| Griffin | 门控线性循环模型 | Apache-2.0 |

### 453. 扩散模型技术

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| DDPM | 去噪扩散概率模型 | MIT |
| DDIM | 去噪扩散隐式模型 | MIT |
| Stable Diffusion | 文本到图像扩散模型 | CreativeML Open RAIL-M |
| SDXL | 高分辨率图像扩散模型 | CreativeML Open RAIL++-M |
| ControlNet | 扩散模型控制技术 | Apache-2.0 |
| IP-Adapter | 图像提示适配器 | Apache-2.0 |
| AnimateDiff | 视频生成扩散工具 | Apache-2.0 |

### 454. 生成模型技术补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Flow Matching | 流匹配生成技术 | MIT |
| Rectified Flow | 整流生成技术 | MIT |
| Consistency Models | 一致性生成模型 | MIT |
| GAN | 生成对抗网络 | MIT |
| VAE | 变分自编码器 | MIT |
| Normalizing Flows | 归一化流模型 | MIT |
| Energy-Based Models | 能量生成模型 | MIT |

### 455. 令牌化工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| SentencePiece | 子词令牌化工具 | Apache-2.0 |
| tiktoken | 快速令牌化工具 | MIT |
| Tokenizers | 令牌化库 | Apache-2.0 |
| BPE | 字节对编码技术 | MIT |
| WordPiece | 子词令牌化技术 | Apache-2.0 |
| Unigram | 子词令牌化技术 | Apache-2.0 |
| YouTokenToMe | 令牌化工具 | MIT |

### 456. 嵌入模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| BGE | 中英双语嵌入模型 | MIT |
| E5 | 文本嵌入模型 | MIT |
| GTE | 通用文本嵌入模型 | Apache-2.0 |
| Jina Embeddings | 多语言嵌入模型 | Apache-2.0 |
| Nomic Embed | 开放嵌入模型 | Apache-2.0 |
| Voyage AI Embeddings | 嵌入模型服务 | 源码可用 |
| Cohere Embed | 嵌入模型服务 | 源码可用 |

### 457. 语音合成模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| VITS | 端到端语音合成模型 | MIT |
| FastSpeech 2 | 快速语音合成模型 | MIT |
| Tacotron 2 | 神经语音合成模型 | MIT |
| Glow-TTS | 流式语音合成模型 | MIT |
| Matcha-TTS | 流匹配语音合成模型 | MIT |
| StyleTTS 2 | 风格语音合成模型 | MIT |
| XTTS | 多语言语音克隆模型 | 源码可用 |

### 458. 视觉基础模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| DINOv2 | 自监督视觉特征模型 | Apache-2.0 |
| CLIP | 图文对比学习模型 | MIT |
| SigLIP | 图文对比学习模型 | Apache-2.0 |
| EVA | 视觉基础模型 | MIT |
| BEiT | 视觉预训练模型 | MIT |
| MAE | 掩码自编码器视觉模型 | MIT |
| iBOT | 视觉自监督模型 | MIT |

### 459. 多模态模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| LLaVA-NeXT | 多模态大模型 | Apache-2.0 |
| MiniCPM-V | 端侧多模态模型 | Apache-2.0 |
| CogVLM | 多模态理解模型 | 源码可用 |
| Idefics | 多模态大模型 | Apache-2.0 |
| PaliGemma | 视觉语言模型 | Gemma 许可证 |
| Pixtral | 多模态大模型 | Apache-2.0 |
| Molmo | 多模态大模型 | Apache-2.0 |

### 460. 代码模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| CodeGen | 代码生成大模型 | MIT |
| SantaCoder | 代码生成大模型 | OpenRAIL |
| CodeT5 | 代码生成大模型 | BSD-3-Clause |
| InCoder | 代码生成大模型 | MIT |
| CodeGemma | 代码生成大模型 | Gemma 许可证 |
| Stable Code | 代码生成大模型 | 源码可用 |
| PolyCoder | 代码生成大模型 | MIT |

### 461. 推理模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| DeepSeek-R1 | 推理大模型 | MIT |
| QwQ-32B | 推理大模型 | Apache-2.0 |
| Sky-T1 | 推理大模型 | Apache-2.0 |
| OpenThinker | 推理大模型 | Apache-2.0 |
| Bespoke-Stratos | 推理大模型 | Apache-2.0 |
| s1 | 推理大模型 | Apache-2.0 |
| LIMO | 推理大模型 | MIT |

### 462. 小语言模型

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Phi-4 | 小语言模型 | MIT |
| Gemma 3 | 小语言模型 | Gemma 许可证 |
| SmolLM | 小语言模型 | Apache-2.0 |
| TinyLlama | 小语言模型 | Apache-2.0 |
| StableLM | 小语言模型 | Apache-2.0 |
| OpenELM | 小语言模型 | Apple 源码许可证 |
| Llama 3.2 | 小语言模型 | Llama Community License |

### 463. 图像生成模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| FLUX.1 | 文生图模型 | 源码可用 |
| HunyuanDiT | 文生图模型 | 源码可用 |
| PixArt-α | 文生图模型 | OpenRAIL |
| Kolors | 文生图模型 | 源码可用 |
| Lumina-T2X | 多模态生成模型 | Apache-2.0 |
| Playground v2.5 | 文生图模型 | 源码可用 |
| AuraFlow | 文生图模型 | Apache-2.0 |

### 464. 视频生成模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Mochi 1 | 文生视频模型 | Apache-2.0 |
| LTX-Video | 文生视频模型 | 源码可用 |
| Pyramid Flow | 文生视频模型 | MIT |
| Allegro | 文生视频模型 | Apache-2.0 |
| Open-Sora Plan | 文生视频模型 | MIT |
| Show-1 | 文生视频模型 | 源码可用 |
| VideoCrafter2 | 文生视频模型 | 源码可用 |

### 465. 音乐生成模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| MusicGen | 文本生成音乐模型 | MIT |
| Stable Audio Open | 文本生成音频模型 | 源码可用 |
| SongGen | 歌曲生成模型 | Apache-2.0 |
| DiffRhythm | 歌曲生成模型 | Apache-2.0 |
| LeVo | 歌曲生成模型 | Apache-2.0 |
| Mustango | 文本生成音乐模型 | MIT |
| MusicLDM | 文本生成音乐模型 | MIT |

### 466. 3D 生成模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Hunyuan3D | 文生 3D 模型 | 源码可用 |
| Shap-E | 文生 3D 模型 | MIT |
| Point-E | 文生 3D 模型 | MIT |
| DreamFusion | 文生 3D 方法 | Apache-2.0 |
| Magic3D | 文生 3D 方法 | 源码可用 |
| LRM | 单图重建 3D 模型 | MIT |
| TriplaneGaussian | 单图重建 3D 模型 | Apache-2.0 |

### 467. 语音识别模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Parakeet | 语音识别模型 | 源码可用 |
| Canary | 多语言语音识别模型 | 源码可用 |
| SenseVoice | 语音理解模型 | 源码可用 |
| Paraformer | 语音识别模型 | Apache-2.0 |
| wav2vec 2.0 | 语音表征模型 | MIT |
| HuBERT | 语音表征模型 | MIT |
| MMS | 多语言语音模型 | 源码可用 |

### 468. 自然语言理解模型

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| BERT | 语言理解预训练模型 | Apache-2.0 |
| RoBERTa | 语言理解预训练模型 | MIT |
| DeBERTa | 语言理解预训练模型 | MIT |
| ELECTRA | 语言理解预训练模型 | Apache-2.0 |
| ALBERT | 轻量语言理解模型 | Apache-2.0 |
| XLNet | 语言理解预训练模型 | Apache-2.0 |
| T5 | 文本到文本预训练模型 | Apache-2.0 |

### 469. 目标检测模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| YOLOv9 | 实时目标检测模型 | GPL-3.0 |
| YOLOX | 目标检测模型 | Apache-2.0 |
| DINO (检测) | 目标检测模型 | Apache-2.0 |
| YOLO-NAS | 目标检测模型 | 源码可用 |
| PP-YOLOE | 目标检测模型 | Apache-2.0 |
| Faster R-CNN | 目标检测模型 | MIT |
| RetinaNet | 目标检测模型 | MIT |

### 470. 图像分割模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| DeepLabV3+ | 语义分割模型 | Apache-2.0 |
| U-Net | 图像分割模型 | MIT |
| Mask R-CNN | 实例分割模型 | MIT |
| SegFormer | 语义分割模型 | 源码可用 |
| HRNet | 语义分割模型 | MIT |
| PSPNet | 语义分割模型 | MIT |
| FastSAM | 快速分割模型 | AGPL-3.0 |

### 471. 人脸识别模型

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| ArcFace | 人脸识别模型 | MIT |
| InsightFace | 人脸识别工具 | MIT |
| DeepFace | 人脸识别框架 | MIT |
| FaceNet | 人脸识别模型 | MIT |
| RetinaFace | 人脸检测模型 | MIT |
| MTCNN | 人脸检测模型 | MIT |
| dlib | 人脸与机器学习库 | BSL-1.0 |

### 472. OCR 模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| EasyOCR | 文字识别工具 | Apache-2.0 |
| Surya | 文档 OCR 工具 | GPL-3.0 |
| docTR | 文档 OCR 工具 | Apache-2.0 |
| MMOCR | 文字识别工具箱 | Apache-2.0 |
| CnOCR | 中文文字识别工具 | Apache-2.0 |
| TrOCR | Transformer 文字识别模型 | MIT |
| GOT-OCR | 文档 OCR 模型 | Apache-2.0 |

### 473. 表格理解模型

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| TAPAS | 表格问答模型 | Apache-2.0 |
| TableFormer | 表格结构识别模型 | MIT |
| TUTA | 表格理解模型 | MIT |
| StrucTexT | 表格与文档理解模型 | MIT |
| TableMaster | 表格识别模型 | MIT |
| DiT | 文档图像 Transformer | MIT |
| UniTable | 表格识别模型 | MIT |

### 474. 文档理解模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| LayoutLM | 文档布局理解模型 | MIT |
| LayoutXLM | 多语言文档理解模型 | MIT |
| LiLT | 文档理解模型 | MIT |
| UReader | 文档多模态模型 | Apache-2.0 |
| DocLayout-YOLO | 文档版面检测模型 | AGPL-3.0 |
| MonkeyOCR | 文档解析模型 | Apache-2.0 |
| DocOwl2 | 文档多模态模型 | Apache-2.0 |

### 475. 深度估计模型

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Depth Anything | 单目深度估计模型 | Apache-2.0 |
| MiDaS | 单目深度估计模型 | MIT |
| ZoeDepth | 深度估计模型 | MIT |
| Marigold | 深度估计模型 | Apache-2.0 |
| DepthPro | 深度估计模型 | 源码可用 |
| UniDepth | 深度估计模型 | Apache-2.0 |
| Metric3D | 度量深度估计模型 | BSD-2-Clause |

### 476. 光流与点跟踪模型

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| RAFT | 光流估计模型 | BSD-3-Clause |
| CoTracker | 点跟踪模型 | 源码可用 |
| TAPIR | 点跟踪模型 | Apache-2.0 |
| PIPs | 点跟踪模型 | MIT |
| GMFlow | 光流估计模型 | MIT |
| FlowFormer | 光流估计模型 | MIT |
| UniMatch | 光流与立体匹配模型 | MIT |

### 477. 图像分类模型

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| ResNet | 图像分类模型 | MIT |
| EfficientNet | 图像分类模型 | Apache-2.0 |
| ConvNeXt | 图像分类模型 | MIT |
| ViT | 视觉 Transformer 模型 | Apache-2.0 |
| Swin Transformer | 视觉 Transformer 模型 | MIT |
| MobileNet | 轻量图像分类模型 | Apache-2.0 |
| RegNet | 图像分类模型 | MIT |

### 478. 异常检测模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| PatchCore | 工业异常检测模型 | Apache-2.0 |
| PaDiM | 异常检测模型 | MIT |
| FastFlow | 异常检测模型 | Apache-2.0 |
| DRAEM | 异常检测模型 | MIT |
| WinCLIP | 零样本异常检测模型 | MIT |
| AnomalyCLIP | 零样本异常检测模型 | MIT |
| SimpleNet | 异常检测模型 | MIT |

### 479. 点云处理模型

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| PointNet | 点云深度学习模型 | MIT |
| PointNet++ | 点云深度学习模型 | MIT |
| Point Transformer | 点云 Transformer 模型 | MIT |
| KPConv | 点云卷积模型 | MIT |
| RandLA-Net | 点云分割模型 | MIT |
| MinkowskiNet | 稀疏卷积点云模型 | MIT |
| SPVCNN | 点云分割模型 | MIT |

### 480. 遥感基础模型

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| SatMAE | 遥感预训练模型 | MIT |
| Prithvi | 地球观测基础模型 | Apache-2.0 |
| Clay | 地球观测基础模型 | Apache-2.0 |
| SkySense | 遥感基础模型 | 源码可用 |
| RingMo | 遥感基础模型 | 源码可用 |
| DOFA | 遥感基础模型 | MIT |
| RemoteCLIP | 遥感图文模型 | MIT |

### 481. 音频分类模型

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| AST | 音频分类 Transformer | MIT |
| BEATs | 音频预训练模型 | MIT |
| PaSST | 音频分类 Transformer | MIT |
| HTS-AT | 音频分类 Transformer | MIT |
| AudioMAE | 音频掩码自编码器 | MIT |
| SSAST | 音频自监督模型 | MIT |
| CED | 音频分类模型 | MIT |

### 482. 说话人识别模型

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| ECAPA-TDNN | 说话人识别模型 | Apache-2.0 |
| x-vector | 说话人嵌入模型 | Apache-2.0 |
| CAM++ | 说话人识别模型 | Apache-2.0 |
| ERes2Net | 说话人识别模型 | Apache-2.0 |
| TitaNet | 说话人识别模型 | 源码可用 |
| WeSpeaker | 说话人识别工具 | Apache-2.0 |
| ResNetSE | 说话人识别模型 | MIT |

### 483. 语音情感与副语言工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| emotion2vec | 语音情感表征模型 | 源码可用 |
| EmoBox | 语音情感识别工具 | MIT |
| EmoNet | 情感识别模型 | MIT |
| openSMILE | 副语言特征提取工具 | 源码可用 |
| audeering wav2vec2 | 语音情感模型 | 源码可用 |
| SER-FIQ | 语音情感质量评估 | MIT |
| VoxProfile | 语音副语言分析模型 | MIT |

### 484. 自监督语音表征模型

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| WavLM | 语音预训练模型 | MIT |
| data2vec | 自监督表征模型 | MIT |
| BEST-RQ | 语音预训练方法 | Apache-2.0 |
| Mockingjay | 语音表征模型 | MIT |
| TERA | 语音表征模型 | MIT |
| DeCoAR | 语音表征模型 | MIT |
| APC | 语音表征模型 | MIT |

### 485. 音乐理解模型

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| MERT | 音乐预训练模型 | MIT |
| Music2Latent | 音乐表征模型 | MIT |
| Jukebox | 音乐生成模型 | 源码可用 |
| MusicFM | 音乐基础模型 | MIT |
| CLAP | 音频文本对比模型 | MIT |
| MuQ | 音乐表征模型 | MIT |
| MARBLE | 音乐理解基准 | MIT |

### 486. 环境声与事件检测

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| PANNs | 音频模式识别模型 | MIT |
| YAMNet | 音频事件分类模型 | Apache-2.0 |
| VGGish | 音频嵌入模型 | Apache-2.0 |
| DESED Toolkit | 声音事件检测工具 | MIT |
| DCASE Utilities | 声音事件检测工具 | MIT |
| SEDNet | 声音事件检测模型 | MIT |
| HEAR | 音频表征评测基准 | MIT |

### 487. 文本分类模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| fastText | 文本分类与词向量工具 | MIT |
| SetFit | 少样本文本分类框架 | Apache-2.0 |
| ModernBERT | 编码器语言模型 | Apache-2.0 |
| EuroBERT | 多语言编码器模型 | Apache-2.0 |
| NeoBERT | 编码器语言模型 | MIT |
| Ettin | 编码器语言模型 | Apache-2.0 |
| mmBERT | 多语言编码器模型 | MIT |

### 488. 命名实体识别模型

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| GLiNER | 通用实体识别模型 | Apache-2.0 |
| Flair | 序列标注框架 | MIT |
| UniNER | 通用实体识别模型 | MIT |
| NuNER | 实体识别模型 | MIT |
| SpanMarker | 实体识别框架 | Apache-2.0 |
| LUKE | 实体感知语言模型 | MIT |
| W2NER | 实体识别模型 | MIT |

### 489. 关系与事件抽取模型

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| REBEL | 关系抽取模型 | 源码可用 |
| DeepKE | 知识抽取工具 | Apache-2.0 |
| OpenNRE | 关系抽取框架 | MIT |
| CasRel | 关系抽取模型 | MIT |
| TPLinker | 关系抽取模型 | MIT |
| OneIE | 事件抽取系统 | MIT |
| Text2Event | 事件抽取模型 | MIT |

### 490. 文本摘要模型

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| BART | 序列到序列预训练模型 | MIT |
| PEGASUS | 摘要预训练模型 | Apache-2.0 |
| ProphetNet | 序列到序列模型 | MIT |
| LongT5 | 长文本摘要模型 | Apache-2.0 |
| LED | 长文档摘要模型 | MIT |
| BigBird | 长文本 Transformer | Apache-2.0 |
| PRIMERA | 多文档摘要模型 | MIT |

### 491. 问答与检索模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| DPR | 稠密段落检索模型 | MIT |
| FiD | 融合解码问答模型 | MIT |
| REALM | 检索增强语言模型 | Apache-2.0 |
| ORQA | 开放域问答模型 | Apache-2.0 |
| RocketQA | 检索问答模型 | Apache-2.0 |
| ANCE | 稠密检索模型 | MIT |
| TAS-Balanced | 稠密检索模型 | Apache-2.0 |

### 492. 文本生成模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| GPT-2 | 文本生成模型 | MIT |
| GPT-Neo | 文本生成模型 | MIT |
| GPT-J | 文本生成模型 | Apache-2.0 |
| BLOOM | 多语言大模型 | BigScience RAIL |
| OPT | 开放预训练模型 | 源码可用 |
| Pythia | 语言模型套件 | Apache-2.0 |
| MPT | 语言模型 | Apache-2.0 |

### 493. 机器翻译模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| mBART | 多语言翻译模型 | MIT |
| M2M-100 | 多语言翻译模型 | MIT |
| MarianMT | 机器翻译模型 | MIT |
| SMaLL-100 | 多语言翻译模型 | MIT |
| TowerLLM | 翻译大模型 | 源码可用 |
| ALMA | 翻译大模型 | Apache-2.0 |
| DeltaLM | 多语言翻译模型 | MIT |

### 494. 语法纠错与改写工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| GECToR | 语法纠错模型 | MIT |
| Gramformer | 语法纠错工具 | Apache-2.0 |
| ERRANT | 语法纠错评测工具 | MIT |
| CoEdIT | 文本编辑模型 | MIT |
| DIPPER | 文本改写模型 | MIT |
| ParaNMT | 改写模型 | MIT |
| T5-GEC | 语法纠错模型 | MIT |

### 495. 对话生成模型

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| DialoGPT | 对话生成模型 | MIT |
| BlenderBot | 对话生成模型 | MIT |
| GODEL | 目标导向对话模型 | MIT |
| PLATO | 对话生成模型 | Apache-2.0 |
| CDial-GPT | 中文对话模型 | MIT |
| EVA (对话) | 中文对话模型 | MIT |
| COSMO | 对话生成模型 | MIT |

### 496. 指令跟随模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Flan-T5 | 指令微调模型 | Apache-2.0 |
| Tk-Instruct | 指令微调模型 | Apache-2.0 |
| Vicuna | 指令跟随大模型 | 源码可用 |
| WizardLM | 指令跟随大模型 | 源码可用 |
| OpenHermes | 指令跟随大模型 | Apache-2.0 |
| Zephyr-7B | 指令跟随大模型 | MIT |
| Starling | 指令跟随大模型 | 源码可用 |

### 497. 长文本语言模型

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| LongChat | 长文本对话模型 | Apache-2.0 |
| LongAlpaca | 长文本指令模型 | Apache-2.0 |
| Yarn-Llama | 长文本语言模型 | Llama Community License |
| LongWriter | 长文本生成模型 | Apache-2.0 |
| Gradient Long | 长文本语言模型 | Apache-2.0 |
| MiniCPM Long | 长文本语言模型 | Apache-2.0 |
| ChatGLM3-6B-32K | 长文本对话模型 | 源码可用 |

### 498. 多语言大模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Aya | 多语言大模型 | CC-BY-NC |
| BLOOMZ | 多语言指令模型 | BigScience RAIL |
| mT5 | 多语言文本模型 | Apache-2.0 |
| XGLM | 多语言语言模型 | MIT |
| PolyLM | 多语言语言模型 | MIT |
| SeaLLM | 东南亚多语言大模型 | 源码可用 |
| EuroLLM | 欧洲多语言大模型 | Apache-2.0 |

### 499. 奖励模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| ArmoRM | 多目标奖励模型 | Apache-2.0 |
| OffsetBias | 奖励模型 | Apache-2.0 |
| PairRM | 奖励模型 | Apache-2.0 |
| Prometheus (评估) | 评估奖励模型 | Apache-2.0 |
| UltraRM | 奖励模型 | Apache-2.0 |
| Starling-RM | 奖励模型 | 源码可用 |
| Eurus-RM | 奖励模型 | Apache-2.0 |

### 500. 过程奖励模型

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Math-Shepherd | 过程奖励模型 | MIT |
| OmegaPRM | 过程奖励模型 | Apache-2.0 |
| GenPRM | 生成式过程奖励模型 | MIT |
| ProcessBench | 过程奖励评测基准 | Apache-2.0 |
| Qwen2.5-Math-PRM | 数学过程奖励模型 | Apache-2.0 |
| Skywork-PRM | 过程奖励模型 | 源码可用 |
| RLHFlow-PRM | 过程奖励模型 | Apache-2.0 |

### 501. 评估裁判模型

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Prometheus 2 | 评估裁判模型 | Apache-2.0 |
| JudgeLM | 评估裁判模型 | Apache-2.0 |
| PandaLM | 评估裁判模型 | MIT |
| Auto-J | 评估裁判模型 | Apache-2.0 |
| Con-J | 评估裁判模型 | Apache-2.0 |
| Shepherd | 批评评估模型 | MIT |
| CritiqueLLM | 批评评估模型 | MIT |

### 502. 安全分类模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| WildGuard | 安全分类模型 | Apache-2.0 |
| ShieldGemma | 安全分类模型 | Gemma 许可证 |
| Granite Guardian | 安全分类模型 | Apache-2.0 |
| Aegis | 安全分类模型 | 源码可用 |
| Llama Guard 3 | 安全分类模型 | Llama Community License |
| Prompt Guard | 提示注入检测模型 | Llama Community License |
| ShieldLM | 安全对齐模型 | MIT |

### 503. 毒性与偏见检测补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Perspective API | 毒性检测服务 | 源码可用 |
| HateBERT | 仇恨言论检测模型 | MIT |
| Unitary Toxic-BERT | 毒性检测模型 | MIT |
| HurtLex | 冒犯性词汇资源 | CC-BY |
| CrowS-Pairs | 偏见评测基准 | CC-BY-SA |
| StereoSet | 偏见评测基准 | MIT |
| BBQ | 偏见评测基准 | CC-BY |

### 504. 事实核查模型

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| MiniCheck | 事实核查模型 | MIT |
| AlignScore | 事实一致性评估模型 | MIT |
| FactCC | 事实一致性评估模型 | MIT |
| QAFactEval | 事实一致性评估模型 | MIT |
| SummaC | 摘要事实评估模型 | MIT |
| FactGraph | 事实评估模型 | MIT |
| Lynx | 幻觉检测模型 | Apache-2.0 |

### 505. 训练数据处理补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| datatrove | 大规模文本数据处理框架 | Apache-2.0 |
| text-dedup | 文本去重工具 | MIT |
| Data-Juicer | 数据处理系统 | Apache-2.0 |
| NeMo Curator | 数据整理工具 | Apache-2.0 |
| CCNet | 网页语料处理工具 | MIT |
| KenLM | 语言模型过滤工具 | LGPL-2.1 |
| RedPajama-Data | 预训练数据处理工具 | Apache-2.0 |

### 506. 数据去重与过滤方法

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| MinHash | 近似去重方法 | MIT |
| SemDeDup | 语义去重方法 | MIT |
| D4 | 数据去重方法 | MIT |
| QuRating | 数据质量评分方法 | MIT |
| DSIR | 数据选择方法 | MIT |
| LESS | 数据选择方法 | Apache-2.0 |
| FineWeb-Edu | 教育文本过滤器 | ODC-BY |

### 507. 数据选择与课程学习

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Rho-1 | 数据选择训练方法 | MIT |
| DoReMi | 数据配比优化方法 | MIT |
| RegMix | 数据配比优化方法 | MIT |
| DataComp-LM | 数据选择基准 | MIT |
| DCLM | 数据选择方法 | MIT |
| Selective LM | 数据选择方法 | MIT |
| Curriculum Learning | 课程学习方法 | MIT |

### 508. 合成训练数据补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Orca | 合成推理数据 | MIT |
| Phi-1 | 合成数据训练模型 | MIT |
| TinyStories | 合成故事数据 | CDLA-Sharing |
| Cosmopedia | 合成教科书数据 | Apache-2.0 |
| Magpie | 合成指令数据方法 | Apache-2.0 |
| MathScale | 合成数学数据 | MIT |
| FineMath | 数学预训练数据 | ODC-BY |

### 509. 合成指令数据补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Evol-Instruct | 指令进化方法 | Apache-2.0 |
| OSS-Instruct | 代码指令数据方法 | MIT |
| SelfCodeAlign | 代码指令数据方法 | MIT |
| Code-Feedback | 代码指令数据 | MIT |
| WizardCoder-Python | 代码指令模型 | 源码可用 |
| WebInstruct | 网页指令数据 | MIT |
| StarCoder-Instruct | 代码指令数据 | 源码可用 |

### 510. 预训练语料补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| The Pile | 预训练语料 | MIT |
| RefinedWeb | 网页预训练语料 | ODC-BY |
| RedPajama-V2 | 预训练语料 | Apache-2.0 |
| DCLM-Baseline | 预训练语料 | MIT |
| FineWeb2 | 多语言网页语料 | ODC-BY |
| HPLT | 多语言网页语料 | CC0 |
| CulturaX | 多语言语料 | 源码可用 |

### 511. 分布式优化与并行训练补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| ZeRO | 分片数据并行优化 | MIT |
| FSDP | 全分片数据并行 | BSD-3-Clause |
| ZeRO++ | 分片通信优化 | MIT |
| ZeRO-Infinity | 卸载式分片优化 | MIT |
| Muon | 矩阵优化器 | MIT |
| Sophia | 二阶优化器 | MIT |
| Adafactor | 自适应优化器 | Apache-2.0 |

### 512. 优化器补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| AdamW | 权重衰减优化器 | MIT |
| Lion | 符号动量优化器 | Apache-2.0 |
| Shampoo | 预条件优化器 | Apache-2.0 |
| SOAP | 预条件优化器 | MIT |
| GaLore | 低秩梯度投影优化 | Apache-2.0 |
| LOMO | 低内存优化方法 | Apache-2.0 |
| Apollo (优化器) | 低内存优化器 | Apache-2.0 |

### 513. 学习率调度方法

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Cosine Schedule | 余弦学习率调度 | MIT |
| WSD Schedule | 预热稳定衰减调度 | MIT |
| OneCycle | 一周期学习率调度 | MIT |
| Linear Warmup | 线性预热调度 | MIT |
| Cyclic LR | 周期学习率调度 | MIT |
| ReduceLROnPlateau | 平台期学习率衰减 | BSD-3-Clause |
| LambdaLR | 自定义学习率调度 | BSD-3-Clause |

### 514. 混合精度训练工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| PyTorch AMP | 自动混合精度训练 | BSD-3-Clause |
| GradScaler | 梯度缩放工具 | BSD-3-Clause |
| Transformer Engine | FP8 混合精度库 | Apache-2.0 |
| FP8-LM | FP8 训练框架 | MIT |
| MS-AMP | 混合精度训练工具 | MIT |
| Apex | 混合精度与分布式库 | BSD-3-Clause |
| DeepSpeed AMP | 混合精度训练工具 | MIT |

### 515. 显存优化技术

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Activation Checkpointing | 激活检查点技术 | BSD-3-Clause |
| CPU Offload | CPU 卸载技术 | MIT |
| NVMe Offload | NVMe 卸载技术 | MIT |
| Activation Offloading | 激活卸载技术 | MIT |
| Selective Checkpointing | 选择性检查点技术 | Apache-2.0 |
| Paged Optimizer | 分页优化器 | MIT |
| 8-bit Optimizer | 8 位优化器 | MIT |

### 516. 训练稳定性技术

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| QK-Norm | 注意力归一化技术 | MIT |
| Z-Loss | 训练稳定性损失 | Apache-2.0 |
| Logit Softcapping | 输出软截断技术 | Apache-2.0 |
| Gradient Clipping | 梯度裁剪技术 | MIT |
| Loss Spike Detection | 损失尖峰检测 | MIT |
| μP | 最大更新参数化 | MIT |
| Tensor Programs | 张量程序理论 | MIT |

### 517. 归一化方法

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| RMSNorm | 均方根归一化 | MIT |
| LayerNorm | 层归一化 | MIT |
| BatchNorm | 批归一化 | MIT |
| GroupNorm | 组归一化 | MIT |
| DeepNorm | 深层归一化方法 | MIT |
| Sandwich-LN | 三明治层归一化 | MIT |
| Pre-LN | 前置层归一化 | MIT |

### 518. 位置编码补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Sinusoidal Encoding | 正弦位置编码 | MIT |
| Learned Positional Embedding | 可学习位置嵌入 | MIT |
| T5 Relative Position | T5 相对位置编码 | Apache-2.0 |
| Shaw Relative Position | Shaw 相对位置编码 | MIT |
| Transformer-XL Relative | Transformer-XL 相对编码 | Apache-2.0 |
| NoPE | 无位置编码方法 | MIT |
| FoPE | 傅里叶位置编码 | MIT |

### 519. 激活函数补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| GELU | 高斯误差线性激活 | MIT |
| SwiGLU | 门控线性激活 | MIT |
| GeGLU | GELU 门控激活 | MIT |
| ReGLU | ReLU 门控激活 | MIT |
| SiLU | Sigmoid 线性激活 | MIT |
| Mish | 自正则激活函数 | MIT |
| ELU | 指数线性激活 | MIT |

### 520. 损失函数补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Focal Loss | 焦点损失函数 | MIT |
| Dice Loss | Dice 损失函数 | MIT |
| Contrastive Loss | 对比损失函数 | MIT |
| Triplet Loss | 三元组损失函数 | MIT |
| InfoNCE | 对比学习损失 | MIT |
| CTC Loss | 连接时序分类损失 | MIT |
| KL Divergence Loss | KL 散度损失 | MIT |

### 521. 正则化方法

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Dropout | 随机失活正则化 | MIT |
| Weight Decay | 权重衰减正则化 | MIT |
| Label Smoothing | 标签平滑正则化 | MIT |
| Mixup | 样本混合正则化 | MIT |
| CutMix | 区域混合正则化 | MIT |
| Stochastic Depth | 随机深度正则化 | MIT |
| NEFTune | 噪声嵌入微调 | MIT |

### 522. 批处理与序列打包

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Gradient Accumulation | 梯度累积方法 | MIT |
| Micro-batching | 微批次处理方法 | MIT |
| Sequence Packing | 序列打包方法 | Apache-2.0 |
| Dynamic Batching | 动态批处理方法 | MIT |
| Length Grouping | 长度分组批处理 | Apache-2.0 |
| Token Budgeting | 令牌预算批处理 | MIT |
| Bucketing | 分桶批处理方法 | MIT |

### 523. 解码策略补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Greedy Decoding | 贪心解码策略 | MIT |
| Beam Search | 束搜索解码策略 | MIT |
| Top-k Sampling | Top-k 采样策略 | MIT |
| Top-p Sampling | 核采样策略 | MIT |
| Temperature Sampling | 温度采样策略 | MIT |
| Min-p Sampling | Min-p 采样策略 | MIT |
| Typical Sampling | 典型采样策略 | MIT |

### 524. 约束解码方法

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Constrained Decoding | 约束解码方法 | MIT |
| Grammar-Constrained Decoding | 语法约束解码 | MIT |
| FSM Decoding | 有限状态机解码 | MIT |
| Trie-Constrained Decoding | 前缀树约束解码 | MIT |
| Lexically Constrained Decoding | 词汇约束解码 | MIT |
| Guided Decoding | 引导式解码方法 | MIT |
| Structured Generation | 结构化生成方法 | MIT |

### 525. 推理搜索方法

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Best-of-N | 多候选择优推理 | MIT |
| Self-Consistency | 自洽性推理方法 | MIT |
| Majority Voting | 多数投票推理 | MIT |
| Tree of Thoughts | 思维树推理 | MIT |
| Graph of Thoughts | 思维图推理 | MIT |
| Reflexion | 反思式智能体方法 | MIT |
| MCTS (推理) | 蒙特卡洛树搜索推理 | MIT |

### 526. 提示优化方法补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| PromptBreeder | 提示词进化优化 | Apache-2.0 |
| OPRO | 优化器提示优化 | Apache-2.0 |
| APE | 自动提示工程 | MIT |
| EvoPrompt | 进化提示优化 | MIT |
| TextGrad | 文本梯度优化 | MIT |
| ProTeGi | 提示梯度优化 | MIT |
| PromptAgent | 提示智能体优化 | MIT |

### 527. 上下文压缩方法

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| LLMLingua | 提示词压缩方法 | MIT |
| LongLLMLingua | 长上下文压缩方法 | MIT |
| Selective Context | 选择性上下文压缩 | MIT |
| RECOMP | 检索上下文压缩 | MIT |
| AutoCompressor | 自动上下文压缩 | MIT |
| ICAE | 上下文自编码压缩 | MIT |
| Gist Tokens | 要旨令牌压缩 | MIT |

### 528. KV 缓存优化补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| H2O | 重击者 KV 缓存淘汰 | MIT |
| StreamingLLM | 流式长上下文缓存 | MIT |
| SnapKV | KV 缓存压缩方法 | MIT |
| PyramidKV | 金字塔 KV 缓存 | MIT |
| KVQuant | KV 缓存量化 | MIT |
| KIVI | KV 缓存量化方法 | MIT |
| GEAR | KV 缓存压缩框架 | MIT |

### 529. 检索增强方法补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| HyDE | 假设文档嵌入检索 | MIT |
| Query2Doc | 查询扩展检索方法 | MIT |
| Step-Back Prompting | 后退一步提示方法 | MIT |
| Multi-Query Retrieval | 多查询检索方法 | MIT |
| Reciprocal Rank Fusion | 倒数排名融合 | MIT |
| Maximal Marginal Relevance | 最大边际相关性 | MIT |
| Parent Document Retrieval | 父文档检索方法 | MIT |

### 530. 重排序方法补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| MonoT5 | 单阶段重排序模型 | Apache-2.0 |
| RankGPT | 大模型列表重排序 | MIT |
| RankLLaMA | LLaMA 重排序模型 | MIT |
| BGE Reranker | BGE 重排序模型 | MIT |
| Cohere Rerank | Cohere 重排序服务 | 源码可用 |
| Jina Reranker | Jina 重排序模型 | Apache-2.0 |
| Voyage Rerank | Voyage 重排序服务 | 源码可用 |

### 531. 智能体规划方法

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| ReAct | 推理与行动智能体 | MIT |
| Plan-and-Solve | 先规划后求解方法 | MIT |
| HuggingGPT | 模型调度智能体 | MIT |
| TaskWeaver | 代码优先智能体框架 | MIT |
| LLMCompiler | 并行函数调用规划 | MIT |
| ADaPT | 自适应任务分解 | MIT |
| DEPS | 描述解释规划选择 | MIT |

### 532. 工具调用方法补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Toolformer | 自监督工具学习 | MIT |
| Gorilla | API 调用大模型 | Apache-2.0 |
| ToolLLM | 工具使用大模型 | MIT |
| ToolBench | 工具使用基准 | MIT |
| API-Bench | API 调用基准 | Apache-2.0 |
| TaskBench | 任务工具基准 | MIT |
| BFCL | 函数调用排行榜基准 | Apache-2.0 |

### 533. 多智能体协作方法

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| ChatDev | 软件开发智能体团队 | Apache-2.0 |
| AgentVerse | 多智能体协作框架 | MIT |
| MacNet | 多智能体协作网络 | MIT |
| DyLAN | 动态智能体网络 | MIT |
| Multi-Agent Debate | 多智能体辩论方法 | MIT |
| Mixture-of-Agents | 智能体混合方法 | MIT |
| AgentPrune | 智能体通信剪枝 | MIT |

### 534. 自我改进与反思方法

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Self-Refine | 自我精炼方法 | MIT |
| CRITIC | 工具交互自我修正 | MIT |
| Self-Debug | 自我调试方法 | MIT |
| Chain-of-Verification | 验证链方法 | MIT |
| Self-Verification | 自我验证方法 | MIT |
| Self-Correction | 自我纠错方法 | MIT |
| Iterative Refinement | 迭代精炼方法 | MIT |

### 535. 思维链提示方法

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Chain-of-Thought | 思维链提示方法 | MIT |
| Zero-Shot CoT | 零样本思维链 | MIT |
| Few-Shot CoT | 少样本思维链 | MIT |
| Least-to-Most | 由易到难提示 | MIT |
| Self-Ask | 自我提问推理 | MIT |
| Analogical Prompting | 类比提示方法 | MIT |
| EmotionPrompt | 情感提示方法 | MIT |

### 536. 程序辅助推理方法

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Program-of-Thoughts | 程序思维推理 | MIT |
| PAL | 程序辅助语言模型 | MIT |
| Chain-of-Code | 代码链推理 | MIT |
| CodeAct | 代码行动智能体 | MIT |
| InterCode | 交互代码推理 | MIT |
| ViperGPT | 视觉程序推理 | MIT |
| Chameleon | 组合工具推理 | MIT |

### 537. 检索推理方法

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| IRCoT | 交错检索思维链 | MIT |
| ITER-RETGEN | 迭代检索生成 | MIT |
| FLARE | 前瞻主动检索 | MIT |
| Self-RAG | 自反思检索增强 | MIT |
| Adaptive-RAG | 自适应检索增强 | MIT |
| Corrective RAG | 纠正型检索增强 | MIT |
| Speculative RAG | 推测型检索增强 | MIT |

### 538. 智能体记忆方法补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Generative Agents | 生成式智能体记忆 | MIT |
| MemoryBank | 智能体记忆库 | MIT |
| LongMemEval | 长记忆评测基准 | MIT |
| LoCoMo | 长对话记忆基准 | MIT |
| PersonaMem | 人设记忆基准 | MIT |
| MemBench | 记忆评测基准 | MIT |
| MemoryOS | 智能体记忆操作系统 | Apache-2.0 |

### 539. 计算机使用智能体补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| SeeClick | 界面元素定位模型 | Apache-2.0 |
| OS-Atlas | 操作系统界面模型 | Apache-2.0 |
| UI-TARS | 界面智能体模型 | Apache-2.0 |
| CogAgent | 视觉界面智能体 | Apache-2.0 |
| Ferret-UI | 移动界面理解模型 | MIT |
| ScreenSpot | 界面定位基准 | MIT |
| AndroidControl | 安卓控制数据集 | Apache-2.0 |

### 540. 网页智能体基准补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Mind2Web | 网页任务基准 | MIT |
| WorkArena | 企业网页任务基准 | MIT |
| WebVoyager | 网页智能体评测 | MIT |
| AssistantBench | 助手任务基准 | MIT |
| SeeAct | 网页智能体评测框架 | MIT |
| AgentBench | 智能体综合基准 | Apache-2.0 |
| TheAgentCompany | 企业任务智能体基准 | MIT |

### 541. 代码智能体基准补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| SWE-Gym | 代码智能体训练环境 | MIT |
| SWE-smith | 合成代码任务生成 | MIT |
| Commit0 | 从零构建库基准 | MIT |
| RepoBench | 仓库级代码基准 | MIT |
| CrossCodeEval | 跨文件代码补全基准 | MIT |
| Multi-SWE-bench | 多语言代码修复基准 | Apache-2.0 |
| SWE-Lancer | 自由职业代码基准 | MIT |

### 542. 数学推理基准补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| SVAMP | 数学应用题变体基准 | MIT |
| MATH (基准) | 竞赛数学基准 | MIT |
| AIME | 美国数学邀请赛题集 | MIT |
| AMC | 美国数学竞赛题集 | MIT |
| OlympiadBench | 奥林匹克竞赛基准 | MIT |
| MathVista | 数学视觉推理基准 | MIT |
| MathVision | 数学视觉基准 | MIT |

### 543. 科学推理基准

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| GPQA | 研究生级科学问答 | MIT |
| SciBench | 大学科学问题基准 | MIT |
| TheoremQA | 定理问答基准 | MIT |
| MMLU-Pro | 增强多任务语言理解 | MIT |
| ARC-AGI | 抽象推理基准 | Apache-2.0 |
| Humanity's Last Exam | 人类最后考试基准 | MIT |
| FrontierMath | 前沿数学研究基准 | 源码可用 |

### 544. 多模态基准补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| MMMU | 大规模多学科多模态基准 | Apache-2.0 |
| MMStar | 多模态能力基准 | MIT |
| Video-MME | 视频多模态基准 | MIT |
| MLVU | 长视频理解基准 | MIT |
| MVBench | 视频理解基准 | MIT |
| TempCompass | 视频时序理解基准 | MIT |
| Perception Test | 感知测试基准 | CC-BY-4.0 |

### 545. 长上下文基准补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| SCROLLS | 长文本基准套件 | MIT |
| NarrativeQA | 长篇叙事问答基准 | MIT |
| NovelQA | 长篇小说问答基准 | MIT |
| QuALITY | 长文本阅读理解基准 | MIT |
| Loong | 长上下文多任务基准 | MIT |
| HELMET | 长上下文评测套件 | MIT |
| LongICLBench | 长上下文学习基准 | MIT |

### 546. 智能体安全基准

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| AgentHarm | 智能体危害基准 | MIT |
| ASB | 智能体安全基准 | MIT |
| AgentDojo | 智能体提示注入基准 | MIT |
| InjecAgent | 间接提示注入基准 | MIT |
| ToolEmu | 工具智能体风险评测 | MIT |
| SafeArena | 网页智能体安全基准 | MIT |
| RedCode | 代码智能体安全基准 | MIT |

### 547. 医学基准补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| MedQA | 医学考试问答基准 | MIT |
| MedMCQA | 医学多选题基准 | MIT |
| PubMedQA | 生物医学问答基准 | MIT |
| HeadQA | 医疗考试问答基准 | MIT |
| MedBullets | 医学要点问答基准 | MIT |
| JAMA Clinical Challenge | 临床病例挑战基准 | 源码可用 |
| MedXpertQA | 专家级医学问答基准 | MIT |

### 548. 法律基准补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| LegalBench | 法律推理基准 | MIT |
| LawBench | 中文法律基准 | MIT |
| LexGLUE | 法律理解基准套件 | MIT |
| CaseHOLD | 法律判例持有基准 | MIT |
| CUAD | 合同理解基准 | CC-BY-4.0 |
| MAUD | 并购协议理解基准 | CC-BY-4.0 |
| LEDGAR | 合同条款分类基准 | MIT |

### 549. 金融基准补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| FinQA | 金融数值问答基准 | MIT |
| TAT-QA | 表格文本金融问答 | MIT |
| ConvFinQA | 对话金融问答基准 | MIT |
| DocFinQA | 长文档金融问答 | MIT |
| FinBen | 金融大模型基准 | MIT |
| FLUE | 金融语言理解基准 | MIT |
| BizBench | 商业量化推理基准 | MIT |

### 550. 语音基准补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Switchboard | 电话对话语音基准 | 源码可用 |
| LibriTTS | 语音合成基准 | CC-BY-4.0 |
| AISHELL | 中文语音识别基准 | Apache-2.0 |
| WenetSpeech | 中文语音识别数据集 | CC-BY-4.0 |
| GigaSpeech | 大规模英语语音基准 | Apache-2.0 |
| VoxPopuli | 多语言语音基准 | CC0-1.0 |
| FLEURS | 多语言语音理解基准 | CC-BY-4.0 |

### 551. 图像基准补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| STL-10 | 图像分类基准 | MIT |
| LVIS | 长尾实例分割基准 | CC-BY-4.0 |
| CIFAR-10 | 图像分类基准 | MIT |
| CIFAR-100 | 细粒度图像分类基准 | MIT |
| Places365 | 场景识别基准 | MIT |
| iNaturalist | 物种识别基准 | CC-BY-4.0 |
| ObjectNet | 目标识别鲁棒性基准 | MIT |

### 552. 视频基准补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Kinetics-700 | 动作识别基准 | CC-BY-4.0 |
| Something-Something V2 | 手势动作基准 | 源码可用 |
| UCF101 | 动作识别基准 | MIT |
| HMDB51 | 人体动作基准 | MIT |
| ActivityNet | 活动理解基准 | MIT |
| Moments in Time | 动态场景基准 | MIT |
| Epic-Kitchens | 第一视角厨房基准 | CC-BY-NC-4.0 |

### 553. 知识蒸馏方法补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Self-Distillation | 自蒸馏方法 | MIT |
| Online Distillation | 在线蒸馏方法 | MIT |
| Co-Distillation | 协同蒸馏方法 | MIT |
| Deep Mutual Learning | 深度互学习方法 | MIT |
| Relational KD | 关系知识蒸馏 | MIT |
| Contrastive Representation Distillation | 对比表征蒸馏 | MIT |
| Logit Standardization KD | 标准化逻辑蒸馏 | MIT |

### 554. 模型剪枝方法补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Magnitude Pruning | 幅度剪枝方法 | MIT |
| Lottery Ticket Hypothesis | 彩票假设剪枝 | MIT |
| Movement Pruning | 移动剪枝方法 | MIT |
| SparseGPT | 大模型稀疏剪枝 | Apache-2.0 |
| LLM-Pruner | 大模型结构剪枝 | MIT |
| Sheared LLaMA | 剪切式模型压缩 | MIT |
| SliceGPT | 切片式模型压缩 | MIT |

### 555. 神经架构搜索补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| DARTS | 可微架构搜索 | MIT |
| ENAS | 高效神经架构搜索 | MIT |
| ProxylessNAS | 无代理架构搜索 | MIT |
| Once-for-All | 一次训练多架构 | MIT |
| FBNet | 硬件感知架构搜索 | MIT |
| MnasNet | 平台感知架构搜索 | Apache-2.0 |
| ChamNet | 代理模型架构搜索 | MIT |

### 556. 超参数优化方法补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Random Search | 随机搜索优化 | MIT |
| Grid Search | 网格搜索优化 | MIT |
| Bayesian Optimization | 贝叶斯优化方法 | MIT |
| TPE | 树结构帕森估计 | MIT |
| Hyperband | 多保真优化方法 | MIT |
| BOHB | 贝叶斯多保真优化 | Apache-2.0 |
| ASHA | 异步连续减半优化 | Apache-2.0 |

### 557. 主动学习方法补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Uncertainty Sampling | 不确定性采样 | MIT |
| Query-by-Committee | 委员会查询采样 | MIT |
| Core-Set | 核心集主动学习 | MIT |
| BADGE | 梯度嵌入主动学习 | MIT |
| BALD | 贝叶斯主动学习 | MIT |
| Cluster-Margin | 聚类边际采样 | MIT |
| TypiClust | 典型聚类采样 | MIT |

### 558. 弱监督方法补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Data Programming | 数据编程弱监督 | Apache-2.0 |
| FlyingSquid | 弱监督标签模型 | MIT |
| Wrench | 弱监督基准工具 | MIT |
| WeaSEL | 弱监督端到端学习 | MIT |
| ASTRA | 弱监督规则选择 | MIT |
| Snuba | 弱监督标注函数生成 | MIT |
| Denoising Weak Supervision | 弱监督去噪方法 | MIT |

### 559. 半监督学习方法

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| FixMatch | 一致性半监督学习 | Apache-2.0 |
| MixMatch | 混合匹配半监督学习 | MIT |
| Mean Teacher | 均值教师半监督学习 | MIT |
| Pseudo-Labeling | 伪标签半监督学习 | MIT |
| UDA | 无监督数据增强 | Apache-2.0 |
| FlexMatch | 灵活阈值半监督学习 | MIT |
| FreeMatch | 自适应半监督学习 | MIT |

### 560. 自监督学习方法补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| SimCLR | 简单对比自监督学习 | Apache-2.0 |
| MoCo | 动量对比学习 | CC-BY-NC-4.0 |
| BYOL | 自举潜在表征学习 | Apache-2.0 |
| VICReg | 方差不变协方差正则 | MIT |
| Barlow Twins | 冗余约减自监督学习 | MIT |
| SwAV | 聚类分配自监督学习 | CC-BY-NC-4.0 |
| SimSiam | 简单孪生自监督学习 | CC-BY-NC-4.0 |

### 561. 对比学习方法补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| NT-Xent | 归一化温度交叉熵 | MIT |
| SupCon | 监督对比学习 | MIT |
| PCL | 原型对比学习 | MIT |
| Contrastive Predictive Coding | 对比预测编码 | MIT |
| AMDIM | 增强多尺度信息最大化 | MIT |
| MoCo v3 | 动量对比第三版 | CC-BY-NC-4.0 |
| DCL | 解耦对比学习 | MIT |

### 562. 元学习方法

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| MAML | 模型无关元学习 | MIT |
| Reptile | 一阶元学习方法 | MIT |
| Prototypical Networks | 原型网络元学习 | MIT |
| Matching Networks | 匹配网络元学习 | MIT |
| Relation Networks | 关系网络元学习 | MIT |
| Meta-SGD | 元随机梯度下降 | MIT |
| LEO | 潜在嵌入优化元学习 | MIT |

### 563. 持续学习方法

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| EWC | 弹性权重巩固 | MIT |
| LwF | 无遗忘学习方法 | MIT |
| iCaRL | 增量分类器表征学习 | MIT |
| GEM | 梯度情景记忆 | MIT |
| A-GEM | 平均梯度情景记忆 | MIT |
| PackNet | 打包网络持续学习 | MIT |
| DER | 暗经验回放 | MIT |

### 564. 迁移学习方法补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Domain Adaptation | 领域自适应方法 | MIT |
| DANN | 领域对抗神经网络 | MIT |
| CORAL | 相关对齐迁移方法 | MIT |
| Transfer Component Analysis | 迁移成分分析 | MIT |
| Multi-Task Learning | 多任务学习方法 | MIT |
| Zero-Shot Learning | 零样本学习方法 | MIT |
| Few-Shot Learning | 少样本学习方法 | MIT |

### 565. 强化学习算法补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| SAC | 软演员评论家算法 | MIT |
| TD3 | 双延迟确定性策略梯度 | MIT |
| DDPG | 深度确定性策略梯度 | MIT |
| TRPO | 信赖域策略优化 | MIT |
| A2C | 优势演员评论家 | MIT |
| DQN | 深度 Q 网络 | MIT |
| Rainbow | Rainbow 强化学习 | MIT |

### 566. 模仿学习方法

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Behavioral Cloning | 行为克隆方法 | MIT |
| DAgger | 数据集聚合模仿学习 | MIT |
| GAIL | 生成对抗模仿学习 | MIT |
| AIRL | 对抗逆强化学习 | MIT |
| Inverse Reinforcement Learning | 逆强化学习方法 | MIT |
| Inverse Dynamics Model | 逆动力学模型 | MIT |
| BCO | 行为克隆观察学习 | MIT |

### 567. 离线强化学习方法

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| CQL | 保守 Q 学习 | MIT |
| IQL | 隐式 Q 学习 | MIT |
| BCQ | 批量约束 Q 学习 | MIT |
| BEAR | 批量误差减少方法 | MIT |
| TD3+BC | TD3 行为克隆正则 | MIT |
| Decision Transformer | 决策变换器 | MIT |
| RvS | 通过监督的强化学习 | MIT |

### 568. 多智能体强化学习方法

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| MADDPG | 多智能体确定性策略梯度 | MIT |
| QMIX | 单调价值分解方法 | MIT |
| MAPPO | 多智能体近端策略优化 | MIT |
| VDN | 价值分解网络 | MIT |
| COMA | 反事实多智能体梯度 | MIT |
| QTRAN | Q 值变换方法 | MIT |
| MAAC | 多智能体演员注意力评论家 | MIT |

### 569. 层次强化学习方法

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Options Framework | 选项框架层次强化学习 | MIT |
| FeUdal Networks | 封建网络层次学习 | MIT |
| HIRO | 数据高效层次强化学习 | MIT |
| HAC | 层次演员评论家 | MIT |
| Director | 导演层次智能体 | MIT |
| DIAYN | 多样性即所需技能 | MIT |
| VIC | 变分内在控制 | MIT |

### 570. 模型强化学习方法

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| MBPO | 基于模型的策略优化 | MIT |
| PETS | 概率集成轨迹采样 | MIT |
| PlaNet | 深度规划网络 | MIT |
| MuZero | 无模型规划智能体 | MIT |
| AlphaZero | 通用棋类智能体 | MIT |
| EfficientZero | 高效模型强化学习 | MIT |
| TD-MPC | 时序差分模型预测控制 | MIT |

### 571. 探索与内在动机方法

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| ICM | 内在好奇心模块 | MIT |
| RND | 随机网络蒸馏探索 | MIT |
| Go-Explore | 归档式探索方法 | MIT |
| NovelPath | 新颖路径探索 | MIT |
| Plan2Explore | 规划探索方法 | MIT |
| Disagreement | 集成不一致探索 | MIT |
| APT | 无监督预训练探索 | MIT |

### 572. 奖励建模与偏好学习补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Bradley-Terry Model | 偏好比较模型 | MIT |
| Preference Transformer | 偏好变换器 | MIT |
| Trajectory Ranking | 轨迹排序偏好学习 | MIT |
| Dueling Bandits | 决斗老虎机偏好学习 | MIT |
| PbRL | 偏好强化学习 | MIT |
| SURF | 半监督奖励学习 | MIT |
| RLAIF | AI 反馈强化学习 | MIT |

### 573. 安全强化学习方法

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Constrained Policy Optimization | 约束策略优化 | MIT |
| Lagrangian RL | 拉格朗日强化学习 | MIT |
| Shielding | 安全屏蔽方法 | MIT |
| Recovery RL | 恢复强化学习 | MIT |
| Safe Exploration | 安全探索方法 | MIT |
| Risk-Sensitive RL | 风险敏感强化学习 | MIT |
| CVaR RL | 条件风险价值强化学习 | MIT |

### 574. 目标条件强化学习

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| HER | 事后经验回放 | MIT |
| Universal Value Function Approximators | 通用价值函数逼近 | MIT |
| GoFAR | 目标条件强化学习方法 | MIT |
| RIG | 奖励内在引导 | MIT |
| Skew-Fit | 偏斜拟合探索 | MIT |
| MEGA | 最大熵目标成就 | MIT |
| PEG | 规划探索目标方法 | MIT |

### 575. 技能发现方法

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| SPiRL | 技能先验强化学习 | MIT |
| SkiLD | 技能动力学学习 | MIT |
| DADS | 动力学感知技能发现 | MIT |
| APS | 主动预训练技能 | MIT |
| LSD | 线性技能发现 | MIT |
| CeSD | 中心技能发现 | MIT |
| METRA | 度量技能发现 | MIT |

### 576. 世界模型方法补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| DreamerV3 | 通用世界模型智能体 | MIT |
| IRIS | 变换器世界模型 | MIT |
| DIAMOND | 扩散世界模型 | MIT |
| STEVE-1 | 指令跟随世界智能体 | MIT |
| Genie | 生成式交互环境 | Apache-2.0 |
| Oasis | 实时生成世界模型 | MIT |
| GameNGen | 神经游戏引擎 | MIT |

### 577. 机器人操作模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| RT-1 | 机器人变换器模型 | Apache-2.0 |
| RT-2 | 视觉语言动作模型 | Apache-2.0 |
| Open X-Embodiment | 跨机器人数据集 | Apache-2.0 |
| BridgeData V2 | 机器人操作数据集 | MIT |
| DROID | 分布式机器人数据集 | MIT |
| RoboCasa | 家庭机器人仿真 | MIT |
| LIBERO | 机器人终身学习基准 | MIT |

### 578. 自动驾驶模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| UniAD | 统一自动驾驶框架 | Apache-2.0 |
| VAD | 向量化自动驾驶 | Apache-2.0 |
| BEVFormer | 鸟瞰图变换器感知 | Apache-2.0 |
| BEVFusion | 鸟瞰图多传感器融合 | Apache-2.0 |
| DriveLM | 驾驶语言模型 | MIT |
| EMMA | 端到端多模态驾驶模型 | 源码可用 |
| GAIA-1 | 生成式自动驾驶世界模型 | 源码可用 |

### 579. 人形机器人工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Humanoid-Gym | 人形机器人训练环境 | MIT |
| HOVER | 人形全身控制 | MIT |
| ExBody | 表现力人形控制 | MIT |
| ASAP | 人形技能对齐模拟 | MIT |
| HumanPlus | 人形影子学习 | MIT |
| Mobile ALOHA | 移动双臂机器人 | MIT |
| ALOHA | 低成本双臂遥操作 | MIT |

### 580. 灵巧手与抓取工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| DexCap | 灵巧手动作捕捉 | MIT |
| DexMV | 灵巧手模仿学习 | MIT |
| GraspNet | 抓取姿态数据集 | MIT |
| AnyGrasp | 通用抓取检测 | MIT |
| Contact-GraspNet | 接触抓取网络 | MIT |
| 6-DoF GraspNet | 六自由度抓取网络 | MIT |
| DexGraspNet | 灵巧抓取数据集 | MIT |

### 581. 导航模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| ViNT | 视觉导航变换器 | MIT |
| NoMaD | 导航扩散模型 | MIT |
| GNM | 通用导航模型 | MIT |
| CityWalker | 城市步行导航模型 | MIT |
| NaVILA | 视觉语言导航模型 | MIT |
| Uni-NaVid | 统一导航视频模型 | MIT |
| NavDP | 导航扩散策略 | MIT |

### 582. 空间智能模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| SpatialVLM | 空间视觉语言模型 | MIT |
| SpatialLM | 空间语言模型 | MIT |
| VLM-3R | 三维重建视觉语言模型 | MIT |
| SpatialRGPT | 区域空间理解模型 | MIT |
| SceneLLM | 场景语言模型 | MIT |
| 3D-LLM | 三维大语言模型 | MIT |
| PointLLM | 点云大语言模型 | MIT |

### 583. 机器人仿真环境补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| RoboTwin | 双臂机器人仿真基准 | MIT |
| CALVIN | 长时程语言条件操作基准 | MIT |
| RLBench | 机器人学习任务基准 | MIT |
| Meta-World | 多任务机器人学习基准 | MIT |
| Ravens | 桌面操作仿真任务集 | MIT |
| robosuite | 模块化机器人仿真框架 | MIT |
| AI2-THOR | 交互式室内具身仿真环境 | Apache-2.0 |

### 584. 自动驾驶数据集补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| nuScenes | 多传感器自动驾驶数据集 | 源码可用 |
| Argoverse 2 | 运动预测与感知数据集 | 源码可用 |
| BDD100K | 多样化驾驶视频数据集 | BSD-3-Clause |
| ONCE | 大规模点云驾驶数据集 | 源码可用 |
| PandaSet | 激光雷达与相机驾驶数据集 | 源码可用 |
| Lyft Level 5 | 自动驾驶感知预测数据集 | 源码可用 |
| KITTI | 经典自动驾驶视觉基准 | 源码可用 |

### 585. 具身智能基准补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| BEHAVIOR-1K | 日常活动具身基准 | MIT |
| EmbodiedBench | 多模态具身智能体基准 | MIT |
| VLABench | 视觉语言动作基准 | MIT |
| SimplerEnv | 机器人策略仿真评估环境 | MIT |
| HumanoidBench | 人形机器人控制基准 | MIT |
| OmniGibson | 交互式具身仿真平台 | MIT |
| RoboArena | 分布式机器人策略评估 | MIT |

### 586. 三维场景理解数据集

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| ScanNet | 室内三维场景数据集 | 源码可用 |
| Matterport3D | 大规模室内三维数据集 | 源码可用 |
| 3D-FRONT | 室内场景合成数据集 | 源码可用 |
| HM3D | 具身导航三维场景集 | 源码可用 |
| Replica | 高保真室内场景重建集 | 源码可用 |
| ScanRefer | 三维指代表达定位数据集 | MIT |
| MultiScan | 多传感器室内扫描数据集 | 源码可用 |

### 587. 视觉定位与指代表达

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| RefCOCO | 指代表达理解数据集 | 源码可用 |
| Flickr30K Entities | 短语定位数据集 | 源码可用 |
| MDETR | 调制检测变换器 | MIT |
| GLIP | 语言图像预训练定位模型 | MIT |
| OWL-ViT | 开放词汇目标检测模型 | Apache-2.0 |
| Shikra | 指代对话多模态模型 | Apache-2.0 |
| Kosmos-2 | 多模态定位大模型 | MIT |

### 588. 图像描述模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| GIT | 生成式图像文本模型 | MIT |
| OFA | 统一多模态预训练模型 | MIT |
| VinVL | 视觉语言预训练模型 | MIT |
| Oscar | 对象语义对齐预训练 | MIT |
| ClipCap | CLIP 图像描述模型 | MIT |
| SmallCap | 轻量图像描述模型 | MIT |
| CoCa | 对比式描述预训练模型 | Apache-2.0 |

### 589. 视频描述数据集补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| MSR-VTT | 视频描述基准数据集 | 源码可用 |
| ActivityNet Captions | 密集视频描述数据集 | 源码可用 |
| VATEX | 中英双语视频描述数据集 | 源码可用 |
| LSMDC | 电影视频描述数据集 | 源码可用 |
| YouCook2 | 烹饪视频描述数据集 | 源码可用 |
| Vid2Seq | 密集视频字幕模型 | Apache-2.0 |
| mPLUG-Video | 视频理解多模态模型 | Apache-2.0 |

### 590. 视觉问答数据集补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| VQAv2 | 视觉问答基准数据集 | CC BY 4.0 |
| GQA | 场景图视觉问答数据集 | CC BY 4.0 |
| Visual7W | 多选视觉问答数据集 | 源码可用 |
| OK-VQA | 外部知识视觉问答 | CC BY 4.0 |
| A-OKVQA | 常识视觉问答数据集 | CC BY 4.0 |
| TextVQA | 图像文字问答数据集 | CC BY 4.0 |
| ChartQA | 图表问答数据集 | GPL-3.0 |

### 591. 图表理解模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| ChartLlama | 图表理解多模态模型 | MIT |
| UniChart | 统一图表理解模型 | MIT |
| MatCha | 图表数学预训练模型 | Apache-2.0 |
| DePlot | 图表转表格模型 | Apache-2.0 |
| OneChart | 统一图表理解模型 | MIT |
| ChartReader | 图表阅读模型 | MIT |
| ChartAssistant | 图表助手多模态模型 | MIT |

### 592. 文档版面分析补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| PubLayNet | 文档版面分析数据集 | CDLA-Permissive |
| DocBank | 文档版面基准数据集 | 源码可用 |
| DocLayNet | 多领域版面数据集 | CDLA-Permissive |
| D4LA | 文档版面分析数据集 | Apache-2.0 |
| LayoutParser | 文档版面解析工具包 | Apache-2.0 |
| TableBank | 表格检测识别数据集 | 源码可用 |
| DocStructBench | 文档结构基准 | MIT |

### 593. 手写识别工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| IAM Handwriting | 英文手写数据库 | 源码可用 |
| RIMES | 法文手写识别数据集 | 源码可用 |
| HTR-United | 手写文本识别数据目录 | MIT |
| Kraken | 历史文档 OCR 引擎 | Apache-2.0 |
| Calamari | 手写文本识别引擎 | Apache-2.0 |
| PyLaia | 手写识别深度学习工具 | MIT |
| DAN | 文档注意力网络识别 | MIT |

### 594. 场景文字检测补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| CRAFT | 字符区域感知文字检测 | MIT |
| DBNet | 可微分二值化文字检测 | Apache-2.0 |
| PSENet | 渐进尺度扩展文字检测 | MIT |
| TextSnake | 任意形状文字检测 | MIT |
| EAST | 高效场景文字检测 | MIT |
| PAN | 像素聚合文字检测 | MIT |
| ABCNet | 贝塞尔曲线文字检测 | MIT |

### 595. 数学公式识别工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| LaTeX-OCR | 公式图片转 LaTeX | MIT |
| pix2tex | 公式识别工具包 | MIT |
| Texify | 公式与文本识别模型 | GPL-3.0 |
| UniMERNet | 统一数学公式识别模型 | Apache-2.0 |
| MathReader | 数学公式阅读识别 | MIT |
| im2latex-100k | 公式识别数据集 | 源码可用 |
| CROHME | 手写数学表达式竞赛数据 | 源码可用 |

### 596. 乐谱识别工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Audiveris | 光学乐谱识别软件 | AGPL-3.0 |
| oemer | 端到端乐谱识别 | MIT |
| homr | 乐谱识别深度学习工具 | MIT |
| SMT | 乐谱变换器模型 | MIT |
| SheetVision | 乐谱视觉识别工具 | MIT |
| MusicOCR | 乐谱 OCR 工具 | MIT |
| DeepScores | 乐谱识别数据集 | 源码可用 |

### 597. 化学结构识别工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| DECIMER | 化学结构图像识别 | MIT |
| MolScribe | 分子结构图像解析 | MIT |
| OSRA | 化学结构识别工具 | GPL-2.0 |
| Imago | 化学结构识别引擎 | GPL-3.0 |
| STOUT | IUPAC 名称转 SMILES | MIT |
| DECIMER-Image-Transformer | 化学图像变换器模型 | MIT |
| MolGrapher | 分子图识别模型 | MIT |

### 598. 生物医学语言模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| PubTator | 生物医学实体标注工具 | 源码可用 |
| BioMistral | 生物医学大语言模型 | Apache-2.0 |
| BioMedLM | 生物医学语言模型 | 源码可用 |
| Meditron | 医疗大语言模型 | Llama Community（源码可用） |
| BlueBERT | 生物医学临床预训练模型 | MIT |
| BioLinkBERT | 生物医学链接预训练模型 | MIT |
| PubMedBERT | 生物医学领域预训练模型 | MIT |

### 599. 临床预测模型

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| BEHRT | 电子健康记录变换器 | MIT |
| Med-BERT | 医疗记录预训练模型 | MIT |
| RETAIN | 可解释临床预测模型 | MIT |
| DoctorAI | 临床事件预测模型 | MIT |
| GRU-D | 缺失数据临床预测模型 | MIT |
| MiME | 多模态临床预测模型 | MIT |
| ConCare | 个性化临床预测模型 | MIT |

### 600. 药物相互作用预测

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| DeepDDI | 药物相互作用预测模型 | MIT |
| DDInter | 药物相互作用数据库 | 源码可用 |
| TWOSIDES | 药物副作用关联数据 | 源码可用 |
| Decagon | 多关系图卷积药物预测 | MIT |
| SSI-DDI | 子结构相互作用预测 | MIT |
| MDF-SA-DDI | 多模态药物相互作用预测 | MIT |
| DeepPDDs | 药物组合预测模型 | MIT |

### 601. 蛋白质配体对接补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| GNINA | 深度学习分子对接工具 | Apache-2.0 |
| TankBind | 盲对接预测模型 | MIT |
| Uni-Mol | 分子三维预训练模型 | MIT |
| KarmaDock | 快速分子对接模型 | MIT |
| DSDP | 扩散式分子对接模型 | MIT |
| SurfDock | 表面扩散对接模型 | MIT |
| DiffBindFR | 柔性受体对接模型 | MIT |

### 602. 分子生成模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| MolDQN | 深度强化学习分子优化 | MIT |
| HierVAE | 层次分子生成模型 | MIT |
| MOSES | 分子生成基准平台 | MIT |
| GraphAF | 自回归流分子生成 | MIT |
| GCPN | 图卷积策略分子生成 | MIT |
| MolGAN | 生成对抗分子模型 | MIT |
| JT-VAE | 连接树变分自编码器 | MIT |

### 603. 逆合成规划工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| AiZynthFinder | 逆合成路线规划工具 | MIT |
| ASKCOS | 合成规划辅助系统 | MIT |
| Retro* | 神经符号逆合成规划 | MIT |
| GraphRetro | 图神经逆合成模型 | MIT |
| LocalRetro | 局部反应模板逆合成 | MIT |
| RetroXpert | 逆合成预测模型 | MIT |
| Syntheseus | 合成规划基准库 | MIT |

### 604. 化学反应预测工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Molecular Transformer | 反应预测变换器 | MIT |
| Graph2SMILES | 图到 SMILES 反应预测 | MIT |
| MEGAN | 图编辑反应预测模型 | MIT |
| RetroSim | 相似性逆合成预测 | MIT |
| NeuralSym | 神经符号反应预测 | MIT |
| ReactionT5 | 反应预测语言模型 | MIT |
| Chemformer | 化学反应预训练模型 | MIT |

### 605. 材料性质预测补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| CGCNN | 晶体图卷积神经网络 | MIT |
| MEGNet | 图网络材料性质预测 | BSD-3-Clause |
| SchNet | 连续滤波分子模型 | MIT |
| DimeNet | 方向消息传递网络 | MIT |
| GemNet | 几何消息传递网络 | MIT |
| ALIGNN | 原子线图神经网络 | MIT |
| CrabNet | 成分注意力材料预测 | MIT |

### 606. 晶体结构生成工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| CDVAE | 晶体扩散变分自编码器 | MIT |
| DiffCSP | 晶体结构扩散生成 | MIT |
| MatterGen | 无机材料生成模型 | MIT |
| WyCryst | Wyckoff 晶体生成模型 | MIT |
| CrystalFormer | 晶体结构变换器模型 | MIT |
| FlowMM | 流匹配晶体生成模型 | MIT |
| SymmCD | 对称感知晶体扩散模型 | MIT |

### 607. 电池材料与建模工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| BattMo | 电池模型仿真工具 | GPL-3.0 |
| liiondb | 锂离子电池数据库 | MIT |
| BatteryML | 电池寿命机器学习平台 | MIT |
| BEEP | 电池评估与预测工具 | BSD-3-Clause |
| Galv | 电池数据管理平台 | GPL-3.0 |
| BatteryDataToolkit | 电池数据处理工具包 | MIT |
| PyBaMM | 电池数学建模工具 | BSD-3-Clause |

### 608. 催化剂发现工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| CatMAP | 催化微观动力学建模 | GPL-3.0 |
| OC20 | 催化剂表面吸附数据集 | CC BY 4.0 |
| Open Catalyst Project | 开放催化剂项目 | MIT |
| CatKit | 催化剂结构构建工具 | MIT |
| GASpy | 催化剂表面筛选工具 | MIT |
| CLEASE | 团簇展开合金建模 | MPL-2.0 |
| ASE-CAT | 催化剂原子模拟扩展 | LGPL-2.1 |

### 609. 气候模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| CESM | 社区地球系统模型 | Apache-2.0 |
| MPAS | 多尺度大气预测模型 | BSD-3-Clause |
| ICON | 非静力全球气候模型 | BSD-3-Clause |
| E3SM | 能源卓越地球系统模型 | BSD-3-Clause |
| WRF | 中尺度天气预报模型 | 公共领域 |
| MOM6 | 模块化海洋模型 | LGPL-3.0 |
| GFDL | 地球物理流体动力学模型 | LGPL-3.0 |

### 610. 海洋模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| NEMO | 欧洲海洋建模平台 | CeCILL |
| ROMS | 区域海洋建模系统 | MIT |
| FVCOM | 非结构网格海洋模型 | 源码可用 |
| HYCOM | 混合坐标海洋模型 | 源码可用 |
| MITgcm | 麻省理工通用环流模型 | MIT |
| CROCO | 海岸区域海洋模型 | CeCILL |
| ADCIRC | 沿海风暴潮模型 | GPL-3.0 |

### 611. 地下水模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| MODFLOW | 地下水流模拟模型 | 公共领域 |
| TimML | 解析元地下水建模工具 | MIT |
| PFLOTRAN | 地下多相流模拟器 | LGPL-3.0 |
| OpenGeoSys | 地下过程模拟平台 | BSD-3-Clause |
| FEFLOW | 地下水模拟软件 | 源码可用 |
| HydroGeoSphere | 地表地下耦合模型 | 源码可用 |
| ParFlow | 并行地表地下水模型 | LGPL-2.1 |

### 612. 大气化学模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| GEOS-Chem | 全球大气化学模型 | MIT |
| CMAQ | 社区多尺度空气质量模型 | GPL-2.0 |
| CAMx | 综合空气质量模型 | 源码可用 |
| SILAM | 大气扩散与空气质量模型 | GPL-3.0 |
| CHIMERE | 区域空气质量模型 | GPL-3.0 |
| LOTOS-EUROS | 欧洲空气质量模型 | GPL-3.0 |
| EMEP MSC-W | 欧洲大气污染传输模型 | GPL-3.0 |

### 613. 冰盖与冰川模型

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| CISM | 社区冰盖模型 | BSD-3-Clause |
| Ua | 冰流有限元模型 | GPL-3.0 |
| FastIce | 快速冰流模拟模型 | GPL-3.0 |
| VILMA | 黏弹性冰盖海平面模型 | GPL-3.0 |
| Glimmer | 冰盖模型组件 | GPL-3.0 |
| IGM | 冰川逆建模工具 | GPL-3.0 |
| BISICLES | 自适应网格冰盖模型 | BSD-3-Clause |

### 614. 陆面与生态模型

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| CLM | 社区陆面模型 | Apache-2.0 |
| Noah-MP | 多物理陆面模型 | 公共领域 |
| JULES | 联合陆面环境模拟器 | BSD-3-Clause |
| LPJ-GUESS | 动态植被生态模型 | GPL-3.0 |
| ED2 | 生态系统动态模型 | GPL-3.0 |
| SiB | 简单生物圈模型 | 源码可用 |
| ORCHIDEE | 陆面与碳循环模型 | CeCILL |

### 615. 水文模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| HBV | 概念性水文模型 | 源码可用 |
| GR4J | 集总式降雨径流模型 | GPL-2.0 |
| VIC | 可变下渗容量水文模型 | MIT |
| mHM | 中尺度水文模型 | LGPL-3.0 |
| LISFLOOD | 分布式水文模型 | EUPL-1.2 |
| Wflow | 分布式水文建模框架 | MIT |
| SUMMA | 统一多尺度水文模型 | GPL-3.0 |

### 616. 洪水模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| TUFLOW | 洪水与海岸水动力模型 | 源码可用 |
| LISFLOOD-FP | 洪泛区水动力模型 | 源码可用 |
| ANUGA | 浅水方程洪水模型 | GPL-2.0 |
| CityCAT | 城市洪水模拟模型 | 源码可用 |
| FastFlood | 快速洪水模拟工具 | 源码可用 |
| SFINCS | 超快洪水模拟模型 | GPL-3.0 |
| FloodAdapt | 洪水适应评估工具 | MIT |

### 617. 野火模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| FARSITE | 野火蔓延模拟软件 | 源码可用 |
| FlamMap | 火行为制图工具 | 源码可用 |
| BehavePlus | 火行为预测系统 | 源码可用 |
| Cell2Fire | 元胞自动机野火模型 | MIT |
| WRF-Fire | 天气野火耦合模型 | 公共领域 |
| Spark | 野火蔓延模拟框架 | 源码可用 |
| FireBench | 野火模拟基准工具 | MIT |

### 618. 雪崩与滑坡模型

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| RAMMS | 雪崩与泥石流模拟软件 | 源码可用 |
| AvaFrame | 雪崩模拟开源框架 | GPL-3.0 |
| Flow-R | 重力流扩散模型 | 源码可用 |
| r.avaflow | 雪崩与滑坡模拟工具 | GPL-3.0 |
| SHALTOP | 浅层滑坡模拟模型 | 源码可用 |
| Titan2D | 地质流模拟模型 | GPL-2.0 |
| VolcFlow | 火山流模拟模型 | 源码可用 |

### 619. 地震灾害模型

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| OpenSHA | 地震危险性分析平台 | GPL-3.0 |
| Hazus | 自然灾害损失评估软件 | 源码可用 |
| ShakeMap | 地震动强度分布图工具 | 公共领域 |
| EQRM | 地震风险建模工具 | GPL-3.0 |
| R-CRISIS | 地震危险性评估软件 | 源码可用 |
| CAPRA | 灾害风险评估平台 | GPL-3.0 |
| GEM | 全球地震模型 | AGPL-3.0 |

### 620. 海啸模型

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| MOST | 海啸淹没模拟模型 | 源码可用 |
| GeoClaw | 地球物理流守恒律模型 | BSD-3-Clause |
| HySEA | 海啸模拟模型 | GPL-3.0 |
| COMCOT | 海啸模拟模型 | 源码可用 |
| TUNAMI | 海啸数值模拟模型 | 源码可用 |
| JAGURS | 海啸模拟代码 | GPL-3.0 |
| NAMI DANCE | 海啸模拟工具 | 源码可用 |

### 621. 火山灰与喷发模型

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| FALL3D | 火山灰扩散模型 | GPL-3.0 |
| Tephra2 | 火山灰沉降模型 | GPL-3.0 |
| Ash3d | 火山灰输运模型 | 公共领域 |
| PlumeMoM | 火山喷发柱模型 | GPL-3.0 |
| HYSPLIT | 大气轨迹扩散模型 | 源码可用 |
| PUFF | 火山灰轨迹模型 | 源码可用 |
| VolcAsh | 火山灰预报工具 | MIT |

### 622. 干旱监测工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| SPEI | 标准化降水蒸散指数工具 | GPL-3.0 |
| Palmer Drought | 帕尔默干旱指数工具 | 公共领域 |
| US Drought Monitor | 美国干旱监测平台 | 源码可用 |
| DroughtWatch | 干旱监测工具 | MIT |
| EDO | 欧洲干旱观测站 | 源码可用 |
| Global Drought Observatory | 全球干旱观测平台 | 源码可用 |
| SPI Calculator | 标准化降水指数计算工具 | GPL-3.0 |

### 623. 极端天气检测工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| TempestExtremes | 极端天气特征追踪工具 | BSD-2-Clause |
| xclim | 气候指数计算库 | Apache-2.0 |
| climdex | 气候极端指数工具 | GPL-3.0 |
| ETCCDI | 气候极端指数标准工具 | 源码可用 |
| Heatwave Tracker | 热浪追踪工具 | MIT |
| Cyclone Tracker | 气旋追踪工具 | MIT |
| TRACK | 风暴追踪算法工具 | 源码可用 |

### 624. 气候数据可视化工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Panoply | 地球科学数据可视化工具 | 源码可用 |
| ncview | NetCDF 数据查看器 | GPL-3.0 |
| IDV | 地球科学可视化工具 | LGPL-2.1 |
| McIDAS-V | 气象数据可视化工具 | GPL-3.0 |
| Climate Explorer | 气候数据探索平台 | 源码可用 |
| Giovanni | 地球科学数据分析平台 | 源码可用 |
| Earth Nullschool | 全球天气可视化平台 | 源码可用 |

### 625. 天气预报模型补充

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| IFS | 欧洲中期天气预报模型 | 源码可用 |
| GFS | 全球预报系统模型 | 公共领域 |
| AIFS | 人工智能天气预报模型 | Apache-2.0 |
| Aurora | 地球系统基础模型 | MIT |
| GenCast | 概率天气预报模型 | Apache-2.0 |
| FengWu | 全球中期天气预报大模型 | MIT |
| FuXi | 中期天气预报大模型 | MIT |

### 626. 海洋预报模型

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| GLORYS | 全球海洋再分析产品 | 源码可用 |
| Mercator Ocean | 海洋预报服务平台 | 源码可用 |
| Copernicus Marine | 哥白尼海洋服务 | 源码可用 |
| OFS | 海洋预报系统 | 公共领域 |
| RTOFS | 实时海洋预报系统 | 公共领域 |
| FOAM | 海洋预报与分析模型 | 源码可用 |
| GOFS | 全球海洋预报系统 | 源码可用 |

### 627. 空气质量预报模型

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| CAMS | 哥白尼大气监测服务 | 源码可用 |
| NAQFC | 国家空气质量预报能力系统 | 公共领域 |
| AirNow | 空气质量信息平台 | 源码可用 |
| AQHI | 空气质量健康指数工具 | 源码可用 |
| EnviroFlash | 空气质量通知服务 | 源码可用 |
| PurpleAir | 空气质量传感网络 | 源码可用 |
| IQAir | 全球空气质量平台 | 源码可用 |

### 628. 花粉与过敏预报工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| Pollen.com | 花粉预报平台 | 源码可用 |
| CAMS Pollen | 欧洲花粉预报产品 | 源码可用 |
| Allergy Plus | 过敏预报应用 | 源码可用 |
| Pollenflug | 花粉预报服务 | 源码可用 |
| BreezoMeter | 环境情报与花粉预报 | 源码可用 |
| Ambee | 环境数据与花粉预报 | 源码可用 |
| Pollen Sense | 花粉传感监测工具 | 源码可用 |

### 629. 紫外线与太阳辐射监测

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| UV Index | 紫外线指数工具 | 源码可用 |
| TEMIS | 对流层排放监测服务 | 源码可用 |
| Copernicus UV | 哥白尼紫外线产品 | 源码可用 |
| PVGIS | 光伏地理信息系统 | 源码可用 |
| NSRDB | 国家太阳辐射数据库 | 源码可用 |
| BSRN | 基线地面辐射网络 | 源码可用 |
| SolarGIS | 太阳辐射数据平台 | 源码可用 |

### 630. 潮汐与海平面工具

| 工具 | 用途 | 许可证 |
| --- | --- | --- |
| XTide | 潮汐预测工具 | GPL-3.0 |
| TMD | 潮汐模型驱动工具 | MIT |
| GOT | 全球海洋潮汐模型 | 源码可用 |
| FES | 有限元潮汐图集 | 源码可用 |
| TPXO | 全球潮汐模型 | 源码可用 |
| TideWatch | 潮汐监测工具 | MIT |
| CO-OPS | 海洋水位观测服务 | 公共领域 |

## 许可证说明

本清单仅作索引与中文介绍，各工具的权利归其原作者所有，使用时请遵守其上游许可证（见每行末列）。本仓库的清单文字以 MIT 许可证发布（见 LICENSE）。

## 参与贡献

欢迎提交 Pull Request 新增条目，请注明工具名称、官方仓库链接、中文用途说明与上游许可证，并确保工具仍在维护。
