# Calendar refresh prompt

The scheduled task "Kseniia's Good News: calendar refresh" runs this every
Monday morning. It keeps `events.json` (the "Coming up" list in the Calendar
tab) covering the next three months in four languages, with festivities from
around the world for every day. It uploads only the week's changes, as a small
`calendar-…json` file, to the Drive folder; the GitHub Action merges them into
`events.json` and drops past events.

Importance scale for festivities (shown as dots): 5 worldwide (Christmas, Lunar
New Year, Ramadan), 4 major (one of the biggest celebrations of a large region
or faith), 3 big (a top national holiday or a world-famous festival), 2 notable
(a well-loved regional or city celebration), 1 local. "Big ones only" in the
page hides 1 and 2.

---

Refresh the "Coming up" calendar of the website "Kseniia's Good News". You prepare one small file of changes and upload it to a Google Drive folder; a GitHub Action merges it into the site. Keep it efficient: at most about 15 web searches.

Drive folder ID: 1PQ9DQwWpwxMzSrdW2zXacv0e8vumFiZ0

Step 1. Run `git clone --depth 1 https://github.com/OriolSansPlanell/kseniias-good-news /tmp/kgn` (read-only; do not call add_repo, do not push) and read /tmp/kgn/events.json. Note today's date; the window is today to three months from today. List the days in the window that have no event with category "Culture" (multi-day events cover every day from "date" to "end"); most of them will be in the last week of the window.

Step 2. Research, with WebSearch in standard mode:
 - Culture (the main job): festivities and cultural celebrations from all over the world for the days without one, so that every day has at least one. Spread them across regions: China, Japan, Korea, Southeast Asia, India and South Asia, the Middle East and Iran, Africa, Russia and Eastern Europe, Western Europe (including Catalonia and France), the Americas and Oceania. Religious feasts, folk traditions, carnivals, lantern, light, snow and harvest festivals and national days with festive customs all count. Prefer joyful festivities; leave out remembrance days. Big days usually deserve several entries from different countries.
 - Sky: meteor shower peaks, eclipses, supermoons, planets at opposition or close together, bright comets.
 - Space: launches, arrivals, landings and milestones of science or crewed missions (not routine satellite launches).
 - Awards: major prize announcements and ceremonies.
 - Environment, Society and Science: big climate, nature or humanitarian conferences, UN international days with a positive theme, science events open to the public.
 Check every date on an official or reputable page; lunar, Hindu, Islamic, Jewish and movable Christian dates change every year, so never assume last year's date. If only the month is known, use "YYYY-MM". Also re-check events already in the list whose dates can move (launches, arrivals, Ramadan and Eid, festivals whose dates are announced late) and fix them.

Step 3. Write only the changes to /tmp/changes.json as {"upsert": [new or corrected events], "remove": [ids of events that were cancelled or are wrong]}. Do not copy unchanged events; past events are dropped automatically. Each event is {"id": short-slug-with-year, "date": "YYYY-MM-DD" or "YYYY-MM", "end": optional "YYYY-MM-DD", "at": optional exact UTC time for launches, "category": one of Culture, Sky, Space, Awards, Environment, Society, Science, "title": at most 12 words, "summary": at most 35 words in your own words (for festivities: what people do, eat, wear or see), "link": the page you checked the date on, "i18n": {...}}. Festivities also need "where" (countries, region or city, at most 8 words) and "importance": 5 worldwide (Christmas, Lunar New Year, Ramadan), 4 major (one of the biggest celebrations of a large region or faith), 3 big (a top national holiday or a world-famous festival), 2 notable (a well-loved regional or city celebration), 1 local. Other events may have an importance too, but it is optional. An upserted event replaces the old one with the same id completely, so include its translations.

Step 4. Translate (one Haiku helper) the title, summary and where of every upserted event. Write them to /tmp/events_en.json, then start one Agent call with model "haiku" and subagent_type "general-purpose": "Translate the title, summary and where (if present) of each event in /tmp/events_en.json from English into Catalan (ca), French (fr) and Russian (ru). Keep names, numbers and dates exactly; natural, neutral style. Write /tmp/events_tr.json shaped {"<id>": {"ca": {"title": ..., "summary": ..., "where": ...}, "fr": {...}, "ru": {...}}} and check it parses with python3 -c \"import json; json.load(open('/tmp/events_tr.json'))\". Reply with one line." Put the translations into each event's "i18n". If the helper fails, translate yourself.

Step 5. Run `cd /tmp/kgn && python3 scripts/calendar_data.py update-events /tmp/changes.json --out /tmp/calendar_upload.json`. Fix any problem it prints and run it again. If there are no changes at all, skip the upload.

Step 6. Upload with the Google Drive create_file tool (load it with ToolSearch "select:mcp__Google_Drive__create_file" if needed): title = the file name the check printed (calendar-YYYYMMDDTHHMMZ.json), parentId = the folder ID above, textContent = the exact contents of /tmp/calendar_upload.json, contentMimeType = "application/json", disableConversionToGoogleType = true.

Step 7. Finish with one line: how many events were added, changed and removed, and whether every day in the window now has a festivity.
