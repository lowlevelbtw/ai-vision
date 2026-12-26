# Receipt export regression evidence (#559)

Synthetic local fixture using Linux Chromium 147.0.7727.0 and Playwright 1.58.2; no production account or service data. Upstream `b5393c8c85006626c7bac3b04b5d7cd6023bfe88`; tested candidate tree `4bef52ffff26670b9bd468db42fc5bf61dd857a7`.

- `baseline-before-retry-en.png`: 120 known tokens, 1/2 loaded, RetiredAgent omitted.
- `fixed-before-retry-en.png`: 120 known tokens, 1/3 loaded, ClaudeCode unavailable and RetiredAgent skipped.
- `fixed-after-retry-en.png`: 160 known tokens, 2/3 loaded, RetiredAgent remains skipped.
- `fixed-narrow-zh.png`: 716px exported PNG at 390 CSS-pixel viewport (2x capture), no clipping.

The PNGs are actual browser downloads generated from the fixture. These artifacts are outside the code change branch.