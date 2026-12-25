# 中国多资产回测框架

供研究员或AI编写外部策略使用的独立回测层：统一撮合、费用、资金池账务、结算、组合状态机与标准绩效报告。仓库不提供策略信号、寻参模型、研究节点或交易平台适配；完整V1尚未验收。

## 接手项目先读

1. 先读本页和 [AGENTS.md](AGENTS.md)，再查 [需求规格](SPEC.md)、[已实现能力和限制](IMPLEMENTATION.md)及[框架接口](docs/API.md)。研究层提交指令，框架负责统一执行和记账。
2. 研究、数据和冻结结果独立保存在本地。纯 Git 检出只含框架和合成示例；如需复现外部研究，须另行取得对应源码、配置、数据与元数据版本，不能将其加入公开 Git。
3. 新回放使用独立输出目录，保留冻结包和旧数据文件。

## 安装与验证

Python 3.12+；在新工作目录创建本机环境，不复用另一台电脑的虚拟环境。

```powershell
py -3.12 -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.lock
.venv\Scripts\python.exe -m pip install --no-deps -e .
.venv\Scripts\python.exe -m pip check
.venv\Scripts\python.exe -m pytest -q -p no:cacheprovider
.venv\Scripts\python.exe -m backtest demo --output outputs/demo/result.json
.venv\Scripts\python.exe examples/external_callback.py --output outputs/callback/result.json
```

demo和外部回调示例使用合成数据，不需要供应商账号或本地研究文件。真实数据、历史规则和时钟需调用方显式准备。

## 接入与输出

外部策略传入`on_bar`回调或不含成交价格的指令。`run_scenario(config, on_bar=callback, output=...)`统一保存结果及标准图表；不传output只适用于内存组合/测试。策略不得直接修改Ledger。回调身份与参数写入provenance，未成交原因与期末残留写入结果。

完整输出为结果JSON及同名目录中的`standard_report/performance.png`、`metrics.json`、`annual.csv`、`daily.csv`。涨红跌绿、中性黑、蓝色PnL线、原回撤面积图；包含年度收益/回撤、夏普、卡尔玛等。

- [研究员与AI接入指引](docs/RESEARCHER_GUIDE.md)
- [接口](docs/API.md) · [标准报告](docs/STANDARD_PERFORMANCE.md)
- [需求规格](SPEC.md) · [实现状态与限制](IMPLEMENTATION.md)
- [账户事件](docs/ACCOUNT_EVENTS.md) · [费用](docs/EXECUTION_FEES.md) · [数据接口](docs/IFIND.md)

## 协作边界

Git只管理框架。研究放独立仓库或被忽略的research/strategies目录；数据与输出被忽略。多电脑各用独立仓库和虚拟环境；OneDrive仅交接已关闭数据库、已完成的快照与结果，不同时写共享Git目录或DuckDB。并发只读须显式使用Store(read_only=True)，它不提供跨电脑分布式锁。

公开仓库的发布约定：

- 每次框架变更经验证后独立提交并同步 GitHub；仅发布通用框架、合成示例、测试和公开文档。研究节点、策略源码、参数、数据、运行日志、账户和凭据继续本地保存，不进入提交对象。
- 使用从当前公开远程分支取得的干净工作副本，核验远程身份与分支头；显式登记并审查发布文件，只作快进更新。不得从含历史研究或本地输出的旧工作树直接推送、合并其历史、使用 `git add -f` 或强制推送。
- 提交前运行框架范围检查和相关测试，并人工审查暂存差异；提交后核对 GitHub 分支头与提交哈希。


框架交付文件由framework_files.json显式登记；新增通用模块/测试/文档需审查后更新清单。运行`python -m scripts.check_framework_scope`检查未登记文件及误入Git的研究材料。清单不是自动判断代码语义的替代，更新时仍须人工审查。
