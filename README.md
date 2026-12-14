# Docked preview layout in Better Paseo

Tested on macOS arm64 with the unmodified web UI from Paseo 0.21.3, a temporary daemon, a test provider and a generated local Markdown file. The plugin baseline was [f87a766](https://github.com/RoundRedDot/better-paseo/commit/f87a7662944131ef3e7058567c6a98d3d6723178). The [fix](https://github.com/alfred0zhu/better-paseo/commit/17946dd47694d5188ed001fc9a2d82cd4120ae9c) is confined to the plugin. See the [change log](CHANGELOG.md).

## Reproduction

1. Enter a draft and open the reply link to guide.md in a 1550 × 880 window. With Better Paseo absent the host opens a [file tab](stock.png). With Better Paseo present the chat stays visible beside the plugin's details panel.
2. Drag the left edge of the panel to increase its width from 443 to 544 px.
3. Narrow the window to 1380 × 880. Check the input, controls above it and whether Send can be clicked without submitting.
4. Restore the original window size and press Escape. Check that the draft and input geometry match the initial state.

| State | Original overlap | Fixed gap with outline on | Fixed gap with outline off |
| --- | ---: | ---: | ---: |
| Open | 238 px | 60 px | 16 px |
| Wider preview | 339 px | 60 px | 16 px |
| Narrower window | 424 px | 60 px | 16 px |

The input was 820 px wide before opening and after closing. The draft survived. Send failed hit testing in all three open states on the baseline and passed on the fix. The captures use a synthetic conversation. Positive overlap in the logs means the panel covers the composer. Negative overlap is the clear gap in CSS pixels.

| Renderer | Before | After |
| --- | --- | --- |
| Chrome after narrowing | ![Before](web-before.png) | ![After](web-after.png) |
| Electron after opening | ![Before](electron-before.png) | ![After](electron-after.png) |

[Chrome baseline](web-before.txt) · [Chrome fixed](web-after.txt) · [Electron baseline](electron-before.txt) · [Electron fixed](electron-after.txt)

The Chrome measurements include both chat outline settings. The separate Electron 44.12.2 BrowserWindow ran with the outline enabled and a fresh profile. The desktop shell itself, Windows, Linux and mobile were not tested.

## Verification

Run from the plugin root with Node 24.22.1, npm dependencies installed, Paseo and Chrome available. To reproduce on the baseline, copy the new integration spec to the original checkout before the first command.

```sh
npm run test:integration -- test/integration/details-composer.test.ts
# Two failures on baseline, two passes on the fix
npm run test:integration -- test/integration/details-composer.test.ts test/integration/gutter-selection.test.ts test/integration/work-kind-tip.test.ts
# 8 passed including the two cases above
npm test -- --maxWorkers=5 --minWorkers=1
# 410 files, 11830 passed, 4 platform-specific skips, 0 failed
npm run typecheck
npm run build:client
npm run check:hermes
npm run check:privacy
# All passed
```

The four skipped unit cases are three Windows-only checks and a non-web translation sheet case. The exhaustive Markdown parser sweeps and remaining integration suites were outside the layout checks.
