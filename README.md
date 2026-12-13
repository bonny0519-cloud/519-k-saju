# 519 STUDIO — 2027 K-사주 (free web app)

Free, one-second saju reading for **2027 정미년 (the Red Goat)** — and the shop window for the
26-page Korean report.

Single `index.html`: CSS, saju engine (만세력 / 천간지지) and canvas share card all inline and run
in the browser. No server, no analytics, no accounts.

- Live (GitHub Pages): https://bonny0519-cloud.github.io/519-k-saju/
- Product (포스타입, 9,900원, 26p PDF): https://www.postype.com/@519studio/post/23836229
- Product (Gumroad, $7.99, EN): https://bonnybee8.gumroad.com/l/k-saju-2027
- Link hub: https://link.inpock.co.kr/519pick

## What the page does

1. **Free, in one second** — 일간 성격 카드, 2027 한 줄 총운, 조심할 달, 2027 키워드,
   월별 힌트, 오행 균형, 행운의 색·숫자·방향, 스토리용 카드 PNG.
2. **Locked report (conversion block)** — three masked previews (돈이 들어오는 달 / 새는 달,
   인연 반전 타이밍, 개운 컬러·아이템·행동). The CTA goes straight to the 9,900원 포스타입 post.
   The price shown is the real price; keep it in sync with the product.
3. **두 사람 궁합** — second tab, same engine, 천간합·육합·삼합·충·형 score and 2027 couple keyword.

## Editing

- Copy (KR/EN) lives in the `COPY` object near the bottom of the file; couple copy in `CU`.
- The offer link and price: `COPY.ko.offerUrl` / `offerCta` / `offerMicro` (and `COPY.en`,
  `CU.ko`, `CU.en` for the couple tab). Change the price string in all four places.
- Share card design: `buildCard(res)` inside the UI block.
- Commit and push to `main`; GitHub Pages serves the repo root.

```bash
git add -A && git commit -m "Update K-Saju" && git push
```

## Rules

- Brand only: **519 STUDIO** / 519 PICK. No personal names, no family details.
- No Netlify deploy (credit budget); GitHub Pages only.
- No analytics, no accounts, no server: birthdays never leave the visitor's browser.
