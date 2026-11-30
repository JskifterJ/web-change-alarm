# Demand test: marketing plan (draft, nothing published)

Test: site/index.html. Offer: CHF 9 one-off alarm, "not available yet", email signup + "What would you watch?" box.
Pass mark in 14 days: 200 visits and 20 signups (10%). Below 5% signups: stop or change the offer.

## Video you can film (phone, 20-30 s each, no editing needed)
1. **Screen + sound demo**: screen recording of the watcher on a sold-out page, then the notice disappears, alarm blares, page opens. Hook caption: "I never miss sold-out tickets now."
2. **Split screen**: you refreshing manually vs. the alarm doing it. Use your Verbier example.
3. **Reaction shot**: phone filming your laptop as the alarm fires.
Claude can make a simple screen-recording-style animated video (HTML/ffmpeg) once you say go; real footage converts better.

## Where to post (honest, rules checked first)
| Channel | Why | Note |
|---|---|---|
| Reddit r/Switzerland, r/skiing, r/snowboarding, r/concerts, r/Sneakers | people hunting sold-out items | Read each sub's self-promo rule. Post as a question/story ("how I got Verbier tickets"), link only if allowed. Many ban links: then answer in comments when asked. |
| Swiss/French ski Facebook groups, forums | local, ticket-driven | Ask admins first |
| Ticket-resale threads | high intent | Disclose it is your project |
| Short video (TikTok/Reels/Shorts) | the alarm demo is visual | Link in bio |
Prefer 1 genuine post per community over spamming. Reddit is worth trying first: free, intent-rich.

## Before publishing (J.)
- Set a real form endpoint in site/index.html (FORM_ENDPOINT_TODO), e.g. a free Formspree/Cloudflare form.
- Add free cookieless analytics to count visits (e.g. Umami Cloud).
- Enable GitHub Pages or Cloudflare Pages for /site.

## Demo video (2026-11-30)
`marketing/demo.mp4` (15 s, silent, 1280x720) is a screen recording of `marketing/demo.html`: sold-out text changes, alarm flashes. Add your own voice or a phone shot of the laptop alarm. It says the product is not available yet.
