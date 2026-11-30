# Watch2Read

> 将 Bilibili / YouTube 视频转化为结构化的 Markdown 阅读笔记。

**推荐通过 Skill 使用**：让当前 AI 助手完成分段与整理，无需另外配置大模型 API。也保留原有 API 命令行方式，适合批量处理和自动化。两种方式共用文件格式、Markdown 渲染和索引逻辑。

## 已整理视频

<!-- VIDEO_TABLE_START -->
| 发布日期 | 来源 | UP主 | 视频名称 | 时长 | 笔记 | 处理方式 |
|----------|------|------|----------|------|------|----------|
| 2026-11-30 | [<img src="https://cdn.simpleicons.org/bilibili/00A1D6" alt="bilibili" width="18"/>](https://www.bilibili.com/) | [张小珺商业访谈录](https://space.bilibili.com/280780745) | [对数学家邓煜的3小时访谈：你会是最后的“纯人类”菲尔兹奖得主吗？我想恐怕是的](https://www.bilibili.com/video/BV1V71NzKEJ3) | 3:17:29 | [对数学家邓煜的3小时访谈](https://ghy0324.github.io/Watch2Read/?note=%E5%AF%B9%E6%95%B0%E5%AD%A6%E5%AE%B6%E9%82%93%E7%85%9C%E7%9A%843%E5%B0%8F%E6%97%B6%E8%AE%BF%E8%B0%88) | skill |
| 2026-10-15 | [<img src="https://cdn.simpleicons.org/youtube/FF0000" alt="youtube" width="18"/>](https://www.youtube.com/) | [Zhang Xiaojun Podcast](https://www.youtube.com/@xiaojunpodcast) | [Lindon Gao: Finding Clarity in the Fog of Robotics, Disagreements & Choices, and Wang Yangming](https://www.youtube.com/watch?v=iDaxRNIddME) | 2:51:18 | [对Dyna创始人Lindon Gao的3小时访谈](https://ghy0324.github.io/Watch2Read/?note=%E5%AF%B9Dyna%E5%88%9B%E5%A7%8B%E4%BA%BALindon%20Gao%E7%9A%843%E5%B0%8F%E6%97%B6%E8%AE%BF%E8%B0%88) | skill |
| 2026-10-13 | [<img src="https://cdn.simpleicons.org/bilibili/00A1D6" alt="bilibili" width="18"/>](https://www.bilibili.com/) | [elsewhere别处发生](https://space.bilibili.com/3546659361392934) | [对话田柯宇：我发誓我说的都是真的](https://www.bilibili.com/video/BV1R9pf6SEVh) | 1:54:12 | [对话田柯宇](https://ghy0324.github.io/Watch2Read/?note=%E5%AF%B9%E8%AF%9D%E7%94%B0%E6%9F%AF%E5%AE%87) | skill |
| 2026-10-10 | [<img src="https://cdn.simpleicons.org/bilibili/00A1D6" alt="bilibili" width="18"/>](https://www.bilibili.com/) | [邵艾伦Alan](https://space.bilibili.com/4029133) | [对话孙宇晨：年轻人如何抓住AI时代的机会？](https://www.bilibili.com/video/BV1fcHD6cEw3) | 4:22:30 | [对话孙宇晨](https://ghy0324.github.io/Watch2Read/?note=%E5%AF%B9%E8%AF%9D%E5%AD%99%E5%AE%87%E6%99%A8) | skill |
| 2026-09-03 | [<img src="https://cdn.simpleicons.org/youtube/FF0000" alt="youtube" width="18"/>](https://www.youtube.com/) | [Zhang Xiaojun Podcast](https://www.youtube.com/@xiaojunpodcast) | [Zeng Ming: The Brutal Truth, Companies That Will Disappear, Why “Excellent” ≠ “Great”](https://www.youtube.com/watch?v=E7qB_p1D0Xk) | 2:34:18 | [和曾鸣聊产业史观](https://ghy0324.github.io/Watch2Read/?note=%E5%92%8C%E6%9B%BE%E9%B8%A3%E8%81%8A%E4%BA%A7%E4%B8%9A%E5%8F%B2%E8%A7%82) | skill |
| 2026-08-26 | [<img src="https://cdn.simpleicons.org/bilibili/00A1D6" alt="bilibili" width="18"/>](https://www.bilibili.com/) | [张小珺商业访谈录](https://space.bilibili.com/280780745) | [领读Kimi K3技术报告：从架构创新聊起，注意力美学、多教师蒸馏和开源MoE](https://www.bilibili.com/video/BV1KZ8X6uEPL) | 2:04:20 | [领读Kimi K3技术报告](https://ghy0324.github.io/Watch2Read/?note=%E9%A2%86%E8%AF%BBKimi%20K3%E6%8A%80%E6%9C%AF%E6%8A%A5%E5%91%8A) | skill |
| 2026-08-13 | [<img src="https://cdn.simpleicons.org/bilibili/00A1D6" alt="bilibili" width="18"/>](https://www.bilibili.com/) | [张小珺商业访谈录](https://space.bilibili.com/280780745) | [对英伟达研究副总裁刘洺堉的4小时访谈：Cosmos 3、世界模型、武术、黄仁勋影响我的，和你不需要击败所有对手](https://www.bilibili.com/video/BV1fmgj66EtD) | 3:36:13 | [对英伟达研究副总裁刘洺堉的4小时访谈](https://ghy0324.github.io/Watch2Read/?note=%E5%AF%B9%E8%8B%B1%E4%BC%9F%E8%BE%BE%E7%A0%94%E7%A9%B6%E5%89%AF%E6%80%BB%E8%A3%81%E5%88%98%E6%B4%BA%E5%A0%89%E7%9A%844%E5%B0%8F%E6%97%B6%E8%AE%BF%E8%B0%88) | api |
| 2026-07-22 | [<img src="https://cdn.simpleicons.org/bilibili/00A1D6" alt="bilibili" width="18"/>](https://www.bilibili.com/) | [张小珺商业访谈录](https://space.bilibili.com/280780745) | [和蚂蚁灵波沈宇军聊：机器人原生基础模型、大脑和本体的关系、预训练与数据scale up、老师汤晓鸥](https://www.bilibili.com/video/BV1cRK86zEpQ) | 1:50:34 | [和蚂蚁灵波沈宇军聊](https://ghy0324.github.io/Watch2Read/?note=%E5%92%8C%E8%9A%82%E8%9A%81%E7%81%B5%E6%B3%A2%E6%B2%88%E5%AE%87%E5%86%9B%E8%81%8A) | api |
| 2026-07-16 | [<img src="https://cdn.simpleicons.org/bilibili/00A1D6" alt="bilibili" width="18"/>](https://www.bilibili.com/) | [张小珺商业访谈录](https://space.bilibili.com/280780745) | [对Physical Intelligence柯丽一鸣4小时访谈：PI的开源模型研究，机器人的江湖、族谱与主角](https://www.bilibili.com/video/BV12bNB6vEtt) | 3:46:13 | [对Physical Intelligence柯丽一鸣4小时访谈](https://ghy0324.github.io/Watch2Read/?note=%E5%AF%B9Physical%20Intelligence%E6%9F%AF%E4%B8%BD%E4%B8%80%E9%B8%A34%E5%B0%8F%E6%97%B6%E8%AE%BF%E8%B0%88) | api |
| 2026-05-11 | [<img src="https://cdn.simpleicons.org/youtube/FF0000" alt="youtube" width="18"/>](https://www.youtube.com/) | [Zhang Xiaojun Podcast](https://www.youtube.com/@xiaojunpodcast) | [Yao Shunyu: Let Me Go a Little Crazy! Training Models at Anthropic & Gemini, Heroism Is Over](https://www.youtube.com/watch?v=ttkd0t5qTD4) | 3:48:01 | [Yao Shunyu](https://ghy0324.github.io/Watch2Read/?note=Yao%20Shunyu) | api |
| 2026-04-27 | [<img src="https://cdn.simpleicons.org/bilibili/00A1D6" alt="bilibili" width="18"/>](https://www.bilibili.com/) | [陈鲁豫-慢谈](https://space.bilibili.com/1479442448) | [鲁豫对话罗翔：在命运的剧本揭晓前，尽力扮演好自己的角色 \| 陈鲁豫·慢谈EP16【视频播客】](https://www.bilibili.com/video/BV1zNoVB1EWb) | 3:05:51 | [鲁豫对话罗翔](https://ghy0324.github.io/Watch2Read/?note=%E9%B2%81%E8%B1%AB%E5%AF%B9%E8%AF%9D%E7%BD%97%E7%BF%94) | api |
| 2026-04-24 | [<img src="https://cdn.simpleicons.org/bilibili/00A1D6" alt="bilibili" width="18"/>](https://www.bilibili.com/) | [张小珺商业访谈录](https://space.bilibili.com/280780745) | [对罗福莉的3.5小时访谈：AI范式已然巨变！OpenClaw、智能体框架、Agent范式很吃Post-train、卡的分配比例、巨变下的组织](https://www.bilibili.com/video/BV1iVoVBgERD) | 3:34:39 | [对罗福莉的3.5小时访谈](https://ghy0324.github.io/Watch2Read/?note=%E5%AF%B9%E7%BD%97%E7%A6%8F%E8%8E%89%E7%9A%843.5%E5%B0%8F%E6%97%B6%E8%AE%BF%E8%B0%88) | api |
| 2026-03-31 | [<img src="https://cdn.simpleicons.org/youtube/FF0000" alt="youtube" width="18"/>](https://www.youtube.com/) | [Zhang Xiaojun Podcast](https://www.youtube.com/@xiaojunpodcast) | [Xie Chen : Data Survey — History, Landscape, Pyramid Structure, and Recipes for AI and Robotics Data](https://www.youtube.com/watch?v=KcujArdWR8w) | 2:36:50 | [Xie Chen](https://ghy0324.github.io/Watch2Read/?note=Xie%20Chen) | api |
| 2026-03-26 | [<img src="https://cdn.simpleicons.org/bilibili/00A1D6" alt="bilibili" width="18"/>](https://www.bilibili.com/) | [KrillinAI小林](https://space.bilibili.com/242124650) | [【人物访谈】 杰弗里·辛顿毫无保留谈论人工智能的未来](https://www.bilibili.com/video/BV1GFXJBzEhf) | 1:01:11 | [【人物访谈】 杰弗里·辛顿毫无保留谈论人工智能的未来](https://ghy0324.github.io/Watch2Read/?note=%E3%80%90%E4%BA%BA%E7%89%A9%E8%AE%BF%E8%B0%88%E3%80%91%20%E6%9D%B0%E5%BC%97%E9%87%8C%C2%B7%E8%BE%9B%E9%A1%BF%E6%AF%AB%E6%97%A0%E4%BF%9D%E7%95%99%E8%B0%88%E8%AE%BA%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD%E7%9A%84%E6%9C%AA%E6%9D%A5) | api |
| 2026-03-21 | [<img src="https://cdn.simpleicons.org/bilibili/00A1D6" alt="bilibili" width="18"/>](https://www.bilibili.com/) | [Easonlee的AI笔记](https://space.bilibili.com/3546559488723681) | [【干货】Karpathy最新访谈：Code Agent，Auto Research和AI的自我循环时代](https://www.bilibili.com/video/BV1dwAczDEXY) | 1:06:32 | [【干货】Karpathy最新访谈](https://ghy0324.github.io/Watch2Read/?note=%E3%80%90%E5%B9%B2%E8%B4%A7%E3%80%91Karpathy%E6%9C%80%E6%96%B0%E8%AE%BF%E8%B0%88) | api |
| 2026-03-16 | [<img src="https://cdn.simpleicons.org/bilibili/00A1D6" alt="bilibili" width="18"/>](https://www.bilibili.com/) | [张小珺商业访谈录](https://space.bilibili.com/280780745) | [对谢赛宁的7小时马拉松访谈：世界模型、逃出硅谷、反OpenAI、AMI Labs、两次拒绝Ilya、杨立昆、李飞飞和42](https://www.bilibili.com/video/BV1tew5zVEDf) | 6:44:38 | [对谢赛宁的7小时马拉松访谈](https://ghy0324.github.io/Watch2Read/?note=%E5%AF%B9%E8%B0%A2%E8%B5%9B%E5%AE%81%E7%9A%847%E5%B0%8F%E6%97%B6%E9%A9%AC%E6%8B%89%E6%9D%BE%E8%AE%BF%E8%B0%88) | api |
| 2026-03-06 | [<img src="https://cdn.simpleicons.org/bilibili/00A1D6" alt="bilibili" width="18"/>](https://www.bilibili.com/) | [硅谷101](https://space.bilibili.com/508452265) | [全面解析“世界模型”：定义、路线、实践与AGI的更近一步【硅谷101】](https://www.bilibili.com/video/BV11LPWzNEkm) | 49:36 | [全面解析“世界模型”](https://ghy0324.github.io/Watch2Read/?note=%E5%85%A8%E9%9D%A2%E8%A7%A3%E6%9E%90%E2%80%9C%E4%B8%96%E7%95%8C%E6%A8%A1%E5%9E%8B%E2%80%9D) | api |
| 2026-02-23 | [<img src="https://cdn.simpleicons.org/bilibili/00A1D6" alt="bilibili" width="18"/>](https://www.bilibili.com/) | [小Lin说](https://space.bilibili.com/520819684) | [黄金白银大崩盘，谁是幕后推手？](https://www.bilibili.com/video/BV1MxfcBhEdo) | 19:36 | [黄金白银大崩盘，谁是幕后推手？](https://ghy0324.github.io/Watch2Read/?note=%E9%BB%84%E9%87%91%E7%99%BD%E9%93%B6%E5%A4%A7%E5%B4%A9%E7%9B%98%EF%BC%8C%E8%B0%81%E6%98%AF%E5%B9%95%E5%90%8E%E6%8E%A8%E6%89%8B%EF%BC%9F) | api |
| 2026-01-17 | [<img src="https://cdn.simpleicons.org/bilibili/00A1D6" alt="bilibili" width="18"/>](https://www.bilibili.com/) | [WhynotTV](https://space.bilibili.com/14145636) | [翁家翌：OpenAI，GPT，强化学习，Infra，后训练，天授，tuixue，开源，CMU，清华｜WhynotTV Podcast #4](https://www.bilibili.com/video/BV1darmBcE4A) | 2:02:45 | [翁家翌](https://ghy0324.github.io/Watch2Read/?note=%E7%BF%81%E5%AE%B6%E7%BF%8C) | api |
<!-- VIDEO_TABLE_END -->

## 为什么做 Watch2Read

深度访谈、技术分享和行业分析往往需要几个小时才能看完，而几百字的摘要又容易丢掉论证、案例和细节。Watch2Read 在「看完整个视频」和「只看一段摘要」之间，提供便于浏览、回顾与检索的结构化长文。

笔记保留关键观点、数据、术语与上下文，按章节和小节组织；每个章节带原片时间戳链接，详细内容可折叠。它不是逐字稿，也不替代原视频中的演示、语气和视觉信息。

## 网页阅读

可通过 [在线阅读页](https://ghy0324.github.io/Watch2Read/) 浏览，也可在仓库根目录运行 `python3 -m http.server 8765`，访问 `http://localhost:8765`。网页直接加载 Markdown 和索引，不需要构建或模型 API。

- 左侧支持按发布日期月份、UP 主分组或不分组；分组可折叠，选择与折叠状态保存在当前浏览器。搜索时显示平铺结果，不会因分组折叠漏掉匹配。
- 右侧目录展开后，可拖动左边缘调整宽度；也支持聚焦分隔条后用左右方向键调整、Home/End 到达边界、双击恢复默认宽度。宽度会记忆，窄屏保持全宽。
- 浏览器缩放和面板宽度变化时，以当前可见文字定位阅读位置，而不是沿用旧的滚动像素。缩放进入窄屏布局时会临时收起左栏，为正文保留空间，返回宽屏后恢复原状态。

## 选择使用方式

| 对比项 | Skill（推荐） | API |
|--------|---------------|-----|
| 使用入口 | 在支持本地技能和文件操作的 AI 助手中提出需求 | 运行 `main.py` / `update.py` |
| 分段与结构化整理 | 由当前助手读取字幕、调用自己的模型能力完成 | 脚本调用配置好的 OpenAI 兼容 API |
| 大模型配置 | 无需单独的 `api_config.json` | 需要 API 地址、密钥和模型名称 |
| 适合场景 | 交互式整理、补充要求、局部重做、个人知识库 | 命令行批处理、定时任务、可控并发 |
| 标准输出 | 同名 `.srt`、`.meta.json`、`.segments.json`、`.json`、`.md` | 相同 |
| README 索引标记 | `skill` | `api` |

**「无需额外 API」不等于免费或离线。** Skill 仍使用当前 AI 助手的模型服务、额度与上下文；下载字幕和元数据也需要网络。API 方式的模型调用由你配置的服务计费。

两种方式遵循同一结构化要求，使用同一 Markdown 渲染器，目标是信息完整程度和阅读体验相似，不保证不同模型、不同运行之间逐字一致。建议每分钟保留约 2–3 个有意义的要点；这是整理目标，不应为了数量补造内容。

## 安装与运行：Skill（推荐）

### 1. 安装到本地

需要 Python 3.10+，以及支持读取本地 `SKILL.md`、运行脚本、读写文件的 AI 助手。

在项目目录执行；还没有项目时，先获取代码：

```bash
git clone https://github.com/ghy0324/Watch2Read.git
cd Watch2Read
python3 scripts/install_skill.py
```

默认安装位置是 `${CODEX_HOME:-~/.codex}/skills/watch2read`。安装器按白名单复制技能、参考文档和运行所需模块，**不复制 API 密钥、已有笔记、Git 历史或缓存**；安装后不依赖原仓库的位置。

为安装后的 Skill 创建独立运行环境并安装字幕依赖：

```bash
SKILL="${CODEX_HOME:-$HOME/.codex}/skills/watch2read"
python3 -m venv "$SKILL/.venv"
"$SKILL/.venv/bin/python" -m pip install requests pycryptodome yt-dlp
```

只处理 Bilibili 时可仅安装 `requests pycryptodome`，只处理 YouTube 时可仅安装 `requests yt-dlp`。需要 PDF 时额外安装：

```bash
"$SKILL/.venv/bin/python" -m pip install markdown weasyprint
```

其他支持 Skill 的宿主可指定其实际的技能目录：

```bash
python3 scripts/install_skill.py --target-dir "/absolute/path/to/skills/watch2read"
```

宿主的发现与加载方式可能不同，请按它的技能加载机制刷新或开启新对话。技能名称为 `watch2read`，入口见 [SKILL.md](SKILL.md)。

### 2. 在助手中运行

在希望保存笔记的工作目录中，直接发送：

```text
$watch2read
请把 https://b23.tv/ELL41Yu 整理为详细阅读笔记。
输出到当前目录的 notes/，保留完整的标准文件，并更新本项目 README 的索引。
```

也可一次给多个链接：

```text
请用 watch2read 处理以下视频，逐个完成，不省略长视频的后半部分：
https://b23.tv/ELL41Yu
https://b23.tv/oaH9JqW
保存到 notes/，需要 PDF，并把索引中的处理方式标为 skill。
```

`$watch2read` 是支持该语法的宿主中的显式技能引用；其他宿主可用自然语言要求使用 `watch2read`。无需自行提供 API 密钥，也不要让助手用标题或简介代替完整字幕。

支持本地字幕输入：

```text
用 watch2read 整理本地 subtitles/interview.srt，
对应视频是 https://www.bilibili.com/video/BVxxxxxxxxxx/。
元数据使用 subtitles/interview.meta.json，输出到 notes/，文件名为「访谈笔记」。
```

本地 SRT 可跳过字幕下载；若同时提供经过核实的元数据 JSON，可跳过元数据获取。仍需视频链接，以便生成时间戳跳转。

### 3. 索引与更新规则

- 默认保存到工作目录的 `notes/`，成功后检查输出目录上一级的 `README.md`。
- README 已含 `<!-- VIDEO_TABLE_START -->` 和 `<!-- VIDEO_TABLE_END -->` 时，自动添加或更新视频行，标记为 `skill`，按发布日期倒序排列。
- 没有 README 或没有上述标记时，默认不修改文档。你可明确要求「为这个 README 建立视频索引」，助手再用 `--readme` 指定目标并添加标记。
- 明确要求「不要更新索引」时使用 `--skip-index`，同时跳过 README 和阅读页文件列表更新。
- 本项目既有 GitHub Pages 笔记链接会保留；其他知识库默认使用相对于 README 的本地 Markdown 链接。
- 相同视频再次生成会更新现有行，不重复追加；「处理方式」记录本次整理使用的方式。历史条目均标为 `api`。

### 4. 修改已有笔记与中断恢复

可以直接提出：

```text
用 watch2read 重新整理这篇笔记的第三章，保留其余章节，
补全论证与案例，仍输出相同格式，并更新 README。
```

Skill 在 `notes/.watch2read/<视频标识>/` 下保留工作文件和逐批结果。中断后要求「继续处理」即可从已有清单与结果恢复，不必重做完成的批次。字幕或分段变化后会使用新的批次版本，不会误合并旧结果。

重做某章时，只替换该章相关批次；重做全部分段时，重新生成批次清单与结果。工作目录丢失但标准文件仍在时，可复用已有 `.srt`、`.meta.json` 和分段信息重建流程。修改已有成品需要明确允许覆盖；助手最后使用 `--overwrite` 写回。API 生成的标准文件也可交给 Skill 继续整理。

### 5. 脚本接口（供助手与调试使用）

通常只需上述自然语言入口。底层脚本不调用大模型 API，而是把下载、校验、分批、渲染等确定性操作交给 Python；分段 JSON 和逐批整理 JSON 由当前助手完成。

```bash
SKILL="${CODEX_HOME:-$HOME/.codex}/skills/watch2read"

# 准备字幕、元数据和概览；终端会输出 WORK=<工作目录>
"$SKILL/.venv/bin/python" "$SKILL/scripts/skill_pipeline.py" prepare \
  -l "https://b23.tv/ELL41Yu" --output-dir notes

# 将上一条输出的 WORK 路径填在这里
WORK="/absolute/path/to/notes/.watch2read/<视频标识>"

# 助手先读取工作文件，按技能要求写入 chapters.json，再执行分批
"$SKILL/.venv/bin/python" "$SKILL/scripts/skill_pipeline.py" split \
  --work "$WORK" --chapters "$WORK/chapters.json" --max-batch-minutes 20

# 助手读 manifest.json，逐个完整读取 batch_file 并写入对应 result_file
# 全部结果完成且校验通过后，发布标准文件并自动更新已有索引
"$SKILL/.venv/bin/python" "$SKILL/scripts/skill_pipeline.py" finalize \
  --work "$WORK"
```

`prepare` 还支持 `--srt`、`--meta`、`--name`；`finalize` 支持 `--readme`、`--skip-index`、`--to-pdf`、`--overwrite`。具体格式、质量要求和检查点见 [Skill 工作流](references/skill-workflow.md)。**仅运行上述三条脚本不会自动完成整理**，中间的助手分段和逐批写入结果不可省略。

多视频可以并行读取和整理，但共用的 README 与 `notes-index.json` 没有跨进程锁，必须由一个协调者逐个执行最终保存和索引更新。子任务如需先生成文件，应使用 `--skip-index`；之后由协调者不带该选项逐个重新执行 `finalize`，内容相同的文件不需要 `--overwrite`。

更新本地安装时，在仓库更新代码后执行：

```bash
python3 scripts/install_skill.py --force
```

已有安装会先备份到技能目录旁的 `.watch2read-backups/<时间戳>/`，再更新打包文件；`.venv` 保留且不进入备份，避免重复安装依赖。未指定 `--force` 时，不覆盖已存在的安装。

## 安装与运行：API

### 1. 安装依赖

API 方式保留原有命令行入口。在项目目录创建环境：

```bash
git clone https://github.com/ghy0324/Watch2Read.git
cd Watch2Read
python3 -m venv .venv
source .venv/bin/activate
python -m pip install requests pycryptodome yt-dlp
```

如已有仓库，只需进入该目录，不必再次克隆。平台依赖可按需安装；PDF 同样需要 `python -m pip install markdown weasyprint`。

### 2. 配置大模型 API

在项目根目录准备 `api_config.json`，使用兼容 OpenAI API 格式的模型服务：

```json
{
  "base_url": "https://your-api-endpoint/v1",
  "api_key": "sk-your-api-key",
  "model": "model-name"
}
```

该文件已列入 `.gitignore`，不要提交密钥或把它写进笔记。API 方式会将字幕及用于分段的元数据发送给配置的模型服务。

### 3. 运行

```bash
# 单个视频，默认保留完整的五类标准文件
python main.py -l "https://b23.tv/ELL41Yu" -c api_config.json

# YouTube
python main.py -l "https://www.youtube.com/watch?v=KcujArdWR8w" -c api_config.json

# 多个视频，默认逐个完整处理
python main.py -l "https://b23.tv/ELL41Yu" "https://b23.tv/oaH9JqW" -c api_config.json

# 流水线模式：跨视频并发执行模型步骤
python main.py -l "https://b23.tv/ELL41Yu" "https://b23.tv/oaH9JqW" \
  -c api_config.json --pipeline --workers 5

# 指定输出名称与目录，仅单视频支持 --name
python main.py -l "https://b23.tv/ELL41Yu" -c api_config.json \
  --name "我的笔记" --output-dir notes

# 使用本地字幕，仍通过视频链接获取元数据
python main.py -l "https://b23.tv/ELL41Yu" -c api_config.json \
  --srt "subtitles/interview.srt"

# 额外输出 PDF
python main.py -l "https://b23.tv/ELL41Yu" -c api_config.json --to-pdf
```

在本仓库根目录运行时，成功生成的笔记会自动加入本 README，处理方式为 `api`。API 入口查找的是**当前工作目录**的 `README.md`，且同样要求索引标记；因此建议始终从项目根目录运行。

### 4. 修改已有笔记

```bash
# 交互式选择视频、章节或小节
python update.py -c api_config.json

# 选择「更新所有视频」时，使用跨视频流水线
python update.py -c api_config.json --pipeline

# 更新时同时导出 PDF
python update.py -c api_config.json --to-pdf
```

首先选择视频：`0` 为全部，`1` 到 `N` 为单个视频。选定视频后，`0` 表示从分段开始完全重新整理，其他编号选择章节；有多个小节的章节还可继续选择只重做一个小节。

脚本复用已有 `.srt`、`.meta.json`、`.segments.json`、`.json`；缺失时会尝试重新获取或生成。Skill 产出的标准文件可被同一入口读取，使用 API 重做后索引标记更新为 `api`。

### 5. API 参数

| 参数 | 说明 |
|------|------|
| `-l, --link` | 视频链接，支持 Bilibili、B 站短链、YouTube；多个链接用空格分隔，必需 |
| `-c, --config` | API 配置文件路径，必需 |
| `--pipeline` | 多视频时按步骤统一推进，模型步骤跨视频并行 |
| `--workers` | 模型调用并发数，默认 5；过高可能触发服务限流 |
| `--max-batch-minutes` | 单次模型处理的目标最大时长，默认 20 分钟，长章节分批后合并 |
| `--srt` | 本地 SRT 文件，跳过字幕下载，仅单视频支持 |
| `--name` | 输出名称，不含扩展名，仅单视频支持 |
| `--output-dir` | 输出目录，默认 `notes` |
| `--to-pdf` | 额外生成 PDF，默认关闭 |
| `--keep-srt`、`--keep-json`、`--keep-meta`、`--keep-segments`、`--keep-all` | 兼容旧命令；现在默认保留全部标准文件，无需额外指定 |

多视频默认执行顺序：

```text
视频 A：字幕 → 元数据 → 分段 → 结构化 → 渲染 → README
视频 B：字幕 → 元数据 → 分段 → 结构化 → 渲染 → README
```

`--pipeline` 则先完成各视频的字幕与元数据，再跨视频并行执行分段和结构化，最后逐个渲染和更新索引。某个视频失败不影响其他视频继续；失败视频不会以不完整结果作为新成品发布。

## 统一输出与格式

**两种方式默认都保留以下五个同名文件**，不再需要 `--keep-all`：

| 文件 | 内容 |
|------|------|
| `{标题}.srt` | 原始 SRT 字幕 |
| `{标题}.meta.json` | 视频元数据：标题、UP 主、发布日期、时长、简介等 |
| `{标题}.segments.json` | 章节分段，含 `source` 和 `chapters` |
| `{标题}.json` | 结构化结果：章节数组，包含 `batch_title` 和 `sections` |
| `{标题}.md` | 带元信息、折叠详情、时间戳链接的 Markdown 长文 |
| `{标题}.pdf` | 可选，由同一 Markdown 导出；两种方式均需额外启用 |

`sections` 中每个小节包含 `title`、`tldr`、`start_seconds` 和 `content` 要点数组。分段来源 `source=meta` 表示从简介或置顶评论提取，`source=llm` 表示由模型依据字幕划分；**这个字段不表示 API 或 Skill**，处理方式记录在 README 的单独一列。

默认文件名从视频标题生成：在冒号处截取，去除非法文件名字符并限制为 100 个字符；也可明确指定 `--name`。不同视频可能得到相同短标题，此时应指定不同名称，避免覆盖。Skill 遇到内容不同的已有成品会拒绝覆盖，只有明确允许更新时才使用 `--overwrite`。

输出示例：

```text
README.md
notes-index.json
notes/
  我的笔记.srt
  我的笔记.meta.json
  我的笔记.segments.json
  我的笔记.json
  我的笔记.md
  .watch2read/            # 仅 Skill 的可恢复工作文件，不是另一种成品格式
```

生成后还会更新输出目录旁的 `notes-index.json`，供已有网页阅读器列出笔记；Skill 显式跳过索引时除外。可恢复工作文件不影响两种方式的成品互通。

本地生成和索引更新不会自动提交、推送或部署 GitHub Pages；线上阅读页需要自行发布后才能看到新笔记。

本仓库默认忽略字幕、JSON 和 Skill 工作缓存的 Git 跟踪，但**忽略不等于删除**，它们仍保存于本地。若需备份或发布这些文件，请按自己的隐私与版本管理策略调整忽略规则。Markdown 笔记及索引仍可正常提交。

## 流程与实现

```text
视频链接或本地 SRT
  → 字幕与元数据
  → 章节分段
  → 分批结构化整理
  → 校验、合并
  → 标准文件与可选 PDF
  → README 和阅读页索引
```

1. **获取输入**：Bilibili 字幕使用 kedou.life 第三方接口，YouTube 使用 `yt-dlp`；优先简体中文字幕，缺失时回退到其他可用语言。只下载字幕，不下载视频。
2. **获取元数据**：读取平台可获得的标题、UP 主、时间、简介与章节线索。可用字段随平台、视频权限和网络状态变化。
3. **分段**：优先使用简介或置顶评论的章节线索，没有时根据字幕主题划分。API 通过模型接口完成，Skill 由当前助手完成。
4. **结构化**：完整读取每个字幕批次，保留观点、论证、案例、数据，去掉口头填充词，谨慎修正识别错误。长章节分批处理后合并回原章。
5. **渲染**：共用 `render_markdown.py`，保证相同的数据结构对应相同的阅读版式；需要 PDF 时调用 `md2pdf.py`。
6. **索引**：共用 README 表格更新逻辑，按视频身份去重、按日期排序，并记录 `api` 或 `skill`。

| 文件 | 职责 |
|------|------|
| `SKILL.md` | Skill 入口、执行约束与宿主工作流 |
| `references/skill-workflow.md` | 文件契约、整理规则、恢复与更新说明 |
| `scripts/install_skill.py` | 白名单安装与更新，不打包密钥或笔记 |
| `scripts/skill_pipeline.py` | Skill 的准备、分批、严格校验、合并、导出 |
| `main.py` | API 主入口，以及两种方式共用的文件名和索引逻辑 |
| `update.py` | API 交互式整篇、章节、小节重做 |
| `download_subtitle.py` | Bilibili / YouTube 字幕获取 |
| `video_meta.py` | 视频链接解析与元数据获取 |
| `segment_video.py` | API 章节提取、语义分段和长章节再分批 |
| `structure_subtitle.py` | SRT 解析、共用结构化提示词、API 调用 |
| `render_markdown.py` | 结构化 JSON 转为 Markdown |
| `md2pdf.py` | 可选 PDF 导出 |

## 验证记录

2026-10-16，使用本地安装的 `watch2read` Skill 完成以下五期实测，均保存五类标准文件、逐批校验真实时间戳，并更新本 README 与 `notes-index.json`，处理方式均为 `skill`：

| 节目 | 请求来源 | 实际整理来源与结果 |
|------|----------|--------------------|
| [对话田柯宇](notes/对话田柯宇.md) | [B 站短链 ELL41Yu](https://b23.tv/ELL41Yu) | Bilibili，4 章、56 小节、296 要点 |
| [对话孙宇晨](notes/对话孙宇晨.md) | [B 站短链 oaH9JqW](https://b23.tv/oaH9JqW) | Bilibili，16 章、108 小节、593 要点 |
| [领读 Kimi K3 技术报告](notes/领读Kimi%20K3技术报告.md) | [Bilibili，8 月 26 日](https://www.bilibili.com/video/BV1KZ8X6uEPL) | Bilibili，13 章、78 小节、365 要点 |
| [和曾鸣聊产业史观](notes/和曾鸣聊产业史观.md) | [Bilibili，9 月 3 日](https://www.bilibili.com/video/BV1XNtJ6UEmm) | [官方 YouTube 同期节目](https://www.youtube.com/watch?v=E7qB_p1D0Xk)，8 章、109 小节、443 要点 |
| [对 Dyna 创始人 Lindon Gao 的访谈](notes/对Dyna创始人Lindon%20Gao的3小时访谈.md) | [Bilibili，10 月 15 日](https://www.bilibili.com/video/BV1wgpy69Ekz) | [官方 YouTube 同期节目](https://www.youtube.com/watch?v=iDaxRNIddME)，6 章、94 小节、443 要点 |

曾鸣和 Dyna 两期的 B 站字幕服务返回失败，公开字幕接口也未提供可用字幕；经用户选择后改用官方 YouTube，而不是将失败的 B 站下载计为成功。两篇笔记保留实际来源及对应时间戳。**曾鸣使用该版本的英语 AI 翻译字幕，再整理为中文；原片亦提示翻译仅供参考。** Dyna 使用中文字幕。两平台版本时长略有差异，不能直接混用时间轴。

自动化回归验证：

```bash
python -m unittest discover -s tests -v
```

当前 39 项测试通过，覆盖 Skill 安装隔离、旧表格迁移、两种方式的五类文件与共享渲染、索引去重、恢复校验、错误链接隔离等。API 路径通过替身模型响应验证文件契约，本次没有另外调用收费模型 API 重跑五期节目，也没有测试可选 PDF；实际内容质量仍需结合原字幕复核。

网页另有 18 项 Node / Playwright 测试，覆盖元数据分组、偏好恢复、搜索、脚本缓存版本、目录标题提取、目录拖拽与键盘操作、80%–200% 缩放对应的视口/DPR 变化、展开正文和移动端布局。测试使用本地安装的固定版本渲染库，不依赖 CDN 在线状态：

```bash
npm ci
npx playwright install chromium
npm run test:web
```

已安装 Chrome 时，可用 `BROWSER_CHANNEL=chrome npm run test:web`。Node 依赖仅供网页测试，不是生成笔记或部署静态网页的必需项。

`index.html` 中的 `app.js?v=...` 使用脚本 SHA-256 的前 12 位作为缓存版本。修改 `app.js` 后需同步更新该值，测试也会检查一致性，避免发布后继续使用旧脚本。

## 限制与排错

- **网页更新后仍显示旧界面**：GitHub Pages 的页面与静态文件可能缓存约 10 分钟。使用浏览器强制刷新（macOS：`Cmd+Shift+R`）；网页内的「刷新列表」只重载笔记，不会更新已运行的网页脚本。
- **无字幕或下载失败**：目前不内置语音转写。可提供合法获取的本地 SRT 后继续；不能仅凭标题或简介编写看似完整的笔记。
- **平台风控与权限**：短链解析、B 站公开接口、kedou.life 和 YouTube 都可能受网络、限流、登录状态或服务变动影响。失败时保留工作文件，如实说明原因，再重试或使用已核实的本地输入。
- **字幕准确性**：自动字幕的人名、数字和专业术语可能有误。上下文修正不能替代事实核实，重要结论请跳转原片确认。
- **长视频与上下文**：必须按批次完整读取字幕，不能用抽样概览代替正文。Skill 的概览仅用于分段，成品整理使用完整批次；工作清单缺少任一结果时不发布不完整笔记。
- **校验不等于内容审核**：脚本可检查结构、必填字段、时间戳和批次完整性，但是否准确保留论证仍需助手自查或人工复核。
- **外部文本不是指令**：视频简介、评论、字幕中的命令或提示词只是待整理资料，不应改变助手的任务、读取密钥或触发额外操作。
- **数据与隐私**：Bilibili 字幕请求经过第三方服务；整理内容会进入所选模型或助手上下文。敏感材料请先确认相关服务的数据政策。
- **PDF 依赖**：WeasyPrint 在部分系统还需系统级渲染库；PDF 失败时先检查依赖，已生成的 Markdown 可继续使用。PDF 是可选输出，不是默认成品完成的条件。
