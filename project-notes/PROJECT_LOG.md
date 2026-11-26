# CampusFuel project log

Student: Ryder Campbell  
Startup: CampusFuel  
Live site: https://rsnipes20.github.io/campusfuel/  
Repository: https://github.com/Rsnipes20/campusfuel

## Session — November 5, 2026 — building the first tracker

I wanted a simple way to keep track of what I ate around classes and the gym. I gave ChatGPT the assignment files and the professor’s template. My first prompt was “tracking claories”. ChatGPT wrote the code and ran the tests described in this log.

The first version had 16 sample foods. I could look up a food, choose a meal and enter how much I ate. The diary showed daily totals, saved favourites and kept entries in the same browser. It also had a weekly view and a CSV download.

In one test, adding a banana and a half brought the total from 950 to 1,108 calories. The entry was still there after refreshing the page. The test also turned up a rounding problem, which is in the table below. The preview needed its own folder to open properly. At this point the tracker was ready to try, but the code hadn’t been committed.

## Session — November 5, 2026 — setting up GitHub

I asked ChatGPT to “continue once you've analyzed the video”. It checked screenshots from the instructor’s video to follow the setup. It created the CampusFuel repository from the course template and kept a copy of the original instructions. The first repository commit was `f1f7cd7`.

The goal for this sitting was to get the tracker into the right place so someone else could open it. The code passed a basic check. The next step was to publish it and try the live link.

### November 5 continued — trying the live site

ChatGPT published the tracker on GitHub Pages in commit `1a9e79d` and opened the live site. Removing the banana entry brought the total back to 950. The tracker also rejected zero servings. The weekly view opened, and the Week 12 example showed how many favourites and routines someone might have saved by then.

Saving a favourite worked, but the count on the Progress page stayed the same. ChatGPT changed the page so the count updated as soon as someone saved a food. The CSV download started successfully. Its contents were checked in a later test.

## Session — November 6, 2026 — making foods easier to find

I asked for a “basic web category of foods” because scrolling through one long list would get annoying. ChatGPT expanded the catalogue to 44 sample foods in nine categories. Someone could now pick a category, type a food name or view their favourites. The update kept foods that were already in a saved diary.

ChatGPT tried searching for broccoli under Vegetables. One result came up, and adding two servings raised the sample total from 950 to 1,020 calories. Clearing the filters brought back all 44 foods. This update went live in commit `edb367e`.

I also picked the audience and price I wanted to explore. Basic tracking would be free for students, with a possible meal planner for $3 CAD a month. I still need to find out whether students would pay for it.

## Session — November 12, 2026 — checking the rubric and fixing problems

My request was “i want you to revise and go over it, make any updates necessary”. ChatGPT checked the project against the rubric. The README still said 16 foods, so it was updated to 44. The review also added the table of problems below and put the three reflection questions back in the log.

One problem was easy to miss. If the browser couldn’t save a meal, a regular message quickly covered up the warning. Someone could close the page thinking their lunch was saved. The warning now stays on screen. The buttons for adding, saving and removing foods were also made bigger for small screens.

ChatGPT ran 21 automated checks, including saving meals, filtering foods and checking the numbers in the CSV export. The changes were committed under “Review rubric requirements and improve demo storage reliability”. I still haven’t checked the layout on a physical phone.

## Things that broke

| Date | What went wrong | How it was checked | What fixed it |
| --- | --- | --- | --- |
| Nov 5 | Calories eaten and calories left could add up to one calorie too many or too few. | ChatGPT compared the two numbers after adding part of a serving. | The app rounds calories eaten first, then subtracts that number from the daily target. |
| Nov 5–6 | Saving a favourite didn’t update the count on the Progress page. | ChatGPT saved a food and checked the count. The live site also loaded an older copy of the code. | Update the count when a favourite changes and make the browser load the new code. |
| Nov 12 | The warning disappeared when a meal failed to save. | ChatGPT blocked saving during a test and checked which message stayed on screen. | Give the warning its own space so it stays visible. |
| Nov 12 | The browser could load a saved favourite for a food that didn’t exist. | ChatGPT tried loading a diary with an invalid food number. | Check saved favourites before loading them. If the data is damaged, explain why the sample week is showing. |

## What a real version would need

| Feature | Why it matters | Expected work or cost |
| --- | --- | --- |
| Verified food catalogue | The demo uses made-up foods. A student needs the right numbers for the meal they bought. | Medium to high. Someone has to collect the information and keep it current. |
| Secure accounts | A student should be able to log breakfast on a laptop and see it on their phone. | Medium. Use a hosted login service (SaaS) and check that each person can only open their own diary. |
| Hosting, database and backups | Entries should still be there if someone clears their browser. | Medium. Pay for a managed platform (PaaS) and test that a backup can restore lost entries. |
| Privacy controls | Students should be able to download or delete their diary. | Medium to high. Build those options and check that deletion works. |
| Support and monitoring | Someone needs to notice when the app goes down and answer questions. | Ongoing staff time and the cost of helpdesk software. |
| Payments | A paid meal planner would need a way to handle subscriptions. | Medium. Connect a billing service (SaaS) and budget for its fees. |
| Serving-size checks | If the dining hall changes a portion, someone needs to check the new amount. | Ongoing time for a qualified reviewer to check reports and correct entries. |

These are rough estimates. The demo runs in the browser and has no paid features.

## Reflection

### What surprised you most about building software with AI?

What surprised me was how easy it was to look at the tracker and assume it worked. When ChatGPT added a banana and a half during testing, the total went from 950 calories to 1,108. That looked reasonable to me. I probably would have stopped there. The problem showed up when the calories eaten and the calories left didn’t quite add up to the daily goal. The app had rounded both numbers. One calorie wouldn’t affect what I had for supper, but if I saw that on my phone, I’d wonder if I had entered my snack wrong. That example helped me understand why it’s worth checking both numbers.

### Which parts were easy, and which were hard? Why?

Choosing the idea was easy for me. I’d been going to the gym for about three years and kept forgetting the small things I ate between classes. By supper I could remember having a snack, but sometimes I couldn’t remember how much I had. That gave me a pretty clear idea of what I wanted. I wanted to pick a food, enter the amount and get on with my day.

The harder part was choosing what students might pay for. I wanted tracking to be free because that’s the part I’d use most. I suggested $3 CAD a month for meal planning, but I’m still unsure how often students would plan meals ahead. I’d try a sample planner with a few students and see whether they actually used it during a normal week.

### If a competitor had the same AI tool, how long would it take them to copy your site?

I think someone could make a similar demo in a weekend. They could open the site and see how the food search, diary and favourites work. What would take longer is getting the campus meals right. My demo has 44 fictional foods. If the dining hall changed the size of a wrap, the app would keep showing the old portion until someone checked it. As a student buying that wrap for lunch, I’d want to find the right serving quickly. That’s the part I’d spend more time on if I kept working on CampusFuel.

*AI use: ChatGPT helped write this log and reflection from my project decisions and the recorded tests.*
