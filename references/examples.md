# Examples

Use the full versions to compare how one scene survives a change of language and groove. The short song is intentional; match the user's requested length.

## Contents

- [Mandarin pop](#mandarin-pop)
- [English jazz ballad](#english-jazz-ballad)
- [Japanese city pop](#japanese-city-pop)
- [Style only](#style-only)
- [Instrumental version](#instrumental-version)
- [Rap hook only](#rap-hook-only)

## Mandarin pop

Brief: A woman rides past her ex's station for the first time. Keep it light, with no rap.

```markdown
1. Lyrics

[Verse]
分手後的第一個週末
我還是搭那班慢車
一聽到熟悉的站名
人已經站在門邊了

[Chorus]
再坐一站　再坐一站
今天不下車找你
原來過了你家那站
就能看見海

2. Style of Music
Mandarin acoustic pop, wistful but light, 88 BPM, fingerpicked guitar, warm female lead, soft shaker

3. Exclude Styles
rap, heavy distortion

4. Title
再坐一站
```

## English jazz ballad

```markdown
1. Lyrics

[Verse]
First Sunday since we said goodbye
Your stop comes up, I start to rise
The doors slide open, then they close
I take the window seat this time

[Chorus]
One more stop, just one more stop
I let your platform slip from view
One more stop and there's the sea
I never knew it was this blue

2. Style of Music
Jazz ballad, English lyrics, tender with a hint of relief, 72 BPM, brushed drums, upright bass, piano, intimate female lead

3. Exclude Styles
rap, heavy distortion

4. Title
One More Stop
```

## Japanese city pop

```markdown
1. Lyrics

[Verse]
別れて初めての日曜日
あなたの駅のアナウンス
つい立ち上がったけど
ドアが閉まるのを見てた

[Chorus]
もうひと駅　もうひと駅
今日は降りずに行こう
ねえ　こんなに近くに
海があったんだね

2. Style of Music
City pop, Japanese lyrics, breezy nostalgia, 106 BPM, syncopated bass, clean rhythm guitar, electric piano, clear female lead, bright J-pop chorus

3. Exclude Styles
rap, heavy distortion

4. Title
もうひと駅
```

## Style only

Request on the English draft: "Only change Style to city pop."

Mistake: returning Japanese lyrics and `Japanese city pop, English jazz ballad, 72 BPM, 106 BPM`. This changes the language, exceeds the requested scope and keeps incompatible cues. Corrected:

```markdown
2. Style of Music
City pop, English lyrics, light bittersweet groove, 106 BPM, clean rhythm guitar, electric piano, syncopated bass, intimate female lead
```

## Instrumental version

From the Japanese draft, turn the hook into a keyboard motif. Put the reminder outside the fields.

```markdown
2. Style of Music
Instrumental city pop, breezy nostalgia, 106 BPM, repeating electric piano motif, syncopated bass, clean rhythm guitar

3. Exclude Styles
vocals, singing, choir, chanting, spoken word, humming, rap, heavy distortion

4. Title
もうひと駅
```

Enable Instrumental in Suno.

## Rap hook only

Unrelated new request: "Give me just a four-line English rap hook about trying again."

```markdown
1. Lyrics

[Hook]
We don't fold, we reload
Step by step on a rough road
If the lights go low, let them all know
We make fire from a cold stone
```
