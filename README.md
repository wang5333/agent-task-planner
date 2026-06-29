# Agent Task Planner

Convert a user request and repository scan into an executable agent checklist.

中文：把用户需求和仓库扫描结果转换成 AI 编程代理可执行 checklist。

## Why / 为什么

AI coding agents work better with explicit repository context and exact operating instructions. This project focuses on one job and produces one useful artifact.

AI 编程代理在拥有明确仓库上下文和精确操作指令时更稳定。本项目只聚焦一个任务，输出一个有用产物。

## Install / 安装

~~~bash
npm install
npm test
~~~

No runtime dependencies. / 无运行时依赖。

## Usage / 用法

~~~bash
agent-task-planner "add login smoke test"
~~~

Default output / 默认输出：`TASK_PLAN.md`

Options / 参数：

- `--repo <path>`: target repository / 目标仓库
- `--input <file>`: input transcript or log / 输入对话或日志
- `--out <file>`: output file / 输出文件
- `--help`: show help / 显示帮助

## Development / 开发

~~~bash
npm test
~~~

## License / 许可证

MIT
