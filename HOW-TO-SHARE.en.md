# How to send this 侠客 Skill to a friend

This is **Version 2**: your friend gives the skill to their own AI, which then uses what it already knows about them. Nothing is uploaded to this website. There is no photo test.

## How they use it

1. Send them `SKILL.md` (Chinese) or `SKILL.en.md` (English). One file is enough; the library is at the end.
2. They give it to their AI in any of these ways:
   - **Skills folder**: drop it into the skills directory used by Claude Code, Cursor, Codex, or a similar tool (often `.agents/skills/knight/SKILL.md` in a project, or the path in that product’s docs). Keep the filename `SKILL.md` if the tool expects that.
   - **Paste**: paste the whole file into the chat as standing instructions or the first message.
   - **Custom GPT / project instructions**: put the full text in the instructions field.
3. Then they say:

> 根据我过去跟你的了解，你认为我最像哪一个侠客？

or, in English:

> Based on what you already know about me, which 侠客 / knight am I most like?

If the AI does not know them yet, it should ask a few questions about their choices rather than inventing a story.

## Notes

- Default matches: the four modern knights already on kokiai.net, plus Zhu Jia, Ju Meng, Lu Zhonglian, Ji Bu, Lu Xun, Mark Twain, and Charlie Chaplin. Guo Jie is archive-only and is not a default “closest role model.”
- The match is about actions and choices, not “you are so-and-so.”
- Friends should not be asked to upload private material to kokiai.net.
