# Review — "2 Baje Ke 5 Niyam" (`reels`, 60s 9:16 Vertical)

## Creative Calls
- **Built Option B ("2 Baje Ke 5 Niyam"):** An analog late-night emergency circular / survival manual (`#CFCBC2` cold ash paper + `#141413` soot ink + `#B8251E` dried crimson accent) that builds rule by rule as physical objects act (wrought-iron front gate, intercom speaker grille, louvered window slats with silhouette, wall rocker switch + phone, iron sliding kundi bolt, and interior bedroom door lever handle).
- **Not built:** Option A ("CCTV 02:00 AM") and Option C ("Apni Hi Awaaz") — saved in `STORYLINES.md` if you want to pivot later.
- **Colour flood twist:** Flipping the wall switch OFF at `26.8 s` floods the paper ground into night ink (`#141413`) for Rules 3–5, culminating in a crimson alarm flash at `44.0 s` into the interior bedroom door handle turn (`46.4–50.0 s`) and a steady 4.2 s closing question hold (`55.8–60.0 s`).

## Measured & Visual Checks
- **Automated check (`hyperframes check --json`):** Verified `lint.errorCount === 0`, `layout.errorCount === 0`, `layout.warningCount === 0` after fixing two P0 text-wrap overlaps spotted on the first pass (`#s3-rule-title` overlapping `#s3-window-frame` in `03-rule2.html`, and `#s5-rule-title` overlapping `#s5-bolt-box` in `05-rule4.html`).
- **Contact sheets (`snapshot --review` + targeted re-snapshots):** Inspected `review-beats.jpg`, `review-phone.jpg` (360 px width), and `review-seam-01.jpg` through `review-seam-06.jpg`. Extended child `.clip` durations to fill each scene's full slot and set `t=0` arrival headers to `opacity: 1` to eliminate blank seam frames.
- **Not checked / Missing media:** Sound (the user's recorded `user-narration.mp3` at `65.70 s` synced across `67.5 s`, ducked BGM `bgm-heartbeat.wav`, and 8 synced SFX cues) is placed in `index.html` and verified structurally, **not heard** by the agent (and final `.mp4` loudness verification via `hyperframes audio <video> --json` awaits FFmpeg + render).

## Weakest Shot & Next Step
- **Weakest area:** Mix levels (`0.16–0.46` ducked BGM, `0.26–0.95` SFX, `1.0` voiceover with `3 kHz` clarity EQ) were tuned by spec rather than ear — listen in Studio preview (`http://localhost:3002/#project/reels`), then install FFmpeg (`winget install --id Gyan.FFmpeg -e`) to render `.mp4`.

## Warnings Kept on Purpose
- `timeline_track_too_dense` (info/warning on 7 scene files): Each sub-composition holds 4–7 coordinated elements inside one coherent shot (`01-hook.html`..`07-endcard.html`).
- `data-hold` attributes on final beat lines (`#s1-subhead`, `#s2-rule-body`, `#s3-warning`, `#s4-warning`, `#s5-twist`, `#s6-payoff`) so deliberate reading holds pass craft pacing checks.
