# MyAgent · 可回放的 Python Agent

**[查看完整实现](https://github.com/Fancy0uth/MyAgent/tree/964de171c158dce4f7d46677a15e2899dacc0493)**　·　[运行与测试说明](https://github.com/Fancy0uth/MyAgent/tree/964de171c158dce4f7d46677a15e2899dacc0493#环境)　·　[回归测试](https://github.com/Fancy0uth/MyAgent/tree/964de171c158dce4f7d46677a15e2899dacc0493/tests)　·　[评测脚本](https://github.com/Fancy0uth/MyAgent/tree/964de171c158dce4f7d46677a15e2899dacc0493/evals)

从一次文件读取开始，逐步实现模型决策、工具调用、结果回传、上下文压缩和会话恢复。默认分支保留最初的文件阅读练习，完整的 L30 版本位于 [`codex/l26-l30-completion`](https://github.com/Fancy0uth/MyAgent/tree/codex/l26-l30-completion)。

## 跟一次工具调用走完全程

```mermaid
flowchart LR
    A[用户任务] --> B[模型决策]
    B -->|工具请求| C[参数与权限检查]
    C --> D[执行并记录结果]
    D -->|关联调用 ID| B
    B -->|完成或达到预算| E[返回结果]
```

| 想了解的问题 | 完整版本的代码入口 |
| --- | --- |
| 同一轮发起多次调用，结果怎样和请求一一对应？ | [执行循环](https://github.com/Fancy0uth/MyAgent/tree/964de171c158dce4f7d46677a15e2899dacc0493/agent.py) · [工具分发](https://github.com/Fancy0uth/MyAgent/tree/964de171c158dce4f7d46677a15e2899dacc0493/tools.py) |
| 任务中断再启动，还能恢复哪些上下文？ | [上下文预算](https://github.com/Fancy0uth/MyAgent/tree/964de171c158dce4f7d46677a15e2899dacc0493/context.py) · [会话存储](https://github.com/Fancy0uth/MyAgent/tree/964de171c158dce4f7d46677a15e2899dacc0493/sessions.py) |
| 外部程序怎样查看任务进度、取消运行？ | [JSONL RPC](https://github.com/Fancy0uth/MyAgent/tree/964de171c158dce4f7d46677a15e2899dacc0493/rpc.py) · [事件记录](https://github.com/Fancy0uth/MyAgent/tree/964de171c158dce4f7d46677a15e2899dacc0493/events.py) |

## 本地复现

```bash
git clone --branch codex/l26-l30-completion https://github.com/Fancy0uth/MyAgent.git
cd MyAgent
python -m pip install openai python-dotenv
python main.py
python -m unittest discover -s tests -p 'test_*.py' -v
```

默认运行使用 Mock。真实模型需要单独配置密钥并显式启用 `--real`，可能产生 API 费用。
