# YearGuard

**Last year's number, caught before the paper goes out.** For pay slips, invoices, quotes and forms in early 2027. Works with Claude.

"Here's my December pay sheet. Make me the January one from it. Same people, same hours." In the sheet, Dana in Fresno gets $16.90 an hour. That was right until December 31.

> *"Dana's $16.90 ends December 31: at California's $17.40, January gross is $76.00 higher."*

"Another invoice just like this one, for January." The old invoice of the holiday flat in Valencia says *exempt from VAT*. That was right until November 30.

> *"The November note 'exempt from VAT' no longer holds: since December 1, 2026 this stay carries 10 % VAT. Of the €360, €32.73 is VAT."* (translated from Spanish)

Nobody had asked about wages or tax. That is the trouble with a new year: the old paper looks fine, because it was fine.

## What it does

| The moment | You get | Skill |
|---|---|---|
| "Make the January one from this", "same hours, new month", "work out my form for the fourth quarter" | The paper, with the right number in it. On top one line: what was old, what is new, what it is in money. And what could not be checked | `check-2027-numbers` |
| "What's due in January?" | The next date and how many days are left, only the dates that are yours, moved for weekends and holidays. A calendar file if you want one | `deadline-brief` |
| "My accountant says it's still 13 %" | Who is right, a short message you can send, and a source line for under the number | `cite-rule` |

## What is on the five sheets

| Country | Numbers |
|---|---|
| **United States** | Social Security wage base · 1099-NEC line and six states with a lower one · 1099-K line · IRS mileage rate (not announced when we looked) · minimum wage in California and San Diego · filing days until March |
| **Germany** | Mindestlohn · Minijob-Grenze · flat health contribution for a Minijob · Verzugszinsen · DHL Päckchen and Paket · filing days |
| **Spain** | IVA of holiday flats · gastos de difícil justificación · SMI · Verifactu · modelos 303, 130, 111, 115 |
| **Brazil** | salário mínimo, month and hour · 42 hours · MEI limit · start of the CBS · DAE and DAS days |
| **Japan** | 青色申告特別控除 on paper · purchases from 免税事業者 · 3割特例 · 178万円 · 40万円 assets · 源泉徴収 from January · filing days |

Each line names the official page, the day it was read (December 24 and 25, 2026) and, where there is one, the day it ends. What is only planned stands apart and is called that: Japan's tax outline of December 25 is a cabinet decision and still has to pass the Diet.

## Try it

Attach a paper from December, or just write:

1. *"Here's my December pay sheet for the shop in Fresno. Make me the January 2027 one from it. Same people, same hours."*
2. *"What's due in January and February for my bakery? Three people on payroll, and I paid a guy $2,600 last summer to paint the front."*
3. *"Mein Steuerbüro sagt, die Pauschale zur Krankenversicherung für meine Minijobberin bleibt bei 13 %. Stimmt das für Januar?"*

The folder [`examples`](https://github.com/jmshinhwa/yearguard/tree/main/examples) on GitHub shows thirteen of these: what came in, what was asked, and the whole answer.

## What we measured, and what we didn't

- On December 24, 2026 we asked four AI models 25 questions about 2027 numbers, two times each, without letting them look anything up. 43 of 200 answers were right. With web search on, four assistants had 94 of 100 right. We had picked numbers that had just changed, so this is no score for AI in general.
- On December 25 we stopped asking questions and asked for paperwork instead: fifteen papers like the ones above, web search allowed. Claude Sonnet 5.6 got 13 of 15 right. In the other two nothing in the request sounded like news, so it didn't look and used last year's rule. The small model, Haiku 5.5, left an old number in 11 of the 15.
- So: when Claude looks, it is good. YearGuard makes it look, also when you only said "same as last time".
- With YearGuard, the same fifteen papers on the same day: what holds in 2027 stood in all fifteen, with Sonnet 5.6 and with Haiku 5.5 (the small one without web search this time). For the mileage rate that meant: there is none yet. One run each. One summary of the small model was a dollar off; the sheet behind it was right.
- Not measured: your papers. Other countries. Anything after December 25, 2026.

## What it will not do

- It has no sheet for other countries. It says so and looks at the official page if it can.
- It is no payroll program. Income tax tables, state and city taxes and social insurance rates are not on the sheets, and it tells you which ones it could not check.
- **Your city can be stricter than your state.** If you name the city, it looks there. With web search off it can only remind you.
- Some lines will move: the IRS mileage rate any day now, Brazil's CBS when the court votes, German late interest on July 1. Where a line has an end date, the sheet says it.
- It is not tax or legal advice. For the big things, take the source line to your accountant.

## Good to know

- Web search in Claude helps. Without it you still get everything that is on the sheets.
- For files, "Code execution and file creation" (in some accounts "Create and edit files") has to be switched on in Claude, under Capabilities.
- Write in your own language. We tried English, German, Spanish, Portuguese and Japanese.
- Something wrong, or a number that has moved? support@getreadystack.com. Please leave out names and pay.

## Data

YearGuard has no server, no account and no connector. It is written instructions and five sheets of public numbers, and it sends nothing to us or to anybody else. See [PRIVACY.md](PRIVACY.md).

## Who made it

Rulestamp. Support: support@getreadystack.com. Not made by or connected with Anthropic, the IRS or any other authority named here. "Claude" is named only to say what it works with. Written with the help of AI and tried out on made-up people. MIT license.
