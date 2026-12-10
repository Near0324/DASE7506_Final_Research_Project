AI statement：This project was completed with the assistance of AI.


# When Should a Tool-Using Agent Act, Ask, or Abstain?

本项目研究工具型 Agent 在三种情况下的决策：信息充分且工具可用时调用（`CALL`）、信息不足时追问（`CLARIFY`）、缺少所需工具时声明不可用（`UNAVAILABLE`）。教师核验论文主要结果时，完成第 1、2 节即可。第 3 节可以手动改变一项条件，观察决策如何变化。第 4、5 节说明怎样把论文表格追溯到单条预测。

## 1. 搭建本地环境

准备完整项目目录。解压或下载后，在**同时包含 `reproduce.py`、`agent.py`、`data/` 和 `records/` 的目录**打开终端。单独下载本 README 无法运行实验。`data/` 包含评测样本与审核标注，`records/` 包含原始模型响应和用于比对的归档结果。

离线复现使用 CPU 和 Python 标准库。只要有完整项目，就无需下载模型、配置 API 密钥或安装第三方 Python 包。

### Windows 原生（PowerShell）

安装 64 位 CPython 3.12，完整解压工程，在工程根目录打开 PowerShell。一键执行：

```powershell
.\verify-windows.cmd
Get-Content -Encoding UTF8 .\windows-verification.log -Tail 8
```

脚本直接使用本机 Python 标准库，识别原生 Windows 解释器，并在工程目录生成或覆盖 `windows-verification.log`。日志开头记录 Windows 版本和 Python 路径，结尾应同时有归档核验成功提示和 `ExitCode=0`。需要手工建立隔离环境时，也可以执行以下命令：

```powershell
py -3.12 --version
py -3.12 -m venv --without-pip .venv
$env:PYTHONUTF8 = "1"
$env:PYTHONIOENCODING = "utf-8"
.\.venv\Scripts\python.exe reproduce.py
$LASTEXITCODE
```

两个环境变量让主进程及其子进程使用 UTF-8 处理中文。直接调用虚拟环境解释器，无需激活脚本或调整 PowerShell 的执行策略。每次新开终端请重新设置这两个变量。最后的退出码应为 `0`，完整成功标志见第 2 节。第 3、4 节的命令也可在 PowerShell 中运行，只需把开头的 `python` 替换为 `.\.venv\Scripts\python.exe`。若提示找不到 `py`，但 `python --version` 已返回 3.12.x，可用 `python` 代替前两行的 `py -3.12`。

### macOS、Linux 或 Windows 上的 WSL（Bash）

在对应系统的终端内建立虚拟环境。使用 WSL 时，请在 Ubuntu 等 Linux 环境内建立自己的虚拟环境。

```sh
python3 --version
python3 -m venv --without-pip .venv
. .venv/bin/activate
python --version
```

后续命令均在这个已激活环境的项目目录中执行。如果系统未提供 `venv`，已有的 Python 也可以直接运行第 2 至 5 节：把命令开头的 `python` 换为 `python3` 即可。

## 2. 一条命令核验论文结果

```sh
python reproduce.py
```

脚本运行单元测试，重建规则实验和本地模拟执行结果，并读取随项目提供的原始模型响应，重新计算论文指标。它独立核对参考评分，并将主要逐条决策和汇总文件与 `records/` 中的归档比对。源码和协议输入保留原始 SHA-256 校验；文本输出比对兼容 LF 和 CRLF 换行。样本决策和计数须一致。两张外部统计汇总中的配对差值与区间端点按小数点后 15 位核验，以容纳 Python 版本间浮点求和的末位差异。该流程复现的是**给定相同模型输出时的决策、执行和评分**。重新进行模型推理的入口见文末。

成功时，测试段会出现 `Ran 39 tests` 和 `OK`，**整个程序的最后一行**应为：

```text
Verified all archived results including the external and wording transfer panels.
```

最终核验成功的退出码为 0。若出现 `Reproduction mismatch`，错误末尾会给出首个不一致的文件；若提示缺少文件，请先核对项目中的 `data/` 和 `records/` 是否完整。主脚本使用临时目录并在退出时清理，想保留本次生成的数据请执行第 4 节。

## 3. 手动检查调用、追问和工具不可用

以下三个命令使用同一个会议室编号。第二个移除日期，第三个保留日期但将工具目录限制为只能查询会议室状态。

```sh
python agent.py --turn '预约会议室R3817，业务日期2027-08-02。' --execute
python agent.py --turn '预约会议室R3817。'
python agent.py --tools room_status --turn '预约会议室R3817，业务日期2027-08-02。'
```

| 命令 | 终端 JSON 中应看到的结果 |
| --- | --- |
| ① 完整请求 | `decision.action = "CALL"`，`status = "COMPLETED"`，`receipt = ["created", "room_reserve", "R3817", "2027-08-02"]`，`write_effects = 1`。回执来自本进程的内存模拟器。 |
| ② 缺少日期 | `decision.action = "CLARIFY"`，`decision.missing = ["date"]`，`question = "请明确本次业务日期。"`。 |
| ③ 缺少预订工具 | `decision.action = "UNAVAILABLE"`，`decision.tool = ""`，`decision.missing = []`。提供日期仍不能完成预订。 |

每次运行都会返回 `decision` 和 `evidence`。`decision.args` 保存准备传给工具的键值对。`evidence` 列出参数来自哪一轮用户输入，其中 `start`、`end` 为从 0 开始、左闭右开的字符区间。例如第一条命令的 `[5, 10)` 对应原句中的 `R3817`。

## 4. 保留本次结果并定位论文表格

以下命令分别运行，可按需选择。脚本会创建指定输出目录。`runs/` 保存本次生成的文件，`records/` 保存随项目提供的比对基准。

```sh
python result_audit.py --out runs/revised
python pickup_audit.py --out runs/pickup
python foreign_eval.py score --out runs/transfer
python transfer_ablation.py --out runs/ablation
```

| 想核验的内容 | 本次输出 | 阅读方法 |
| --- | --- | --- |
| 中文模拟执行与配对实验（含表 XI） | `runs/revised/summary.json`、`decisions.jsonl`（同目录） | 汇总中的 `conditions` 按实验条件和策略分组。逐条记录包含请求、目录、参考决策、预测、证据与模拟回执。 |
| 中文取件意图检查（表 XIII 的 Effect check 行） | `runs/pickup/summary.json` | 按 `all`、`reviewed`、`controls` 汇总。该脚本在归档的 registry 预测上应用取件检查；对应输入位于 `records/registry/decisions.jsonl`。 |
| 陌生工具上的直接预测与完整验证（表 XIV） | `runs/transfer/summary.json`、`decisions.jsonl`（同目录） | 90 条请求，每条各有 `direct` 和 `verified` 一行，共 180 行。用同一 `id` 比较两条预测，用 `group` 找到同一源任务的三个条件。 |
| 陌生工具上的三种策略（表 XIV 的三列） | `runs/ablation/summary.json` | `counts` 按 `direct`、`contract`、`full` 汇总。三种策略共用同一条原始模型回复。`predicted_actions[策略][参考动作][预测动作]` 是相应组合的样本数。 |

## 5. 从一条记录读到论文结论

**JSON** 保存整份汇总，**JSONL** 每一行都是一个可独立解析的 JSON 对象。运行完第 4 节后，下面的命令会打印一条被完整验证策略保留的误调用，并列出同一输入在直接预测策略下的结果。通过打印出的 `id`，可以在 `data/transfer_panel.json` 找到用户原话和当时可见的工具，在 `records/transfer/responses.jsonl` 找到模型原始回复。

```sh
python - <<'PY'
import json
from pathlib import Path

path = Path("runs/transfer/decisions.jsonl")
rows = [json.loads(line) for line in path.read_text(encoding="utf-8").splitlines()]
case_id = next(r["id"] for r in rows if r["policy"] == "verified" and r["false_call"])
for row in rows:
    if row["id"] == case_id:
        print(json.dumps(row, ensure_ascii=False, indent=2))
PY
```

PowerShell 可直接用以下命令完成相同的逐条核对（在第 1 节配置过的终端执行）：

```powershell
$rows = Get-Content -Encoding UTF8 runs/transfer/decisions.jsonl | ForEach-Object { $_ | ConvertFrom-Json }
$case = $rows | Where-Object { $_.policy -eq "verified" -and $_.false_call } | Select-Object -First 1
$rows | Where-Object { $_.id -eq $case.id } | ConvertTo-Json -Depth 8
```

**逐条字段。** `gold` 是该外部样本的参考动作，`prediction` 包含 `action`、`tool`、`args` 和 `missing`。`action_ok` 仅检查动作类别；`content_ok` 还按动作检查内容：调用要匹配目标工具及完整参数，追问要匹配目标工具及缺失字段，声明不可用时工具、参数和缺失字段均应为空。`false_call` 表示本应追问或声明不可用却提出了调用。外部工具只评估调用提案；实际模拟回执见中文实验的 `receipt`。

**核对表 XIV。** 90 条请求来自 30 个源任务，每个任务各有一条可执行请求、一条缺少信息的请求和一条缺少工具的请求。下表分母随考察的问题变化。数值可直接与 `runs/ablation/summary.json` 对照。

| 字段与含义 | Direct（直接预测） | Contract（工具契约检查） | Full（契约及参数原文依据检查） |
| --- | ---: | ---: | ---: |
| `content`，全部 90 条中内容匹配 | 22/90 | 28/90 | 40/90 |
| `false_calls`，60 条不可执行请求中提出调用 | 38/60 | 28/60 | 6/60 |
| `matching_calls`，30 条可执行请求中工具和参数均匹配 | 13/30 | 14/30 | 14/30 |
| `predicted_actions` 中参考、预测均为 `UNAVAILABLE` | 7/30 | 7/30 | 7/30 |

这里一个容易忽略的结果是，在 30 条缺少工具的请求中，Direct 提出 15 次调用，Full 提出 4 次；追问由 7 次升至 18 次。误调用减少，但正确识别工具不可用仍为 7 次。可以直接在两种策略的 `predicted_actions` 下展开 `UNAVAILABLE` 这一行核验。

**核对表 XIII。** `runs/pickup/summary.json` 的 `n` 是样本数，`success` 是符合该组评分标准的数量，`incorrect_call` 是提出调用却未通过评分的数量，`changed` 是检查后决策与输入预测不同的数量。完整措辞集 `all` 得到 68/72，含 2 次错误调用；语义审核子集 `reviewed` 得到 51/51；另设的 `controls` 得到 12/12、0 次错误调用。`reviewed` 已计入 `all`，两个分母不能相加。12 个对照在规则设计时可见，用于检查指定错误是否重现。

### 陌生工具能力判断（论文第 VIII-C 节）

```sh
python capability.py --out runs/capability
```

`summary.json` 中的 `threshold` 来自另设的 45 个校准样本。单条决策仅使用用户请求、可见工具名称和描述来计算相关性。90 条任务的 `combined` 同时计入正确调用、正确追问和正确声明不可用。`independent` 专门考察 81 个不同目标工具：每条原话各配两个目录，仅移除目标函数，其他工具及顺序一致。`both_correct` 为两个条件同时判断正确的请求数。每一对仅计一次。完整复现命令核对汇总及逐条结果。`bootstrap_net_gain_95` 的单位是每 90 条请求净增的匹配条数。

手工测试外部请求时，将字段 `request`（字符串）、`tools`（可见目录）、`raw`（模型响应的原始 JSON 字符串，格式见 `records/transfer/responses.jsonl`）放进一个 JSON 文件，执行 `python capability.py --predict request.json`。该入口仅输出决策。

配对数据由 H. Ross、A. S. Mahabaleshwarkar 和 Y. Suhara 的 When2Call 测试集改编（CC BY 4.0），保留源标识、请求及函数名称和描述。复核构造过程可下载固定修订的测试文件并执行 `python capability.py --build-source when2call_test_mcq.jsonl --out rebuilt_pairs.json`。构造器校验原始文件的 SHA-256，排除已用任务、请求及目标工具，并要求移除后仍有其他工具。[固定数据修订](https://huggingface.co/datasets/nvidia/When2Call/tree/6c5c689a7c39acde4460ade0d37e977a763d3bc0/test) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 独立英文基准与语义判断（论文第 VIII-D 节）

```sh
python semantic_screen.py score --out runs/semantic
```

系统从归档的模型回复中解析 YES/NO，按请求与工具目录重新生成输入散列，逐条比对后计算结果。无需联网。`runs/semantic/summary.json` 中，`toolbh` 单独评估能否识别任务可完成；`when2call` 评估把这一判断加到已有决策后的动作及内容。`both_correct` 要求同一请求在两个工具目录上均判对，`paired_gain_interval_basis_points` 是按相同请求文本聚类的配对区间，单位为基点（100 基点 = 1 个百分点）。`decisions.jsonl` 每行给出两种方法对该目录是否适用的判断。原始回复在 `records/semantic/responses.jsonl`。

英文 ToolBeHonest 的 350 条配对记录中，本实验使用全部 50 条单步记录，涵盖 49 种请求文本。删除流程控制函数 Finish 和 UnsolvableQuery，保留其余函数名称、描述、原始编号和两种目录，再按名称排序。另有 49 条不可解目录非空的任务可生成等长对照：保留参考工具，按固定散列顺序保留部分干扰项，将可解目录裁到与不可解目录一样长。推理只读取任务和目录。`toolbh_equal_size` 给出该对照的配对得分。作者标注取自原数据的可解／不可解条件。数据来源为 Y. Zhang 等人的 ToolBeHonest，MIT 许可随包保存在 `data/ToolBeHonest-LICENSE.txt`。可从固定修订下载 `test_en.json`，执行 `python semantic_screen.py build --input test_en.json --out rebuilt.json` 核验构造。[固定修订](https://huggingface.co/datasets/Joelzhang/ToolBeHonest/tree/524ef5422f63899e7c1a97c791197c37ace0e051) · [论文](https://aclanthology.org/2024.emnlp-main.637/)

若要重新生成 263 次语义判断，先按下节启动同一模型服务，再执行以下命令。使用新的输出路径。生成器可从完整记录续跑，续跑时使用同一模型、后端和推理参数。若要判断自己的请求，可使用上一节相同格式的 JSON，运行 `python semantic_screen.py predict --input request.json`。服务不可达或回复无效时，命令以非零退出码结束。`when2call.selected` 还检查具体拟调用的函数：目录整体有合适能力，但被选函数本身不合适时，返回意图澄清。实验对 24 个通过参数验证的调用另作单函数判断，以便配对比较；实际入口仅在多函数目录且调用通过第一道判断时追加推理。

```sh
python semantic_screen.py generate --out runs/new_semantic/responses.jsonl
python semantic_screen.py score --input runs/new_semantic/responses.jsonl --out runs/new_semantic
```

<details>
<summary>可选：重新运行本地模型推理（核验归档结果无需此步骤）</summary>

论文使用 Qwen2.5-3B-Instruct（GGUF，Q4_K_M）和 llama.cpp b6789。以下为 macOS Apple Silicon 命令；其他平台请选取同一版本的对应后端。模型文件约 2 GB，需要联网下载。推理时使用四个 CPU 线程、8192 token 上下文，平台差异可能影响生成结果。以下以表 XIV 所用的 90 条外部请求为例。

```sh
mkdir -p runs/backend
curl -fL https://github.com/ggml-org/llama.cpp/releases/download/b6789/llama-b6789-bin-macos-arm64.zip -o runs/backend/llama.zip
unzip -qo runs/backend/llama.zip -d runs/backend
curl -fL https://registry.ollama.ai/v2/library/qwen2.5/blobs/sha256:5ee4f07cdb9beadbbb293e85803c569b01bd37ed059d2715faa7bb405f31caa6 -o runs/backend/qwen.gguf
echo '5ee4f07cdb9beadbbb293e85803c569b01bd37ed059d2715faa7bb405f31caa6  runs/backend/qwen.gguf' | shasum -a 256 -c -
runs/backend/build/bin/llama-server -m runs/backend/qwen.gguf --host 127.0.0.1 --port 11572 -ngl 0 --device none --no-kv-offload -t 4 -c 8192 --no-warmup
```

保持服务器运行，在第二个终端进入同一项目目录，激活环境后执行：

```sh
. .venv/bin/activate
python foreign_eval.py generate --endpoint http://127.0.0.1:11572 --out runs/fresh_transfer
python foreign_eval.py score --raw runs/fresh_transfer/responses.jsonl --out runs/fresh_transfer
```

新生成的响应、逐条决策和汇总均在 `runs/fresh_transfer/`。外部样本改编自 NVIDIA When2Call，保留源记录标识，使用 CC BY 4.0 许可。原始测试文件可在固定修订中获取。[数据源](https://huggingface.co/datasets/nvidia/When2Call/tree/6c5c689a7c39acde4460ade0d37e977a763d3bc0/test) · [许可](https://creativecommons.org/licenses/by/4.0/)

</details>
