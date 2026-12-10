# SchedX-Agent 决赛演示

`demo/run_demo.sh` 是与操作系统赛道对应的可复现入口，实际执行由 `src/scripts/run_competition_demo.sh` 调用。

## 运行前提

需要 openEuler 24.03 LTS SP4、匹配的 sched_ext 内核工具链、nginx、wrk、stress-ng、sysbench，以及相应的 root 权限。模型服务为可选项；无模型时使用规则路径。请在隔离实验环境中运行特权实验。

## 运行

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e . pytest
sudo bash demo/run_demo.sh
```

演示会生成环境快照、策略提案、Action/cgroup/scx/eBPF 证据、Canary verdict、回滚摘要和清理结果。运行输出默认写入本地 `results/competition-demo` 与 `reports/competition-final.md`，这些目录已忽略，不属于最终提交材料。
