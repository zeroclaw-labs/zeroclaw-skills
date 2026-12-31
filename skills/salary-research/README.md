# Salary research

Use `zeroclaw skills install salary-research` to install the skill.

Paste job postings or JSON into the conversation. This edition needs no file, shell or network permissions. It works with text from any source, including the [public sample](https://api.thejobsapi.com/v1/demo/jobs?limit=3) from The [Jobs API](https://thejobsapi.com).

## Try it

> Compare these Canadian analyst offers for the same level and schedule. A pays CAD 30 to 40 per hour. B pays CAD 34 to 44 per hour. C pays at least CAD 36 per hour. D pays CAD 75,000 per year. E lists no pay. A appears a second time under the same posting ID.

Expect five distinct postings and four with stated pay (80%). The two complete hourly ranges have median endpoints of CAD 32 and 42. C counts as a lower bound only. D stays in its own annual row. E stays in the disclosure denominator.

Adapted from the [MIT salary research skill](https://github.com/thejobsapi/skills/tree/main/skills/salary-research). This version uses only the data provided in the conversation.
