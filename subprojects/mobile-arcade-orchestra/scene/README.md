# Arcade Orchestra — Insert Coin

A local, single-user Strudel sketch: a low sine pulse, triangle bass, square-wave signal and short white-noise ticks. It uses original patterns and built-in synthesis, not licensed game samples or external sample banks. This is an arcade-style texture, not an emulation of a particular console.

## Run in Strudel

1. Turn device/speaker volume down first. Prefer quiet speakers for the first check; do not start with loud headphones. The code has conservative gains, but neither code nor a browser measurement guarantees safe acoustic loudness.
2. Open **https://strudel.cc/** in a current browser. Open `arcade-orchestra.strudel` as text, copy **all** its contents and replace the editor contents. No repository checkout, installation or account is needed.
3. Click **play**. This user gesture starts browser audio. Raise device volume only as far as comfortable; do not compensate for missing bass on a small speaker by turning everything up.
4. Change one marked setting, then click **update**. Typing alone does not apply the change. Listen for at least two bars (about 4.8 seconds) before the next edit; do not expect an edit to land on an exact shared downbeat.
5. Click **stop** to finish. If anything is uncomfortable, lower/mute the device immediately rather than waiting for a musical ending.

If silent, check tab/device mute and the selected output, then Stop and Play again. If an edit causes an error, paste the saved source again and click Update/Play. Keep the quotes, commas and parentheses intact. Internet is needed to load Strudel; this scene has no additional sample dependencies. Offline operation is not promised.

## Three beginner changes

Edit only the values on the three marked `const` lines, not the explanatory comments.

| Control | Default → alternative | Intended listening cue |
|---|---|---|
| `ticks` | `4` → `8` | Noise moves from quarter-note to eighth-note ticks; the pitched parts keep their pace. Keep `noiseOn = 1` to hear this. |
| `melody` | `"c5 ~ eb5 g5 ~ bb5 g5 ~"` → `"c5 ~ eb5 g5 ~ bb5 c6 ~"` | The last sounding note jumps from G5 to C6; rhythm stays unchanged. `~` is a rest. |
| `noiseOn` | `1` → `0` | Noise ticks drop out, leaving the three pitched layers. Restore `1` to bring them back. |

Use only these listed alternatives initially. Do not edit gains or tempo as a beginner exercise. These bounded choices preserve rhythmic alignment and avoid an empty-buffer task; whether a newcomer can hear and intentionally explain each change still needs an actual user test.

## Musician-facing notes

- **Time:** 100 BPM, four beats per cycle, a 2.4-second one-bar loop. No swing, randomness, long effects tails or automatic form.
- **Pitch/material:** C-minor colour in the hook over a C/G bass figure. The sine pulse sits at C2; the triangle bass uses C3/G2. A low-pass-filtered square wave supplies the hook; filtered noise supplies the rhythmic edge. Small speakers may underrepresent the pulse.
- **Rehearsal shape:** start at defaults for four bars; double ticks for four; switch to melody B for four; remove noise for four; restore defaults; Stop. This is a manual suggestion, not a programmed arrangement or a tested performance.
- **Level:** fixed per-layer gains are 0.04 / 0.02 / 0.0125 / 0.0075, with short attacks/releases and no feedback effects. More noise events need not mean a larger instantaneous peak. Leave gain controls alone initially.

## Browser test — what was actually observed

Tested **18 December 2026**, at the live `https://strudel.cc/` site using Python Playwright and **headless Chromium 159.0.8154.6**, Linux, a fresh browser context and a running **44,100 Hz AudioContext**. Playwright filled the editor, clicked Play for defaults, then clicked Update for each remaining combination. A silent analyser side branch monitored nodes feeding the audio destination; the normal destination connections were retained.

All **eight** combinations of ticks {4, 8}, melody {A, B}, and noise {1, 0} produced nonzero output. Each was measured for approximately **5 seconds after a 1-second settling interval**. No page exceptions, console errors or failed requests were recorded in this successful run.

| ticks | melody | noiseOn | Sampled peak, linear | Sampled RMS, linear |
|---:|:---:|---:|---:|---:|
| 4 | A | 1 | 0.018471 | 0.002340 |
| 4 | A | 0 | 0.017652 | 0.002428 |
| 4 | B | 1 | 0.018471 | 0.002255 |
| 4 | B | 0 | 0.017652 | 0.002295 |
| 8 | A | 1 | 0.018471 | 0.002329 |
| 8 | A | 0 | 0.017652 | 0.002369 |
| 8 | B | 1 | 0.018471 | 0.002306 |
| 8 | B | 0 | 0.017652 | 0.002318 |

Oscillator-start instrumentation found C6 at approximately **1046.5 Hz only with melody B**. Noise buffer starts rose from **8–9 to 16–17** per measurement window when ticks changed from 4 to 8. Buffer scheduling continues when `noiseOn = 0`; that control mutes the layer rather than stopping its scheduler. After clicking **Stop** and waiting 1 second, a further 2-second measurement returned **peak 0, RMS 0 and no new oscillator or noise-buffer starts**.

The maximum sampled peak was approximately **−34.7 dBFS**, with no clipping in the sampled analyser windows. These are intermittent waveform observations, not continuous true-peak measurement, calibrated SPL, proof of hearing safety or a perceptual loudness comparison. Different windows cover different portions of the repeating phrase, so their RMS values should not be read as controlled A/B differences.

**Not tested:** human listening or musical quality; beginner comprehension; physical speaker/headphone output; smartphones, Safari or Firefox; touch editing; latency or exact bar-boundary updates; multi-user editing; synchronized phones; network audio; controller integration; audience participation. No such capabilities are implemented here. An early development attempt failed on interpolated mini-notation; the delivered source avoids it, and the successful results above concern the corrected source.

## Relation to PlayPulse

The [PlayPulse roadmap](https://github.com/pekollik/PlayPulse), read 18 December 2026, lists the Mobile Arcade Orchestra browser-based participatory prototype as **planned**, and MAO-HIP controller work as experimental. This sketch is a concrete local rehearsal seed, not completion of either system.

The workspace participation comparison (`co-scientist-outputs/Smartphone music participation approaches/comparison.md`, not included in this branch) motivates bounded edits and explicit listening cues, and separates access, musical agency and collective understanding. This scene addresses only a bounded individual edit; it chooses one local browser as renderer and makes no claim about collective contribution or routing across devices.
