# DailyBits Content

开放内容目录。这里存放可以公开的题库、知识卡片和日报，不放内部信息、用户标识、密钥或程序。示例 HTTP 内容可以直接订阅。日报频道仅登记，不自带新闻。

## 目录协议 v1

订阅端从 main 读取 [catalog.json](catalog.json)，以同一提交读取所有内容。仅登记的栏目会展示。请将新栏目和对应文件放在同一个提交里，使用 UTF-8 JSON。

| 数组 | 文件 | 示例 |
| --- | --- | --- |
| questions | questions/{id}.json | [选择题](questions/http-basics.json) |
| knowledge | knowledge/{id}.json | [知识点](knowledge/http-notes.json) |
| digests | digests/{ID}/YYYY-MM-DD.json | [日报样例，仅供参考](examples/edition.json) |

每个数组最多 100 个栏目，必填 id、title（1–80 字），description 可选（最多 300 字）。ID 最长 64 个字符，英文字母、数字、下划线或短横线，首字符为字母或数字。资讯 ID 仅用大写字母、数字和下划线，首字符为字母，保留 KNOWLEDGE。不要以同一 ID 发布不同主题。

- 题库和知识库为非空数组，最多 5000 条。条目 ID 在库内唯一且永久稳定。题目 content、explanation 各最多 2000 字，options 为四个字符串（各最多 500 字），correctAnswer 为 A/B/C/D。知识点 content 最多 3000 字，支持 Markdown。
- 原 ID 修订原条目，新增 ID 追加。删除单条不会清除已导入内容，整栏下架请从目录移除。历史记录保留，恢复原栏目 ID 后原订阅可能继续推送。
- 日报按北京时间出刊。例：digests/AI_NEWS/2026-12-14.json，channel 必须与目录 ID 一致，date 必须和日期一致。status 为 published 时 items 为 1–12 条，每条包含唯一 id、title（100 字）、summary（250 字）、可选 insight（180 字）、不重复的 HTTPS url（512 字以内，括号请转义）。标题及新闻文本用单行纯文本，不含尖括号和方括号。
- 明确空刊使用 status 为 empty 且 items 为空数组。未出刊不要放占位文件。首次有效同步后同日版本冻结，含空刊。历史日报不自动补推。
- 每个文件最多 4 MiB。只接受上面列出的字段。不运行仓库中的脚本。请自行核实来源和转载权限。

## License

本仓原创示例与文档采用 [MIT](LICENSE)；外部链接的内容归原权利人所有。
