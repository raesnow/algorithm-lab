# 初始化说明

根 README 原样取自 Notion 项目页：
https://app.notion.com/p/42aa872bb75181ad8904e6c01f53909b?pvs=204

本次只创建目录、中文文档和最小配置；没有实现服务或算法，没有安装依赖、运行模型、创建 Git 仓库、提交或推送。
空目录用 .gitkeep 占位；新增实际文件后可以删除对应占位文件。不得把目录骨架视为功能已完成。
实验记录参考 ../templates/experiment-record.md。
根 .env.example 只是模板，不自动加载；依赖锁文件应在首次实际解析后生成并提交。

## 后续启用
在项目根目录执行 `uv sync --group dev` 准备 Python 环境；添加题解与有效用例后执行 `uv run pytest`。
当前没有题解与测试，pytest 未收集到测试时不能报告为通过。Java/Go 在首次实际重写时再配置工具链。
纯算法通常不需要环境变量，因此 .env.example 只保留注释，不引入密钥或无用途的运行参数。
