# VulWiki

> 中文漏洞知识库：按产品、CVE 和指纹，快速查找漏洞原理与公开复现资料。

[![在线 Wiki](docs/assets/online-wiki.svg)](https://ares-x.com/wiki/) [![Markdown](docs/assets/markdown.svg)](#本地阅读与检索) [![提交记录](docs/assets/commits.svg)](https://github.com/Ares-X/VulWiki/commits/master/) [![Sponsor](docs/assets/sponsor.svg)](https://github.com/sponsors/Ares-X)

**[在线阅读](https://ares-x.com/wiki/) · [产品索引](INDEX.md) · [CVE 索引](INDEX-CVE.md) · [指纹索引](INDEX-FOFA.md) · [反馈与纠错](https://github.com/Ares-X/VulWiki/issues)**

## 简介

VulWiki 整理 Web 应用、中间件、网络设备与系统漏洞的中文分析和复现资料。文章以本地 Markdown 保存，可以直接在 GitHub 阅读、克隆到本地检索，也可以通过在线 Wiki 按分类浏览和搜索。

**项目定位**：收录、合并、整理和优化公开技术资料，方便研究人员参考；不要求维护者实际复现漏洞。维护重点是内容保真、资料对应关系、排版、资源与快速检索。

**收录标准**：提供可参考的漏洞原理、源码分析、请求、代码、复现步骤或验证方法；篇幅长短不是门槛，独立分析与失败实验也可保留。只有标题、纯预警或严重残缺且无技术主体的材料暂不进入默认查询。来源、版本或技术结论待核的文章加具体提醒，仍保留查询入口；未由维护者复现不构成拒收或隔离理由，见[待核与隔离边界](CONTRIBUTING.md)。历史导入内容持续复核，收录不代表已在本地验证可利用。

## 快速查询

| 想查什么 | GitHub 入口 | 在线入口 |
|---|---|---|
| 产品、组件与分类 | [产品索引](INDEX.md) | [按产品浏览](https://ares-x.com/wiki/#/./VulWiki/INDEX) |
| CVE 编号与年份 | [CVE 索引](INDEX-CVE.md) | [按 CVE 查询](https://ares-x.com/wiki/#/./VulWiki/INDEX-CVE) |
| 网络测绘指纹 | [指纹索引](INDEX-FOFA.md) | [按指纹查询](https://ares-x.com/wiki/#/./VulWiki/INDEX-FOFA) |

在线 Wiki 支持分类逐级展开，默认搜索标题、产品、CVE、版本和指纹；需要搜索正文时切换到“全文”，首次使用会按需加载正文索引。按 `Ctrl / Cmd + K` 可聚焦搜索。

三类索引由同一份 Markdown 元数据生成。主 CVE 只取明确主编号，不取正文引用或未核角色的旧字段；旧候选仍可本地检索并标为 candidate-non-primary，未入主索引不代表 CVE 不存在。待核状态会显示，隔离条目见[待核清单](docs/REVIEW-QUEUE.md)。指纹仅做保守语法检查，不证明漏洞存在。

## 内容范围

当前统计（2026-11-10）：三大正文目录共6071篇Markdown，包含产品内README，不含资源目录中的出处说明；生成目录为5971个主入口、6069份可检索来源、2份隔离材料。文件数不等于独立漏洞数或已验证漏洞数。

| 分类 | 当前内容 Markdown |
|---|---:|
| Web安全 | 5538 |
| 系统安全 | 253 |
| IOT安全 | 280 |
| 合计 | **6071** |

<details>
<summary>查看2026-10-02历史文件快照</summary>


以下为 **2026-10-02 文件快照**，统计三大正文目录中的 Markdown，包含产品内 README，不包含根目录概览和查询索引。文件数不等于独立漏洞数或已验证漏洞数。

| 分类 | 内容 Markdown | 主要内容 |
|---|---:|---|
| Web安全 | 5215 | Web 应用、中间件、开发框架、网络与安全设备等 |
| 系统安全 | 215 | Windows / Linux 系统漏洞与提权分析 |
| IOT安全 | 224 | 摄像头、路由器、工控与其他设备 |
| 合计 | **5654** | 正文文件数；查询索引与侧栏按有效主入口计数 |

</details>

## 本地阅读与检索

仓库内容是普通 Markdown，可用熟悉的编辑器阅读。下载最新内容：

```sh
git clone --depth 1 https://github.com/Ares-X/VulWiki.git
cd VulWiki
```

已安装 [ripgrep](https://github.com/BurntSushi/ripgrep) 时，可以按编号或产品搜索正文：

```sh
rg -n -i --glob '*.md' 'CVE-2024-41107' Web安全 系统安全 IOT安全
rg -l -i --glob '*.md' 'CloudStack' Web安全 系统安全 IOT安全
```

在线版采用 Docsify 渲染，页面外壳、侧栏和搜索数据由博客的 Hexo 项目构建。本仓库保存内容；仅克隆本仓库即可阅读 Markdown，完整的在线界面由博客发布流程生成。

## 目录结构

<details>
<summary>展开查看主要分类</summary>

```text
Web安全/
├── OA办公/          # 致远/泛微/通达/蓝凌/万户/金和…
├── ERP企业/         # 用友/金蝶/SAP/浪潮/明源…
├── CMS内容/         # WordPress/Discuz/DedeCMS…
├── 中间件/          # WebLogic/Tomcat/Nginx/Solr…
├── 开发框架/        # Spring/Struts2/Fastjson/Shiro…
├── 网络设备/        # Cisco/华为/华三/锐捷/Fortinet…
├── 商业软件/        # 商城/CRM/工单/进销存…
├── AI应用/          # Langflow/Ollama/ComfyUI/vLLM…
├── 桌面软件/        # WinRAR/WPS/浏览器/阅读器…
├── 安全设备/        # WAF/堡垒机/EDR/杀毒…
├── 云平台/          # VMware/K8s/Docker/OSS…
├── 服务器软件/      # Exim/Samba/SSH/Zabbix…
├── 数据库/          # MySQL/Oracle/Redis/达梦…
├── 智能设备/        # 海康/大华/摄像机/DVR/NVR…
├── 邮件系统/        # Exchange/ zimbra/ postfix…
├── 运维面板/        # 宝塔/1panel/nginxWebUI…
└── 其他软件/        # 未归类的待人工细分
系统安全/  # Windows/Linux提权
IOT安全/   # 摄像头/路由器/工控
```

</details>

## 如何添加新的文章

欢迎通过 [Pull Request](https://github.com/Ares-X/VulWiki/pulls) 补充文章、修复排版与链接；发现编号、版本或来源错误可提交 [Issue](https://github.com/Ares-X/VulWiki/issues/new)。

1. 先按产品、漏洞编号与原文标题搜索，避免重复收录；找到对应分类与产品目录，没有时再新建，勿用文章标题截断片段作为产品名称。
2. Markdown 文件名是既有链接的一部分；显示标题使用 `title` 与正文一级标题，修正标题时不必改动已发布文件路径。正文应说明漏洞原理或影响、受影响版本与前提、复现步骤或验证方法，并保留参考来源。网络测绘指纹按实际情况提供，不适用时省略。
3. 图片存放在当前 Markdown 同级的 `.resource/文章名/media/`，正文使用相对路径引用；代码块注明语言，文件名使用单个 `.md` 后缀。
4. 使用[内容模板](docs/templates/ARTICLE.md)和[字符串字段规范](docs/CONTENT-SCHEMA.md)。主产品、主编号、来源及验证状态分别记录；历史内容渐进兼容，不默认已验证。
5. 运行 `python scripts/wiki.py build` 重建三类索引和机器目录，无需手工补索引。Markdown 仍为唯一维护源；博客侧栏与全文搜索继续用现有发布流程。
6. 按[贡献指南](CONTRIBUTING.md)运行单测、质量校验与生成一致性检查；记录前提、副作用、来源和复现边界。

## 质量与机器检索

```sh
python -m unittest discover -s tests -v
python scripts/wiki.py check --baseline docs/quality-baseline.json --report /tmp/wiki-quality.json
python scripts/resource-audit.py --require-local --report /tmp/wiki-resource-audit.json
python scripts/wiki.py build --check
python scripts/wiki.py search CloudStack
```

上述检查只需 Python 3.10+ 标准库，离线运行，不执行文章内代码。资源检查是独立门禁，文章质量基线不能豁免缺失、空文件、HTML 错误页或远程图片；完整检查范围及本地渲染测试见[维护与验收流程](docs/REVIEW-WORKFLOW.md)。`docs/generated/records.jsonl` 是主入口投影，`sources.jsonl` 保留来源元数据，`entities.jsonl` 仅包含人工实体关系。同 CVE 和重复候选不会自动删除文章；详见[字段说明](docs/CONTENT-SCHEMA.md)。

带 baseline 检查成功只代表没有新增非致命问题，不表示历史质量债消失、外部事实已核对或漏洞已复现。fatal 与活动 HTML 问题不能通过重建 baseline 放行。严格全库检查用 `python scripts/wiki.py check`，尚存问题会返回非零。

## 引用来源（致谢）

本库在 2026-09 进行了集中补档，以下项目与社区是主要公开来源。历史导入内容仍在复核来源、重复条目和排版，引用内容版权归原作者所有：

| 来源 | 说明 |
|---|---|
| [零组攻防实验室 (0-sec)](https://wiki.0-sec.org) | 本库初始血源 |
| [wy876 漏洞文库](https://github.com/wy876/POC)（备份镜像 [DMW11525708/wiki](https://github.com/DMW11525708/wiki)、[cvi-Qing/poc](https://github.com/cvi-Qing/poc)） | 国产 1day POC 文库，2023-2025 主力来源 |
| [SourByte05/Vulnerability-Wiki-PoC](https://github.com/SourByte05/Vulnerability-Wiki-PoC) | 2024-至今高价值资产 1day 复现归档 |
| [Threekiii/Vulnerability-Wiki](https://github.com/Threekiii/Vulnerability-Wiki) & [Threekiii/Awesome-POC](https://github.com/Threekiii/Awesome-POC) | 中文漏洞知识库 + PoC 知识库（含乌云/0sec 归档） |
| [BaizeSec/bylibrary 白阁文库](https://github.com/BaizeSec/bylibrary) | 白泽Sec 漏洞 POC/EXP 文库 |
| [Mr-xn/Penetration_Testing_POC](https://github.com/Mr-xn/Penetration_Testing_POC) | 渗透测试 POC/EXP 汇总 |
| [MrWQ/vulnerability-paper](https://github.com/MrWQ/vulnerability-paper) | 漏洞分析文章合集（重点漏洞补齐来源） |
| [lal0ne/vulnerability](https://github.com/lal0ne/vulnerability) | 公开 POC 整理（边界设备 0day/1day） |
| [Vulhub](https://github.com/vulhub/vulhub) | 部分 docker 复现环境参考 |
| 先知社区 / 跳跳糖 / Seebug / 安全客 / Y4er Blog 等 | 部分文章原始出处，文内缺失的来源仍待补齐 |

每篇应通过 `source` 字段或文末 `> 来源：` 脚注保留逐篇原始出处；只写补库批次不能替代来源，历史缺失项待补齐。引用内容仅作学习研究用途，严禁非法使用。

## Change Log

以下按合并日期补记维护内容；不同批次的修订路径可能重叠，不累计为唯一文章数。收录和静态验收不表示漏洞已由维护者复现。

* 2026-11-10（PR #37）新增11篇、补充2篇：整理LiteLLM密文重放、YesWiki、SiYuan、两项独立io_uring研究、Pillow EPS/FlashPix、Ruby Onigmo、PentestCode、LocalAI及CyberStrikeAI的公开资料；为既有Node.js Brotli文补充Node2Shell别名、利用实现与探测判据差异，为PHP Session文补充静态审阅和适用条件。保留认证、特定构建、失败对照、修复映射及图片证据缺口，不把探测结果或本地崩溃泛化为通用RCE。修复离线资源检查对本地srcset候选和SVG资源依赖的遗漏，并按实际CI覆盖更新维护说明；质量baseline未变。详见[Node2Shell专项](docs/reviews/20261102-node2shell/README.md)、[第二批补漏](docs/reviews/20261102-secondwave/README.md)及[第三批来源复核](docs/reviews/20261102-thirdwave/README.md)。

* 2026-11-02（PR #36）新增10篇、补充1篇：整理 node-forge、Linux timer/TCP、Wasmtime、svg-hush/xml、AEM、MLflow、Flowise、OAuthLib 和 imgproxy 的公开研究；为已有 Brotli 文追加固定 WordPress 镜像的响应解码入口及分支回移修复边界。区分原始披露、修复和详细材料发布时间，保留版本冲突、失败对照与作者结果的限制。详见[补漏记录](docs/reviews/20261102-gap-review/README.md)和[集成复核](docs/reviews/20261102-gap-review/integration-review.md)。

* 2026-11-02（PR #35）新增6篇、补充1篇：整理 The Grid、sanitize-svg、FreeSWITCH、pypdf、Flyimg 和 SOCFortress CoPilot 的公开研究；区分触发前提、探针误判、不同修复版本与证据缺口，追加 GitLab 的特定构建例外及清理风险。PiFlow 既有分析继续以 needs-review 保留原地址和查询入口，不采用 PR #33 的移出方案。详见[周维护记录](docs/reviews/20261102-weekly/README.md)和[合并复核](docs/reviews/20261102-weekly/integration-review.md)。

* 2026-10-26（PR #32）新增6篇、补充2篇：整理 Divi Plus、Camel Spring Redis、LiteLLM user_config、Langflow 公开流程及 Traefik digestAuth，补入 piflow 认证与命令工具调用链分析；保留其完整网络请求记录及修复状态待核的边界。既有两篇 LiteLLM 原文完整保留，追加不同编号的认证条件与修复版本说明。详见[周维护与验收记录](docs/reviews/20261026-weekly/README.md)。

* 2026-10-25（PR #30）新增10篇、修订1篇：整理PHP请求清理与Session、Node.js Brotli与DNS、Plex2Shell，并补充FortiSIEM、Laravel、Echo、Drupal及Linux/Android研究；追加既有PwnEscape条目的公开探针与完整逃逸链证据边界。保留特定构建、人工writer/gadget及失败对照等条件，不把DNS白名单实验写成完整SSRF或把临时root泛化为通用能力。详见[周维护记录](docs/reviews/20261025-weekly/README.md)与[六项研究补充](docs/reviews/20261025-supplement/README.md)。
* 2026-10-19（PR #29）新增65篇、修订19篇：其中新增42篇IoT研究，另补充GitLab、Zimbra、Nextcloud、OpenCTI、Windows等资料，包括GitLab CI正则编译整数溢出（CVE-2026-97229）、Zimbra跨账号邮箱读取（CVE-2026-10631）和PwnEscape TAP泄露探针（CVE-2026-99999）。澄清认证、版本和编号对应关系，修正旧Tenda主CVE误关联，保留Glances、Langflow、Ahsay等资料的补丁与证据限制。详见[维护记录](docs/reviews/20261019-weekly/README.md)与[合并验收](docs/reviews/20261019-weekly/pr29-acceptance.md)。
* 2026-10-13（PR #28）新增10篇、补充1篇：涵盖Magento StyleSmuggler、Discuz! X5.0、Joomla UP/AcyMailing、Trilium、AstronRPA、Docker AuthZ/CopyEscape、Linux AF_UNIX及EasyCVR；补核既有AnyDesk文章的编号与版本范围，纠正利用前提和修复边界。6篇重复新稿未进入主分支，未删除既有文章。详见[PR #28审阅记录](docs/reviews/20261013-pr28.md)。
* 2026-10-12（PR #27）新增91篇、更新2篇：覆盖LMCache、Langflow、SGLang、vLLM、Sub2API、WordPress及路由器等资料；保留vLLM历史材料，修正版本、认证与配置前提，关联4对摘要与完整分析并统一Sub2API目录。94篇原始审阅稿中的Mooncake恢复基点，最终净改动为93篇。详见[PR #27复审与验收](docs/reviews/20261012-pr27/README.md)。
* 2026-10-07（PR #25）合并10月5日开始的FrameVul来源核对批次，新增14篇、补充14篇：涵盖Gitea、Resin、GitLab、Jenkins、phpMyAdmin、MeterSphere等，补充GeoServer、Nacos、JumpServer等来源与条件说明，纠正phpMyAdmin文件包含性质和修复版本。详见[来源台账与最终复核](docs/reviews/20261005-framevul/README.md)。
* 2026-10-05（PR #20、#21）新增Phproject、http4s、image-downloader及Loom四篇公开研究整理，并补核既有GitLab CVE-2026-85706文章的官方公告、分支和回移修复；保留历史正文与仍待核的技术说法。详见[每周维护记录](docs/reviews/20261005-weekly/README.md)。
* 2026-10-05（PR #22、#23、#26）开展正文图片离线归档及后续恢复：首批修订2244篇，将18348处正文图片改为库内引用；随后修复16篇懒加载和损坏HTML图片，并为15篇恢复159处图片。当时仍缺101处正文图片，保留原引用与缺口说明。详见[离线归档](docs/reviews/20261005-offline-images/README.md)与[搜索恢复记录](docs/reviews/20261005-image-search/README.md)。
* 2026-10-04（PR #11）合入KEV公开技术资料批次，新增135篇、补充95篇：涵盖Langflow、NetScaler、SharePoint、TeamCity、Oracle EBS及历年设备漏洞等；修正LiteLLM、Struts、PAN-OS与Magento的版本或条件说明，保留原始材料和未完成来源范围。详见[收录清单](docs/KEV-COLLECTION-20261003.md)及[PR #11审阅记录](docs/reviews/20261004-pr11/REVIEW.md)。
* 2026-10-04（PR #14—#18）完成三轮保真检查，修订1101篇，恢复44个历史空PNG，纠正指纹、编号角色、排版和Ivanti乱码；后续补核22篇编号角色、恢复30条及追加3条原文FOFA表达式，纠正DedeCMS分类，并修正79篇Pandoc注释框、图片占位与文字恢复问题。详见[三轮验收](docs/reviews/2026-10-04-final-acceptance/README.md)、[编号补核](docs/reviews/2026-10-04-search-polish/README.md)、[FOFA恢复](docs/reviews/2026-10-04-fofa-literals/README.md)、[分类纠正](docs/reviews/2026-10-04-dedecms-category/README.md)及[排版修正](docs/reviews/2026-10-04-pandoc-format/README.md)。

- 2026-10-03 完成进一步三轮整体检查及12篇局部修正，保留原始代码与测试值；机器覆盖、候选判读、独立保真验收及历史缺口分别记录，见[三轮检查报告与完整证据](docs/reviews/2026-10-03-three-rounds/README.md)。

* 2026-10-03 扩展公开PoC资料：新增43篇中文分析、补证或纠正14篇既有文章，完成指定来源及45项Linux/sudo候选的有界处置；来源、利用前提、版本、副作用与未核缺口见[收录与取舍记录](docs/POC-COLLECTION-20261003.md)。
* 2026-10-03 第二轮补充6篇英文原始研究的中文技术综述：Jellyfin、graphql-ruby、Goja/Nuclei、Linux OVS、Lean、Gogs；核对来源、固定补丁、适用条件与代码副作用，详见[覆盖与取舍记录](docs/ENGLISH-RESEARCH-UPDATE-20261003.md)。
* 2026-10-03 核对多源公开增量，新增 6 篇原创技术分析（3 篇窗口内新披露、3 篇历史补缺）；记录 NetScaler PoC 权限修改风险、Visual Composer 版本边界冲突及 PowerJob 修复待核。全部仅完成静态审阅，未本地复现；详见[来源覆盖与取舍](docs/UPSTREAM-UPDATE-20261003.md)。

* 2026-10-03 完成全库元数据与索引标准化复核：修复正文误改，27 篇由隔离改为带提醒保留，统一目录与检索的收录状态；详见[PR #4 复核记录](docs/REVIEW-PR4-20261002.md)。
* 2026-10-03 完成第三轮全库静态精校：检查 5,666 篇，修正 115 篇的 362 处排版与显示问题，保留原文技术值与解释，补齐已有归档字段和完整参考链接的检索投影；详见[本轮检查记录与实际覆盖范围](docs/REVIEW-THIRD-POLISH-20261003.md)。

* 2026-10-02 复核 OA 候选分支 102 篇：修订收录 58 篇，丢弃 8 篇确认重复稿，另 36 篇因公开依据不足暂不收录；修正接口、参数、影响前提及 Markdown，补齐来源和产品/CVE/指纹索引。本批完成公开资料静态核对，未作本地漏洞复现。

* 2026-10-01 更新 GitHub 首页、在线 Wiki 与三类查询入口，明确内容统计口径和贡献流程；在线版已上线分类按需展开、关键词检索及按需全文搜索。

<details>
<summary>查看历史导入记录</summary>

以下保留当时的批次记录，累计数量、覆盖率与漏洞表述不作为本次质量复核结论；当前文件数量见上方快照。

* 2026-09-27 第四波收录 +2208 篇：gelusus/wxvl 公众号漏洞文库定向收割（CVE 复现文 2051 + 国产 1day 无 CVE 精选 157，覆盖 2022-04→2026-09，重点漏洞覆盖 48→58/63）
* 2026-09-27 标准放宽+第三波收录 +866 篇：短篇但描述清楚+有利用方式的复活 190 篇；MrWQ/vulnerability-paper 中文复现文章 676 篇（总量 3011 → 3874）
* 2026-09-27 重点漏洞补全：ProxyShell/vCenter/PrintNightmare/Zyxel/PaperCut/Citrix/Ivanti×3/XZ后门/regreSSHion/SAP/SharePoint 等历年 A 级漏洞 12 篇（含利用方式与 PoC 链接）
* 2026-09-27 结构重构：组件目录字母分片、frontmatter 索引、INDEX 重建、坏目录清洗 197 个、大小写归并 17 组、修复历史断链图片引用 1500+、fastjson 2026 双 0day（CVE-2026-16723 / CVE-2026-44034）入库
* 2026-09-27 批量补档 +2028 篇（来源见上表），总量 988 → 3000
* 2021-03 沿用历史记录见 git log

</details>

## 维护方向

- 复核历史文章的主 CVE、影响版本、来源和收录质量，合并重复内容。
- 修复 Markdown 排版、失效图片与链接，完善产品分类。
- 使用自动索引和增量质量门禁；保留人工审核、来源核对和待核项，逐步减少历史质量债。
