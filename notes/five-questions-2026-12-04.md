# accel-preflight 五问审计（full 级）· 2026-12-04

- 题面：`python3 scripts/five_questions.py prompt --project accel-preflight`，按「五条 + 通用 7 条约束」逐条执行。
- 基线：`main` @ `6eccbaa`；测试 `python3 -m pytest tests -q` = **69 passed in 0.11s**（与 `make eval` 的 `unittest discover` 同一批用例）。
- 规模：包 `accel_preflight/` **882 行/6 文件**（db 368 / scan 229 / cli 143 / report 130 / init 12 / main 8），`tests/` 599 行/5 文件，`bench/` 135，`eval/` 160，合计 **1827 行 Python**。
- 机器：16 核共享机，跑前 `python3 scripts/resource-guard.py --check`（exit 0）；基准均 `taskset -c 0-3 nice -n 15`。
- 覆盖率（在 `/tmp/fq/ap` 副本测，工作区路径含反斜杠会让 coverage 报 `No source for code`）：
  `TOTAL 281 18 94%`；分文件 `report.py 100% / db.py 100%(17 语句, 其余是规则数据) / scan.py 93% / cli.py 92%`。

## 第 1 节：性能 ×100（不采纳，实测物理上限 1.10×，瓶颈已量化）

**基线（跑项目自带基准）**：
```
$ python3 bench/scan_latency.py
accel-preflight scan latency (median of 20):
  cold import        : 0.003078 s
  cmd scan (rocm)    : 0.000105 s  [4 findings]
  reqs 200 (dcu)     : 0.000996 s  [220 findings]
  rules              : 9 flag / 2 env / 9 pkg
```
仓库里已提交的基线（`bench/results.json` @ HEAD）同量级：`cold_import_s: 0.002289`、`scan_command.median_s: 9e-05`、`scan_requirements_200.median_s: 0.000715`。

**端到端（用户真正感知的时间）**：
```
python3 -c pass                        :   54.39 ms
python3 -c import accel_preflight.cli  :   67.07 ms
python3 -m accel_preflight scan (cmd)  :   60.43 ms
```
`-X importtime` 显示 `site` 26.9 ms（其中 `__editable___llmtriage_0_2_0_finder` 17.8 ms，是**本机另一个包的 editable 安装**，与本项目无关）、`accel_preflight.cli` 自身 5.9 ms、`re` 3.9 ms。

**为什么 100× 不可能**（判据，不是感觉）：
1. 应用层已是 **105 µs/次扫描**；100× 要求 1.05 µs，低于「Python 调用一次 `re.search` + 一次 dict 查找 + 一次 list.append」的下限量级（本项目 rule 匹配就有 9 条 flag 规则 × N flag）。
2. 端到端 60.43 ms 里 **54.39 ms（90%）是解释器启动**，与本项目代码无关；把应用层优化到 0 也只能到 54.4 ms，即 **1.10× 上限**。
3. 输入规模是线性的（实测）：
```
reqs    200 lines:     1.80 ms  findings=220
reqs   2000 lines:    11.25 ms  findings=2200
reqs  20000 lines:   132.07 ms  findings=22000
```
200→20000 行（100× 数据）只花 73× 时间 → 无二次复杂度缺陷可挖。

**裁决：不采纳。** 实测应用层 105 µs、端到端 60.43 ms（90% 是解释器启动），100× 目标物理不可达；能拿到的最大收益是应用层归零的 1.10×。**瓶颈依据**：`accel_preflight/scan.py:104-130`（flag 循环 × 规则列表，O(flags×rules)，9 条规则）与 `accel_preflight/db.py:359-366`（每次 `flag_rules()` 做一次 list comprehension，无缓存——纳秒级，不值得改）。真正浪费时间的在本机 `site` 的无关 editable 包，不在本仓。
**唯一有理由做的微优化**（未做）：把 `db.flag_rules()/env_rules()/package_rules()` 的结果缓存成模块级常量（`lru_cache`），可省 ~2 µs/次扫描——收益低于测量噪声，按通用约束第 1 条不写进结论。

## 第 2 节：删掉一半代码保留功能（不采纳，实测可删 2 行 / 1827 行）

**功能未变的证明**：`python3 -m pytest tests -q` → `72 passed in 0.19s`（改动后，比基线 69 多 3 条新回归测试）；`python3 -m accel_preflight --prove-red` 仍能红能绿（CI 用它当反证门）。

**实际删除/清理**：
- `accel_preflight/scan.py:166` `seen_torch = True` + `scan.py:159` `seen_torch = False`——赋值后从未被读（`ruff check --select F841` 唯一命中）。删除 2 行，行为不变（`72 passed`）。
- 全仓其余 F401/F541/F811/F821 = 0（`ruff check --select F,E9,B,ARG,SIM` 现在 `All checks passed!`）。

**行数变化（真实 `wc -l`）**：包 882 → **903**，测试 599 → **671**，合计 1827 → 1869（净 +42，因为审计加的是修复与回归测试；删掉的是 2 行死变量）。

**为什么做不到 50%**：
1. `db.py` 368 行里 300+ 行是**规则 + 证据台账数据**（`EVIDENCE` S0–S13、9 条 flag 规则、9 条 package 规则），删任何一条 = 删功能（且 `tests/test_db_integrity.py` 会立刻红）。
2. 要达到一半（914 行）只能删 `tests/`(599) + `bench/`+`eval/`(295) = 894 行——删测试/删基准属于通用约束第 2 条明令禁止的「改口径达标」。
3. 唯一下得了手的「重复/过度抽象」是 `_make_finding` 与 `_torch_wheel_finding` 两处构造 finding dict 的逻辑，抽出可省 ~4 行，复杂度换 4 行不划算。

**反例记录（差点误删）**：`bench/scan_latency.py:74` `from accel_preflight import cli` 被 pyflakes 报 F401，但那是基准脚本**故意**导入以测量冷启动 import 成本，删掉会让 `cold import` 这一项失去意义 → 保留。

**裁决：不采纳。** 可安全删除 2 行（0.1%），距 50% 差三个数量级；本仓代码密度高（包 903 行 / 72 个用例），「删一半」只能靠砍规则库或砍测试实现，按题面作废。

## 第 3 节：找出所有潜在的边界条件和逻辑漏洞（采纳，修 4 处，报 3 处待办）

按六类逐类扫（方法：读全部 6 个模块 + 对每个入口构造变体输入 + 故障注入）：

### 3.1 输入域 —— 命中 2 个真 bug（已修）
**(a) `torch` 轮子后缀带空格 → blocker 降级为 unknown（漏报，退出码 1→0）**
`accel_preflight/scan.py` 改前 `_version_of` 用 `(?:==|>=|<=|~=)\s*([0-9][^\s,;\]]*)`，版本串在空格处截断。实测矩阵（修前）：
```
'torch==2.5.1+cu128'         nvidia=ok  rocm=blocked  dcu=blocked
'torch == 2.5.1 + cu128'     nvidia=unknown  rocm=unknown  dcu=unknown
'torch== 2.5.1 +cu128'       nvidia=unknown  rocm=unknown  dcu=unknown
exit_code for status unknown vs blocked: 1  0
```
即同一个 CUDA 轮子，只因等号/加号周围多一个空格，`rocm` 目标从 `blocked`（CI 失败）变成 `unknown`（CI 通过）——恰好违背本项目的核心承诺「unknown 不猜测、blocked 必须拦」。修法：先把整行空白压掉再匹配（`compact = re.sub(r"\s+", "", raw)`）。修后同一矩阵三行全 `rocm=blocked ... exit=1`（见「可复算证据」）。

**(b) `scan_text()` 必崩：`AttributeError: 'list' object has no attribute 'splitlines'`**
`accel_preflight/scan.py:227` 把 `[ln for ln in text.splitlines()]`（list）传给 `scan_requirements()`，后者调用 `text.splitlines()`。修前实测：
```
1) scan_text on a mixed doc:
   RAISED AttributeError 'list' object has no attribute 'splitlines'
```
该函数无任何调用方（`grep -rn "scan_text"` 只命中自身定义），属于「公开 API + 死代码 + 必崩」三合一。修法：直接传 `text`。修后：
```
POST-FIX scan_text: ['FLAG-ROCM-005', 'PKG-VLLM-001', 'PKG-TORCHWHEEL-001']
```

### 3.2 文件/环境输入 —— 命中 1 个（已修）
`accel_preflight/cli.py:31` `_read_file` 裸 `open()`：`accel-preflight scan --requirements /nope/x.txt` 直接抛 `FileNotFoundError` traceback（用户看到堆栈而不是用法错误）。修法：`except OSError` → stderr 一行 + `return 2`（与 docstring 里「2 = 用法错误」一致）。回归测试 `tests/test_report_cli.py::TestCliFileErrors`。

### 3.3 故障注入 —— 2 个未修（待办，附复现）
- **缺规则仍会 `StopIteration`**：`scan.py` `_torch_wheel_finding` 用 `next(r for r in db.ALL_RULES if r["id"] == "PKG-TORCHWHEEL-001")`，无 default。实测（临时移掉该规则）：
  ```
  RAISED StopIteration
  ```
  触发条件：规则库被重构/改名时；后果：整个扫描崩而不是「规则缺失」提示。修法：`next(..., None)` + 返回 unknown finding。
- **未知平台 → `KeyError`**：同一函数用 `{"nvidia":…,"rocm":…,"dcu":…}[platform]`。实测 `scan.scan_requirements("torch==2.5.1+cu128", "intel")` → `RAISED KeyError 'intel'`。CLI 侧有 `choices=db.PLATFORMS`（`cli.py:120`）挡住，**库 API 不挡**。修法：`.get(platform, "unknown")`。

### 3.4 并发 / 时序 —— 已查，无命中
判据：`grep -rn "import socket|import urllib|import requests|subprocess|os.system|eval(|exec(|__import__" accel_preflight/` → 零命中；全仓无文件写入、无网络、无线程/进程、无全局可变状态写入（`db.ALL_RULES` 只读）。所以没有并发/时序面。

### 3.5 资源上限 —— 已查，线性
200/2000/20000 行 = 1.80/11.25/132.07 ms（见第 1 节），无二次项；`_read_file` 全量读入内存，20k 行 ~1 MB 无风险。**未测量**：100 MB 级畸形文件（本机共享，未跑）。

### 3.6 权限 —— 已查，无命中
纯本地只读 CLI：不写文件、不读 home 配置、不联网、无凭据处理；`SECURITY.md` 声明的威胁模型与代码一致。

## 第 4 节：假设无限时间重审方案（不采纳重写；点名一个最贵的决定）

**分层是对的**：`db`（规则+证据，纯数据）/ `scan`（纯函数，无 IO）/ `report`（渲染，无业务逻辑）/ `cli`（薄壳，只做 argparse 与退出码）。94% 覆盖率、`--prove-red` 自检进 CI、证据台账和 `docs/sources.md` 有完整性测试——这套结构不需要推翻。

**当前方案里最贵的一个决定**：**「通用规则进数据、特例进代码」**。`_scan_deps` 对所有包走 `db.package_rules()`，唯独 `torch` 在 `accel_preflight/scan.py` 里被特判成 `_torch_wheel_finding`（自定义版本解析 + 平台字典 + 三条状态分支）。代价已经在 2026-12-04 兑现：第 3.1(a) 的漏报、3.3 的 `StopIteration` 与 `KeyError` 全部长在这条特判里，因为特判路径既没有 schema（`test_db_integrity.py` 只校验 `ALL_RULES`），也没有「平台字典齐全」的测试。
如果今天重做：把 `torch` 的 wheel 后缀判定表达成规则数据（`kind: "wheel-suffix"` + `suffix_map: {cu: {...}, rocm: {...}}`），扫描器只留一条通用分支；`PLATFORMS` 成为唯一真值源，`.get()` 兜底 unknown。
- 迁移成本：约半天（1 个 PR，~40 行改动 + 5 条测试）。
- 回滚点：`git revert` 单个 commit；无数据/接口迁移，CLI 输出 schema 不变（已有 `test_report_cli` 的 JSON 断言兜底）。
- 与第 1/2 条交叉：这条改动不碰性能（105 µs 不变），删行数与现在持平（+10 行数据 -10 行分支），所以前两节的结论不失效。

**裁决：不采纳「重写」，采纳「torch 特判数据化」这一条结构改动**（进待办，本次未改，因为会动已发表行为的判定路径，需人复核一次输出 diff）。

## 第 5 节：顶级工程师打磨（采纳 2 项已做，5 项进待办）

**已做（都有验证）**：
1. `cli._read_file` 错误处理 → 用法错误 exit 2（§3.2）。
2. `scan._version_of` 空白归一（§3.1a）、`scan_text` 传参修正（§3.1b）、`seen_torch` 死变量删除（第 2 节）。
3. 三条回归测试：`tests/test_scan.py::TestFixedRegressions`（空格后缀仍 blocked、scan_text 不崩）、`tests/test_report_cli.py::TestCliFileErrors`（缺文件 exit 2）。
验证：`python3 -m pytest tests -q` → `72 passed in 0.19s`；`ruff check --select F,E9,B,ARG,SIM` → `All checks passed!`；`python3 -m accel_preflight --prove-red` 仍绿。

**有判据的差距（未做）**：
1. **`requires-python = ">=3.8"` 但 CI 只测 3.10–3.13**（`pyproject.toml:13` vs `.github/workflows/ci.yml` matrix）→ 声明了没验证的兼容性。改法：matrix 加 `3.8`/`3.9`（本机实测 AST 层面无 PEP 604/585 语法，理论上能跑，但没跑过 = 未测量）。
2. **无覆盖率门**：实测 94%，但 CI 没装 `--cov`，回归无护栏。改法：CI 加 `pytest --cov=accel_preflight --cov-fail-under=90`（本机 94%，留 4 点余量）。
3. **缺规则即崩**（§3.3）→ `next(..., None)` + unknown finding，2 行。
4. **库 API 不校验平台**（§3.3）→ `.get(platform, "unknown")`，1 行；或在 `scan_command` 入口 `if platform not in db.PLATFORMS: raise ValueError`。
5. `Makefile` 只有 `eval` 一个目标（`python3 -m unittest discover -s tests -v`），没有 `lint`/`bench` 目标，而 ruff 与基准脚本都在仓里 → 入口不齐。
6. 文档面：`README.md` 未提 `scan_text()`（Python API）用法，且该函数此前必崩；修好后仍无文档与示例 → 建议要么补 3 行 API 文档，要么标私有。

## 待办 / 未做

| # | 事项 | 位置 | 为什么不现在做 |
|---|------|------|----------------|
| 1 | `torch` 特判数据化（suffix 规则进 db） | `accel_preflight/scan.py:186-206`、`db.py` | 会改动已发布判定路径，需人复核输出 diff |
| 2 | `next(..., None)` + 缺失规则降级 unknown | `accel_preflight/scan.py:199` | 需先定「规则缺失」的 finding id 与文案 |
| 3 | 平台字典 `.get()` 兜底 / 入口校验 | `accel_preflight/scan.py:203,205`、`scan_command` | 同上，语义决策 |
| 4 | CI 加覆盖率门（≥90%） | `.github/workflows/ci.yml` | 本机已测 94%，但 CI 环境未验 |
| 5 | `requires-python>=3.8` 与 CI matrix 对齐 | `pyproject.toml:13`、`ci.yml` | 未在 3.8/3.9 实跑（本机只有 3.12） |
| 6 | Makefile 补 `lint`/`bench` 目标 | `Makefile` | 低价值，留给下一轮打磨 |
| 未测量 | 100 MB 级畸形 requirements 的内存上限、3.8/3.9 实跑、PyPI wheel 安装验证 | — | 机器共享/无解释器 |

**一句话最值得先做的事**：先在 CI 里加覆盖率门（当前 94%，加了才有护栏），再修 §3.3 的两处「规则库一变就崩」——这两处是本项目唯一的单点故障面。

## 改动清单（未提交、未 push）

```
 M accel_preflight/scan.py        (+16/-9  _version_of 空白归一、scan_text 传参、删 seen_torch)
 M accel_preflight/cli.py         (+19/-4  _read_file OSError → exit 2)
 M tests/test_scan.py             (+20     TestFixedRegressions 2 用例)
 M tests/test_report_cli.py       (+9      TestCliFileErrors 1 用例)
```
`bench/results.json` 因跑基准被改写，已用 `git show HEAD:bench/results.json` 还原，未进入 diff（还原命令见执行记录）。测试 69 → 72 passed，ruff 由 1 条 F841 变 0。

## 落地记录（本地 commit，未 push）

- 本地 commit：`c5ea26f`（`fix(scan,cli): torch 版本串带空格漏报 + scan_text 必崩 + 文件读取 traceback；五问 full 级登记`）。
- 提交内容：`accel_preflight/scan.py`、`accel_preflight/cli.py`、`tests/test_scan.py`、`tests/test_report_cli.py`、本报告；`bench/results.json` 已用 `git show HEAD:bench/results.json >` 还原，不在提交内。
- 修后复跑原文（2026-12-04 21:10 本地）：
  ```
  $ python3 -m pytest tests -q
  ........................................................................ [100%]
  72 passed in 0.49s
  $ ruff check --select F,E9,B,ARG,SIM .
  All checks passed!
  ```
- 回归反证的来源：两条断言各自的「修前」行为都是先实测再修 —— `torch == 2.5.1 + cu128` 在旧 `_version_of` 上返回 `unknown`/exit 0（漏报），旧 `scan_text()` 直接 `AttributeError: 'list' object has no attribute 'splitlines'`，旧 `_read_file` 抛 `FileNotFoundError` traceback。测试只断言修后行为，未在测试里做版本回滚。
