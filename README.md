# Understanding Factors that Affect Academic Performance

A survey study of how **lifestyle, socio-economic, psychological and environmental factors** relate to the academic performance (CGPA) of university students in Bangladesh. It was conducted at North South University, Dhaka.

> **Status:** this repository currently contains the study instrument ([`Survey questionnaire.pdf`](Survey%20questionnaire.pdf)). Individual responses are not published, to protect participant confidentiality.

## Research question

Which everyday factors, such as study habits, sleep, screen time, finances, commuting, social support and health, are associated with higher or lower CGPA, after accounting for prior achievement (SSC/HSC grades)?

## Instrument

An anonymous, voluntary online questionnaire (Google Forms, 35 items, about 10–15 minutes) with informed consent at the start. The items cover nine domains:

| Domain | Items | Example questions |
|---|---|---|
| Demographics | 2–5 | age group, gender, number of siblings, self-reported economic class |
| Study habits | 6–10 | daily self-study time, preferred study time, self-rated productivity, handling of assignments, approach to tasks |
| Finances | 11–13, 22–23 | views on tuition fees, cost-of-living concerns, managing own expenses, income source, hours at work |
| Commute | 14–15 | travel time to campus, mode of transport |
| Health | 16 | existing medical conditions |
| Academic fit | 17–18, 32 | satisfaction with major, reason for choosing the department, perceived role of teaching methods |
| Family and social support | 19–21, 29–31 | time with family, whom students confide in, number of friends, feeling excluded, whom they ask for help |
| Screen time and sleep | 24–28 | main screen activities, daily device hours, sleep disruption from academic pressure, racing thoughts at bedtime, usual bedtime |
| Academic outcomes | 33–35 | current CGPA band; HSC/A-level and SSC/O-level grades (prior achievement) |

## Analysis plan

1. **Data preparation**: anonymise responses (drop names and timestamps), encode ordinal answers (for example study time and CGPA bands) as ordered categories, and recode prior grades to a common scale.
2. **Descriptive analysis**: response distributions for each domain, plus CGPA by group.
3. **Bivariate tests**: χ² or Fisher's exact tests between each factor and the CGPA band; Spearman correlations for ordinal variables, with false-discovery-rate correction across the many comparisons.
4. **Multivariable model**: ordinal logistic regression of the CGPA band on the factors, adjusting for SSC/HSC grades, gender and economic class. Results are reported as odds ratios with 95 % confidence intervals.
5. **Exploratory model**: a tree-based classifier (for example random forest) with permutation importance, to check for non-linear patterns. It is interpreted cautiously given the sample size.

## Ethics

Participation was voluntary and anonymous, with consent recorded at the start of the form. Results are reported only in aggregate.

## Author

Sadia Sultana, North South University · [GitHub](https://github.com/Sadia-Sultana-Tithi)
