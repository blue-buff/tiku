# tiku — 高中生题目检索 CLI

从学科网 (chujuan.cn) 发现试卷、拆解题目、本地检索。

## 安装

```bash
# 软链接到 PATH
ln -sf "$(pwd)/cli.py" ~/.local/bin/tiku

# 确认 ~/.local/bin 在 PATH 中
echo $PATH | grep -q ~/.local/bin || echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
```

可选：设置 STUDYAGENT 项目路径（用于共享登录态）

```bash
export TIKU_PROJECT_DIR="$HOME/project/STUDYAGENT/get from web"
```

## 用法

```bash
# 发现试卷
tiku discover 数学 --zone exam

# 拆解试卷
tiku extract 6339985

# 一键摄入（拆卷+入库+补答案图）
tiku ingest 6339985 -f

# 检索题目
tiku search 数学 -k 导数 -t 单选题 -a -n 5

# 补答案（下载解析图）
tiku enrich -s 数学 --limit 20

# 题库统计
tiku stats

# 自然语言（Agent 模式）
python3 agent.py
```

## Agent 模式

```bash
python3 agent.py
# > 我导数比较弱，找5道中等难度的选择题
# > 物理有什么卷子
# > 题库里有多少题
```

## 支持学科

数学 物理 化学 生物 语文 英语 历史 政治 地理

## 环境变量

| 变量 | 用途 | 默认 |
|------|------|------|
| `TIKU_PROJECT_DIR` | STUDYAGENT 项目路径 | `~/project/STUDYAGENT/get from web` |
| `TIKU_SHARED_DIR` | 登录态目录 | `{PROJECT_DIR}/shared` |
| `TIKU_DB_PATH` | SQLite 数据库路径 | `./questions.db` |
