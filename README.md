# Kling AI skill

A Kling AI production guide for Claude Code. It covers Kling 4.0 (the skill's default model:
3-30 second clips, up to 10 keyframes, Omni-Ref, native stereo audio, 4K for members, Flash
tier) and the 3.0 series, used when one job needs both a character element and a start frame,
or a shot with no audio track. It explains model choice, prompt writing, start and end frames,
multi-shot storyboards, cinematic transitions and the Element Library.

The Kling 4.0 guide (`skills/kling-ai-master/references/kling-4-guide.md`) tags each claim with
its source: Kling's official pages, a measurement on the Kling MCP server, a community report, or none (unverified).

The skill loads when you mention Kling or ask for a video prompt.

## Install

In Claude Code:

```
/plugin marketplace add denizpan/kling-ai-skill
/plugin install kling-ai-skill@kling-ai-skill
```

## Customise for your project

The skill holds platform knowledge and general technique. It knows nothing about your brand,
your characters or your budget. Put those in the `CLAUDE.md` file at the root of your project
(or in a project skill of your own); they are layered on top of this guide and win on conflict.
Copy this block and fill it in:

```markdown
## Video rules for this project (Kling)

- Look: <for example: 3D animation, soft daylight, never photorealistic>
- Characters: <name, Element Library name, what must never change>
- Camera: <moves you want, moves you never want>
- Audio: <dialogue language, music policy, characters who never speak>
- Format: <aspect ratio, clip length, resolution for drafts and for finals>
- Budget: <who approves paid jobs, credit ceiling per test>
```

Kling changes often. The web research dates from 2026-10-18, and the parameters of the official
Kling MCP server were checked again on 2026-12-04. The skill works without the Kling MCP server;
with it, Claude can read the live parameters through the server's `who_am_i` tool before a job.
For anything expensive, trust the Kling app or a fresh `who_am_i` call over this guide.

This is an independent guide. It is not affiliated with or endorsed by Kling AI.

## Related

- [elevenlabs-skill](https://github.com/denizpan/elevenlabs-skill): ElevenLabs guide
- [translation-bible](https://github.com/denizpan/translation-bible): professional translation and natural writing standards
- [turkce-dil-uzmanlari](https://github.com/denizpan/turkce-dil-uzmanlari): Turkish and English language experts
- [denetci-ajani](https://github.com/denizpan/denetci-ajani): an independent auditor agent that checks work before it is called done (in Turkish)
- [chatgpt-claude-bridge](https://github.com/denizpan/chatgpt-claude-bridge): a local mailbox that lets Claude Code and Codex leave each other messages
- [voiceover-quality-gate](https://github.com/denizpan/voiceover-quality-gate): checks generated narration before it is published
- [public-release-audit](https://github.com/denizpan/public-release-audit): audits a private skill, plugin or repository before it is published
- [picture-book-kit](https://github.com/denizpan/picture-book-kit): writes the text of a children's picture book and builds a fixed-layout EPUB 3 from finished page images
- [kids-content-review-board](https://github.com/denizpan/kids-content-review-board): AI readers for children's stories and texts, and a safety and privacy check for the pages and apps that carry them

## Licence

MIT. See `LICENSE`.

---

Kling AI video rehberi (İngilizce). Kling adını andığında ya da video istemi istediğinde
yüklenir. Kendi projene uyarlamak için "Customise for your project" bölümündeki bloğu projenin
kökündeki `CLAUDE.md` dosyasına kopyalayıp doldur: görsel dil, karakterler, kamera, ses, biçim
ve bütçe kuralları.
