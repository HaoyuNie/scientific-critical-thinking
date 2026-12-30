# Scientific Critical Thinking

[**下载完整安装包 · Download ZIP**](https://github.com/HaoyuNie/scientific-critical-thinking/raw/refs/heads/main/scientific-critical-thinking.zip)　·　[中文原理](./PHILOSOPHY.md#中文)　·　[English guide](./PHILOSOPHY.md#english)　·　[双语 PDF](./Guide.pdf)　·　[安装 · Install](#install)

**先给结论，受到质疑时复核双方依据，再决定是否改判。** 这个 Skill 帮助 ChatGPT 和 Codex 审查证据、检验假设，直接指出会影响结论的问题。

> 所有人都先用界面 A，再用 B，第二次平均快了 20 秒。能说 B 节省了 20 秒吗？

还不能。第二次确实更快，但练习也可能带来改善。[八项原则](./PHILOSOPHY.md#中文)用这个例子说明什么证据足以改变判断。

**为什么只有文字也能工作？** 模型选用这个 Skill 后，会读取 [SKILL.md](./SKILL.md) 里的指令。它能引导模型复核推理，不能保证每次都判断正确。这份 Skill 不需要运行脚本。

## Install

下载页首的安装包即可。解压后打开 `Guide.pdf` 阅读中英双语说明。只需选择适合自己的一种使用方式。

- **[Codex](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)**　将解压后含有 `SKILL.md` 的整个 `scientific-critical-thinking` 文件夹放进用户主目录下的 `.agents/skills/`。输入 `$scientific-critical-thinking` 调用。如果没有显示，重启 Codex。
- **[ChatGPT](https://help.openai.com/zh-hans-cn/articles/20001066-skills-in-chatgpt)**　如果有上传入口，打开 **Plugins → Skills → Add → Upload from your computer**，选择页首下载的原始 ZIP。上传选项取决于账号和工作区设置。
- **没有上传入口时**　可将 [ChatGPT-ZH.txt](./ChatGPT-ZH.txt) 的内容加入 **设置 → 个性化 → [自定义指令](https://help.openai.com/zh-hans-cn/articles/8096356-chatgpt-custom-instructions)**。这种方式会影响其他对话，使用前请保留自己的原有指令。

## English

**Lead with the conclusion. When challenged, check both arguments and let the evidence decide whether to revise.** This skill gives ChatGPT and Codex written instructions for evaluating claims, research designs and decisions. It requires no scripts. Read the [eight principles](./PHILOSOPHY.md#english) or open the [PDF on page 4](./Guide.pdf#page=4).

- **Codex** — Unzip the package linked at the top. Copy the folder containing `SKILL.md` to `~/.agents/skills/scientific-critical-thinking/` so that `SKILL.md` sits directly inside it. Invoke with `$scientific-critical-thinking`. Restart Codex if needed.
- **ChatGPT** — Where skill uploads are enabled, select **Plugins → Skills → Add → Upload from your computer** and choose the ZIP linked at the top. The package also includes optional custom instructions in Chinese.

### Try it

> Two groups each have 20 observations. Their means are 10 and 14. Is the combined mean 13?

The combined mean is **12**. If the second group actually has 60 observations, the weighted mean becomes **13**. The different sample size changes the answer. Repeating the claim alone does not.
