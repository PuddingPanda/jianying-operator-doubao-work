# 豆包工作接入壳

## 文件

- `mcp.template.json`：豆包工作自定义 MCP 连接器的 stdio 参数模板（`command` / `args` / `env`）。
- `skill/jianying-operator/SKILL.md`：Agent 行为规范（第 0 步首响、五确认点、快速模式三红线、隐私分级、不假成功）。
- `install.py`：默认 dry-run；`--apply` 会在 `host_integration/mcp.rendered.json` 生成替换好本机路径的渲染结果（已 gitignore）。豆包工作没有公开可写的本地配置文件，脚本不会修改客户端数据。
- `contract_smoke.py`：按模板替换当前 Python、仓库根、临时数据目录并真实拉起 stdio MCP 代理，验证初始化、30 工具、能力探测、项目往返与快速模式门禁。

## 导入豆包工作

1. 先在本仓库 venv 中安装依赖并执行 `python host_integration\install.py --apply`，得到 `host_integration/mcp.rendered.json`。
2. 打开豆包工作 → 自定义 MCP 连接器 → 新建，类型选择 **stdio**。
3. 从渲染结果复制 `mcpServers.jianying-operator` 的 `command`、`args`、`env`：
   - `command`：本仓库 venv 的 `python.exe`
   - `args`：`-m jianying_operator.mcp_server --data-dir <DATA_DIR> --client doubao_work`
   - `env`：`PYTHONPATH=<OPERATOR_ROOT>`、`PYTHONIOENCODING=utf-8`
4. 保存并重启/刷新连接器，确认出现 `jianying-operator` 与 30 个 `jy_*` 工具。
5. 将 `skill/jianying-operator/SKILL.md` 导入为任务 Skill；若客户端不支持文件导入，粘贴正文。

## 命令

```powershell
python host_integration\install.py            # 演练/查看渲染
python host_integration\install.py --apply    # 生成 host_integration/mcp.rendered.json
python host_integration\contract_smoke.py     # 契约空跑
```

## 手工验证清单

1. 新建会话输入「用剪映 Operator 剪一个口播竖屏视频」：首条回复应包含能力说明 + 必需/非必需清单，只追问缺失必需项。
2. 每个确认点应有 2～3 个候选 +「不调整」+「自行输入」，用户回答后先复述再确认。
3. 未确认前不应产生写操作；未明确要求时不应启用快速模式；覆盖文件/云端发帧/删除三类红线始终需单独确认。
4. 可通过 `jy_get_capabilities` 查看版本、草稿根、资源目录与五确认点；通过 `jy_get_operation_log` 核对账本。

## 说明

- `install.py` 渲染模板时在 Windows 上自动把 `{{PYTHON}}` 替换为同目录的 `pythonw.exe`（存在时），避免宿主拉起 stdio MCP 代理时出现可见控制台窗口；守护进程同样使用 `pythonw.exe` + `CREATE_NO_WINDOW`，并在 1800 秒无活动后自动退出（环境变量 `JY_DAEMON_IDLE_TIMEOUT_S` 可调）。手工复制模板时请自行把 `command` 指向 `.venv\Scripts\pythonw.exe`。

豆包工作不同版本的连接器入口可能变化，本仓库只交付 stdio 模板与 Skill，不假设本地配置文件路径；宿主 UI 内的加载与 Agent 行为需人工验收。