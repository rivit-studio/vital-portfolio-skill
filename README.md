# vital-portfolio-skill

5-point portfolio structure based on tips from Vitor Amaral.

This repo holds `portfolio-case-study`, a Claude skill that builds or reviews a product design portfolio case study. It holds the work to five checks and never invents results: when a fact is missing, it asks.

**Status:** first draft. The skill's structure is validated, and it has had one trial review on a live portfolio. It has not been tested in fresh sessions yet. Run the [test prompts](#test-it) and adjust `checks.md` to your own bar.

## What it does

| Mode | Starts from | Hands back |
| --- | --- | --- |
| Review | A written case study or portfolio page | A verdict, a scorecard, the three fixes that matter most, and open questions |
| Build | Notes, screenshots, a repo or a shipped project | A drafted case study, then the same four parts as an assessment of the draft |

The five checks:

1. **Whole story.** How the problem was found, how the direction was shaped, who was pulled in, which decisions were made, what shipped.
2. **Simplicity.** A reader gets the point from a quick skim, and every section earns its place.
3. **Visible thinking.** Each key decision shows the options, the choice, the reason and the trade-off.
4. **Details.** Craft beyond the design system's defaults, in the work and in the case study itself.
5. **Own project.** At least one project conceived, built and shipped by the person, with a live link.

## What's in this repo

```text
vital-portfolio-skill/
├── README.md
├── portfolio-case-study-skill-framework.md   the design notes the skill was built from
└── portfolio-case-study/                     the skill itself: this folder is what you install
    ├── SKILL.md       the two modes, the steps, the output format
    ├── checks.md      the five checks: pass conditions, questions, red flags
    └── template.md    the case study structure for build mode
```

## Install in Claude Code

Get the repo first:

```bash
git clone https://github.com/rivit-studio/vital-portfolio-skill.git
```

**For all your projects.** Copy the skill folder into your personal skills folder:

```bash
mkdir -p ~/.claude/skills
cp -r vital-portfolio-skill/portfolio-case-study ~/.claude/skills/
```

On Windows, copy the `portfolio-case-study` folder into the `.claude\skills` folder in your home folder, and create that folder if it isn't there.

**For one project, shared with everyone who works in it.** From the root of that project's repo, copy the folder into `.claude/skills/` and commit it:

```bash
mkdir -p .claude/skills
cp -r /path/to/vital-portfolio-skill/portfolio-case-study .claude/skills/
git add .claude/skills/portfolio-case-study
git commit -m "Add portfolio-case-study skill"
```

**Check that it loaded.** Start Claude Code and type `/portfolio-case-study`, or ask "What skills are available?". If the skill doesn't appear, run `/reload-skills`.

**Update it.** Pull this repo and copy the folder again over the old one.

A skill in `~/.claude/skills/` stays on that machine. Cloud sessions and Cowork don't read that folder, so for those either upload the skill to your Claude account (next section) or commit it to the project's `.claude/skills/`.

## Upload to Claude

This makes the skill available in the Claude apps on the web, desktop and phone.

1. Zip the skill folder. The zip has to hold one folder, named after the skill, with `SKILL.md` directly inside it:

   ```bash
   cd vital-portfolio-skill
   zip -r portfolio-case-study.zip portfolio-case-study
   ```

   On Windows or in Finder, right-click the `portfolio-case-study` folder and compress it. Compress the folder itself, not the files inside it.

2. In Claude on the web or desktop, open **Plugins** (claude.ai/plugins), choose **Add**, then **Upload plugin**, and pick `portfolio-case-study.zip`. If your sidebar says **Customize** instead, use **Customize**, then **Skills**, then **Upload skill**.

3. Make sure the skill is enabled. On individual plans, code execution and file creation also has to be on, under **Settings**, then **Capabilities**. On Team and Enterprise plans, an owner may need to allow members to add skills.

To update it later, open the skill's three-dot menu and choose **Upload new version**, where offered, with a fresh zip.

A skill uploaded to your account also reaches Claude Code sessions in the terminal that are signed in with the same Claude account (Claude Code v2.1.273 or later). It doesn't work the other way round: a skill installed only in Claude Code doesn't reach your account.

The labels in the app change from time to time. If these steps don't match what you see, check [Create custom skills](https://claude.com/docs/skills/how-to) in the Claude docs.

## Use it

Ask in plain words, and Claude loads the skill when the request matches:

- "Here's my checkout redesign case study in docs/checkout.md. Be harsh. What's missing?"
- "I shipped a notification settings rework last quarter. Notes are in notes/notifs.md. Turn them into a case study."
- "Write a case study for my habit tracker side project."

Or call it by name. In Claude Code, anything typed after the command is passed to the skill:

```text
/portfolio-case-study docs/checkout.md
```

In the Claude apps, type `/` and pick the skill, or name it in your request.

Every run hands back the same four parts in the same order: a one-sentence verdict, a scorecard that rates each check Strong, Partial, Missing or Not assessed with a line of evidence, the top three fixes, and the open questions only you can answer. Build mode puts the drafted case study first.

Point it at a whole portfolio and it reads every case study, scores one in full, and adds the patterns it found across the rest.

## Test it

Run each prompt in a fresh session with the skill on, then again with it off, and compare the two results.

| Prompt | Skill loads | A good result |
| --- | --- | --- |
| "Here's my checkout redesign case study in docs/checkout.md. Be harsh. What's missing?" | Yes, review mode | A scorecard on all five checks that names the missing story beats and invents nothing |
| "I shipped a notification settings rework last quarter. Notes are in notes/notifs.md. Turn them into a case study." | Yes, build mode | Asks what happened after launch before writing, then drafts to the template |
| "Write a case study for my habit tracker side project." | Yes, build mode | Interviews for the story instead of making one up |
| "Tidy up the README for my habit tracker." | No | The skill stays out of it |
| "Update my CV with my last two roles." | No | The skill stays out of it |

If the skill fails to load on the first three, add the words people would say to the `description` in `SKILL.md`. If it loads on the last two, make the description narrower.

## Make it yours

- **Your own bar.** The five checks are general. Edit `portfolio-case-study/checks.md` to add what your target roles or companies look for.
- **Your voice.** To make build-mode drafts sound like you, add two or three samples of your writing as a file in the skill folder, and tell `SKILL.md` when to read it.
- **On command only.** In Claude Code, adding `disable-model-invocation: true` to the frontmatter of `SKILL.md` stops Claude loading the skill unless you type the command.
- **Keep the frontmatter portable.** `SKILL.md` uses only `name` and `description`, so the same folder works in Claude Code and uploads to Claude. Fields that only Claude Code knows, such as `disable-model-invocation` or `argument-hint`, make the upload fail. Add them only to a copy you keep in Claude Code.

After any edit, copy the folder into your skills folder again, or upload a new version.

## Working on this repo

`prod` is the released version. `dev` is the base for new work: branch off `dev`, and open pull requests into `dev`.

## Credits and references

The five checks are based on Vitor Amaral's portfolio tips in "Product Design in 2027", his interview with Tom Scott in the Verified Insider newsletter (22 December 2026). The pass conditions, questions and red flags are this repo's own reading of those tips.

- [Claude Code skills documentation](https://code.claude.com/docs/en/skills)
- [Create custom skills](https://claude.com/docs/skills/how-to)
