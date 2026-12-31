# GitHub规范提交

来源灵感：github/awesome-copilot 的 git-commit。本技能为适配王鑫的本地改写，不复制外部脚本。

## 适用
- 用户要求提交代码、写 commit message、拆分提交、整理 GitHub 仓库变更。

## 规则
1. 先看 diff，再决定 type、scope 和 summary；不要只根据文件名猜。
2. 格式：`<type>(<scope>): <summary>`，scope 可省略。
3. 常用 type：feat、fix、docs、style、refactor、test、chore、build、ci、perf。
4. summary 用祈使语气，首行不超过 72 字符，结尾不加句号。
5. body 说明改了什么、为什么改；footer 可写 `Refs: #123` 或 `Closes #123`。
6. 一次提交只做一件事；无关改动拆开，不把临时文件、密钥、个人数据提交进仓库。
7. 提交前检查 diff 中是否有密码、Token、身份证号、手机号、客户隐私和大文件。
8. 未经用户明确要求，不 push、不建 PR、不 rebase、不改历史、不强推。
9. 提交后读回结果，报告仓库、分支、commit 摘要和是否已推送。
