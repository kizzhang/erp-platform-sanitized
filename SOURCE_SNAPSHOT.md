# 源码交付说明

本仓库为物料综合管理平台的源码快照，涵盖物料编码、请购与需求审批、采购进度同步、BOM 管理、图纸管理、生产工单、领料/调仓及设备标签模块。

## 交付范围声明

- **不包含生产数据**：真实数据库、工程图纸文件、客户/供应商资料、业务 Excel/Word 模板、导出产物、日志、密码、API Key、隧道配置及第三方字体均未纳入本仓库。
- **配置与示例替换**：提交对象已使用通用身份重建。交付以复审通过的文件清单为准。

## 本地运行与测试

依赖见 `requirements.txt`，建议在独立 Python 3.12 虚拟环境中运行；首次启动前请先根据本地环境配置数据源与外部集成参数。

```powershell
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe -m unittest discover -s tests -p test_database_configuration.py -q
.venv\Scripts\python.exe platform_service.py --port 8765
```

## 2026-12-08 生产工单分享页源码核验

- 保存分支：`codex/production-share-source-20261208`，基于现有 `main` 创建。
- 页面入口：`/production-share`；路由位于 `app/main.py`，复用 `app/static/production_orders.html` 和 `production_orders.js`。
- 已逐文件核对当前运行项目的 127 个应用源码、依赖和服务入口文件。统一换行符并忽略 UTF-8 BOM 后，126 个文件与仓库一致；`start_platform_services.ps1` 仅保留仓库已有的两个通用计划任务名称替换。
- 本分支继承已存在的应用源码，新增本次核验记录；没有重复覆盖相同源码，也没有改动运行中的服务目录。
- 文件清单、SHA-256、排除范围和验证结果见 [源码快照清单](docs/source-snapshots/2026-12-08-production-share.json)。真实数据库、图纸、业务文件、密钥、日志、虚拟环境和运行时均未上传。
- 验证：生产分享页、只读路由、服务监听及数据库配置的 20 项 Python 测试通过；60 个 Python 源文件语法检查通过。两组前端测试共 7 项，6 项通过、1 项失败。
- 已知遗留：`tests/test_global_table_tools_ui.js` 中的全局断言禁止任何 `data-table-tools="off"`，而现有 `app/static/demand_approval.html` 包含该配置。测试和应用文件均与基线提交一致，本次按源码快照保留，未修改该行为。
