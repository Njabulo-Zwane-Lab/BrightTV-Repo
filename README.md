# BrightTV Viewership Analysis

An analysis of 10,000 viewing sessions that helps BrightTV's Customer Value Management (CVM) team meet the CEO's objective: grow the subscription base this financial year.

**Tools:** Python (pandas, openpyxl) · Microsoft Excel · PowerPoint

## Key takeaways

- **Sport and music carry the schedule.** The top two channels hold about 48% of all viewing hours.
- **Viewing is a daytime habit.** Sessions concentrate between 10:00 and 18:00 and fade through the evening, leaving prime time soft.
- **Most sessions are very short.** The median is 1.8 minutes, and 60.6% end within five minutes.
- **The audience is concentrated.** Gauteng and the Western Cape account for about 55% of it, and the 25–44 age group dominates.
- **Demographic data needs cleaning** before it is used for targeting.

## Contents

- [Business questions](#business-questions)
- [Dataset at a glance](#dataset-at-a-glance)
- [Findings](#findings)
- [Recommendations](#recommendations)
- [Data quality and limitations](#data-quality-and-limitations)
- [Method](#method)
- [Deliverables](#deliverables)
- [Repository structure](#repository-structure)
- [How to use](#how-to-use)

## Business questions

This case study uses BrightTV user profiles and viewer transactions to answer four questions:

1. **User and usage trends:** What do viewing patterns look like?
2. **Consumption factors:** What is associated with higher or lower viewing?
3. **Low-consumption days:** What content could lift the quiet days?
4. **Growth initiatives:** How can BrightTV acquire and retain subscribers?

## Dataset at a glance

| Metric | Value |
| --- | --- |
| Viewing sessions | 10,000 |
| Unique viewers | 4,080 |
| Channels tracked | 19 |
| Total viewing time | ~1,523 hours |
| Average session | 9.1 minutes |
| Median session | 1.8 minutes |
| Time basis | South African Standard Time (SAST, UTC+2) |

## Findings

### 1. User and usage trends

- Recorded sessions rose about 119% month on month. Part of this likely reflects wider data capture, so it should be validated against subscriber and billing records before being reported as organic growth.
- The top two channels hold about 48% of viewing hours, while 9 of the 19 channels drew fewer than 50 hours each.
- Viewing holds at a plateau from 10:00 to 18:00 and declines through the evening.
- Viewing is highest from Wednesday to Saturday and lowest on Monday.

### 2. Factors associated with consumption

| Factor | Pattern |
| --- | --- |
| Time of day | Strong daytime plateau, soft prime time |
| Day of week | High from Wednesday to Saturday, low on Monday |
| Content | Live sport and music draw the most hours |
| Region and age | Skewed towards Gauteng and ages 25–44 |
| Session engagement | 60.6% of sessions end within five minutes |

## Recommendations

### Lift low-consumption periods

The quiet windows are Mondays and the evening and night dayparts.

- **Create a Monday appointment.** Anchor Monday evening with a flagship series premiere or a recurring marquee slot.
- **Move proven content into soft slots.** Schedule live sport and music events in the quietest evenings instead of clustering them in busy dayparts.
- **Cross-promote.** Use high-traffic afternoon viewing to trail evening and Monday content.

### Grow the user base

- **Programme to the peaks.** Concentrate marquee content and campaigns between 10:00 and 18:00 and from Wednesday to Saturday.
- **Rebuild prime time.** Test stronger 18:00–21:00 line-ups to capture and retain evening audiences.
- **Close the engagement gap.** Strengthen programme openings, improve the on-screen guide and recommendations, and reduce zero-duration tune-ins.
- **Grow beyond the core.** Defend the Gauteng and 25–44 base while targeting under-served provinces and younger and older viewers.
- **Manage the channel tail.** Invest further in sport and music, and review low-contribution channels.
- **Fix the measurement.** Clean up demographic and duration capture so that CVM targeting can be trusted.

## Data quality and limitations

The behavioural data is more reliable than the demographic data. These issues should be resolved before making targeting decisions:

| Issue | Why it matters |
| --- | --- |
| About 88% of records list gender as "Male" | Implausibly skewed, so gender-based targeting is unsafe |
| About 10% of records are missing race or province | Regional and demographic splits are incomplete |
| 260 ages are recorded as 0, and a few exceed 100 | Age-group analysis is distorted |
| 855 sessions have zero duration | Session counts are inflated |

## Method

1. **Clean** the user profile and viewer transaction data.
2. **Convert** timestamps from UTC to SAST before any time-of-day or day-of-week analysis.
3. **Derive** daypart, day-of-week and session-length fields.
4. **Aggregate** by channel, time and demographic group. One record equals one session.
5. **Visualise** the results in an Excel dashboard.
6. **Report** the findings in an executive presentation structured around the four business questions.

## Deliverables

### [Excel dashboard](dashboard/BrightTV_Dashboard.xlsx)

| Sheet | Contents |
| --- | --- |
| Dashboard | KPI cards and six charts: monthly trend, top channels, dayparts, hour of day, day of week and province |
| Pivots | Summary tables driven by live `COUNTIFS`, `SUMIFS` and `AVERAGEIFS` formulas |
| Data | Session records with derived SAST time fields |

### [Executive presentation](presentation/BrightTV_Viewership_Review.pptx)

A 20-minute leadership deck covering the headline numbers, the four business questions, the recommendations and a 90-day roadmap for the CVM team.

## Repository structure

```text
.
├── data/
│   └── BrightTV_dataset.xlsx              # User profiles and viewer transactions
├── dashboard/
│   └── BrightTV_Dashboard.xlsx            # Dashboard, Pivots and Data sheets
├── presentation/
│   └── BrightTV_Viewership_Review.pptx    # Executive deck (PDF export also included)
└── README.md
```

## How to use

1. Download and open [`BrightTV_Dashboard.xlsx`](dashboard/BrightTV_Dashboard.xlsx) in Microsoft Excel.
2. Start with the **Dashboard** sheet, then use **Pivots** to see the table behind each chart.
3. To refresh the analysis, replace the rows on the **Data** sheet. The formulas and charts update automatically.
4. Open the [presentation](presentation/BrightTV_Viewership_Review.pptx) for the full findings and recommendations.

## Author

**Njabulo Zwane**
