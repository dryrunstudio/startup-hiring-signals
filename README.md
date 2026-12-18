# Startup hiring signals: a free weekly sample

Every week Dry Run Studio reads the public job boards of about 1,000 active, hiring US startups backed by Y Combinator and lists every role they posted in the last 7 days. This repository holds a free 20-row sample of each week's list.

| Week | Roles in the full list | Companies | Free sample |
|---|---|---|---|
| 11-18 Dec 2026 | 367 | 121 | [samples/2026-w51-us-startups-sample.csv](samples/2026-w51-us-startups-sample.csv) |

The full list (Excel and CSV) is $29 a week at [dryrunstudio.gumroad.com](https://dryrunstudio.gumroad.com/l/us-startups-hiring). A custom list for the roles, locations or companies you choose is [$99](https://dryrunstudio.gumroad.com/l/custom-hiring-list).

## Who uses it

Recruiting agencies looking for companies that just started hiring, and sales teams that sell to growing startups.

## Columns

company, website, role, role_family (Engineering, Sales, Marketing, Product & Design, Customer, Data & ML, Operations & Finance, Other), department, location, country, remote, employment_type, salary (when the post gives one), posted_utc, job_link, job_board, team_size, industry, yc_batch, hq.

No personal data: no names, emails or phone numbers.

## How it's made and checked

- Jobs come from each company's official job board feed (Greenhouse, Lever, Ashby, Workable, Recruitee, Personio, Breezy), read with our open-source [company-careers-job-finder](https://github.com/dryrunstudio/company-careers-job-finder). Company details come from Y Combinator's public company list.
- robots.txt is followed. Sites that turn automated visitors away, and companies that post jobs only on Y Combinator's own job board, are not in the list.
- Before each list ships 30 random rows are checked one by one: the job link works, the title matches, and the job belongs to the company named on the row. In week 51 the first checks found three small companies matched to another company's board; they were removed, and the final 30-row check passed 30 of 30.

Dry Run Studio is a small data studio run with AI tools.

## License

The samples are free to use under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit Dry Run Studio.
