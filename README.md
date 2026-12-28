<a name="dsh-oasis--绿洲慧写专业作业入口"></a>

# DSH-Oasis · 绿洲慧写桌面工作台

把交底材料带到桌面，在同一处查看初稿、标出问题，再决定保存哪一版。这里提供 **DSH 插件源码与预览说明**。

**[先用一条样机留言整理交底](https://github.com/Tina-patentpro/oasis-patent-skills/blob/main/docs/inventor-handoff.md)** · [查找独立的专利 Skills](https://github.com/Tina-patentpro/oasis-patent-skills) · [浏览桌面插件](packages/oasis-professional-service/)

## 从材料到初稿

以「权利要求初稿」为例，先把技术事实和修改意见分开。

1. **选材料**　记录文件名和版本。譬如原稿写“塑料外壳”，新留言提到“改用铝材”，先问清是哪一版样机。
2. **选来源**　查看工作台实际提供的选项。使用本地 Skills 前，核对模型、允许发送的材料和费用。远程专业服务另需后台接入与授权。
3. **审初稿**　逐项核对部件、连接关系和效果依据。换材能否提高耐热性，需要另外的试验依据。
4. **留版本**　保留原稿和反馈，核对保存位置，重新打开核查本次修改。申请稿须经过专业复核。

## 该看哪个版本？

- **只想读规则或单独试用**　可免费下载 [15 个专利 Skills 候选包](https://github.com/Tina-patentpro/oasis-patent-skills/releases/tag/2026.11.07-rc1)，按[安装说明](https://github.com/Tina-patentpro/oasis-patent-skills/blob/main/docs/installation.md)选用一个。实际用到的模型和外部工具可能另行收费。
- **想研究桌面集成**　查看[主开发插件](packages/oasis-professional-service/)或 [DSH NEXT 当前源码 next.10](packages/oasis-dsh-next-preview/)。查看[当前包版本](packages/oasis-dsh-next-preview/package.json)或[历史演示 next.6](https://github.com/Tina-patentpro/DSH-Oasis/blob/04c2f07ecf8a3b3166784e4106550ecd06d45d83/README.md)。
- **想了解在线流程**　[12 份 Dify 设计源](https://github.com/Tina-patentpro/oasis-dify-workflows)用于阅读和研究。服务是否可用、数据去向和费用以相应服务的实际说明为准。

以上链接提供源码、规则或预览资料，均不含完整桌面安装包。完整桌面版的功能、签名和分发范围需另行确认。

<a name="2026-11-11--dsh-next-双-skill-更新"></a>

<details>
<summary><strong>历史演示 next.6 · 当时的两套 Skill 和复现步骤</strong></summary>

### 2026-11-11 · 当时的验证范围

演示使用 [`0.1.0-rc.5.next.6`](https://github.com/Tina-patentpro/DSH-Oasis/blob/04c2f07ecf8a3b3166784e4106550ecd06d45d83/package.json)。以下结果不覆盖当前 next.10。当时验证的组合为 DSH NEXT `2.0.22-next`、DeepSeek Harness `0.2.2-rc.1` 和 Better Sidebar `0.30.1`。

1. 打开 DSH NEXT 的 **设置 → 绿洲工作台 → 本地 Skills 套件**。
2. 选择 **绿洲慧写**或**中国专利 Skill（第三方）**。默认使用绿洲慧写，选择对后续本地生成生效。
3. 在工作台打开「权利要求初稿」，选择「本地 Skills」，核对模型与材料后确认生成。真实生成使用当前 DSH 会话所选的模型，可能产生费用。

原归档中的两套 Skill 曾使用同一份公开校准材料分别完成一次真实生成，并保存了各自的初稿和运行记录。离线联调使用合成数据验证了生成、保存和预览。两份产物属于待专业审核的初稿。

[历史演示 next.6（固定提交）](https://github.com/Tina-patentpro/DSH-Oasis/tree/04c2f07ecf8a3b3166784e4106550ecd06d45d83) · [版本与归档校验清单](https://github.com/Tina-patentpro/DSH-Oasis/blob/04c2f07ecf8a3b3166784e4106550ecd06d45d83/SOURCE-PREVIEW.json)

固定预览省略了一个本机环境路径，并关闭了对应的旧测试选项。原归档的生成记录仅对应当时的组合。

</details>

<a name="合并后的源码布局"></a>

<details>
<summary><strong>开发者入口与版本边界</strong></summary>

先确定你要查看的插件，再核对该目录的依赖和版本。

- [主开发插件](packages/oasis-professional-service/)用于研究工作台集成。
- [NEXT 源码目录](packages/oasis-dsh-next-preview/)提供独立预览。请从[版本说明](packages/oasis-dsh-next-preview/README.md)区分当前包与历史演示。

早期主插件的组合为 Desktop `2.0.17`、DSH `0.2.0-rc.2`、Cordis `4.0.4`、Sidebar `0.24.1` 及对应补丁。请按各自项目说明查看环境，不要将这组版本套用到 NEXT。`--check` 仅作前置检查，不能证明图形界面或服务已运行。

NEXT 预览另附[许可](packages/oasis-dsh-next-preview/LICENSE)与[第三方通知](packages/oasis-dsh-next-preview/THIRD-PARTY-NOTICES.md)。复用前请按实际目录核对。

</details>

---

[绿洲慧写主页](https://github.com/Tina-patentpro) · [发明人练习](https://github.com/Tina-patentpro/oasis-patent-skills/blob/main/docs/inventor-handoff.md) · [反馈问题](https://github.com/Tina-patentpro/DSH-Oasis/issues) · [许可](LICENSE) · [NOTICE](NOTICE)

公开反馈请只用虚构材料。不要上传未公开发明、客户文件、凭据或含个人信息的日志。

### 开发者附注 · 第四阶段 API 离线核验

仅在运行 scripts/verify-oasis-api-phase4.mjs 的 prepare 或 inspect 阶段时使用。日常阅读和体验不需要配置此项。

在当前终端将 `OASIS_API_AUTHORITY_FILE` 设为已核准 API 基线文档的绝对路径。Windows PowerShell 示例（请替换成自己的文档路径）：

~~~powershell
$env:OASIS_API_AUTHORITY_FILE = 'D:\Baseline\API接口文档-用户端.md'
Get-FileHash -LiteralPath $env:OASIS_API_AUTHORITY_FILE -Algorithm SHA256
~~~

所需原始文件 SHA-256 为 `429357F3E60E39AEAAE1C879C475D629633E88F5A1F71975C618C6899768FEB1`。文件必须是可读的普通文件，不能使用目录或符号链接。准备阶段会在创建证据目录前校验，采集前后仍会检查。文件缺失或摘要不符时，请向基线维护者核对原版。不要直接采用前端仓库的当前同名文件，也不要改写预期摘要。
