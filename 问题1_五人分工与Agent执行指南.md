# 问题 1｜大量数据中的快速检索 · 五人分工与 Agent 执行指南

组长为李程浩，组员为唐宇天、郑敦凯、古哲、刘恒星。项目交付一个从 TSV 文件读取参考对象和查询、按共同特征数返回 Top-k 的命令行工具。采用**直接扫描**和**排序索引 + 二分查找**两种实现，分别用于建立对照和减少查询时的候选比较。

项目仓库为 [rootrisk/feature-overlap-search](https://github.com/rootrisk/feature-overlap-search)，默认分支是 `main`。仓库已公开，组员和老师可直接通过链接查看。五项任务已登记在 [GitHub Issues](https://github.com/rootrisk/feature-overlap-search/issues)，进度和验收记录以对应 Issue、PR 为准。

## 如何交给 Agent

有项目仓库写入权限的组员可以直接克隆；其他组员可先 Fork，将下面的克隆地址换成自己的 Fork 地址，再从 Fork 发起 PR。克隆后在仓库目录打开 Agent，附上本文件，把下面指令中的姓名换成自己的姓名。

```bash
git clone https://github.com/rootrisk/feature-overlap-search.git
cd feature-overlap-search
```

```text
我是【组员姓名】。请读取《问题1_五人分工与Agent执行指南.md》，
在 rootrisk/feature-overlap-search 中打开分工表里我名下的 Issue。
检查当前分支和已有改动，按 Issue 与本指南落实代码、验收和报告小节。
最后给出实际验收结果、PR 描述和交接说明。共享接口沿用仓库约定。
```

## 所有 Agent 共用的要求

1. 先打开对应 Issue 查看进展，再检查仓库现有代码、分支和未提交改动。已有实现时在原模块补齐。有对应任务分支时沿用该分支，首次开发从 `main` 创建表中的建议分支。
2. 本次只实现派给你的模块及其报告小节。若依赖的模块还没到位，按共享接口开发，用内存样例、独立用例或小规模干跑验证当前能验证的部分，记录后续联调需要的分支和命令。
3. 报告中写清方法、结果和你负责部分的贡献。将待实测的数据标为待测，最终验收以实际运行结果为准。
4. 完成后输出改动文件、运行命令与结果、仍待验收的事项和 PR 描述。PR 以任务分支为来源、`main` 为目标，在描述中写入对应的 `Closes #编号`，例如李程浩的任务使用 `Closes #1`。所有 PR 统一由组长李程浩审查，通过后合并。

| Issue | 负责人 | 建议分支 | 审查人 | 报告草稿 |
| --- | --- | --- | --- | --- |
| [#1 命令行与集成](https://github.com/rootrisk/feature-overlap-search/issues/1) | 李程浩（组长） | `feat/cli-io` | 李程浩（组长） | `docs/report/01-problem.md` |
| [#2 直接扫描](https://github.com/rootrisk/feature-overlap-search/issues/2) | 唐宇天 | `feat/scan` | 李程浩（组长） | `docs/report/02-scan.md` |
| [#3 排序索引](https://github.com/rootrisk/feature-overlap-search/issues/3) | 郑敦凯 | `feat/sorted-index` | 李程浩（组长） | `docs/report/03-index.md` |
| [#4 正确性测试](https://github.com/rootrisk/feature-overlap-search/issues/4) | 古哲 | `test/search-correctness` | 李程浩（组长） | `docs/report/04-validation.md` |
| [#5 性能实验](https://github.com/rootrisk/feature-overlap-search/issues/5) | 刘恒星 | `perf/search-benchmark` | 李程浩（组长） | `docs/report/05-benchmarks.md` |

## 共享接口

以下是仓库尚未定接口时的默认约定。李程浩先将共同接口写入 README。已有等价且可用的接口时，沿用并同步给组员。

- 输入是 UTF-8 TSV。参考表列名为 `ref_id`、`features`，查询表列名为 `query_id`、`features`。特征以英文逗号分隔，转换为集合后传给算法。空特征字段表示空集合。对象 ID 按字符串比较。
- `search_io.py` 提供 `read_references(path)` 和 `read_queries(path)`，分别返回 `list[tuple[str, frozenset[str]]]`，第一项为该行 ID，第二项为特征集合。`write_results(path, results)` 接收按输入顺序产生的 `(query_id, matches)`，其中 `matches` 为有序的 `(ref_id, overlap)` 列表。
- `algorithms/scan.py` 和 `algorithms/index.py` 各提供 `build(references)` 及 `search(state, query_features, k)`。`build` 保持输入记录及其顺序原样，返回可用于多次查询的预处理状态。`search` 单次接收一条查询的特征集合，返回 `list[tuple[str, int]]`。
- 每个匹配的 `overlap` 等于共同特征个数。使用 `(-overlap, ref_id)` 排序，保留最多 `k` 个正分候选。结果 TSV 列顺序为 `query_id`、`rank`、`ref_id`、`overlap`。每条查询的 `rank` 从 1 开始，无正分候选的查询没有数据行。
- CLI 采用 `python main.py search --db <参考表> --query <查询表> --algo <scan或index> --k <正整数> --out <结果表>`。`--k` 默认 4，`--algo` 默认 `scan`。课程实验使用 `k=4`。

## #1 李程浩（组长）｜命令行、数据接口与集成

- **修改范围**　`main.py`、`search_io.py`、`README.md`、`examples/` 和本人报告小节。
- 先落实共享接口、TSV 读写与参数校验，将课程小样例保存为 `examples/reference.tsv`、`examples/queries.tsv` 和 `examples/expected.tsv`。README 写明 Python 环境、数据位置，以及运行两种模式的实际命令。
- 对每次 CLI 调用构建一次选定算法的状态，再按输入顺序逐条查询并写出结果。接口首版只实现自己负责的模块，用手算结果验证 TSV 读写。算法 PR 就绪后接入 `scan` 和 `index`。
- **验收**　分别执行下列命令，核对两个结果文件的表头与数据行都匹配 `examples/expected.tsv`。请队友按 README 从干净检出复现一次。报告写问题定义、输入输出和工具入口。
- **答辩（1 分 30 秒）**　介绍项目并现场演示 CLI。

```bash
python main.py search --db examples/reference.tsv --query examples/queries.tsv --algo scan --k 4 --out scan-results.tsv
python main.py search --db examples/reference.tsv --query examples/queries.tsv --algo index --k 4 --out index-results.tsv
```

## #2 唐宇天｜直接扫描基线

- **修改范围**　`algorithms/scan.py` 和本人报告小节。
- 实现 `build` 和 `search`。每条查询遍历所有参考对象，用集合交集计分，只保留正分候选，按统一规则排序并取前 `k` 个。预处理与查询分别暴露，供实验脚本计时。
- **验收**　直接调用模块验证课程样例，并手算一组同分、零匹配和少于 `k` 的输入。集成后运行 README 中的 `scan` 命令。报告提供伪代码和正确性说明，分析遍历、交集计分与候选排序的成本，区分建库、单次查询时间和额外空间。
- **答辩（1 分钟）**　说明逐条扫描如何计算分数，以及基线如何用于核对索引版。

## #3 郑敦凯｜排序索引与二分检索

- **修改范围**　`algorithms/index.py` 和本人报告小节。
- `build` 将参考对象展开成 `(特征, ref_id)` 记录并按特征排序。`search` 对查询中每个特征二分定位匹配区间，将命中记录按对象累计，再按统一规则取 Top-k。索引在查询间复用。若实现保留了额外的查找键数组，将其计入内存分析。
- **验收**　分别核对特征落在索引首尾、特征不存在、多个对象共享特征、多个查询特征命中同一对象的情况。接入 CLI 后用古哲的对拍命令验证两套数据。报告提供索引伪代码和正确性说明，解释构建、二分定位、区间遍历、计分和排序的代价，以及高频特征对查询的影响。
- **答辩（1 分 45 秒）**　讲解排序、二分定位和候选对象计分。

## #4 古哲｜正确性测试与持续集成

- **修改范围**　`tests/`、`.github/workflows/test.yml` 和本人报告小节。
- 为两种算法和 CLI 建立独立的手算预期，覆盖重复特征、同分 ID 排序、第 `k` 名同分、无匹配、空特征和不足 `k`。核对 CLI 的表头、排名与分数。若仓库没有现成测试框架，使用 `unittest`，GitHub Actions 运行小样例和边界用例。
- 实现可独立运行的 `tests/compare_results.py`，接受 `--data-dir`、`--k`。对同一批查询比较两个算法的有序结果，差异中报告查询 ID、首个差异排名和双方结果。脚本应适合传入任一课程数据目录。
- **验收**　运行全套小测试，并用下列命令检查两套数据。将通过的用例与实际对拍结果写进报告。尚未集成时可以先验证手算预期和比较逻辑。
- **答辩（1 分 15 秒）**　展示一个同分或重复特征用例，说明如何核对输出。

```bash
python -m unittest discover -s tests
python tests/compare_results.py --data-dir student_data/01_search/medium_10k --k 4
python tests/compare_results.py --data-dir student_data/01_search/large_100k --k 4
```

## #5 刘恒星｜性能实验与结果分析

- **修改范围**　`benchmarks/` 和本人报告小节。
- 实现 `benchmarks/run.py`，接受 `--data-dir`、`--k`、`--repeat`、`--out`。使用同一组输入和接口分别测量 `build` 与整批查询，统一记录读入和结果写出是否包含在各阶段。额外内存以载入相同输入后的用量为基线，统计构建及查询的额外峰值，注明工具和计量单位。内存采样和时间统计尽量分开执行。
- 在 `medium_10k`（10,000 个参考对象、200 个查询）和 `large_100k`（100,000 个参考对象、500 个查询）上使用 `k=4`，保存每轮数据和统计汇总。记录实际查询数、环境、命令及代码版本。可先用 `examples/` 验证脚本，正式实验在通过对拍的版本上运行。
- **验收**　分别使用两套数据目录运行下列命令。报告保留预处理、查询和内存的对比图表，解释索引额外开销、查询收益和局限。
- **答辩（1 分 30 秒）**　用图表解释不同规模下的时间与内存取舍。

```bash
python benchmarks/run.py --data-dir student_data/01_search/medium_10k --k 4 --repeat 3 --out benchmarks/medium-results.tsv
python benchmarks/run.py --data-dir student_data/01_search/large_100k --k 4 --repeat 3 --out benchmarks/large-results.tsv
```

## 交接顺序

1. 李程浩公布接口和样例。唐宇天、郑敦凯并行完成算法，古哲和刘恒星同步准备测试与实验脚本。
2. 两个算法接入后，古哲先跑小样例和全量对拍。发现差异时，记录可复现命令和首个出错查询，由对应实现的负责人修正。对拍通过后，刘恒星跑正式实验。

## 报告、答辩与提交

- **报告**　每人负责上表对应小节，记录本人参与的 Issue 和 PR。刘恒星汇总为 4–6 页，覆盖问题定义、算法与伪代码、正确性和复杂度、实验结果、改进与局限、成员贡献。
- **答辩与视频**　按各自任务中的时长安排 7 分钟展示，李程浩现场运行工具。五人各自录制负责的演示片段，由李程浩汇总视频。3 分钟问答由对应模块的组员回答。
- **最终提交**　古哲从干净检出按 README 复现。李程浩核对仓库中的源码、安装和运行说明、样例输入输出、测试数据或生成脚本，汇总仓库链接、演示视频和报告。
