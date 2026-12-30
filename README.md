# Scientific Critical Thinking

A compact skill for ChatGPT and Codex that leads with the answer, checks the evidence and revises conclusions when the reasons change.

[Download the skill package](./scientific-critical-thinking.zip) · [Read the instructions](./SKILL.md) · [Reasoning guide](./PHILOSOPHY.md) · [中文原理说明](./PHILOSOPHY.md#中文)

## Use it

- **ChatGPT** — If your workspace supports skill uploads, open Plugins → Skills → Add → Upload from your computer and select `scientific-critical-thinking.zip`.
- **Codex** — Extract the ZIP into `~/.agents/skills/` so that `scientific-critical-thinking/SKILL.md` sits inside it. Invoke the skill with `$scientific-critical-thinking`.

## Example

> Two groups each have 20 observations. Their means are 10 and 14. Is the combined mean 13?

The combined mean is **12**. If the second group actually has 60 observations, the weighted mean becomes **13**. The different sample size changes the answer. Repeating the claim alone does not.

## Principles

If everyone tries interface A first and B second, did B make them faster or did practice help? The [reasoning guide](./PHILOSOPHY.md) uses this example to explain all eight principles and when a conclusion should change.
