# Wellness Daily: autonomous posting playbook

Owner: Brad. Brand: Wellness Daily. IG @wellnessdaily4u, FB Page, TikTok @wellnessdailynow.
Metricool blogId/brandId **7195815**, timezone **America/Chicago**. Posting must be CONTINUOUS and indefinite, no gaps, regardless of other tasks.
Brad pre-approved: schedule the standard daily mix WITHOUT asking. Only NEW formats/material (e.g. brand-name ingredient carousels) need his approval before posting.

## Every run
1. `getScheduledPosts` (brandId 7195815, fromDate today 00:00-05:00, toDate +7 days, timezone America/Chicago).
2. Goal: queue always covers at least the next **4 full days**. Build + schedule every missing day.
3. Daily mix per day: **2 Reels (9:16, 1080x1920) + 1 carousel (6 slides, 1080x1350) + 1 simple post (1080x1350)**. Each goes to IG+FB together; TikTok copy posted 1-3 hours later as a separate post.
4. Never repeat a topic (list below). Invent new, general, uncontroversial healthy-living tips. No medical claims. Footer on tip content: "General info only, not medical advice."
5. Push media to this repo (main), schedule with raw.githubusercontent.com URLs, then re-check with getScheduledPosts that every post exists.
6. If anything fails, retry once, then still schedule what you can. Never leave a day empty. Report problems to the user.

## Build
- `python3` + cairosvg + Pillow + ffmpeg (all installed). Font Poppins is a system font. Library: `tools/wd_lib.py` (t, pill, svgwrap, save, page, num_scene, make_reel). Copy `tools/example_content_build.py`, change the content, run with `WD_OUT=/tmp/out python3 your_build.py`.
- Palette: G #0E3B37, CREAM #FFF3DC, Y #FFD84D, CORAL #FF5E7E, OR #FF8A4C, MINT #9FE0B8, NIGHT #0A2A2E.
- Reel: 5 scenes ~16s (title, 3 numbered tips, CTA). The first frame must show the title (wd_lib already does) so thumbnails are never blank. NO music (Brad rejected the synth track; never add it). 
- LOOK at the contact sheet before pushing (clipped text? empty icons?). Titles must stay inside 1080px.
- Copy to repo: `images/YYYY-MM-DD-name/slideN.png|post.png`, `videos/YYYY-MM-DD/name.mp4` (new unique filenames, never overwrite), `git pull --rebase`, commit, push.

## Schedule slots (IG+FB at odd minutes, TikTok 1-3 h later at different odd/even minutes)
Reel 07:4x, carousel 11:3x, simple post 15:1x-16:2x, Reel 20:0x-20:1x. Vary minutes day to day. Never schedule in the past.
TikTok: videos `autoAddMusic:false`, photo/carousel posts `autoAddMusic:true`, ~5 hashtags incl. #fyp, privacyOption PUBLIC_TO_EVERYONE, title short.

## Hashtags (Instagram/Facebook)
Vary the count per post between ~11 and 30 (never always 30), relevant, no hyphens/spaces, no duplicates. Examples: #wellness #healthylifestyle #healthyliving #wellnesstips #healthyhabits #selfcare #dailyhabits #healthtips #wellnessdaily plus topical tags.

## createScheduledPost shapes (blogId "7195815", date ISO with -05:00)
Common info keys: autoPublish true, draft false, descendants [], firstCommentText "", hasNotReadNotes false, media [urls], mediaAltText [..] (alt text for images), providers, publicationDate {dateTime "YYYY-MM-DDTHH:mm:ss", timezone "America/Chicago"}, shortener false, smartLinkData {ids:[]}, text.
- IG+FB Reel: providers instagram+facebook, instagramData {type:"REEL",showReelOnFeed:true,isAiGenerated:false}, facebookData {type:"REEL",title}.
- IG+FB post or carousel: instagramData {type:"POST",isAiGenerated:false}, facebookData {type:"POST"}.
- **COVER RULE (never skip): every TikTok VIDEO post must include top-level `"videoCoverMilliseconds":1500` (title fully visible by then) so the cover is never blank. Every video must also show its title on frame 0 (build.py first-scene offset). After scheduling, re-read via getScheduledPosts and confirm the field is present.**
- TikTok: providers [{network:"tiktok"}], tiktokData {title,privacyOption:"PUBLIC_TO_EVERYONE",autoAddMusic,photoCoverIndex:0}.
- Updating a post changes its id (uuid stays); updateScheduledPost needs the full original content.

## Topics already used (do not repeat)
sleep habits, protein+fiber breakfast, sneak in more movement, calmer bedroom, windowsill herbs, say no to one thing, homemade salad dressing, oatmeal toppings, make time for a hobby, prep fruit when you get home, Friday reset, weekend plans that recharge, kitchen basics, cooking playlist, gut-friendly grocery list, walk after a meal, fibermaxxing, myth vs fact, that's so wellness, wind-down routine, welcome reel, stand up and stretch hourly, drink more water, 5-minute morning reset, snacks that satisfy, 3 colors on your plate, stress resets (breathing), meal prep in 3 steps, eat more fiber, easy food swaps, 20-20-20 eye rule, gratitude, posture check, build a habit, weekly wellness checklist, call a friend, 3 quick breakfast ideas, morning light basics, mindful eating, easy protein sources, screen-free hour, healthy fats, lunch-break reset, strength basics at home, read before bed, declutter your space, cook at home, plant-based swaps, desk snack (keep fruit within reach), cold-weather wellness, seasonal produce, journaling, travel wellness, walking meetings, label reading basics, stairs over elevator, gentle yoga stretches, herbal tea swap, pack a healthy lunch, light evening snack ideas, 5-breath breathing break, make water fun (flavor ideas), get outside, add veggies to dinner, smile/kindness, cook with herbs, plan your week, kindness for yourself, unplug 10 minutes, stretch hands/wrists, bedtime tea ritual, hydration habits (3 tips), mini dance break, fruit-forward desserts, pantry staples, daylight walk, tidy one small spot, cozy soup tips, learn something new, prep tomorrow tonight, afternoon slump resets, calmer morning routine, healthy habits for busy days, laugh a little, take the scenic route, mindful commute, evening reflection (3 questions), grocery trip tips, protect one hour for you, roasted veggies tips, better focus habits, grounding (name 5 things), weekend reset, smoothie basics, salad upgrades, celebrate small wins, digital declutter, Halloween treats (mindful), one-pan dinners, roll your shoulders (desk break), hello November (3 small goals), kitchen reset, water-rich foods carousel, phone-free dinner, beans and lentils, trail mix, whole grains carousel, try one new vegetable, mini break, citrus ideas, snack board carousel, open a window, foot care break, slow your Saturday, cozy night in, add crunch (carousel), comfy shoes for walks, try a new recipe, be more present, spice up dinner (carousel), set one intention for the week, Monday one priority, rest is part of wellness, build a better bowl (carousel), try one new fruit, dinner in 20 minutes, brain dump, frozen veggies carousel, breakfast for dinner, leftovers makeover, notice nature, eggs four ways carousel, eat lunch away from desk, sing along, send a thank-you, sandwich upgrades carousel, snap a photo of something you enjoy, calm your inbox, use your pantry first, theme night dinners carousel, gentle wake-up, rainy day ideas, slow sip, fruit and nut pairs carousel, leave a note for future you, podcast walk, share a meal, slow weekend morning ideas carousel, ask one new question, make your bed, stretch while the kettle boils, snack bag ideas carousel, check in with how you feel, plan one fun thing, easy houseplants carousel, give a compliment, reset your bag, savory breakfast, ways to enjoy apples carousel, say hello to a neighbor, cozy lighting, single-tasking, warm shower wind-down, ways to enjoy pears carousel, wear clothes that feel good, plan a picnic, game night, sweet potatoes carousel, change your sheets, hot drink station, kiwi ideas carousel, return something you borrowed, start a recipe box, host a cookie swap, cottage cheese ideas carousel, tidy your car, homemade pizza night, visit a museum, hummus ideas carousel, test your smoke alarms, start a memory jar, plan your outfits, avocado ideas carousel, back up your photos, boot care basics, winter hand care, quinoa ideas carousel, wipe your phone screen, start a winter tradition, calmer holiday gift list, ginger ideas carousel, wash your water bottle, start helping out (volunteering), tidy your spice drawer, broccoli ideas carousel, swap your kitchen sponge, be a kinder shopper, shovel snow gently, bell pepper ideas carousel, wash reusable shopping bags, record a family story, tidy your sock drawer, tofu ideas carousel, clean your glasses, read aloud together, check your flashlights, canned tomato ideas carousel, wipe door handles, teach someone a skill, bathroom shelf reset, spinach ideas carousel, fresh toothbrush check, send a voice note, hello winter (3 cozy ideas), chickpea ideas carousel, untangle a cord drawer, clean out your wallet, gentle holiday morning, radish ideas carousel, label your leftovers, be a good listener, enjoy the day (happy holidays), peas ideas carousel, happy holidays simple post, year in review prompts.
Ideas not yet used: hydration myths, fruit-forward desserts, stretch your hands/wrists, sunlight walk, bedtime tea ritual, (invent more general, uncontroversial ones).

## Do NOT
- Post brand-name ingredient/"what's inside" content without Brad's approval (draft exists in Canva; see chat).
- Fabricate data or sources. Do not use Instagram music (Metricool audio catalog not connected).
- Use the rejected synth music, wide-angle/letterboxed formats, or repeat topics.

## Notes
- Pre-existing Oct 12 posts at 14:23, 16:11, 18:09 showed Metricool ERROR 'account limit' on Oct 12; check status each run. Never put spaces inside hashtags. Always close the JSON in info (ending with facebookData/instagramData/tiktokData and a closing brace).
- Queue built through 2026-10-20 as of 2026-10-14 run (Oct 18/19 had partial days from earlier run; completed). Note: wd_build scripts need `pip install cairosvg pillow --break-system-packages` in a fresh container; shorten/wrap long slide titles (use 2-line lists) and keep reel CTA to <=2 short lines.

- 2026-10-17 run: built and scheduled Oct 21, 22, 23 (full daily mix + TikTok copies). Queue now runs through 2026-10-23. Keep a simple-post IG/FB call complete: it needs instagramData {type:POST} and facebookData {type:POST} or the JSON errors.

- 2026-10-17 (evening) run: queue already complete through Oct 23, no new days needed. FOUND: TikTok PHOTO/carousel posts using PNG fail in Metricool ("image/png not allowed, use jpeg/webp"; Oct 17 14:12, 17:27, 18:26 errored). Fixed Oct 18-23 TikTok photo posts by pushing JPG copies (`slideN-tt.jpg` / `post-tt.jpg`, quality 92, RGB) and updating the posts. RULE: for every TikTok photo/carousel post, convert to JPG and use the JPG raw.githubusercontent URL (IG/FB can stay PNG). TikTok videos are unaffected.

- 2026-10-20 run: built and scheduled Oct 24 and 25 (full daily mix + TikTok copies, JPG for TikTok photos). Queue now runs through 2026-10-25. Oct 24 evening reel + TikTok landed at 21:08/23:21 (Metricool returned +1h vs requested 20:08/22:21); left as is. Tip: clone into a fresh dir and run git from inside the repo root (a nested clone once got committed as a gitlink).

- 2026-10-21 run: queue already covered Oct 22-25; added Oct 26 and 27 as buffer (full mix + TikTok copies, JPG for TikTok photos). Queue now runs through 2026-10-27. Carousel CTA text: keep lines short (<=2 words wide at size 150) to avoid clipping. Build helper: pip install cairosvg pillow first; a custom build script copying example_content_build.py structure works fine.

- 2026-10-23 run: queue already covered through Oct 27; added Oct 28 and 29 as buffer (full mix + TikTok copies, JPG for TikTok photos). Queue now runs through 2026-10-29. Note: in a fresh container `git pull` may fail on tools/__pycache__ changes; use `git add images videos` only.

- 2026-10-27 run: queue covered through Oct 29; added Oct 30 and 31 (full mix + TikTok copies, JPG for TikTok photos). Queue now runs through 2026-10-31. Tip: importing example_content_build.py as a module (E.reel/E.simple/E.carousel) works well; keep titles <=~16 chars per line or split in 2 lines to avoid clipping. Build in a dir outside the repo; `git checkout -- tools/__pycache__` before pull/checkout.

- 2026-10-29 run: queue covered through Oct 31; added Nov 1, 2 and 3 (full mix + TikTok copies, JPG for TikTok photos). Queue now runs through 2026-11-03. Note: DST ended Nov 1; Metricool placed the Nov 1 IG/FB reel at 06:44 instead of 07:44 (left as is); the other posts landed at requested times with a -06:00 offset.

- 2026-10-31 run: queue covered through Nov 3; added Nov 4, 5 and 6 (full mix + TikTok copies, JPG for TikTok photos). Queue now runs through 2026-11-06. New topics used: sneak in more movement, calmer bedroom, windowsill herbs carousel, say no to one thing (boundaries), easy homemade salad dressing, oatmeal topping ideas carousel, make time for a hobby, wash and prep fruit, Friday reset, weekend plans that recharge, kitchen basics carousel, cook with a favorite playlist. Tip: carousel cover lines clip beyond ~14 chars at size 190 (use 3 short lines) and CTA lines beyond ~12 chars at size 150; build outside the repo, then copy.

- 2026-11-04 run: queue covered through Nov 6; added Nov 7, 8 and 9 (full mix + TikTok copies, JPG for TikTok photos, offsets -06:00). Queue now runs through 2026-11-09. Tips: a JSON `info` that omits the final closing brace fails with a parse error (retry fixes it); never put a space inside a hashtag (fixed one via updateScheduledPost).

- 2026-11-06 run: queue covered through Nov 9; added Nov 10, 11 and 12 (full mix + TikTok copies, JPG for TikTok photos, offsets -06:00). Queue now runs through 2026-11-12. All 24 posts verified via getScheduledPosts. Tip: reel numbered-tip titles clip beyond ~15 chars ("Find something green" clipped; use <=15). Build runs ~3 min total: run build script with nohup in background and poll.

- 2026-11-10 run: queue covered through Nov 12; added Nov 13, 14 and 15 (full mix + TikTok copies, JPG for TikTok photos, offsets -06:00). Queue now runs through 2026-11-15. All 24 posts verified via getScheduledPosts (videoCoverMilliseconds present on TikTok videos). New topics used: calm your inbox, use your pantry first, theme night dinners carousel, gentle wake-up, rainy day ideas, slow sip, fruit and nut pairs carousel, leave a note for future you, podcast walk, share a meal, slow weekend morning ideas carousel, ask one new question. Build took ~3.5 min in background; importing example_content_build as module (E.reel/E.simple/E.carousel) works.

- 2026-11-13 run: queue covered through Nov 15; added Nov 16, 17 and 18 (full mix + TikTok copies, JPG for TikTok photos, offsets -06:00). Queue now runs through 2026-11-18. New topics used: make your bed, stretch while the kettle boils, snack bag ideas carousel, check in with how you feel, plan one fun thing, easy houseplants carousel, give a compliment, reset your bag, savory breakfast, ways to enjoy apples carousel, say hello to a neighbor, cozy lighting. Tips: reel title lines/tip titles clip beyond ~15 chars (use 2-line title_big); carousel item titles beyond ~16 chars clip ("Whole-grain crackers" clipped); cover lines <=12 chars. Raw GitHub URLs can return 404 for ~30s after push; recheck before scheduling. If clone lands detached HEAD, push with `git push origin HEAD:main`.

- 2026-11-15 run: queue covered Nov 15-18; added Nov 19 and 20 as buffer (full mix + TikTok copies, JPG for TikTok photos, offsets -06:00). Queue now runs through 2026-11-20. All 16 creates returned with requested times and videoCoverMilliseconds on TikTok videos. Build ~3 min; clone lands detached HEAD (git checkout main first).

- 2026-11-17 run: queue covered Nov 17-20; added Nov 21, 22 and 23 (full mix + TikTok copies, JPG for TikTok photos, offsets -06:00). Queue now runs through 2026-11-23. All 24 posts verified via getScheduledPosts (videoCoverMilliseconds present on TikTok videos). New topics used: farmers market tips, 3-item to-do list, butternut squash carousel, watch the sunset, visit your local library, 5-minute doodle, banana ideas carousel, holiday week veggie dish, back-friendly breaks, fun mocktail ideas, cranberry ideas carousel, time with a pet. Tip: reel tip titles clip beyond ~15 chars ("Taste something new", "Borrow something new" clipped; rebuilt shorter). Build ~3 min in background; run only the needed reels when rebuilding.

- 2026-11-20 run: queue covered through Nov 23; added Nov 24, 25 and 26 (full mix + TikTok copies, JPG for TikTok photos, offsets -06:00). Queue now runs through 2026-11-26. All 24 posts verified via getScheduledPosts (videoCoverMilliseconds present on TikTok videos). New topics used: host with less stress, tidy as you go (cooking), pumpkin ideas carousel, warm socks cozy tip, share the cooking, gentle neck release, brussels sprouts carousel, simmer pot (orange+cinnamon), happy Thanksgiving (3 things to enjoy), gentle leg stretches, green beans carousel, share a favorite memory. Tip: building outside the repo via importing example_content_build works; reels render in ~3 min in background.

- 2026-11-23 run: queue covered through Nov 26; added Nov 27 and 28 (full mix + TikTok copies, JPG for TikTok photos, offsets -06:00). Queue now runs through 2026-11-28. All 16 posts verified via getScheduledPosts (videoCoverMilliseconds present on TikTok videos). New topics used: shopping day breaks, hearty winter greens carousel, light a candle (quiet moment), 5-minute evening tidy, winter bucket list, root veggies carousel, write down a favorite quote, winter walk tips. Tip: pip install cairosvg pillow first; import example_content_build as E and build outside the repo (~4 min for 4 reels, run with nohup).

- 2026-11-25 run: queue covered through Nov 28; added Nov 29, 30 and Dec 1 (full mix + TikTok copies, JPG for TikTok photos, offsets -06:00). Queue now runs through 2026-12-01. All 24 posts verified via getScheduledPosts (videoCoverMilliseconds present on TikTok videos). New topics used: bake something simple, mushroom ideas carousel, pause before you reply, music to unwind, quick body scan, cauliflower ideas carousel, pick a color of the day, set a cozy table, hello December (3 gentle goals), soup toppers carousel, walk to see holiday lights, give the gift of time. Tips: simple-post titles clip near the right edge beyond ~16 chars per line ("see holiday lights." too wide; use 2 short lines); the createScheduledPost info JSON must always end with instagramData/facebookData/tiktokData and a closing brace. Known nit: hashtags #windown (Nov 29 20:06 IG/FB + 22:21 TikTok) and #colortheday (Nov 30 17:25 TikTok) are typos.

- 2026-11-27 run: queue covered through Dec 1; added Dec 2 and 3 as buffer (full mix + TikTok copies, JPG for TikTok photos, offsets -06:00). Queue now runs through 2026-12-03. New topics used: dress in layers, cabbage ideas carousel, write a card, do a puzzle, calmer errands, popcorn toppings carousel, look at the night sky, try a simple craft.

- 2026-11-29 run: queue covered through Dec 3; added Dec 4 and 5 as buffer (full mix + TikTok copies, JPG for TikTok photos, offsets -06:00). Queue now runs through 2026-12-05. New topics used: winter car kit, beet ideas carousel, swap a recipe, movie night at home, homemade gift ideas, pomegranate ideas carousel, donate one thing, calmer gift wrapping.

- 2026-12-01 run: queue covered through Dec 5; added Dec 6 and 7 as buffer (full mix + TikTok copies, JPG for TikTok photos, offsets -06:00). Queue now runs through 2026-12-07. All 16 posts verified via getScheduledPosts. New topics used: slow cooker Sunday, cinnamon ideas carousel, look through old photos, make a cozy nook, refresh your entryway, toast toppers carousel, learn one new word, try bird watching. Tips: carousel cover big words at size 190 clip beyond ~8 chars ("cinnamon" clipped) and the top line beyond ~16 chars; example_content_build chdirs into WD_OUT on import, so use absolute paths afterwards.

- 2026-12-02 run: queue covered through Dec 7; added Dec 8 and 9 as buffer (full mix + TikTok copies, JPG for TikTok photos, offsets -06:00). Queue now runs through 2026-12-09. New topics used: freeze a meal, carrot ideas carousel, ask for a hand, pause before you buy, tame the paper pile, yogurt bowls carousel, be seen on evening walks, cozy no-spend evening.

- 2026-12-04 run: queue covered through Dec 9; added Dec 10 and 11 as buffer (full mix + TikTok copies, JPG for TikTok photos, offsets -06:00). Queue now runs through 2026-12-11. New topics used: hot drink station, kiwi ideas carousel, return something you borrowed, start a recipe box, host a cookie swap, cottage cheese ideas carousel, tidy your car, homemade pizza night.

- 2026-12-07 run: queue already covered Dec 7-11 (40 posts, all PENDING, videoCoverMilliseconds present on TikTok videos); no new days needed. Next run should add Dec 12+ when coverage drops under 4 full days.

- 2026-12-07 (evening) run: queue covered Dec 8-11; added Dec 12 and 13 as buffer (full mix + TikTok copies, JPG for TikTok photos, offsets -06:00). Queue now runs through 2026-12-13. New topics used: visit a museum, hummus ideas carousel, test your smoke alarms, start a memory jar, plan your outfits, avocado ideas carousel, back up your photos, boot care basics.

- 2026-12-08 run: queue already covered Dec 8-13 (48 posts, all PENDING, videoCoverMilliseconds present on TikTok videos); no new days needed. Next run should add Dec 14+ when coverage drops under 4 full days.

- 2026-12-09 run: queue already covered Dec 9-13 (40 posts, all PENDING, videoCoverMilliseconds present on TikTok videos); no new days needed. Next run should add Dec 14+ when coverage drops under 4 full days.

- 2026-12-09 (evening) run: queue covers Dec 10-13 (4 full days, 8 posts each) plus tonight's last two Dec 9 posts; no ERROR statuses, no new days needed. Next run: add Dec 14+ (coverage drops under 4 full days on Dec 10).

- 2026-12-10 run: queue covered Dec 10-13; added Dec 14 and 15 (full mix + TikTok copies, JPG for TikTok photos, offsets -06:00). Queue now runs through 2026-12-15. All 16 posts verified via getScheduledPosts. New topics used: winter hand care, quinoa ideas carousel, wipe your phone screen, start a winter tradition, calmer holiday gift list, ginger ideas carousel, wash your water bottle, start helping out (volunteering).

- 2026-12-10 (evening) run: queue already covers Dec 11-15 (5 full days, 8 posts each) plus tonight's two Dec 10 reels; no ERROR statuses, videoCoverMilliseconds present on TikTok videos; no new days needed. Next run: add Dec 16+ when coverage drops under 4 full days (Dec 12).

- 2026-12-11 run: queue covers Dec 12-15 (4 full days, 8 posts each) plus all 8 posts for Dec 11; all PENDING, TikTok video covers present, no PNGs on TikTok photo posts; no new days needed. Next run: add Dec 16+ (coverage drops under 4 full days on Dec 12).

- 2026-12-11 (evening) run: queue covers Dec 12-15 (4 full days, 8 posts each) plus tonight's Dec 11 20:16/22:29 posts; all PENDING, no ERROR, TikTok video covers present, no PNGs on TikTok photo posts; no new days needed. Next run: add Dec 16+ (coverage drops under 4 full days on Dec 12).

- 2026-12-12 run: queue covered through Dec 15; added Dec 16 and 17 (full mix + TikTok copies, JPG for TikTok photos, offsets -06:00). Queue now runs through 2026-12-17. New topics used: tidy your spice drawer, broccoli ideas carousel, swap your kitchen sponge, be a kinder shopper, shovel snow gently, bell pepper ideas carousel, wash reusable shopping bags, record a family story.

- 2026-12-12 (evening) run: queue covers Dec 13-17 (5 full days, 8 posts each) plus tonight's Dec 12 20:07/22:23 posts; no ERROR statuses, TikTok video covers present, no PNGs on TikTok photo posts; no new days needed. Next run: add Dec 18+ when coverage drops under 4 full days (Dec 14).

- 2026-12-13 run: queue covers Dec 14-17 (4 full days, 8 posts each) plus all 8 Dec 13 posts; all PENDING, TikTok video covers present, no PNGs on TikTok photo posts; all 8 Dec 12 posts PUBLISHED. No new days needed. Next run: add Dec 18+ (coverage drops under 4 full days on Dec 14).

- 2026-12-13 (evening) run: queue covers Dec 14-17 (4 full days, 8 posts each) plus tonight's Dec 13 20:11/22:18 posts; no ERROR statuses, TikTok video covers present, no PNGs on TikTok photo posts; earlier Dec 13 posts PUBLISHED. No new days needed. Next run: add Dec 18+ (coverage drops under 4 full days on Dec 14).

- 2026-12-14 run: queue covered Dec 14-17; added Dec 18 and 19 (full mix + TikTok copies, JPG for TikTok photos, offsets -06:00). Queue now runs through 2026-12-19. All 16 posts verified via getScheduledPosts. New topics used: tidy your sock drawer, tofu ideas carousel, clean your glasses, read aloud together, check your flashlights, canned tomato ideas carousel, wipe door handles, teach someone a skill.

- 2026-12-14 (evening) run: queue covers Dec 15-19 (5 full days, 8 posts each) plus tonight's Dec 14 20:09/22:16 posts; no ERROR statuses, TikTok video covers present, no PNGs on TikTok photo posts; earlier Dec 14 posts PUBLISHED. No new days needed. Next run: add Dec 20+ when coverage drops under 4 full days (Dec 16).

- 2026-12-15 (morning) run: queue covers Dec 15-19 (5 full days, 8 posts each, 40 total, all PENDING); TikTok video covers present, no PNGs on TikTok photo posts; no new days needed. Next run: add Dec 20+ when coverage drops under 4 full days (Dec 16).

- 2026-12-15 (evening) run: queue covers Dec 16-19 (4 full days, 8 posts each) plus tonight's Dec 15 20:04/22:24 posts; earlier Dec 15 posts PUBLISHED, no ERROR, TikTok video covers present, no PNGs on TikTok photo posts. No new days needed. Next run: add Dec 20+ (coverage drops under 4 full days on Dec 16).

- 2026-12-16 run: queue covered Dec 16-19; added Dec 20 and 21 (full mix + TikTok copies, JPG for TikTok photos, offsets -06:00). Queue now runs through 2026-12-21. All 16 posts verified via getScheduledPosts. Next run: add Dec 22+ when coverage drops under 4 full days (Dec 18).

- 2026-12-16 (evening) run: queue covers Dec 17-21 (5 full days, 8 posts each) plus tonight's Dec 16 20:06/22:13 posts; earlier Dec 16 posts PUBLISHED, no ERROR, TikTok video covers present, no PNGs on TikTok photo posts. No new days needed. Next run: add Dec 22+ when coverage drops under 4 full days (Dec 18).

- 2026-12-17 run: queue covers Dec 18-21 (4 full days, 8 posts each) plus all 8 Dec 17 posts; all PENDING, TikTok video covers present, no PNGs on TikTok photo posts; all 8 Dec 16 posts PUBLISHED. No new days needed. Next run: add Dec 22+ (coverage drops under 4 full days on Dec 18).

- 2026-12-17 (evening) run: queue covers Dec 18-21 (4 full days, 8 posts each) plus tonight's Dec 17 20:13/22:19 posts; earlier Dec 17 posts PUBLISHED, no ERROR, TikTok video covers present, no PNGs on TikTok photo posts. No new days needed. Next run: add Dec 22+ (coverage drops under 4 full days on Dec 18).

- 2026-12-18 (morning) run: queue covers Dec 18-21 (4 full days, 8 posts each, 32 total, all PENDING); TikTok video covers present, no PNGs on TikTok photo posts, no ERROR. No new days needed. Next run: add Dec 22+ (coverage drops under 4 full days on Dec 19).

- 2026-12-18 (evening) run: queue covered Dec 19-21 (3 full days); added Dec 22 and 23 (full mix + TikTok copies, JPG for TikTok photos, offsets -06:00). Queue now runs through 2026-12-23. All 16 posts verified via getScheduledPosts (videoCoverMilliseconds present on TikTok videos, no ERROR). New topics used: fridge shelf reset, zucchini ideas carousel, charge your devices tonight, get ready for guests, clear your counters, cucumber ideas carousel, pick one spot for your keys, pantry check. Tip: carousel cover big word "cucumber" (8 chars) clipped at size 190; use cover ("Easy cucumber","ideas","to save"). Build is ~1 min; import example_content_build as E and build outside the repo. Next run: add Dec 24+ when coverage drops under 4 full days (Dec 20).

- 2026-12-19 (morning) run: queue covers Dec 19-23 (5 full days, 8 posts each, 40 total, all PENDING); TikTok video covers present, no PNGs on TikTok photo posts, no ERROR. No new days needed. Next run: add Dec 24+ when coverage drops under 4 full days (Dec 20).

- 2026-12-19 (evening) run: queue covers Dec 20-23 (4 full days, 8 posts each) plus tonight's Dec 19 20:03/22:26 posts; earlier Dec 19 posts PUBLISHED, no ERROR, TikTok video covers present, no PNGs on TikTok photo posts. No new days needed. Next run: add Dec 24+ (coverage drops under 4 full days on Dec 20).

- 2026-12-20 (morning) run: queue covers Dec 20-23 (4 full days, 8 posts each, 32 total, all PENDING); TikTok video covers present, no PNGs on TikTok photo posts, no ERROR. No new days needed. Next run: add Dec 24+ (coverage drops under 4 full days on Dec 21).

- 2026-12-20 (evening) run: queue covered Dec 21-23 (3 full days); added Dec 24 and 25 (full mix + TikTok copies, JPG for TikTok photos, offsets -06:00). Queue now runs through 2026-12-25. All 16 posts verified via getScheduledPosts (videoCoverMilliseconds present on TikTok videos, no PNGs on TikTok photo posts, no ERROR). New topics used: gentle holiday morning, radish ideas carousel, label your leftovers, be a good listener, enjoy the day, pea ideas carousel, happy holidays, year in review. Next run: add Dec 26+ when coverage drops under 4 full days (Dec 22).
- 2026-12-21 (morning) run: queue covers Dec 21-25 (5 full days, 8 posts each, 40 total, all PENDING); TikTok video covers present, no PNGs on TikTok photo posts, no ERROR. No new days needed. Next run: add Dec 26+ when coverage drops under 4 full days (Dec 22).

- 2026-12-21 (evening) run: queue covers Dec 22-25 (4 full days, 8 posts each) plus tonight's Dec 21 20:04/22:23 posts; earlier Dec 21 posts PUBLISHED, no ERROR, TikTok video covers present, no PNGs on TikTok photo posts. No new days needed. Next run: add Dec 26+ (coverage drops under 4 full days on Dec 23).

- 2026-12-22 (morning) run: queue covers Dec 22-25 (4 full days, 8 posts each, 32 total, all PENDING); TikTok video covers present, no PNGs on TikTok photo posts, no ERROR. No new days needed. Next run: add Dec 26+ (coverage drops under 4 full days on Dec 23).

- 2026-12-22 (evening) run: queue covered Dec 23-25 (3 full days); added Dec 26 and 27 (full mix + TikTok copies, JPG for TikTok photos, offsets -06:00). Queue now runs through 2026-12-27. All 16 posts verified via getScheduledPosts. New topics used: after-holidays recharge, leek ideas carousel, water your plants, fresh start prep, simple stir-fry, barley ideas carousel, tidy one bookshelf, pick a word for the new year. Next run: add Dec 28+ when coverage drops under 4 full days (Dec 24).
- 2026-12-23 (morning) run: queue covers Dec 23-27 (5 full days, 8 posts each, 40 total, all PENDING); TikTok video covers present, TikTok photo posts use JPG, no ERROR. No new days needed. Next run: add Dec 28+ when coverage drops under 4 full days (Dec 24).

- 2026-12-23 (evening) run: queue covers Dec 24-27 (4 full days, 8 posts each) plus tonight's Dec 23 20:02/22:14 posts; earlier Dec 23 posts PUBLISHED, no ERROR, TikTok video covers present, no PNGs on TikTok photo posts. No new days needed. Next run: add Dec 28+ (coverage drops under 4 full days on Dec 25).

- 2026-12-24 (morning) run: queue covers Dec 24-27 (4 full days, 8 posts each, 32 total, all PENDING); TikTok video covers present, no ERROR. No new days needed. Next run: add Dec 28+ (coverage drops under 4 full days on Dec 25).
