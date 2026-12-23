# 守拙的 AI 审计工具箱

一个审计人，把日常工作中反复遇到的问题，做成了可以使用的工具。

这里收集我在探索 AI 审计过程中制作的小工具、审计方法、Skills 和实操模板。希望能帮做审计的同行，少花一点时间在重复劳动上，多花一点时间在真正需要专业判断的地方。

## 从手头的工作开始

| 你正在做什么 | 从这里进入 | 建议先想清楚的问题 |
| --- | --- | --- |
| 把制度拆成审前检查表 | [制度转审计检查清单](https://github.com/wanghuifangshouzhuo/policy-to-checklist) · [下载 ZIP](https://github.com/wanghuifangshouzhuo/policy-to-checklist/releases/latest/download/policy-to-checklist.zip) | 哪些条件会触发检查？遇到例外还要查什么？ |
| 查国企采购 | [国企采购审计](https://github.com/wanghuifangshouzhuo/soe-procurement-audit-skills-guoqi-caigou) | 这笔采购发生时，适用哪一版制度和哪一档审批权限？ |
| 查贸易业务 | [贸易审计](https://github.com/wanghuifangshouzhuo/trade-audit-skill) | 抽一笔交易，合同、交付记录和回款能否对应？ |
| 查工程项目 | [工程审计](https://github.com/wanghuifangshouzhuo/gongcheng-audit) | 结算里多出来的工程量，能追到哪张签证单？ |
| 查服务区提档升级 | [服务区提档升级审计](https://github.com/wanghuifangshouzhuo/fuwuqu-upgrade-audit) | 验收清单上的改造内容，现场能否逐项找到？ |
| 复核审计发现 | [审计问题是否写入报告](https://github.com/wanghuifangshouzhuo/audit-report-check) | 现有证据能支持哪一句判断？还缺哪一份材料？ |

表里最后一列是我建议的切入点。各项目的具体功能、使用环境和操作方法，请看对应仓库的说明。Skill 是给 AI 助手使用的一组工作指引，使用前先确认你的工具支持相应格式。

## 制度转审计检查清单

[使用说明和四表样例](https://github.com/wanghuifangshouzhuo/policy-to-checklist) · [下载 Skill 安装包 ZIP](https://github.com/wanghuifangshouzhuo/policy-to-checklist/releases/latest/download/policy-to-checklist.zip)

审前只有制度、还没拿到台账时，可以先把条款拆成检查问题、调取资料和核查步骤，再用虚构情形验证、纠错和复测。比如“达到 5 万元”是否包含恰好 5 万元？免询价后还要不要经理批准？

这个 Skill 用于编制和复核清单。下方的「制度规则审单工作台」是另一个项目，用于逐笔筛查付款。试用请用模拟或获准使用的脱敏材料，结果需人工复核。

## 正在准备免费分享

**制度规则审单工作台** · 采购付款筛查

把适用的制度要求整理成检查规则，导入 Excel 付款台账，先列出值得抽查的付款及对应条款，再导出底稿。

举个模拟例子。同一供应商同一天收到 26 万元和 25 万元，两笔合计 51 万元，超过示例制度设定的 50 万元合并复核门槛。工具把两笔一起列出来，你再调采购申请，看看是否属于同一项需求、有没有一起报批。

目前公开试用包尚未上架。上面的国企采购审计项目与这款工作台是两份不同的资源。

## 第一次使用

先用虚构数据跑一笔你知道答案的业务。核对金额单位、日期、适用制度和例外条件，再看结果能否追溯到原始单据。未命中规则的业务也值得抽几笔反查。

反馈时请写明项目名称、版本、模拟输入、预期结果和实际结果。请勿在公开讨论里粘贴真实台账、单位制度、合同、账号或密钥。

如果这份导航对你有帮助，欢迎点 Star 收藏，方便下次回来找工具。
