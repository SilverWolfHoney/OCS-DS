# OCS 网课助手 5.9.0（DeepSeek 答题版）

基于官方 OCS 5.9.0 的本地改造版：题目交给 DeepSeek API 作答，其余逻辑保持官方原样。

## 文件

| 文件 | 说明 |
| --- | --- |
| `OCS 网课助手-5.9.0-DS.user.js` | 脚本本体 |
| `deepseek-answerer-config.json` | 题库配置，把 key 换成自己的即可 |

## 与官方版的差异

1. `@connect` 增加 `// @connect api.deepseek.com`
2. `autoNotify` 默认值改为 `false`（不自动检查更新、不弹更新提示）
3. 超星 PDF 文档任务点：识别 `ananas/modules/pdf` 的文档 iframe，遇到“文档转码失败”时改用旧版预览页完成，取不到信息则跳过，不让流程卡死

## 安装

1. 浏览器装好 Tampermonkey
2. 把 `OCS 网课助手-5.9.0-DS.user.js` 拖进 Tampermonkey 管理面板安装
3. 装之前先禁用或删除旧的 OCS 版本

## 配置

1. 打开 `deepseek-answerer-config.json`，把 `sk-REPLACE_WITH_YOUR_KEY` 换成自己的 DeepSeek key（`Bearer ` 前缀保留）
2. 进任意网课页面，等 OCS 悬浮窗出现 →「通用」→「全局设置」→「题库配置」→ 粘贴 json 全文 →「应用」
3. 需要答图片题：全局设置 →「高级设置」→ 打开「图片题优化」

## 参数

| 参数 | 值 | 说明 |
| --- | --- | --- |
| `model` | `deepseek-flash` | 主模型，支持识图 |
| `thinking` | `{"type":"disabled"}` | 关闭思考模式，否则每题会先输出长推理 |
| `temperature` | `0` | 固定输出，减少随机性 |
| `messages` / `handler` | handler | 拼接请求、清洗答案格式 |

想更准可以改成 `"thinking":{"type":"enabled"}` + `"reasoning_effort":"high"`（此时 `temperature` 失效）。

## 官方更新后怎么合并

1. 下载官方最新版：<https://cdn.ocsjs.com/ocs.user.js>
2. 在 `@connect` 列表加一行 `// @connect api.deepseek.com`
3. 搜 `autoNotify:`，把 `defaultValue: true` 改成 `false`
4. 重新打文档补丁（`isPdfDoc` 分支 + `JobRunner.pdf`）

## 注意

- key 以明文存在 json 里，不要外传
- 自动更新已切断，Tampermonkey 不会再提示升级
