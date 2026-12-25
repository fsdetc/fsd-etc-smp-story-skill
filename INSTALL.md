# Install

Checked against official documentation on 2026-12-26 (sources at the bottom of the detailed guide in the research). Menu names can change; if a menu differs, follow your app's current labels. We do not claim one-click install anywhere — each route below was checked against official docs, and the Claude skill zip structure follows Anthropic's documented format.

## Download
Get the packages from the GitHub Release v1.0.0:
- https://github.com/fsdetc/fsd-etc-smp-story-skill/releases/download/v1.0.0/smp-story-master.zip
- https://github.com/fsdetc/fsd-etc-smp-story-skill/releases/download/v1.0.0/title-description.zip

## Claude app
1. Open Claude. In the desktop app sidebar open **Customize → Skills** (if you see **Plugins**, open that). On the web, open your skills page.
2. Choose **Add → Upload skill** (or **Upload plugin** / **+ → Create skill → Upload a skill**, depending on layout).
3. Select `smp-story-master.zip` and upload.
4. Turn the skill on in the skill list.
5. Test: ask for a Minecraft SMP story idea.
Note: on Team/Enterprise plans an admin may need to allow skills/uploads.

## Claude Code
Copy the `smp-story-master` folder into `~/.claude/skills/` (all projects) or `.claude/skills/` in your project, then type `/smp-story-master` or ask for an SMP story.

## ChatGPT
Honest status as of 2026-12-26: custom GPTs were retired (standard retirement 11 December 2026) and personal accounts cannot create new GPTs; the new route is Plugins via Plugin Creator, and the plugin ZIP format was not confirmed in official docs, so we did not invent one. Use the instructions and knowledge files in the release package `chatgpt-instructions.zip`, or paste `skills/smp-story-master/SKILL.md` into a chat as instructions.

## Other AI tools
Paste the contents of `skills/smp-story-master/SKILL.md` (and `references/beat-sheet.md`) as system/custom instructions, or attach them as knowledge files where the tool supports that.

## Sources checked 2026-12-26
- Anthropic: https://claude.com/docs/skills/how-to
- OpenAI: https://help.openai.com/en/articles/20001256-plugins-in-chatgpt
- OpenAI: https://help.openai.com/en/articles/8798878-sharing-and-publishing-gpts
