# CampusFuel project log

Student / driver: Ryder Campbell

Startup name: CampusFuel 
Live site: https://rsnipes20.github.io/campusfuel/
Repository: https://github.com/Rsnipes20/campusfuel

## Session — November 5, 2026 — AI-assisted initial build

- User direction: “tracking claories”; “i want you to make it all for me”. User supplied the professor's GitHub template and assignment files.
- Tool: ChatGPT. This was not a Copilot session and was not performed by the student in Codespaces.
- Goal: prepare a plain HTML/CSS/JavaScript calorie-tracker prototype, based on the template's file structure and assignment restrictions.
- Work completed: replaced the sample listing experience with food search, four meal categories, fractional servings, calorie/macro totals, favourites, a seven-day view, local browser persistence, CSV export and a switching-cost illustration.
- Data: 16 fictional food entries. No account, payment, real nutrition API, personal identifiers or external libraries.
- Check results: JavaScript syntax passed. In-browser adding 1.5 bananas increased the initial 950 calories to 1,108 displayed calories; the entry survived reload. Removal and the Week 12 illustration were checked.
- Problem found: rounding the consumed and remaining calories independently could produce a one-calorie discrepancy. Remaining calories now use the rounded consumed total.
- Preview setup issue: the preview service required a subdirectory instead of the site root. A separate preview copy solved this; preview configuration is excluded from the student deliverable.
- Commit status: no student GitHub commits made. Do not present this session as several sessions or fabricate commit history.
- Business case: a worksheet was prepared. The student's final reasoning and writing are still needed.

## What a real version would need

| Feature | Why needed | Relative effort/cost assumption |
| --- | --- | --- |
| Verified food database | Demo entries are fictional and cannot support real dietary decisions | Medium to high: licensing, review and updates |
| Secure accounts | Sync records across devices without exposing them | Medium: hosted authentication service (SaaS), access rules and security testing |
| Application hosting, database and backups | Durable histories beyond one browser and shared access across devices | Medium: managed application/database platform (PaaS), migrations and tested restores; IaaS would add server management work |
| Privacy controls | Consent, export, deletion and limited retention | Medium to high: design, implementation and review |
| Support and monitoring | Find failures and help users | Ongoing staff plus helpdesk software (SaaS); monitor outages and spending |
| Payment provider | Only if premium features are sold | Medium: hosted billing service (SaaS), integration and ongoing fees |
| Qualified nutrition review and corrections | Review serving sizes and correct errors; moderate shared recipes only if introduced later | Ongoing specialist and moderation staff cost |

These are relative estimates, not vendor quotes. No paid features or cloud services were configured.

## Session — November 5, 2026 — repository setup and deployment preparation

- User direction: “i want you to do all of this”, then “continue once you've analyzed the video”.
- Tool and operator: ChatGPT acting with the student's authorization; not a student-operated Copilot session.
- Reviewed sampled screen frames across the 28-minute 35-second instructor video. No audio transcript was available. Visible workflow: local VS Code demonstration, template copy, Codespaces, AI edits, preview repair, commits, project log, GitHub Pages.
- Created Rsnipes20/campusfuel through GitHub's Use this template flow. Initial commit: f1f7cd73212d7c3f74ac956ca84ae070f5a2b7ea.
- Reused the previously prepared CampusFuel prototype rather than claiming a new independent build. Preserved the original template README separately.
- JavaScript syntax checks passed for app.js and data.js. Browser checks and deployment verification are pending at this checkpoint.
- Planned commit: Add CampusFuel tracker and honest project worksheets.
- The business case remains a student writing worksheet, and the personal reflection is unfinished.

## Session continuation — November 5, 2026 — live testing and publishing

- Committed the prepared tracker: 1a9e79ddc21afda105adc203ffea0b65089131ab (Add CampusFuel tracker and honest project worksheets).
- Enabled GitHub Pages from main, repository root, with required HTTPS. GitHub reported the site live; opened the deployed page successfully.
- Created the Codespace “ubiquitous system”. VS Code opened with the project files; it initially shows Restricted Mode. No Copilot prompt was sent in this workspace.
- Live browser checks passed: sample total 950 kcal; adding 1.5 bananas produced 1,108 kcal displayed and 1,092 remaining; persisted after reload; removing the entry restored 950; zero servings were rejected; favourites filter and empty search worked; weekly view rendered; Week 12 simulation showed 84 days, 18 favourites and 8 routines.
- CSV export triggered a successful browser download. The downloaded bytes were not accessible to the local checker, so CSV contents were not independently parsed in this session.
- Issue found: the progress page's favourites count did not refresh immediately after saving a favourite. Added renderProgress() to the favourite-toggle handler. This is a real observed bug and repair, not a fabricated session.
- Responsive CSS is included. Desktop browser rendering was reviewed; an actual phone check is still needed by the student.
- Business-case writing and personal reflection remain for the student. No claims of interviews, user research, or completed student practice have been added.


## Session — November 6, 2026 — expanded food catalogue

- User requested a basic food category/search expansion and asked the assistant to choose whichever fits the rubric. Selected fictional local sample data, consistent with the assignment; no external nutrition API or libraries.
- User approved targeting university students who go to the gym, free basic tracking and a proposed CAD $3/month planning tier. This is a proposed business model, not an implemented payment feature or validated demand.
- Expanded from 16 to 44 fictional foods across nine categories. Added a labelled category selector, matching-food count and clear-filters button. Category, text search and favourites filter work together. Existing food IDs remain stable for saved diaries.
- Versioned both data and application script links to avoid reusing an older catalogue or application script after publishing.
- Assistant checks passed: JavaScript syntax and all 44 food records validated; Vegetables plus “broccoli” returned one matching food; two servings added 70 kcal (950 to 1,020); the entry persisted after reload; the favourites filter included the saved food; an incompatible category/search showed an empty state; clearing filters restored all 44 foods. Test additions were removed afterwards.
- Published feature commit: edb367e5d3f06206a798d49fbf5173ab7937deeb. GitHub Pages deployment succeeded. Desktop category display reviewed; no phone check or student-performed test is claimed.


## Session — November 12, 2026 — rubric review and reliability fixes

- Operator: ChatGPT, at Ryder's request. Key prompt: “i want you to revise and go over it, make any updates necessary”.
- Reviewed the newly supplied writing guide, rubric and project slides against the current repository at b1f7445. The repository is newer than the original ZIP.
- Corrected the README's outdated 16-food description to 44 foods across nine categories. Restored the business-case section titles, added the recorded pricing decision and a truthful worksheet AI-use line, and clarified the need for competitor time estimates and a cross-reference to this operations table.
- Added the missing running breakages table and restored the instructor's three reflection questions. Earlier session records are preserved; no extra work sessions, interviews or student tests have been invented.
- Code review found that a failed local save showed a short warning immediately overwritten by the normal action message. A persistent storage warning now remains visible, and malformed saved favourites or JSON fall back to the sample week with an explanation.
- Increased small add/favourite/remove controls to 44 pixels and added wrapping for very narrow screens. These are CSS improvements, not a claim of completed physical-phone testing.
- Checks: JavaScript syntax passed. Twenty-one automated DOM checks covered food/category counts, totals and rounding, reload, invalid servings, favourites, filters, navigation, simulation, CSV values, reset/cancel and storage failures. The CSV fixture was corrected to match the fictional Banana record's 26 g of carbs per serving (39 g at 1.5 servings); no nutrition-data change was needed.
- Test environment limitation: local Chromium could not launch, so automated DOM tests do not prove visual layout or native downloads. Test dependencies were kept outside this repository; the submitted website still has no libraries, package files or build tools.
- Commit message for this work: “Review rubric requirements and improve demo storage reliability”. The resulting repository commit records the actual timestamp.
- Still needed: the student's business-case reasoning and wording, a 300–500-word personal reflection, and hands-on phone/laptop checks.

## Things that broke (running list)

| Date | What went wrong | What we tried | What finally fixed it |
| --- | --- | --- | --- |
| Nov 5 | Independent rounding could make remaining calories differ by one | Compared fractional-serving totals | Calculate remaining from the rounded consumed total |
| Nov 5–6 | Saving a favourite left the Progress count stale | Updated the favourite handler; live page initially loaded older code | Refresh Progress on favourite changes and version the script URL |
| Nov 12 | Normal action messages overwrote failed-save warnings | Inspected save and announce call order; reproduced with blocked storage in DOM test | Persistent warning separate from temporary action status |
| Nov 12 | Invalid favourite IDs could be accepted from saved storage | Loaded malformed saved state in DOM test | Validate favourite IDs and uniqueness, with visible fallback notice |

## Reflection

### What surprised you most about building software with AI?

The one-calorie bug surprised me. When ChatGPT tested the tracker, adding a banana and a half took the daily total from 950 calories to 1,108. If I saw that on my phone, I’d probably move on because the number went up like I expected. What I wouldn’t have thought to check was whether the calories I’d eaten and the calories I had left still added up to my daily target. The app rounded each number separately, so sometimes they were off by one. One calorie wouldn’t change what I ate for supper, but seeing two numbers disagree would make me wonder if I’d logged something wrong. ChatGPT wrote the code and ran that test. For me, the interesting part was realizing how easily I could have missed the problem just by looking at the screen.

### Which parts were easy, and which were hard? Why?

Picking the idea was easy. I’d already spent about three years going to the gym, and I knew exactly where I lost track of what I ate. I could remember breakfast and supper. It was the little things I grabbed between classes that I’d forget by the end of the day. That also made it easy to decide what belonged on the main screen. I wanted to log a portion quickly and see my calories and protein.

The harder part was figuring out what I could actually charge for. I chose to keep tracking free and suggested $3 CAD a month for meal planning. I know why I’d open the app after eating a snack. Whether I’d open it the night before to plan tomorrow’s meals is a different question. I’d want to see students use a sample planner for a few days before spending time building it.

### If a competitor had the same AI tool, how long would it take them to copy your site?

My guess is a weekend for a similar demo. Someone can open CampusFuel and see how the search, favourites and diary work. The part I think would take longest is keeping the campus meals accurate. Right now the tracker has 44 fictional foods. If the dining hall started serving a smaller wrap next week, someone would have to notice, check the new portion and update the entry. That’s where I’d put extra time if I kept working on CampusFuel. As a student standing in line for lunch, I’d care more about finding the exact wrap in my hand than how many foods the app could list.

*AI use: ChatGPT drafted this reflection using my project decisions and the tests recorded in this log.*
