# CodexGuard
📖 项目简介 CodexGuard 是一个基于 PreToolUse 钩子（Hooks） 的安全策略框架，专为 OpenAI Codex CLI 设计。它在 Codex 执行任何 Bash 命令之前介入，根据预定义的规则集对命令进行审批（Approve）、拒绝（Deny） 或 标记为需要人工审核（Ask）。  核心理念：为 AI 编码代理建立“护栏”——在保留 Codex 强大自动化能力的同时，防止意外执行危险命令、写入敏感文件或产生“范围蔓延（Scope Creep）”。
快速开始
前置要求
OpenAI Codex CLI 已安装并配置

Node.js 18+ 或 Python 3.10+（视实现语言而定）

安装
bash
# 克隆仓库
git clone https://github.com/yourusername/codexguard.git
cd codexguard

# 安装依赖（以 Node.js 为例）
npm install -g .
配置 Codex 钩子
将 CodexGuard 注册为 Codex 的 PreToolUse 钩子：

bash
# 在 Codex 配置目录中注册钩子
codex config set hooks.pre_tool_use "codexguard --policy ./policy.json"
编写策略文件
创建 policy.json 定义安全规则：

json
{
  "rules": [
    {
      "pattern": "rm -rf /",
      "action": "deny",
      "message": "🚫 禁止递归删除根目录"
    },
    {
      "pattern": "git push --force",
      "action": "ask",
      "message": "⚠️ 强制推送可能覆盖远程历史，请确认"
    },
    {
      "pattern": "npm install -g",
      "action": "ask",
      "message": "⚠️ 全局安装可能影响系统，请确认"
    }
  ],
  "protected_paths": [
    ".git/",
    "~/.ssh/",
    "/etc/",
    "~/.aws/"
  ]
}
运行
启动 Codex 会话，CodexGuard 将自动生效：

bash
codex "帮我优化这个项目的 CI 流程"
📁 项目结构
text
codexguard/
├── src/
│   ├── index.js          # 主入口，钩子注册与命令处理
│   ├── policy.js         # 策略引擎（规则匹配与评估）
│   ├── audit.js          # 审计日志模块
│   └── cli.js            # 命令行接口
├── config/
│   └── default-policy.json # 默认安全策略模板
├── tests/                # 单元测试
├── docs/                 # 完整文档
├── examples/             # 使用示例
├── LICENSE               # Apache-2.0
├── README.md
└── package.json
🔧 配置选项
参数	类型	默认值	描述
--policy	string	~/.codexguard/policy.json	策略文件路径
--log-level	string	info	日志级别（debug/info/warn/error）
--audit-log	string	~/.codexguard/audit.log	审计日志路径
--mode	string	enforce	运行模式（enforce/monitor/disabled）
📝 安全策略示例
场景：保护生产环境

json
{
  "rules": [
    { "pattern": "kubectl delete", "action": "deny" },
    { "pattern": "terraform destroy", "action": "deny" },
    { "pattern": "rm -rf .*prod", "action": "deny" },
    { "pattern": "docker rmi", "action": "ask" },
    { "pattern": "npm publish", "action": "ask" }
  ],
  "protected_paths": [
    "/etc/kubernetes/",
    "~/.kube/",
    "terraform.tfstate"
  ]
}
🤝 贡献指南
Fork 本仓库

创建你的特性分支 (git checkout -b feature/amazing-feature)

提交你的更改 (git commit -m 'Add some amazing feature')

推送到分支 (git push origin feature/amazing-feature)

打开一个 Pull Request
