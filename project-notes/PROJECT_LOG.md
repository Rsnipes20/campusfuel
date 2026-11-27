# CampusFuel project log

Student: Ryder Campbell  
Startup: CampusFuel  
Live site: https://rsnipes20.github.io/campusfuel/  
Repository: https://github.com/Rsnipes20/campusfuel

## Session — November 5, 2026 — building the first tracker

I wanted a simple way to keep track of what I ate around classes and the gym. My first prompt was “tracking claories”.

The first version had 16 sample foods. I could look up a food, choose a meal and enter how much I ate. The diary showed daily totals, saved favourites and kept entries in the same browser. It also had a weekly view and a CSV download.

In one test, adding a banana and a half brought the total from 950 to 1,108 calories. The entry was still there after refreshing the page. The test also turned up a rounding problem, which is in the table below. The preview needed its own folder to open properly. At this point the tracker was ready to try, but the code hadn’t been committed.

## Session — November 5, 2026 — setting up GitHub

My prompt was “continue once you've analyzed the video”. The setup followed the steps shown in the instructor’s video. The repository started from the course template, with a separate copy of the original instructions. The first repository commit was `f1f7cd7`.

The goal for this sitting was to get the tracker into the right place so someone else could open it. The code passed a basic check. The next step was to publish it and try the live link.

### November 5 continued — trying the live site

The tracker went live on GitHub Pages with commit `1a9e79d`. Removing the banana entry brought the total back to 950. The tracker also rejected zero servings. The weekly view opened, and the Week 12 example showed how many favourites and routines someone might have saved by then.

Saving a favourite worked, but the count on the Progress page stayed the same. After the fix, the count updated as soon as someone saved a food. The CSV download started successfully. Its contents were checked in a later test.

## Session — November 6, 2026 — making foods easier to find

I asked for a “basic web category of foods” because scrolling through one long list would get annoying. The catalogue grew to 44 sample foods in nine categories. Someone could now pick a category, type a food name or view their favourites. The update kept foods that were already in a saved diary.

Searching for broccoli under Vegetables gave one result, and adding two servings raised the sample total from 950 to 1,020 calories. Clearing the filters brought back all 44 foods. This update went live in commit `edb367e`.

I also picked the audience and price I wanted to explore. Basic tracking would be free for students, with a possible meal planner for $3 CAD a month. I still need to find out whether students would pay for it.

## Session — November 12, 2026 — checking the rubric and fixing problems

My request was “i want you to revise and go over it, make any updates necessary”. The README still said 16 foods, so it was updated to 44. The review also added the table of problems below and put the three reflection questions back in the log.

One problem was easy to miss. If the browser couldn’t save a meal, a regular message quickly covered up the warning. Someone could close the page thinking their lunch was saved. The warning now stays on screen. The buttons for adding, saving and removing foods were also made bigger for small screens.

The 21 automated checks covered features like saving meals, filtering foods and exporting the diary to CSV. The changes were committed as `28a11f7`, “Review rubric requirements and improve demo storage reliability”. I still haven’t checked the layout on a physical phone.

## Session — November 27, 2026 — final check of the live site

I asked ChatGPT to review the project against the assignment guide and grading rubric. ChatGPT tested the published site in a desktop browser. Searching for banana under Fruit and adding 1.5 servings brought the sample total from 950 to 1,108 kcal. The entry was still there after a refresh. Removing it took the total back to 950. The Progress page showed seven days, and changing the example to Week 12 on the Why it matters page showed 84 days of history, 18 favourites and eight repeat meal routines.

### AI help on the project

I chose the calorie-tracking problem, the student audience and the proposed $3 CAD monthly price for meal planning. ChatGPT helped build and deploy the prototype, ran the checks described above and helped draft and edit project notes.

## Things that broke

| Date | What went wrong | How it was checked | What fixed it |
| --- | --- | --- | --- |
| Nov 5 | Calories eaten and calories left could add up to one calorie too many or too few. | Compared both totals after adding part of a serving. | The app rounds calories eaten first, then subtracts that number from the daily target. |
| Nov 5–6 | Saving a favourite didn’t update the count on the Progress page. | Saved a food and checked the count. The live site also loaded an older copy of the code. | Update the count when a favourite changes and make the browser load the new code. |
| Nov 12 | The warning disappeared when a meal failed to save. | Blocked saving and checked which message stayed on screen. | Give the warning its own space so it stays visible. |
| Nov 12 | The browser could load a saved favourite for a food that didn’t exist. | Loaded a diary with an invalid food number. | Check saved favourites before loading them. If the data is damaged, explain why the sample week is showing. |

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

The thing that surprised me was how easily I could take a look at the tracker and think that it was working. One test showed that adding a banana and a half brought the total from 950 to 1,108 calories. To me it seemed to be a good estimate. I'd have been there. The issue arose because of the difference in the number of calories consumed and the number of calories remaining to be consumed per day. The app had rounded the two numbers. If I saw that on my phone, I would wonder if I had entered my snack, but one calorie wouldn't affect what I had for supper. That example gave me an idea of why it's a good idea to test both numbers.

### Which parts were easy, and which were hard? Why?

I had no trouble in selecting the idea. I had been working out for around 3 years and was starting to forget what I ate between workouts. I was able to remember that I had a snack at supper time, but sometimes I could not remember how much I did have. This left me with a fairly good understanding of what I wanted. I just wanted to select a food and get on with my day. 

The challenge was to decide on the student's price. I wanted tracking to be free because that's what I would use the most. I said $3 CAD a month for meal planning, but I'm not sure how often the students would plan ahead. I would attempt to use a sample planner with a few students and see if they actually filled in the planner during a regular week.

### If a competitor had the same AI tool, how long would it take them to copy your site?

I believe it's possible to create a comparable demo over a weekend. They could be able to click on the site and view how the food search, diary and favourites functions. Getting the campus meals right is going to take longer. In my demo I have 44 imaginary foods. If the dining hall had reduced the size of the wrap, the app would continue to display the previous size until someone checked it. Often I would want to grab the right serving in a matter of seconds when purchasing that wrap for lunch. That would be the thing I would spend more time on if I continued working on CampusFuel.
