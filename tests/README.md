# 测试与验证材料

先在项目根目录安装项目和 pytest：

```bash
python -m pip install -e . pytest
python -m pytest -q
python -m compileall -q src/schedx src/scripts
```

本目录覆盖 Agent skills、策略路由、cgroup 与 sched_ext 控制、eBPF、进程恢复、工具准入、基准测试和演示入口。需要 Linux 内核或特权能力的测试会在不具备条件的平台上跳过，不能用 macOS 回归替代真实内核验证。

正式演示和实验脚本会把原始 JSON、日志和报告写入本地 `results/`、`reports/`；这些运行产物已加入 `.gitignore`，避免把中间过程文件带入最终提交目录。
