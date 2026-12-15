# Personal Growth Skills

**用八个 Codex 技能练习做决定。** 从界定问题、理解生意、设计方案，到带团队、验证机会和回看判断，每个技能都可以单独使用。

[English quick start](README.en.md) · [一题八练](examples/print-studio.md) · [安装](#安装) · [使用边界](#使用边界)

`pg` 是 **Personal Growth** 的缩写。技能内容为中文，目录名与调用名一致。

## 先试一道题

> 一家社区版画工坊的周日课总是很快约满，上课时却常有空位。下个月只够试一次改动。你会先增加场次、调整预约方式，还是暂缓投入？

想自己先判断，可以把题目和这句话一起发给 Codex。

```text
$pg-personal-development 请用这道题训练我。第一轮只问我准备怎么做，
不要透露推荐选项。等我回答，再给一条可能推翻我判断的新信息。
```

如果今天就需要建议，换一种问法。

```text
$pg-project-framing 我只能投入半天做验证。请给出两种解释，
指出最值得先查的一项事实，并说明不同结果会让我怎样改选。
```

还没安装？打开[题目与练习](examples/print-studio.md)，可以直接在纸上作答。所有案例均为虚构。

## 选一个技能开始

| 此刻想解决的问题 | 技能 | 你会得到什么 |
| --- | --- | --- |
| 怎样做一次独立判断？ | [pg-personal-development](skills/pg-personal-development/SKILL.md) | 分轮练习、反证与反馈 |
| 应该先解决哪个问题？ | [pg-project-framing](skills/pg-project-framing/SKILL.md) | 可选方案与改判条件 |
| 这门生意靠什么赚钱？ | [pg-business-consulting](skills/pg-business-consulting/SKILL.md) | 一笔交易的拆解与投入取舍 |
| 用户真的需要这个功能吗？ | [pg-product-chain-review](skills/pg-product-chain-review/SKILL.md) | 最小试验与可观察的验收任务 |
| 哪种设计能扛住关键故障？ | [pg-technical-design-review](skills/pg-technical-design-review/SKILL.md) | 替代方案、故障推演与验证计划 |
| 我离开后团队接得住吗？ | [pg-organization-leadership](skills/pg-organization-leadership/SKILL.md) | 授权边界、反对意见与交接演练 |
| 有人愿意付钱吗？ | [pg-business-building](skills/pg-business-building/SKILL.md) | 报价假设、单位经济性与退出条件 |
| 这次结果能教会我什么？ | [pg-project-retrospective](skills/pg-project-retrospective/SKILL.md) | 证据、例外与下一次验证动作 |

## 安装

每个目录内只有 `SKILL.md` 与 `agents/openai.yaml`。可以下载仓库 ZIP，解压后将需要的 `skills/pg-*` 目录复制到个人技能目录 `~/.agents/skills/`。保留每个技能的文件夹层级。若已有同名目录，先核对差异。

在 macOS 或 Linux 上，也可以用下面的命令安装全部八项。已有同名目录会跳过。

```sh
git clone https://github.com/MJR0122/personal-growth-skills.git
cd personal-growth-skills
mkdir -p "$HOME/.agents/skills"
for src in skills/pg-*; do
  dest="$HOME/.agents/skills/${src##*/}"
  if [ -e "$dest" ] || [ -L "$dest" ]; then
    printf 'Skip existing %s\n' "$dest"
  else
    cp -R "$src" "$dest"
  fi
done
```

安装后在新会话中输入 `$pg-` 查找技能。若未显示，检查路径是否形如 `~/.agents/skills/pg-project-framing/SKILL.md`，再重启 Codex。只想试一项时，手动复制对应文件夹即可。

## 使用边界

- 这是一组可读的提示指令。它们默认只用当前对话提供的信息，不附带执行脚本、遥测、账户或历史数据库。
- 指令不能代替宿主的权限控制。对话是否被处理或保存取决于所用服务和设置。请使用自拟或获准的材料，避免粘贴身份、凭据和内部数据。
- 模拟练习不能证明真实用户采用、付费意愿或个人履历。需要判断实际结果时，保留证据和未验证项。
- 如需反馈问题，请用虚构输入、预期行为与实际差异说明。公开讨论中不要粘贴真实工作记录。
