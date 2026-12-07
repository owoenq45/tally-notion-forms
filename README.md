# Tally vs Notion Forms: which should you use, what does conditional logic really cost, and what breaks when Tally writes to your Notion database?

Use Notion Forms for short internal forms whose answers belong in a database your team already opens every day. Use Tally for public-facing forms that need branching, payments, signatures or file uploads, especially if your team is on Notion Free or Plus. The price gap is the part most comparisons blur: Notion puts conditional logic behind Business at **$20 per member per month**, while Tally includes it on the free plan and charges **$29 a month** for Pro with no per-seat pricing. The part they skip is the sync. Tally's native Notion integration does not support Person or Relation properties, so a database built around an assignee or a client relation needs a workaround before you migrate anything.

> Most teams should run both: Notion Forms for internal requests, Tally for anything a customer, applicant or agency touches. If you want one tool and your forms face the public, start on Tally's free plan and pay only when you need the badge gone or a custom domain. 👉 [See Tally's current plans and pricing](https://tally.cello.so/WVJISjtLWDg)

## How the two tools are built

Notion Forms is a database view. Every question you add becomes a property, and every answer becomes a row. There is no connection step because the form lives where the data lives.

Tally is a standalone form builder with a document-style editor. You type `/` to insert a block, the same muscle memory as writing a Notion page. Answers sit in Tally until you connect the Notion integration, which maps each field to a property and creates a page per submission.

That difference explains most of what follows. Notion's version is convenient and shallow. Tally's version is deeper and needs a mapping step.

## Tally's plans and what each one costs

Tally's pricing page lists three tiers, plus a custom plan for usage that exceeds its fair-use policy.

| Plan | What you get | Price | Billing | Link |
| --- | --- | --- | --- | --- |
| Free | Unlimited forms and submissions within fair use, conditional logic, calculations, Stripe payments, signatures, file uploads up to 10 MB per file, hidden fields, answer piping, custom thank-you pages, redirects, self-email notifications, multi-language support, Notion integration | $0 | Free forever, no card | [Start on the free plan](https://tally.cello.so/WVJISjtLWDg) |
| Pro | Everything in Free, plus Tally branding removed, unlimited custom domains, unlimited team members, partial submissions, custom CSS, unlimited upload size, drop-off analytics, 30-day version history | $29/mo billed monthly; about $24/mo billed yearly ($290/yr) | Monthly or yearly | [Compare Pro billing options](https://tally.cello.so/WVJISjtLWDg) |
| Business | Everything in Pro, plus automatic deletion of submission data after a set period, respondent email verification, 90-day version history | $89/mo billed monthly; about $74/mo billed yearly ($890/yr) | Monthly or yearly | [Check the Business tier](https://tally.cello.so/WVJISjtLWDg) |

Two notes the table cannot hold. The custom plan is quoted quarterly on top of your subscription when usage consistently passes roughly 50,000 submissions a month, 100 GB of uploads a month or 50,000 email notifications a month. Non-profits and education accounts get 30% off Pro, which works out to $20 a month or $203 a year.

## What Notion Forms does free, and where it stops

Notion Forms is free to create on every plan, including Free. A form is a database view, so questions are properties: text, number, select, multi-select, date, person, files and media. You can share the link with anyone, including people outside your workspace, and those responses are anonymous.

The person property is worth pausing on. A request form can assign an owner directly, with no mapping step that can break later.

The limits appear quickly.

- **Conditional logic requires Business or Enterprise, and only works on multiple-choice questions.** On Free or Plus the option is not in the menu at all.
- **Public forms carry Notion branding until you pay.** Removing it starts with Plus at $10 per member per month.
- **The built-in form cannot be embedded, closed on a date, or redirected to a custom page after submission.** No payments, no signatures, no hidden fields, no answer piping, no calculations, no multi-language, no email notification when someone submits.
- **You cannot build or edit a form on mobile.** You also cannot export a form view directly; you export from the table view.
- **Notion's own help page warns that forms may load slowly once responses pile up.**

## What Tally gives away free

This is where the comparison stops being close. Tally's free plan includes conditional logic, calculations, Stripe payments, signatures, file uploads up to 10 MB per file, hidden fields, answer piping, custom thank-you screens, redirects, self-email notifications, multi-language support, and embedding for images, video, audio, PDFs, Calendly, Google Maps, Figma files and X posts. You can close a form on a date or after a set number of responses. You can import an existing form from a PDF, screenshot, Word, CSV, JSON or Markdown file, or migrate from Typeform in one click.

The paid features are narrow: remove the Tally badge, use your own domain, add custom CSS, lift the 10 MB upload cap, and get partial submissions plus drop-off analytics. That is what $29 a month buys. Team members are unlimited on Pro, and Tally does not charge per seat.

👉 [Try the free plan before paying for Pro](https://tally.cello.so/WVJISjtLWDg)

## The five-person cost comparison

Notion charges per member. That changes the math fast.

| What you need | Notion route | Tally route |
| --- | --- | --- |
| Conditional logic for a 5-person team | Business: 5 × $20 × 12 = **$1,200/year** | Free plan: **$0** within fair use |
| Remove branding from public forms, 5 people | Plus: 5 × $10 × 12 = **$600/year** | Pro: **$290/year** billed yearly, or $348 monthly |

A solo user who needs branching pays $240 a year for Notion Business. Tally's free plan covers the same branching for nothing. Business also buys Notion AI and other workspace features, so the comparison is not purely about forms. The point stands: the gap comes from the billing model. Notion multiplies by headcount, Tally charges per account.

👉 [See what the Pro plan adds](https://tally.cello.so/WVJISjtLWDg)

## What breaks when Tally writes to Notion

The integration itself is free and takes a few minutes. Connect your workspace, pick a database, map each field to a property, and new submissions arrive as pages. The catches are in the documentation.

- **Person properties are not supported.** If your database has an Assignee or Owner column, Tally cannot fill it. Tally's own docs point to a Make scenario as the workaround.
- **Relation properties are not supported either.** A form that should link a submission to a Clients or Projects database needs the same workaround.
- **Each Notion property can only receive one field.**
- **Databases without a title property do not appear in the picker.**
- **Submission times arrive in UTC.**

Text, select, date, number, email and URL map cleanly. Files and signatures map to Files and media. Notion's native forms support a person question, so if your workflow depends on assigning an owner at submission time, the built-in form does that job better.

The practical rule: if your database is driven by assignees or relations, do not migrate that form yet. Keep it in Notion, or budget for a Make scenario.

## When Notion Forms is the right call

- The form is internal and short: time-off requests, bug reports, content pitches from colleagues.
- The answers should land in a database your team already works from, with statuses and assignees attached.
- You do not need branching, payments, signatures or custom branding.
- You want zero setup and no second tool to manage.

The person question is the one feature where the built-in form genuinely beats Tally's sync, and it matters for any request pipeline that assigns an owner on arrival.

## When Tally is the right call

- The form faces customers, applicants or agencies.
- You need conditional logic and your team is on Notion Free or Plus.
- You need payments, signatures or file uploads without upgrading Notion.
- You want your own domain, custom CSS or a form without a vendor badge.
- You collect sensitive data and want EU hosting with GDPR compliance.

Other builders compete here on template count and layout blocks, including Fillout and NoteForms. For a Notion-centered workflow, the decision usually comes down to these two.

## FAQ

**Is Notion Forms free?**
Yes. Members on every Notion plan can create and share forms. Removing Notion branding from a public form requires a paid plan, starting with Plus at $10 per member per month.

**Is conditional logic free in Notion?**
No. It requires Business or Enterprise, and it only works on multiple-choice questions. Tally includes conditional logic on its free plan.

**Can Tally send responses to Notion for free?**
Yes. The native integration is free. Connect your workspace, choose a database and map fields. Person and Relation properties are not supported; Tally's documentation suggests Make for those.

**Do people outside my workspace need a Notion account to fill in a Notion form?**
No. You can share a public link, and those responses are anonymous.

**Can I use both tools?**
Yes, and many teams do. Notion Forms handles internal requests while Tally handles public forms that write into the same database. Tally is a certified Notion technology partner, and its forms embed in Notion pages.

## The rule I would use

Internal form, short, answers belong in Notion, no branching: Notion Forms. Public form with branching, payments, uploads or branding control, especially on Free or Plus: Tally, starting free. A database that depends on Person or Relation properties: keep that form in Notion or plan the Make scenario. Running both is common and supported.

Before you pay for Pro, confirm two things. Whether you need the monthly $29 rate or the yearly rate around $24 a month, and whether your files stay under 10 MB each. If the second answer is yes, the free plan may still be enough.

👉 [Check Tally's plans and start free](https://tally.cello.so/WVJISjtLWDg)
