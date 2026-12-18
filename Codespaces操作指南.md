# 在 iPad 上用 Codespaces 重做订单检查工具

## 准备
1. Safari 登录 GitHub，进入 order-check-for-test 仓库
2. Code → Codespaces → Create codespace on main，等待编辑器打开
3. 打开右侧 Copilot Chat（对话框图标），模式选 Agent

## 分步 Prompt（每步确认没问题再进行下一步）

### 第 1 步：出方案
请阅读 需求说明.md，先不要写代码。告诉我你打算怎么实现、分哪几个文件、有哪些需求没写清楚需要我决定。

我的决定（AI 问到时这样回答）：
- 重复下单合并为 1 条，订单号一起列出；10 分钟用 ≤，48 小时用 >
- 一条数据命中多条规则时，每条规则各输出一行
- 电话：1 开头的 11 位数字，前后空格先去掉再校验
- 开发时拆成 src/index.html + src/js/*.js，另外打包一个单文件 dist/index.html
- 脚本用 Python

### 第 2 步：造测试数据
按需求说明第 6 节，写脚本 scripts/generate_data.py 生成模拟数据和答案表 data/expected.csv。
检查时间固定为 2026-12-18 14:30。告诉我每条规则埋了哪几条错误。

### 第 3 步：实现工具
按需求说明实现网页工具。页面显示检查时间，默认当前时间，可修改。
超时时长显示精确到分钟，例如「已 48 小时 34 分」。

### 第 4 步：验证
写 scripts/verify.py，把工具导出的异常清单与 expected.csv 对比，列出漏报和误报。
有问题就修复，直到完全一致。

### 第 5 步：测异常输入
上传空文件、缺少某列的文件、列顺序不同的文件，确认页面给出清楚的中文提示、不崩溃。

## 保存到 GitHub
左侧「源代码管理」图标 → 填写说明 → Commit → Sync Changes

## 用完停止
- 编辑器左下角蓝色按钮（显示 Codespaces）→ Stop Current Codespace
- 或打开 github.com/codespaces → 对应条目右侧「…」→ Stop codespace
- 项目做完不再用：同一菜单选 Delete（代码已保存在仓库里，删除不影响）
