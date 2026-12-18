# Rokumon Village roadmap

## Now

- [x] Split the rules into deterministic functions driven by elapsed time, with an injectable random source
- [x] Versioned, validated save with backup recovery and safe reset on bad data
- [x] Cap offline progress at eight hours and stop clock-rollback repeats
- [x] Stop place-and-clear farming of raising grants
- [x] Keyboard play with visible focus, board arrow keys and focus kept after actions
- [x] Screen reader announcements for builds, tiers, arrivals and offline summaries
- [x] Contrast fixes for costs, disabled cards and the focus ring on light panels
- [x] Unit tests, simulated playthrough and Playwright smoke test, run in GitHub Actions
- [ ] Human playtest on a desktop browser and a physical phone

## Next

- [ ] Rebalance from human play: founding opens in about a minute and a full slope is done in about 23 minutes
- [ ] Give the Seat tier a reason to exist (it opens nothing today)
- [ ] Check with a real screen reader (NVDA, VoiceOver) and in Safari and Firefox
- [ ] Hub intake: confirm the bridge events and the grant channels with the hub team
- [ ] Cover and screenshots for the manifest media fields (first cover added 18 December in `media/`; screenshots and logo still open)

## Later

- [ ] Hand-drawn art for the buildings and the slope
- [ ] Ambient sound and a quiet music bed, with separate volume controls
- [ ] More slopes or seasonal events that change the rules of a settlement
- [ ] Optional cloud save through the hub
