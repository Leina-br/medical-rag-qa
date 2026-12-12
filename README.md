# 医疗领域 RAG 问答系统

## 作者与方向

- 学号　SZ2615068
- 姓名　冒鑫焱
- 作业方向　01-NLP（自然语言处理）
- 项目与领域　医疗领域 RAG 问答系统，围绕成人高血压、糖尿病、心血管风险和模拟门诊开展中文多轮问答。

## 代码与 Demo

- 目标代码仓库　[CAI-testbooks/LLM-Course](https://github.com/CAI-testbooks/LLM-Course)，目标分支为 `main`。
- 提交代码仓库　[mao04-min/LLM-Course](https://github.com/mao04-min/LLM-Course)，作业分支为 `nlp/sz2615068-medical-qa`。
- 独立项目仓库　[mao04-min/medical-rag-qa](https://github.com/mao04-min/medical-rag-qa)
- 课程 PR　[CAI-testbooks/LLM-Course #136](https://github.com/CAI-testbooks/LLM-Course/pull/136) · [查看代码改动](https://github.com/CAI-testbooks/LLM-Course/pull/136/files)
- 本次代码目录　[LLM-Course-Assignments-2026/01-NLP/submissions/SZ2615068-medical-qa/](https://github.com/mao04-min/LLM-Course/tree/nlp/sz2615068-medical-qa/LLM-Course-Assignments-2026/01-NLP/submissions/SZ2615068-medical-qa)
- Demo　按 README 启动模型和 FastAPI 后，在本机访问 [http://127.0.0.1:8000](http://127.0.0.1:8000/)。[运行说明](./README.md#在本机运行)
- Demo 截图　[连续追问](./results/iteration-demo.png) · [一次提问分项引用](./results/iteration-multi.png) · [模拟门诊原文定位](./results/fusion-demo.png)
- 报告　[SZ2615068-冒鑫焱-01-NLP.md](./SZ2615068-冒鑫焱-01-NLP.md)
- 迭代日志　[第 1 次 · 扩充语料与多轮问答](./SZ2615068-冒鑫焱-01-NLP-迭代1.md) · [第 2 次 · 口语追问与模拟门诊](./SZ2615068-冒鑫焱-01-NLP-迭代2.md)
- 附录　[评测题集](./eval/) · [逐题结果与实验曲线](./results/)

本次为 2026 年 NLP 综合作业的进度更新，通过个人 Fork 向课程仓库提交。独立仓库提供完整代码、复现步骤和实验报告。

## 数据、方法与评估

- 数据　从 cMedQA2 官方训练集抽取 30,000 对去重问答来匹配问法。面向用户的健康教育回答只引用 10 份权威资料中的 60 条要点。另有 2 份教学用模拟制度，共 11 段。
- 模型与检索　Qwen3-0.6B Q8_0 从 SQLite 字符 TF-IDF 和 BM25 联合检索的候选中选择证据。社区答案、模型权重和数据库只保存在本机。
- 多轮对话　保留最近 12 轮提问及引用，支持切换咨询对象、一次问多个问题、点击相关问题继续交流。健康教育模式每轮最多处理 3 个子问题，分别列出要点、说明和出处。
- 适用范围　提供一般成人慢病健康教育。缺少依据时澄清或拒答，个人诊断和调药交给医生判断。模拟门诊规则只用于课程演示。
- 长文验证　通过 FastAPI 发送追问及背景，模型实际接收 34,267 tokens 并选中目标证据。把同一问题的证据移至开头、中间、末尾也分别命中。[接口记录](./results/iteration-long.json) · [位置测试](./results/iteration-positions.json)
- 对话表现　第二次迭代后，用 5 组共 20 轮新对话对照原融合版，通过轮数从 9 增至 19，其中 15 轮追问从 7 增至 14。通过要求回答方式和全部引用同时正确。[新题](./eval/additional.json) · [逐轮结果](./results/iteration-replay.json)
- 回归验证　60 轮开发对话全部通过。另一批 24 轮口语题从原融合版 6 轮通过，到第一次扩充后通过 17 轮，修复已知错误再测通过 24 轮。回归和首次测试分开报告。
- 检索表现　同一组 100 道 cMedQA2 官方测试题中，正确候选排在第一位的题数从 59 降到 57，排在前三位的题数从 70 升到 71。该实验只测候选排序。自建题成绩不能作为临床准确率。

![同一轮关于袖带和上臂位置的两个问题，各自有可查的出处](./results/iteration-multi.png)

### 可以这样试

| 想验证的能力 | 在页面里依次输入 |
|---|---|
| 省略主题继续问 | “成年人一天能吃多少盐？” → “那生抽也得算进去吗？” → “包装上的钠怎么换算？” → “还有呢？” |
| 一次问两点 | “血压测量时袖带怎么绑，手臂放多高？” → 分别点两条回答旁的编号 |
| 切换咨询人群 | “我爸在家怎么测血压？” → “换成小朋友呢？” → “回到我爸，复诊带什么？” |
| 模拟门诊 | 切换到“模拟医院服务制度”，问“预约可以提前多久？” → “那取消呢？” |

通过主题筛选和“换一组”可浏览 8 个主题下的 60 个示例。建议问题会随回答更新。切换资料库或点击“重新对话”会清空当前提问和引用历史。

### 融合与数据来源

健康教育模式采用向量检索、BM25 字符匹配与 Qwen 证据选择。模拟门诊模式保留 WorkBuddy 项目 `e765e21` 中的 D01、D07 两份教学文档，以及章节、行号和字符区间，供页面定位原文。5,200 条模板变体未计入医疗语料规模。[模拟制度](./service_corpus.json) · [混合检索](./hybrid.py) · [健康教育资料及出处](./evidence.js)

## 在本机运行

实测环境为 Windows x64、Python 3.12、RTX 5060 Laptop GPU（8 GB）、llama.cpp b13043 Vulkan。工作目录为本 README 所在目录。首次启动需要下载约 610 MiB 模型文件、运行器和 cMedQA2 原始压缩包。请保留至少 2 GB 磁盘空间。默认仅本机访问。**从旧版升级时，请先停止网页服务，重新运行第 1 步的建库命令，再启动网页。** 旧库不含新增要点，系统会检查资料版本。

1. 在 PowerShell 中准备 Python 环境和索引。

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\python -m pip install -r requirements.txt
   .\.venv\Scripts\python corpus.py
   ```

2. 在同一目录的另一个 PowerShell 中启动模型，保持窗口运行。脚本会核验模型和运行器的 SHA-256。

   ```powershell
   .\start-model.ps1
   ```

3. 在第一个窗口启动网页服务，再打开 [本机 Demo](http://127.0.0.1:8000/)。

   ```powershell
   .\.venv\Scripts\python -m uvicorn app:app --host 127.0.0.1 --port 8000
   ```

先问“我爸有高血压，平时吃饭要注意什么？”，再问“那酱油也算吗？”。点引用编号可查看资料名、章节和原文链接。网页可展开“附加长文资料”，每轮的“查看本轮处理”会显示模型服务实际接收的 token 数。两个服务窗口可用 Ctrl+C 关闭。

双击 `index.html` 可以运行保留的离线交互样例。课程的模型推理和实验通过 FastAPI 或命令行入口完成。离线模式仅演示证据浏览和基础关键词匹配，不运行 Qwen。

### 已有 llama.cpp 或其他操作系统

实测模型为 `Qwen/Qwen3-0.6B-GGUF` 的 Q8_0 文件。其他平台可使用相同构建版本的 llama-server，指定 `-m <模型路径> --alias medical-qwen --port 18461 -c 40960 -np 1 -ngl 99 -fa on --reasoning off --no-context-shift`。后端可通过 `QA_BASE_URL`、`QA_MODEL` 更改模型地址和别名。长文实验另用 llama.cpp 的 `/tokenize` 和 `/detokenize` 接口。[官方模型卡](https://huggingface.co/Qwen/Qwen3-0.6B-GGUF)

## 数据、训练与推理

- **数据准备与检索器训练**：`corpus.py` 下载四个官方压缩包并比对固定哈希，按官方训练正例对齐问答，排除测试问题及相同题面，清理空白、HTML 和常见联系方式，按问题去重，优先采样与心血管相关的问法。长度超过 320 字符的答案按 32 字符重叠切块。随后在训练语料及指南卡上拟合一元、二元字符 IDF，持久化归一化 TF-IDF 向量的非零坐标。SQLite 按词项索引计算精确余弦相似度。3 万对问答用于辅助匹配问法。60 条健康教育要点按独立编号检索，每条都有关联追问和权威出处。[数据来源及非商业研究说明](https://github.com/zhangsheng93/cMedQA2)
- **推理**：`rag.py` 和 `dialogue.py` 为网页和命令行提供相同的推理逻辑。优化版解析前文对象和人群、补充省略的主题、扩展同义词、筛选并排序指南段落。Qwen 从候选段落编号或拒答项中作出选择。系统显示预先与指南对应的陈述，因此回答内容、章节和链接能一起核查。社区问答的原始内容和模型二进制只在本机缓存中保存。
- **命令行示例**：`python rag.py "那酱油也算吗？" --history "我爸平时吃饭要注意什么"`。加 `--background-file 文件.txt` 传入 UTF-8 资料。输出中可见检索到的编号、实际模型输入长度和采用的引用。
- **可选 LoRA**：另设 Python 环境，安装与显卡兼容的 PyTorch 2.6+、`transformers==4.52.4 peft==0.15.2 accelerate==1.7.0`，先建好库，再执行 `python train_lora.py --model Qwen/Qwen3-0.6B --samples 128 --seed 2026`。脚本使用训练集正负候选进行监督学习，遮蔽提示词损失，保存适配器到 `.cache/lora`、合并权重到 `.cache/merged`。本次报告实测采用原始量化权重；LoRA 脚本为可选实验。

## 复现实验

建库并启动两个服务后，在项目目录运行以下命令。PowerShell 中的 `$py` 指向第 1 步的虚拟环境。Node.js 18 以上版本可运行额外的浏览器脚本自检。

```powershell
$py = ".\.venv\Scripts\python.exe"
& $py evaluate_iteration.py
& $py evaluate.py --suite cmedqa
& $py long_context.py
& $py long_context.py --api-url http://127.0.0.1:8000
& $py -m pip install matplotlib==3.10.3
& $py plot_results.py --iteration
& $py -m unittest -q test_dialogue
node check.cjs
```

要重测扩充前的同题表现，请单独检出旧项目，避免替换当前工作目录或数据库。已有的 [对照结果](./results/iteration-before.json) 可直接用于绘图。

```powershell
git clone https://github.com/mao04-min/medical-rag-qa.git ../medical-rag-baseline
git -C ../medical-rag-baseline checkout --detach 220c4ba37068cd4b6346f992ab7eb96c2860150e
& $py ../medical-rag-baseline/corpus.py
& $py evaluate_iteration.py --previous ../medical-rag-baseline
```

### 本次迭代

| 文件 | 可核查内容 |
|---|---|
| [20 轮新对话](./eval/additional.json) · [本轮结果](./results/iteration-replay.json) · [对比图](./results/iteration-followups.png) | 与原融合版比较，包含新问法、同题回归和 60 个界面示例的检查 |
| [60 轮开发对话](./eval/conversations.json) · [24 轮口语对话](./eval/transfer.json) | 每组按真实顺序输入，保留上一轮的实际预测，避免使用标准答案代替历史 |
| [旧版](./results/iteration-before.json) · [扩充版](./results/iteration-after.json) | 各轮行为、引用、模型输入长度、错误数和汇总指标 |
| [新索引统计](./results/corpus.json) · [官方抽样](./results/cmedqa-expanded.json) | 语料规模和首个正确候选排名 |
| [对比图](./results/iteration-comparison.png) | 对话表现与检索命中曲线 |

当前版本的 `evaluate_iteration.py` 生成 `iteration-replay.json`。第一次扩充的 `iteration-after.json` 单独保留，可在独立仓库的 [09cec40](https://github.com/mao04-min/medical-rag-qa/tree/09cec401827a48d0f7368627bd3a8eb33b6048de) 中建库并运行当时的同名评测脚本复现。运行 `plot_results.py --iteration` 同时生成两轮的图。7 项 Python 单元测试和 Node 脚本自检均可脱离模型运行。

### 历史实验

下表保留旧版 6,000 对问答的实测结果。复现历史数据请在上面的旧版目录中按原 README 操作。在当前目录运行旧策略的 `evaluate.py --suite dialogues` 或 `--suite fusion` 将使用新索引，并保存为 `replay-*.json`。

| 文件 | 可核查内容 |
|---|---|
| [语料统计](results/corpus-v1.json) | 训练/测试划分、清洗后条数、切块数及索引规模 |
| [开发题](eval/cases.json) · [开发结果](results/development.json) | 基线、首次优化和修正后的版本，包括首次优化的退化 |
| [验收题](eval/heldout.json) · [逐题输出](results/dialogues.json) | 同一冻结题集上的行为、引用、正确性和实际输入长度 |
| [发布版回归](results/release-regression.json) | 在验收后补充口语儿童称谓，再用同一批题检查影响 |
| [cMedQA2 结果](results/cmedqa.json) | 随机种子、官方测试题编号和每个正确候选的首个排名 |
| [长文结果](results/long_context.json) | 真实背景、证据位置、实际输入长度、预测编号和耗时 |
| [实验图](results/comparison.png) | 官方数据候选召回曲线与端到端问答指标 |
| [同题融合对照](results/fusion-guide.json) | 34 道指南回归题，上一发布版和融合版均为 31/34 |
| [服务制度验证](results/fusion-service.json) | 12 道功能回归，覆盖原文选择、越界拒答及追问 |
| [融合版长文](results/fusion-long.json) | 经 FastAPI 提交长文和历史，记录首次选择、复核和最终引用 |

原始压缩包、数据库、模型权重和运行器存放在 `.cache/`，可按上面的脚本重建。实验报告位于本仓库根目录。[查看报告](./SZ2615068-冒鑫焱-01-NLP.md)

课程作业的更新沿用 [PR #136](https://github.com/CAI-testbooks/LLM-Course/pull/136)，无需另开 PR。
