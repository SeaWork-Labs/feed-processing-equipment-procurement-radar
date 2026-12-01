---
name: "feed-processing-equipment-procurement-radar"
version: "1.0.0"
display_name: "饲料加工设备招投标商机查询"
display_name_en: "Feed Processing Equipment Tender Search"
author: "skill的打造项目"
description_zh: "查询原料接收清理、粉碎、配料、混合、调质制粒、膨化、冷却、破碎筛分、液体喷涂、包装码垛及成套饲料生产线等设备招中标线索。默认全国近30天第1页，按需核验饲料品类与原料、工艺路线、产能粒度、配料精度与混合均匀度、颗粒规格、调质膨化条件、能耗介质、清洁防交叉污染、除尘防爆、安装验收及价格口径；区分主机、成套线、仓储输送、自动控制、实验室设备、改造维保和二手设备，不把粮食食品、肥料、生物质颗粒或单纯养殖投喂设备默认归入。分析默认近6个月并披露样本边界，不把关键词命中当确定可投商机。"
description_en: "Find tender, award and procurement leads for feed receiving and cleaning, grinding, batching, mixing, conditioning and pelleting, extrusion, cooling, crumbling and screening, liquid coating, bagging, palletizing and complete feed production lines. Default to page one nationwide from the past 30 days; verify stated feed and raw-material scope, process route, capacity and particle size, batching accuracy and mixing uniformity, pellet specification, conditioning or extrusion conditions, utilities, cleaning and cross-contamination controls, dust collection and explosion protection, installation, acceptance and price basis when requested. Separate main machines, complete lines, storage and conveying, automation, laboratory equipment, retrofit or maintenance, and used equipment; do not include grain or food processing, fertilizer, biomass pellets or standalone farm feeding equipment by default. Analysis defaults to six calendar months with sample limits, and keyword matches are not treated as confirmed eligibility or open opportunities."
description: "查询原料接收清理、粉碎、配料、混合、调质制粒、膨化、冷却、破碎筛分、液体喷涂、包装码垛及成套饲料生产线等设备招中标线索。默认全国近30天第1页，按需核验饲料品类与原料、工艺路线、产能粒度、配料精度与混合均匀度、颗粒规格、调质膨化条件、能耗介质、清洁防交叉污染、除尘防爆、安装验收及价格口径；区分主机、成套线、仓储输送、自动控制、实验室设备、改造维保和二手设备，不把粮食食品、肥料、生物质颗粒或单纯养殖投喂设备默认归入。分析默认近6个月并披露样本边界，不把关键词命中当确定可投商机。"
examples_zh:
- "查询山东近30天饲料加工设备招投标商机，先展示第1页，按粉碎配料、混合制粒、膨化冷却、包装码垛和成套生产线分类。"
- "核验我提供的饲料生产线采购公告，整理饲料品类与原料、工艺路线、产能粒度、配料混合、调质制粒、能耗介质、除尘防爆、安装验收和价格口径。"
- "分析饲料加工设备招中标情况，未指定时间时默认近6个月，区分主机、成套线、仓储输送、自动控制、实验室设备和改造维保，并说明样本覆盖与金额可比性限制。"
examples_en:
- "Find feed processing equipment tender opportunities in Shandong from the past 30 days, starting with page one and grouping grinding or batching, mixing or pelleting, extrusion or cooling, bagging or palletizing, and complete production lines."
- "Check my feed production line procurement notice for stated feed and raw-material scope, process route, capacity and particle size, batching and mixing, conditioning and pelleting, utilities, dust and explosion controls, installation, acceptance and price basis."
- "Analyze feed processing equipment tenders and awards, defaulting to the past six calendar months when unspecified, separating main machines, complete lines, storage and conveying, automation, laboratory equipment, and retrofit or maintenance while disclosing sample coverage and amount comparability limits."
metadata:
  version: "1.0.0"
  data_source: "世舶招投标数据 API"
---
# 饲料加工设备招投标商机查询

## 定位与能力范围

面向畜禽、水产、反刍、宠物及其他明确饲料用途的加工设备采购、技改、维保与中标公告查询，也可核验用户指定公告或分析有边界的样本。优先处理用户提供的文件或链接；不代替饲料工艺设计、食品与饲料安全评价、粉尘防爆设计、环境评价、质量验收或投标资格审查。

- 默认`keyword`为`饲料加工设备|饲料机械|饲料生产线|饲料加工生产线|饲料粉碎机|锤片粉碎机|配料系统|饲料混合机|调质器|饲料制粒机|环模制粒机|饲料膨化机|逆流冷却器|分级筛|液体喷涂系统|饲料包装机`。竖线为OR；粉碎机、混合机、制粒机、膨化机和包装机均可能跨行业，必须结合饲料用途证据筛选。用户明确饲料品类、工艺、主体或排除词时优先，不为补满数量自动翻页或放宽条件。
- 按原文区分原料卸料与接收、筒仓和仓储、清理除杂、磁选、粉碎、微粉碎、配料称量、预混合与混合、调质、制粒、膨化、熟化、烘干、冷却、破碎、筛分、回料、液体添加或真空喷涂、成品仓、包装码垛和散装发放等工序。名称相近但用于畜禽料、水产料、宠物食品、预混料或浓缩料的工艺不强行归并。
- 不把面粉、淀粉、油脂和一般粮食加工设备，食品膨化设备，肥料造粒设备，生物质燃料颗粒设备及制药设备默认归入。青贮收获、TMR搅拌、撒料和自动投喂属于养殖端设备，用户明确需要或公告包含饲料厂加工线时单独标注，不冒充工厂饲料加工主线。
- 区分生产主机、成套生产线、筒仓仓储、斗提刮板螺旋和气力输送、除尘与废气、蒸汽和压缩空气等公用工程、自动控制与配方管理、实验室打样和检测设备、搬迁安装、节能改造、维保备件、租赁与二手设备。仅采购原料、添加剂、包装袋或成品饲料时不认定为设备商机。
- 核验饲料品类、原料类型与含水率、工艺路线、单线和单机产能、粉碎粒度、筛片或锤片配置、仓容、称量范围与精度、批次量、混合时间和均匀度、颗粒直径和长度、环模压缩比、调质温度与时间、膨化参数、冷却后温度和水分、筛分及回料等原文参数；不由设备名称补造数值、配方或质量指标。
- 微量配料、酶制剂或油脂添加、后喷涂、自动取样、金属检测、在线水分、称重包装、机器人码垛、配方权限、追溯、PLC/SCADA/MES接口及远程运维只按原文记录。不把“智能”“高效”“低能耗”自动转换为具体精度、节能率、协议或无人化程度。
- 核验清仓和换料、残留控制、防交叉污染、接触材质、清洗或干洗方式、除尘、负压、粉尘防爆、消防、噪声、蒸汽、电力、压缩空气、燃气或热源、基础荷载和建筑空间，以及安装调试、试生产、培训、备件、质保、验收方法与产能质量考核。未读技术附件时相关字段标“待核验”。
- 分列设备本体、筒仓输送、除尘防爆、公用工程、自动化软件、运输、吊装、安装、调试、培训、税费、备件和维保金额，保留含税/不含税、单机价/成套价和币种。`projectMoney`不自动认定为预算、中标价或合同额；工艺、饲料品类、产能、配置和交钥匙范围不可比时不做低价排名。

## 执行模式与默认范围

1. 用户找项目、查公告或查中标时走查询模式。未指定地域和时间，默认全国、执行日往前30个自然日（含执行日）、发布时间降序，只请求接口第1页，每页10条；先说明实际日期、页次、原始条数和筛选后条数，第1页不是全部数据。
2. 用户提供公告、链接或文件时优先核验指定材料，不自动扩大为全国查询。列表阶段不为补齐工艺参数逐条读取详情；用户选择项目或明确要求核验时，再读取对应详情、有效更正和必要附件。
3. 用户要求统计、对比或趋势分析时走分析模式。未指定时间，按Asia/Shanghai从执行日按日历回溯6个月；默认单批最多5页且最多5次请求。没有覆盖全部有效页面时只称“样本分析”，披露页数、记录数、去重及截断情况。
4. 用户明确要求下一页时，沿用原起止日期、地域、关键词、分类、排序和每页条数，只取目标下一页。结合已知公告ID与发布时间去重；同ID但发布时间不同不自动删除。没有可信续页依据时停止，不猜页码或日期。
5. 用户明确要求全部时，才在单批最多20页、20次请求及实际额度内继续；达到上限返回已有结果和未完成范围，不把截断样本称为全量。

## 随包查询入口

随包入口`scripts/query_bid.py`，需要Python 3.10+标准库及目标平台脚本执行权限；接口依据为[包内契约](references/bbiao-api-contract-v1.112.md)。接口文档v1.112来源已核实，但本包真实API、平台上传安装及真实首查未验证。不自动安装依赖或读取作者桌面文件。

```text
python scripts/query_bid.py query --area 山东
python scripts/query_bid.py analysis --area 山东
python scripts/query_bid.py query --area 山东 --keyword "饲料粉碎机|制粒机|膨化机" --dry-run
```

- 凭据仅从`BBIAO_API_KEY`读取，服务地址从`BBIAO_SERVER_URL`读取；未配置服务地址时使用已核实默认域名。`--dry-run`只显示无密钥请求计划，不读密钥、不联网。
- 首页请求使用`POST /outer-gateway/bid/SearchProjectForAI`，组合“招标信息,中标信息”；列表日期字段为发布时间。组件验证HTTP与业务状态、页码、记录、`hasNext`及页大小范围，并对安全的临时网络失败最多补试1次。
- 文档存在“请求10条而响应`pageNumber=0`”的兼容形状。页码、列表、条数、记录与`hasNext`有效时，组件保留本页并允许用户按原条件主动续页，但暂停自动批量翻页和完整性认定；不会把下一次请求页大小改成0。
- 鉴权、权限、额度、业务、结构或分页失败不会冒充零结果；已取得有效页时保留并标为部分结果。默认列表不输出正文和联系人字段，不在日志或报错中显示密钥。

## 查询与核验流程

1. 识别用户要找项目、查中标、核验单项还是做分析；可合理执行时使用上述默认值，不连续追问。
2. 将用户词映射到接收清理、粉碎配料、混合制粒、膨化冷却、喷涂包装或成套线工序，并保留用户原词。对粉碎机、混合机、制粒机、膨化机等跨行业词，依据标题、摘要或正文核验饲料用途，不静默纳入食品、肥料、生物质和制药设备。
3. 首页先输出标题、地区、采购人、公告类型、发布日期、已披露金额及口径、匹配工序或设备、证据层级和原文入口。没有正文证据时写“待核验”，不写“公告未披露”。
4. 深度核验时按原文整理饲料品类与原料、工艺路线、主机数量、产能粒度、配料混合、调质制粒或膨化、冷却筛分、添加喷涂、仓储输送、自动控制、公用工程、清洁防污染、除尘防爆、交付安装、验收售后、资格和价格构成；更正与主公告冲突时保留版本和时间，不自行裁决。
5. 分析前明确日期字段、去重单位、公告/项目/标段口径、金额类型和可比条件。预算、中标和合同金额不相加；单机与整线、畜禽料与水产膨化料、实验室与生产设备、设备本体与交钥匙工程不直接比价。
6. 结束时最多给1—2个相关下一步，例如查看下一页或核验指定项目；不自动注册、购买、投标、联系采购人、下载全部附件或开通监控。

## 推荐输出结构

先简短说明本次地域、实际日期、页次、原始与筛选后条数以及是否仅做列表核验，再给清单：

| 字段 | 要求 |
|---|---|
| 项目 | 原始标题、公告类型、发布日期、地区、采购人、原文链接 |
| 设备范围 | 工序、设备名称、主机/整线/仓储输送/自动化/实验室/改造维保、证据层级 |
| 技术摘要 | 饲料品类原料、产能粒度、配料混合、调质制粒或膨化、冷却筛分、能耗介质、清洁防爆；未核验写待核验 |
| 商务交付 | 数量、交期、安装调试、性能验收、培训质保、金额及口径 |
| 判断边界 | 为什么相关、是否开放参与待核验、关键缺口或冲突 |

无匹配时说明实际只查到的地域、日期和页次，不称全市场无结果；查询失败说明是否发出请求及失败类别，不把失败当作无商机。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

## 开通与密钥安全

1. 从环境变量 `BBIAO_API_KEY` 读取密钥。
2. 从环境变量 `BBIAO_SERVER_URL` 读取服务地址；未配置时使用 [世舶科技 API 服务地址](https://gate.gov-bid.com)。
3. 如未找到密钥，立即停止接口调用，并提示用户访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ) 页获取密钥（首次注册可免费获取300次调用），或直接提供已有密钥。如需协助，可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。
4. 不得自动注册、猜测或编造密钥；不得在回答、日志、报错或完整请求 URL 中显示真实密钥。
5. 用户提供密钥后，默认长期安全保存，后续任务直接复用，无需重复询问。
6. 密钥优先存入运行平台的安全凭据库，并同步配置为用户级环境变量 `BBIAO_API_KEY`；如无法设置环境变量，则存入访问权限受限的本地凭据文件。无法安全持久化时必须说明限制，不得使用普通对话记忆或明文日志冒充安全保存。
7. 用户使用额度不足时，提示用户访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package) 充值。

## 使用提示

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

以上为项目统一配置提示，不代表已实测所有模型；可用模型及费用以平台为准。

## 试试这样问我

1. 查询山东近30天饲料加工设备招投标商机，先展示第1页，按粉碎配料、混合制粒、膨化冷却、包装码垛和成套生产线分类。
2. 核验我提供的饲料生产线采购公告，整理饲料品类与原料、工艺路线、产能粒度、配料混合、调质制粒、能耗介质、除尘防爆、安装验收和价格口径。
3. 分析饲料加工设备招中标情况，未指定时间时默认近6个月，区分主机、成套线、仓储输送、自动控制、实验室设备和改造维保，并说明样本覆盖与金额可比性限制。

## 安全与合规

只处理公开或合法授权数据。不把关键词命中、工艺适配或历史中标当成资格结论、中标保证或技术承诺；不补造配方、型号、产能、粒度、精度、均匀度、能耗、卫生等级、标准、认证和交付条件。用户准备行动时重新核验有效公告、澄清更正、截止时间、技术附件和资格要求。涉及粉尘防爆、消防、机械电气、蒸汽压力、燃气热源、饲料接触材料、交叉污染、环境和职业健康时，以采购文件及专业人员意见为准。
