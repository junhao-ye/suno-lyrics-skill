# Suno Lyrics Sources

## Source inventory

Reviewed 2026-12-13. The product links describe available workflows, not guarantees about a generation. The four numbered labels are a package convention.

| Source | Confidence and use | Boundary |
|---|---|---|
| [Agent Skills specification](https://agentskills.io/specification) | High, primary: frontmatter, skill folder name, optional license and relative references. | The repository name is not the installed skill name. |
| [Custom lyrics](https://help.suno.com/en/articles/2415873) and [Custom Mode](https://help.suno.com/en/articles/3726721) | High, official: user lyrics, Instrumental, styles and title. | Do not assume identical controls across devices. |
| [Exclude](https://help.suno.com/en/articles/3161921) and [Vocal Gender](https://help.suno.com/en/articles/10153473) | High, official: omit unwanted sounds and align voice cues with available settings. | Not hard filters. Keep UI advice outside prompt values. |
| [Reuse Prompt](https://help.suno.com/en/articles/2417409) and [Extend](https://help.suno.com/en/articles/2409601) | High, official: new versions versus a continuation from a chosen point. | Neither guarantees an exact vocal take. |
| [Edit Lyrics](https://help.suno.com/en/articles/15021953) and [Song Editor](https://help.suno.com/en/articles/6141505) | High, official: lyric-led regeneration versus editing a selected region. | Music can change; do not assume every control is available. |
| [Personas](https://help.suno.com/en/articles/3484161) and [My Taste](https://help.suno.com/en/articles/11362561) | High, official: optional sources of style information. | Check actual settings before attributing a mismatch to them. |
| [ReMi announcement](https://suno.com/blog/v4) | High for the original workflow, historical for availability. | Offer a portable brief even if the named option is absent. |
| Repository baseline `24265c0`: `SKILL.md`, `SPEC.md` and `references/` | High for the existing output contract; heuristic for tags, BPM and writing advice. | Preserve existing labels and adapt recipes to the brief. |
| [Original examples](references/examples.md) and [manual replays](SPEC.md#validation) | Synthetic cases informed by multilingual revision patterns. | No private lyrics, audio or claims of user approval. |

## Decisions and coverage

- **Adopted:** a reference-backed lyric generator with lightweight routing. Keep shared decisions in `SKILL.md` and optional craft, tags, examples and repairs in the existing five references. A single inline guide would load unrelated recipes on small edits.
- **Narrowed:** full-version requests and isolated rewrites have different output scopes. Keep the requested voice, emotional range and protected text without treating an earlier genre as permanent.
- **Rejected:** mandatory app automation, account access and model-specific tag promises. Text generation needs no API or provider-specific agent features.

| Coverage | Evidence | Check |
|---|---|---|
| Core and follow-ups | Full Mandarin, English and Japanese examples | Compare scene, hook meaning, vocal cues and all four fields. |
| Edge and repair | Style-only correction, instrumental example and troubleshooting matrix | Check explicit limits, stale cues and edit scope. |
| Negative and recovery | Trigger pairs below and missing-source case in `SPEC.md` | Reject an unrelated translation; ask for a missing draft. |
| Version variance | Official workflow notes above | Keep app-specific controls conditional. |

## Description test set

Should trigger:
- "幫我寫一首 Suno 歌，主題是搬家。"
- "Give me just the Style of Music and Exclude Styles for a Suno jazz trio."
- "Suno のインスト曲に歌声が入る。プロンプトを直して。"
- "Write a ReMi lyric brief for a morning commute."
- "Suno Extend: add a bridge and an outro after this chorus."
- "Suno keeps choosing the wrong voice. Help me revise the prompt."
- With a full Suno draft: "改成日文版，保留原本的女聲。"
- With a Suno draft: "只改副歌，其他不要動。"

Should not trigger:
- "把這份說明書改成日文版。"
- "Explain the harmony in a city pop chorus."
- "幫我把人聲混音。"
- "查詢 Suno 會員價格。"
- "Make a cover image for my Suno track."
- "Rewrite this paragraph in a warmer style."

## Change log and gaps

- 2026-12-13: Replaced an ambiguous rewrite default with field and section limits, added multilingual version examples, and separated text edits from Suno workflows. Removed dated product notes from the runtime prompt.
- Official docs cover the relevant controls. More tag lists would not establish sung quality. Next evidence: permission-cleared paired drafts and listening feedback on pronunciation, hook retention and unwanted vocals.
- No user-approved holdout corpus or live audio benchmark. Recheck Suno Help if UI names or availability change.
