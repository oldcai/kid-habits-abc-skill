[English](README.md) | 简体中文

# kid-habits-abc-skill

把孩子的一个坏习惯告诉 agent：孩子几岁、在什么场景下出现、你现在怎么管的。它按 **ABC 模型**（前因、行为、后果）分八步走一遍，最后交给你一页**本周计划**，连该说的原话都写好。

方法出自龙海（[@longhaiqwe123](https://x.com/longhaiqwe123)）的长文《万字长文，讲透纠正孩子坏习惯的第一性原理》，原帖：

https://x.com/longhaiqwe123/status/2130276085396889927

本仓库是对这篇公开文章方法的独立整理和重写，不是原文的翻译或转载，和原作者没有关联。

配套讲解视频，系列「改掉孩子坏习惯」共 3 节课（播放列表：https://www.youtube.com/playlist?list=PLew_lerQ5uAk）：
- 第 1 节课 为什么越管越糟：https://youtu.be/1PVhakUWDYo
- 第 2 节课 让好行为先发生（A 和 B）：https://youtu.be/fDiBS3MP1Gw
- 第 3 节课 让好行为留下来（C）：https://youtu.be/7U5uOlT-5Mg

## 安全放在最前面

skill 给 agent 的第一段指令：

- **危险行为先挡住，绝不忽略。** 拿东西打人、咬人、往马路上冲：先平静地用手挡住。忽略只用于不伤人的小行为。
- **不体罚。** agent 不建议打手心、拍屁股或任何体罚；你问了，它会明确说不。
- **什么时候找专业人员。** 出现自伤、严重攻击、发育落后或倒退的迹象，或者坚持几周仍没改善，agent 会建议看儿科医生或儿童心理专业人员。
- **不做诊断。** 它不会判断孩子是不是多动症、自闭症或其他问题；可以帮你写一份观察记录带去看医生。
- 这是一套养育方法，不是医疗或心理治疗。

## 八步

| 步 | 产出 |
|---|---|
| ① 不能还是不想 | 孩子是还做不到还是不想做；饿、困、正在崩溃等要先解决的前提 |
| ② 正向对立行为 | 你希望他改成做什么，写成谁都能判断的具体动作（陌生人测试） |
| ③ 前因 | 这个场景里的原话：走近、轻声、加「请」；两个都能接受的选择；先来几个轻松的小请求；先陪着做，再慢慢退出 |
| ④ 塑造或演练 | 从孩子今天就做得到的一小步起的阶梯，或者平静时玩的 2 分钟假装游戏 |
| ⑤ 表扬 | 马上、具体、按年龄、带肢体接触，夸完不拖尾巴 |
| ⑥ 是什么在维持它 | 先查谁在强化这个行为（包括老人、兄弟姐妹）；有计划的忽略只在适用时用，写好消退爆发和之后反复的预案，配对表扬 |
| ⑦ 温和后果 | 四条边界：少用、短、提前说好平静执行、别把读书、写字、陪伴这类想让孩子爱上的事变成惩罚 |
| ⑧ 本周计划 | 一张冰箱卡（有打人时附上所有大人统一的现场做法）、每日记录，加一张习惯反复出现时用的 5 行排查表 |

## 仓库里有什么

```
skills/
  kid-habits-abc/
    SKILL.md                          安全规则、输入、①–⑧ 八步
    templates/weekly-plan.zh-CN.md    一页本周计划 + 5 行排查表，中文
    templates/weekly-plan.en.md       一页本周计划 + 5 行排查表，英文
    templates/rehearsal-games.md      可改编的演练游戏脚本
    templates/praise-lines.md         按年龄的表扬句式、拖尾巴怎么改
    references/method.md              每一步背后的道理
    references/original-cases.md      原文案例摘要（已标注）
    references/worked-example.md      一个完整的虚构示例（中文）
```

## 安装

先把仓库克隆到本机：

```bash
git clone https://github.com/oldcai/kid-habits-abc-skill ~/kid-habits-abc-skill
```

**Claude Code**：全局放 `~/.claude/skills/`，或只给某个项目放 `.claude/skills/`。

```bash
# 全局
mkdir -p ~/.claude/skills
cp -R ~/kid-habits-abc-skill/skills/kid-habits-abc ~/.claude/skills/

# 或只给当前项目
mkdir -p .claude/skills
cp -R ~/kid-habits-abc-skill/skills/kid-habits-abc .claude/skills/
```

**Google Antigravity**：放进工作目录的 `.agents/skills/`。

```bash
cd ~/my-parenting-notes        # 换成你自己的私人文件夹
mkdir -p .agents/skills
cp -R ~/kid-habits-abc-skill/skills/kid-habits-abc .agents/skills/
```

装好后新开一个对话，问一句「当前加载了哪些 skills？」，确认 `kid-habits-abc` 在。

## 怎么开始

挑一个最让你头疼的习惯，照实说，包括自己做得不太好的地方：「我女儿 4 岁，一关电视就尖叫。我一般会吼回去，有时候再让她看五分钟。」agent 最多问三个问题，然后给出八部分，并问你要不要把本周计划存到你的文件夹里。明天就开始第一级阶梯或第一次演练，做好第 2–3 天更难一点的准备。

## 延伸阅读（原文推荐书目）

- Alan E. Kazdin，《The Everyday Parenting Toolkit》（2013）
- Alan E. Kazdin，《The Kazdin Method for Parenting the Defiant Child》（2008）
- Daniel J. Siegel & Tina Payne Bryson，《去情绪化管教》（英文原版 *No-Drama Discipline*，2014；中文版 2018）

## 局限

- 方法背后的研究以原文和推荐书目的引用为准，agent 不核实具体研究。
- 「1–2 分钟」「做稳约 3 天」「表扬是后果的 4–5 倍」「第 2–3 天」这些数字是经验参考，不是精确门槛。
- 例子适合大约 2–10 岁的孩子；婴儿和青春期孩子需要另外的做法。
- agent 只知道你告诉它的情况，不能评估你的孩子，也代替不了儿科医生或儿童心理专业人员。

## License

MIT，见 [LICENSE](LICENSE)。
