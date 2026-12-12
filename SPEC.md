# Suno Lyrics Specification

## Intent

`suno-lyrics` helps agents create paste-ready Suno custom mode inputs with strong lyrics, controlled song structure, style prompts, excludes, and titles. It should behave like a practical music prompt and lyric writing assistant, not a loose encyclopedia of tags.

## Scope

In scope:
- New Suno lyric generation.
- Suno custom mode prompt fields.
- Song structure tags, ad-libs, style prompts, excludes, and titles.
- Prompt troubleshooting after a poor generation.
- Full-song adaptations across languages and genres, targeted revisions and continuations.
- Instrumental prompts and vocal-exclusion guidance.
- Text guidance for in-app lyric drafting, new versions and edits when relevant.

Out of scope:
- Copying existing copyrighted lyrics.
- Producing a living artist imitation by name.
- Guaranteeing Suno will obey every tag or exclude.
- Audio editing, stem extraction, publishing, licensing, or account operations.

## Users And Trigger Context

- Primary users: creators making AI-generated songs in Suno.
- Trigger on an explicit Suno writing or revision task or an in-context follow-up. See [trigger cases](SOURCES.md#description-test-set).
- Do not infer a Suno request from a generic translation, genre name, account question or audio production task.

## Runtime Contract

- Identify the active draft, requested changes and output scope. Do not carry details into an unrelated song.
- Full vocal versions keep the ordered `Lyrics`, `Style of Music`, `Exclude Styles` and `Title` contract. These are package labels, not a guarantee of identical UI wording.
- Partial answers contain the requested values only. Full instrumentals omit lyrics, exclude vocals and separate the setup note from the fields.
- Preserve explicit locks and compatible constraints across turns. Keep new lyrics original, singable and faithful to the requested language and emotional range.
- Expected bundled files loaded at runtime: only the references needed for the requested branch.

## Source And Evidence Model

Authoritative sources:
- Official Suno help articles about Custom mode, custom lyrics, instrumental mode, Reuse Prompt, and Style fields.
- Official product guidance on Exclude, vocals and editing. Treat older feature announcements as historical unless reconfirmed.

Useful improvement sources:
- accepted user outputs.
- failed Suno generations and the prompt that caused them.
- community heuristics that survive repeated use, stored as probabilistic guidance.

Data that must not be stored:
- unpublished client lyrics unless explicitly intended as examples.
- private release plans, names, or campaign details.
- copied lyrics from existing songs.

## Reference Architecture

- `SKILL.md` contains trigger description, workflow, output contract, routing, and quality gate.
- `references/structure-tags.md` contains section tags and performance notation.
- `references/lyric-craft.md` contains lyric writing and revision guidance.
- `references/style-prompts.md` contains Style of Music and Exclude Styles guidance.
- `references/troubleshooting.md` contains Suno failure diagnosis.
- `references/examples.md` contains compact transformed examples.
- `scripts/` and `assets/` are not currently used.

## Validation

Validate the installed folder named `suno-lyrics`. Check frontmatter, direct links to each reference, relative paths and pasteable examples. The repository slug differs from the skill name.

| Manual replay | Acceptance criteria |
|---|---|
| Full song, then two language and genre changes | All four fields on each turn. Preserve the scene, vocal brief and emotional limit. Replace stale tags and update the hook, style and title together. |
| Style only, then chorus only | Return field 2, then field 1 with the chorus only. A new genre is not a language instruction. |
| Bilingual version with a locked refrain | Preserve the refrain verbatim. Check the language split in lyrics and style. |
| Instrumental, then back to vocals | Fields 2-4 plus a separate note, then all four with no conflicting vocal ban. |
| Extend after verse two | No new intro or replay of the whole song. |
| Wrong voice or a request to edit generated words | Target the conflict or the relevant edit workflow. Never claim that audio was edited. |
| Missing draft or a fresh song | Ask once for essential missing input; use fresh defaults for an unrelated song. |

Review text behavior separately from actual Suno output. Keep any new holdout prompts separate from examples used to tune the skill.

## Known Limitations

- Suno behavior changes over time and can ignore some tags or excludes.
- The skill can improve prompt quality but cannot guarantee a specific melody, vocalist, pronunciation, or mix.
- Latest product UI details should be verified against official Suno help when precision matters.

## Maintenance Notes

- Update `SKILL.md` when triggers, output contract, routing, or safety rules change.
- Update references when a branch grows, shrinks, or proves unreliable.
- Update `SOURCES.md` when official Suno guidance or community evidence changes the skill's assumptions.
