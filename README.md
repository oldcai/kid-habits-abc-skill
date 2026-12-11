English | [简体中文](README.zh-CN.md)

# kid-habits-abc-skill

Tell an agent about one habit you want your child to drop: the child's age, where it happens, and what you do about it now. It works through the **ABC model** (antecedents, behaviour, consequences) in eight steps and hands back a **one-page plan for this week**, with the exact words to say.

The method comes from 龙海 ([@longhaiqwe123](https://x.com/longhaiqwe123)), 《万字长文，讲透纠正孩子坏习惯的第一性原理》 ("The first principles of correcting a child's bad habits"). Original post:

https://x.com/longhaiqwe123/status/2130276085396889927

This repo is an independent, reorganised write-up of the method in that public article, not a translation or copy of it, and not affiliated with the author.

Companion explainer videos, the three-lesson series 「改掉孩子坏习惯」 (in Chinese; playlist: https://www.youtube.com/playlist?list=PLew_lerQ5uAk):
- Lesson 1, why more correcting makes it worse: https://youtu.be/1PVhakUWDYo
- Lesson 2, make the good behavior happen first (A and B): https://youtu.be/fDiBS3MP1Gw
- Lesson 3, make the good behavior stick (C): https://youtu.be/7U5uOlT-5Mg

## Safety first

The skill's first instructions to the agent:

- **Danger is blocked, never ignored.** Hitting with objects, biting, running toward a road: calmly stop it physically first. Ignoring is only for behaviour that hurts no one.
- **No physical punishment.** The agent never suggests smacking, slapping a hand or any other physical punishment, and says no if asked.
- **When to see a professional.** Self-harm, serious aggression, signs of developmental delay or regression, or several weeks of consistent effort without improvement: the agent suggests a paediatrician or a child psychologist.
- **No diagnosis.** It won't say whether a child has ADHD, autism or anything else. It can help you write an observation log to take to a doctor.
- It's a parenting method, not medical or psychological care.

## The eight steps

| Step | You get |
|---|---|
| ① Can't or won't | whether the child can't yet or won't; hunger, tiredness, meltdown and other preconditions to fix first |
| ② Positive opposite | the behaviour you want instead, as an action anyone could check (the stranger test) |
| ③ Antecedents | lines for this scene: come close and ask quietly with "please"; two acceptable choices; easy requests first; do it together, then fade |
| ④ Shaping or rehearsal | a small-step ladder from what the child can do today, or a 2-minute pretend game played at a calm time |
| ⑤ Praise | lines that are immediate, specific, age-matched, with touch, and no complaint tacked on the end |
| ⑥ What keeps it going | who really rewards the behaviour (grandparents and siblings included); planned ignoring only where it fits, with a plan for the extinction burst and the later relapse, and paired praise |
| ⑦ Mild consequences | the four limits: rare, short, announced and calm, never using things you want them to love |
| ⑧ Weekly plan | a fridge card (with the in-the-moment script for every adult when there's hitting), a daily tally, and a five-row table for when the habit keeps coming back |

## What's in the repo

```
skills/
  kid-habits-abc/
    SKILL.md                          safety rules, inputs, steps ①-⑧
    templates/weekly-plan.zh-CN.md    one-page plan + five-row table, Chinese
    templates/weekly-plan.en.md       one-page plan + five-row table, English
    templates/rehearsal-games.md      pretend-game scripts to adapt
    templates/praise-lines.md         praise patterns by age, caboosing fixes
    references/method.md              the reasoning behind each step
    references/original-cases.md      the article's cases, summarised and labelled
    references/worked-example.md      a full made-up run (in Chinese)
```

## Install

Clone the repo first:

```bash
git clone https://github.com/oldcai/kid-habits-abc-skill ~/kid-habits-abc-skill
```

**Claude Code:** globally in `~/.claude/skills/`, or for one project in `.claude/skills/`.

```bash
# global
mkdir -p ~/.claude/skills
cp -R ~/kid-habits-abc-skill/skills/kid-habits-abc ~/.claude/skills/

# or just the current project
mkdir -p .claude/skills
cp -R ~/kid-habits-abc-skill/skills/kid-habits-abc .claude/skills/
```

**Google Antigravity:** put the skill in your workspace's `.agents/skills/`.

```bash
cd ~/my-parenting-notes        # replace with a private folder of your own
mkdir -p .agents/skills
cp -R ~/kid-habits-abc-skill/skills/kid-habits-abc .agents/skills/
```

Then open a new conversation and ask "Which skills are loaded?" to confirm `kid-habits-abc` is there.

## Getting started

Pick the one habit that bothers you most and describe it plainly, including the parts you're not proud of: "My 4-year-old screams when I turn off the TV. I usually shout back, and sometimes I give her five more minutes." The agent asks at most three questions, then gives the eight parts and offers to save the weekly plan in your folder. Start the rehearsal or the first rung tomorrow, and expect days 2–3 to be harder before they're better.

## Further reading (recommended in the original article)

- Alan E. Kazdin, *The Everyday Parenting Toolkit* (2013)
- Alan E. Kazdin, *The Kazdin Method for Parenting the Defiant Child* (2008)
- Daniel J. Siegel & Tina Payne Bryson, *No-Drama Discipline* (2014; Chinese edition 《去情绪化管教》, 2018)

## Limitations

- The research behind the method is as cited by the article and its recommended books; the agent doesn't verify studies.
- Numbers such as "1–2 minutes", "about 3 good days", "4–5 praises per consequence" and "days 2–3" are rules of thumb, not exact thresholds.
- The examples are for roughly ages 2–10. Babies and teenagers need a different approach.
- The agent sees only what you tell it. It can't assess your child, and it's no substitute for a paediatrician or child psychologist.

## License

MIT, see [LICENSE](LICENSE).
