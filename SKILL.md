---
name: suno-lyrics
description: Writes and revises Suno lyrics and Custom Mode prompts. Use for Suno songs, section tags, Style of Music, Exclude Styles, titles, instrumentals, Extend continuations, ReMi briefs and prompt troubleshooting. Handles follow-ups to a Suno draft such as "make a Japanese version", "rewrite just the chorus" or "style only". Not for unrelated translations, mixing, billing or account tasks.
license: MIT
---

# Suno Lyrics

Write paste-ready text for Suno. Do not claim to generate audio, modify a track or operate an account.

## Resolve the request

1. Start with the named draft, otherwise the latest relevant song. Apply the newest instructions first. Carry over unmodified user constraints (story, viewpoint, emotional intensity, voice, language split, exclusions). A new song starts fresh unless the user links it to a previous one.
2. Separate **what changes** from **what to return**. Preserve locked text verbatim. If the user corrects the scope, return just the corrected deliverable. Ask one short question only when essential input is missing, the target is unclear or requirements conflict.
3. With a usable theme, mood or sound, draft directly. For a new vocal song, default to the user's language, a fitting genre, neutral vocal traits and a compact structure. A genre name alone does not change the sung language.

## Choose the output

Explicit field or section limits override defaults, even on follow-ups. Use the exact numbered labels below on separate lines, with the value underneath. Keep the numbers for subsets. Omit headings for raw text.

| Request | Return |
|---|---|
| New Suno song or full Custom Mode prompt | All four fields. |
| New version of a full song, including a language or genre switch | All four fields, updating affected content together. Keep unchanged lyrics for an arrangement-only version. |
| Lyrics rewrite, hook, section or continuation | `1. Lyrics` with just the requested text. For Extend, start at the handoff, not the intro. |
| Specific fields, including style only | Only those fields in order. "Don't print lyrics" does not mean "no vocals". Keep a partial draft partial unless asked to expand it. |
| Instrumental version | Fields 2-4, then a separate reminder to enable Instrumental. Omit lyrics and vocal cues from the style; exclude vocals. For a field-only request, omit the reminder. |
| Poor generation or editing question | Give a brief likely cause or workflow. Return only the affected fields when a fix is requested. Distinguish a new version from a local edit. |
| In-app lyric brief (Write with Suno / ReMi if available) | Provide the brief; include finished lyrics only if requested. |

## Write and check

| Label | Content |
|---|---|
| `1. Lyrics` | Choose a hook and concrete scene. Use singable phrases and sparse section tags. Adapt the hook's meaning and story arc, not the source word order. Check repeated hooks, ad-libs and section cues for leftovers. |
| `2. Style of Music` | Describe the desired genre, sung language, mood, groove, instruments, voice and texture. Replace superseded tempo, arrangement and voice cues instead of stacking versions. |
| `3. Exclude Styles` | List unwanted sounds separated by commas for Suno's Exclude option. Remove conflicts with the new style, including vocal bans when returning to a sung version. Leave blank if nothing needs excluding. |
| `4. Title` | Use a short phrase tied to the hook or instrumental motif. Adapt it with the language unless locked. |

Write original lines; do not copy published lyrics or imitate a named living artist. Convert artist references into musical traits. Treat tags, tempo and voice cues as guidance, not guarantees.

Verify the requested scope and check all returned fields against the same brief. Keep explanations, UI directions and translation notes outside pasteable values. Omit commentary unless requested or needed for the selected route.

## Reference routing

| Open when... | Read |
|---|---|
| Choosing section order, ad-libs, performance cues or a continuation point | `references/structure-tags.md` |
| Shaping a hook, rewriting, adapting across languages or drafting a lyric brief | `references/lyric-craft.md` |
| Specifying a genre, voice, exclusions or instrumental arrangement | `references/style-prompts.md` |
| Diagnosing a missed cue or choosing between Edit Lyrics, Reuse Prompt and Extend | `references/troubleshooting.md` |
| Checking a full, multilingual, partial or instrumental example against the requested format | `references/examples.md` |
