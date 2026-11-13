# CampusFuel project review

Reviewed November 12, 2026 against the supplied rubric, writing guide and project slides. This is feedback and a completion checklist, not a graded business case or a personal reflection.

## Overall status

The prototype has a working diary, food search with 44 fictional foods across nine categories, favourites, progress totals, CSV export and an interactive switching-cost illustration. The largest remaining gap is the written submission: BUSINESS_CASE.md is still a worksheet and the reflection has not been written. The project is not ready for final submission yet.

## Rubric review

| Criterion | Points | Current finding and next action |
| --- | --- | --- |
| Value proposition and IT | 10 | Target and proposed model are recorded: gym-going university students, free tracking, optional CAD $3/month planning. Explain the current alternative and why students would switch; connect automatic calculations and reusable entries to service delivery. |
| Network effects | 15 | The current private tracker has no direct network effect. Explain why another user's arrival does not improve an existing diary. Distinguish growth, personal history and switching costs. Link to Why it matters and explain standalone usefulness at launch. |
| Imitation resistance | 20 | Do not claim the interface is a moat. Evaluate specialised reliable food data, routines/history and trust against all four VRIN tests. State what exists versus what is proposed. Add a reasoned estimate of competitor copying time and explain what could strengthen over time. |
| Cloud, operations and risk | 10 | The log now maps real requirements to service types and effort assumptions. Explain your choice and cross-reference that table. Include outage recovery, provider price increases, portability, privacy and food-data corrections. |
| Prototype shows the business | 20 | Diary flow, progress dashboard and interactive history selector are implemented. The selector uses invented scenarios, not measured retention or network growth. Keep those labels. |
| Prototype works and is usable | 10 | Twenty-one automated DOM checks passed and JavaScript syntax passed. Saving warnings and invalid saved-data handling improved. Responsive CSS and larger controls are included; visual phone/laptop testing remains necessary. |
| Build log and reflection | 15 | Earlier dated sessions retained, running breakages table added, original three reflection questions restored. Write a genuine 300–500-word reflection and record future work as it happens. |

No numeric grade is predicted: unfinished writing, visual checks and the instructor's assessment prevent a reliable estimate.

## Write the business case

Keep the six numbered section headings in BUSINESS_CASE.md. The guide suggests about 1,500 words total: roughly 200 for the idea, 200 for IT, 300 for network effects, 450 for imitation resistance, 200 for operations and 150 for risks. Those rounded targets total 1,500. Text beyond 1,800 words is not graded.

Use your own reasoning, examples and wording. The existing separate AI review draft is brainstorming material, not a submission to paste unchanged. Its older references to 16 foods and unapproved pricing are superseded by the current repository: 44 foods, nine categories, and the model recorded as approved in the November 6 log. No pilot, revenue, partnerships or verified nutrition outcomes have been established.

End the business case with a truthful AI-use line describing the actual help. The assignment permits AI code, brainstorming and feedback but requires your business-case argument and words to be yours. Replace worksheet prompts before submission.

## Hands-on checks

1. Open the live site on a laptop and phone. Confirm no horizontal scrolling or clipped controls on all three views.
2. Add 1.5 servings of Banana to Sunday's sample diary: 950 becomes 1,108 displayed calories and 1,092 remaining at the 2,200 demo goal. Reload, remove the added entry, and verify 950 returns.
3. Combine a food category and search, try no matches, clear filters, and save a favourite. Confirm Progress updates.
4. Download and open the CSV; confirm the rows match your current diary. Try reset cancellation, then confirm reset.
5. On Why it matters, switch Week 1 to Week 12. Explain why accumulated history can create switching costs without creating a network effect.

Record only checks you actually perform. The assistant's DOM tests are not a substitute for your personal observations or real-device visual checks.

## Submission

Both graded documents belong in project-notes in the GitHub repository. Commit your final writing and verify it is visible on github.com. Submit only the live website and repository links on Moodle by Friday, November 27, 2026 at 11:59 pm. The instructor grades the repository at the deadline.

Keep the student-prototype footer and fictional-data labels. Do not add real login/payment forms, personal customer information, API keys, external libraries, CDN links or build dependencies. These are explicit rubric deduction items.
