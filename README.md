# agent-skills

Practical skills for AI agents, distilled from real daily work — not demos.
Each skill is a playbook an agent (Muse, Codex, Claude, or any agent that
reads Markdown instructions) can follow to finish a job reliably and report
verified results instead of guesses.

[中文说明](#中文说明)

## Skills

| Skill | What it does |
| --- | --- |
| [muse-digital-human](skills/muse-digital-human/SKILL.md) | End-to-end workflow for multi-segment talking-head (digital human) videos: verbatim script checks, first/last-frame anchoring, frame-level consistency QC, seam verification, and region-based Lab color matching. Ships with a zero-dependency Python QC/compositing script (ffmpeg only). |
| [verify-free-tier-before-signup](skills/verify-free-tier-before-signup/SKILL.md) | Verify the usable credit, eligibility gates, control method, and live account state of a free tier, trial, or promotional cloud offer before recommending signup or promising the resource. |
| [preflight-unattended-web-action](skills/preflight-unattended-web-action/SKILL.md) | Prove site approval, login, and session persistence in the scheduled context before promising a timed web action will run while the user is away. |
| [recover-undelivered-digital-purchase](skills/recover-undelivered-digital-purchase/SKILL.md) | Recover a paid digital purchase that never arrived: label every identifier from its source document, draft paste-ready complaint copy, and escalate on the exact transaction. |

## How to use

Copy a skill folder into your agent's skills directory, or point your agent at
the `SKILL.md` file and ask it to follow the playbook for the task at hand.
Skills are plain Markdown (plus one Python script); there is nothing to build
and no API key is required.

## Principles

- **Verify, don't assume.** A submitted form is not a success; a headline
  credit is not usable credit. Every skill separates what was proven from
  what was merely claimed.
- **Fail visibly.** When a step is blocked, the report names the exact step
  and what would unblock it.
- **Real workflows only.** Every skill here earned its place by being used
  repeatedly in production-like daily tasks, and gets updated when it fails.

## Contributing

Issues and pull requests are welcome — especially failure reports from real
runs, which are how these playbooks improve. See
[CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)

---

## 中文说明

从真实日常工作里沉淀的 AI Agent Skills 合集，不是演示稿。每个 skill 都是一份
可执行的操作手册，Agent（Muse、Codex、Claude 等能读 Markdown 指令的 Agent）
照着做就能把事情做完，并汇报可验证的结果，而不是猜测。

- **muse-digital-human**：多段单人数字人口播视频端到端工作流，含逐字台词校验、
  首尾帧同图锚定、抽帧一致性检查、接缝核验与区域 Lab 调色合成，附零第三方依赖的
  Python 质检脚本（仅需 ffmpeg）。
- **verify-free-tier-before-signup**：注册免费额度/试用/云厂商活动前，先核实
  真正能用的额度、资格门槛、操控方式和账号实时状态，再决定是否推荐注册。
- **preflight-unattended-web-action**：承诺定时网页任务能无人值守运行前，先在
  定时任务的真实上下文里验证批准、登录和会话持久性。
- **recover-undelivered-digital-purchase**：付了钱但数字商品没到货时，如何
  按单据标注每个编号、写可直接粘贴的投诉文案、并对准具体交易升级维权。

使用方法：把 skill 文件夹复制到你的 Agent 的 skills 目录，或直接让 Agent
读取对应的 `SKILL.md` 并按手册执行。无需构建，无需 API Key。
