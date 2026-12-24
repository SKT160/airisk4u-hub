# AiRisk4u Hub - Ella video series wise nga — Bio Landing Page

Page name (Santosh, 24 Dec 2026): **AiRisk4u Hub - Ella video series wise nga**.
Instagram handle
`@airisk4u` and the `AiRisk4U` brand chip above the Mini Santosh miniature
stay as-is; no Day N above the miniature.

`index.html` — single-file, mobile-first page (~507 KB, no external dependencies,
Mini Santosh + free checklist embedded), catchy design matching the Muse space
version: shock hero "AI scam vandha, neenga ready-a nga?!", big Mini Santosh with
speech bubble (no Day text in header/above miniature), Follow + Best Picks CTAs,
sticker stats, series ticker, promise strip, "Neenga endha team nga?" poll
recommending a series, ranked Best Picks (top 6 by Views) with pulsing play
cards, Start Here path, SAFE/PROMPT/JOB keyword copy buttons, free checklist
with copy button, sticky search + wrapping filter chips, sticky follow bar with
safe-area padding. Template lives in `build_landing.py`, so auto-update rebuilds
keep the design; build asserts the catchy elements + no-Day-in-header + no
internal series codes. All **48 posted reels** organised into 6 series.

Series renamed 24 Dec 2026 to final public names. Counts:
🛡️ AIYO SCAM NGA! 7 · 🚀 MARANA AI UPDATE NGA! 28 · ⚡ ORU AI TRICK NGA! 4 ·
🎓 AI BASICS SIMPLE NGA! 2 · 😱 AI NEJAM vs POI NGA! 5 · 💼 AI JOB READY NGA! 2 = 48.

**Public-facing rule (Santosh, 24 Dec 2026):** internal series codes are
sheet/internal only — never on the page, thumbnails, or videos.
Only the final public series names above are rendered; `videos.json` stores
`series` (new name) + `series_slug` (e.g. `aiyo-scam-nga`), no code field.
`build_landing.py` strips any code prefix and maps pre-rename sheet names to
the new names, and fails the build if a code or old series name would render. Views fresh from Instagram insights
24 Dec 2026. Planned videos omitted (avoid confusion); add after posting.
Rebuild: refresh /tmp/sheet.json + /tmp/views.json, run `build_landing.py`.

## Bio-la add panna steps (Santosh approval apram)
1. Page-a host pannanum (public URL venum): Muse space publish, illa
   Netlify/Vercel/GitHub Pages-la `index.html` upload — Santosh choose pannanum.
2. Instagram app → @airisk4u → Edit profile → Links → Add external link →
   URL paste, title: `🎬 Ella Videos Series-wise nga`
3. Bio last line: `👇 Ella videos-um series-wise inga paarunga nga`
4. Story-la link sticker + pinned comment-la "Ella videos-um bio link-la
   series-wise irukku nga" add pannunga.

## Improvements — priority order (effort / impact)
1. **Auto-update after each post** (low effort, high impact): posting job
   sheet update pannum podhe page-um rebuild + redeploy. Illana page stale aagum.
2. **Highlights per series** (low/high): per-series highlight covers Mini Santosh-oda;
   bio page + highlights rendu-me navigation. Pinned comment ovvoru reel-layum.
3. **Checklist lead magnet** (medium/high): free checklist download-ku
   WhatsApp/email collect panna, audience own panna mudiyum; apram ₹299 pack.
4. **Analytics + UTM** (low/medium): page-la simple analytics, bio link-la
   `?utm_source=instagram_bio`; endha series click aagudhu theriyum.
5. **Tags + Tamil search** (medium/medium): card-la tags (free/scam/job/Gemini),
   Tamil script titles-um search-la; ippo English/Tanglish search mattum.
6. Short link/QR (low/low): reels end frame + visiting card-ku.
7. Share/save buttons per card (low/low).
8. YouTube mirror + SEO titles (high/medium, later).
9. WhatsApp/Telegram channel link section (medium/medium, followers vandha apram).
10. A/B headline test (low/low): "AIYO SCAM NGA!" vs "MARANA AI UPDATE NGA!" hero.

## Caveats
- 🚀 MARANA AI UPDATE NGA!-la pazhaya Top 10 roundups-um irukku (stop-list-ku munnaadi posted);
  page-la irundhu remove panna Santosh decide pannanum.
- Views daily maarum; page views "24 Dec check" snapshot dhaan.
- Bio change / public publish Santosh approval illama pannala.

## Auto-update (24 Dec 2026)
- Posting jobs update `videos.json` after every successful post + sheet update, rebuild via `build_landing.py`, then sync Muse space `airisk4u-landing-page` via artifact.edit (existing catchy mobile design preserved).
- Safety net cron `airisk4u-hub-auto-update-daily` daily 22:30 IST: live reels vs videos.json, adds missing (dedupe by link), refreshes views, rebuilds + syncs, reports only if changed. HTTP 429 = stop, no retry.
- Public Share-link copy updates only when Santosh taps Sync updates in Share link.

## GitHub Pages auto-host (24 Dec 2026)
- Repo: `SKT160/airisk4u-hub` (public), Pages main/root, live https://skt160.github.io/airisk4u-hub/
- Publish: `bash publish-github-pages.sh` in this folder (pushes github-pages/index.html + videos.json + README.md).
- Posting jobs + daily 22:30 hub job run publish after rebuild once repo/App/Pages setup done.
- Status 24 Dec 09:50 IST: LIVE verified https://skt160.github.io/airisk4u-hub/ HTTP 200, 48 unique reel links, series names, zero S-codes. @airisk4u bio link points to GitHub Pages URL with title 'AiRisk4u Hub - Ella video series wise nga', verified. Auto-update publish verified wired (posting jobs + daily 22:30). Repo description/homepage still empty (paste via About).

## Contact (24 Dec 2026)
- Hub contact section: **airisk4u@gmail.com** for IT job help, AI safety guidance, resources and mentorship.
- Mailto button with prefilled subject/body + copy-email button; safety note: no password/OTP/PIN/bank details by email.
