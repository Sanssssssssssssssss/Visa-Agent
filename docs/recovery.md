# Restore Visa Agent / 恢复项目

[Documentation / 文档](README.md) · [English deployment](docker.md) · [中文部署](docker.zh-CN.md)

## Start from a clean checkout

Clone the repository. Use Git and [uv](https://docs.astral.sh/uv/getting-started/installation/) with network access to the package index. The lockfile selects Python 3.12 dependencies and OCR models.

```sh
git clone https://github.com/Sanssssssssssssssss/Visa-Agent.git
cd Visa-Agent
uv sync --locked --python 3.12
uv run visa-agent --mode offline verify-dataset
uv run visa-agent --data data/recovery-check --mode offline --hitl on replay datasets/cases/dev_visitor.json --approve-demo
```

The replay ends in `COMPLETE` and prints a ZIP path. Open `START-HERE.html` inside the ZIP to check the handover. For the full offline suite, run `uv run pytest -q`.

To start a new email service, copy [.env.example](../.env.example) to `.env` and follow the [Docker guide](docker.md) or [native guide](deployment.md) with your own credentials. The repository contains the source, lockfile, synthetic samples and public validation records. Existing inbox configuration, stored cases, private attachments and raw mail must come from the operator's backup. Native case paths were saved as absolute paths. Restore them at their original location before starting the worker.

## 从 GitHub 重新部署

安装 Git 和 [uv](https://docs.astral.sh/uv/getting-started/installation/)，执行上面的命令。锁文件会装好 Python 3.12 所用的依赖和 OCR 模型。回放应输出 `COMPLETE` 和 ZIP 路径，解压打开 `START-HERE.html`。需要全套离线回归时运行 `uv run pytest -q`。

要启动新邮箱服务，把 [.env.example](../.env.example) 复制为私有 `.env`，按 [Docker 部署](docker.zh-CN.md)或[本机部署](deployment.zh-CN.md)填写新的授权配置。已有案件、收件配置、附件和原始邮件从操作者的私有备份恢复。Windows 旧案件保存了附件的绝对路径，恢复到原路径后再启动 worker。
