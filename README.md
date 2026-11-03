# MindScope: Workplace Mental Health Dashboard

An interactive **Tableau** dashboard exploring how workplace conditions, company support and demographics relate to mental health and to whether people seek treatment, based on a survey of tech-industry employees.

![Dashboard preview](figures/dashboard_preview.png)

*Preview of the dashboard (the thumbnail saved in the Tableau workbook). Open the `.twb` file in Tableau for the full interactive version.*

## Questions explored

- Does company size affect whether employees get **mental health benefits**?
- How does seeking **treatment** vary by gender and family history?
- Are people more comfortable discussing mental health with **supervisors or coworkers**?
- Does **remote work** change how much mental health interferes with work?
- Does **awareness** of available resources relate to seeking help?
- How does treatment vary **by country**?

## Key findings

- **Benefits rise steadily with company size:** 12% of people at companies with 1–5 employees had mental health benefits, compared with 65% at companies with more than 1,000.
- **Gender gap in treatment:** 70% of women had sought treatment, compared with 45% of men.
- **Openness depends on who you'd tell:** most respondents (about 65%) would discuss mental health with *some* of their coworkers, and about 43% would talk to their supervisor, but only about 19% would talk to all their coworkers.

## Dashboard views

The workbook contains these worksheets, combined into a dashboard and a story:

- Mental Health Benefits by Company Size
- Gender and Treatment %
- Family History and Treatment
- Supervisor vs Coworker
- Work Interference vs Remote Work
- Awareness of Resources vs Seeking Treatment
- Mental Health Treatment by Country (map)

Filters and calculated fields (such as a cleaned gender field and treatment percentages) let you explore by any of these dimensions.

## Repository

| File | What it is |
|---|---|
| `Mental Health Analysis dashboard.twb` | The Tableau workbook |
| `figures/dashboard_preview.png` | Preview image |

The workbook uses the **Mental Health in Tech Survey** (`survey.csv`, about 1,250 responses). To open it, download the survey data and point the workbook's data source to it.

## Tools

Tableau (calculated fields, filters, maps, dashboards and stories)

---

[Tisya Vaidya](https://tisyavaidya.com) · [LinkedIn](https://www.linkedin.com/in/tisya-vaidya/) · [GitHub](https://github.com/tisyavaidya)
