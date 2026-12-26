# Why do students leave Eureka College?

**Eureka College keeps 50% of its first-year students. Given who it enrolls, a model expects 66%.** This project measures that gap with federal data, tests whether it is real, and prototypes an early-warning model that could help close it.

By **Solomon Muliira**, Computer Science major at Eureka College

[**Open the notebook**](eureka_retention_project.ipynb) · Python, pandas, scikit-learn, statsmodels, matplotlib

![Line chart of first-year retention, falls 2007 to 2024. The peer median stays near 72% while Eureka falls from 82% in 2015 to 50% in 2024.](figures/06_trend.png)

## Key findings

| Question | Answer |
| --- | --- |
| How does Eureka compare? | It keeps **50.4%** of first-years. The median of similar colleges is **72.4%**, and only about 6% of them keep a smaller share. |
| Does the student body explain it? | Only partly. The model expects **66.4%**, so about 6 of the 22 points are explained and **16 are not**. |
| Is it getting worse? | Yes. Retention has fallen about **2.5 points a year** since fall 2015 (95% CI 1.1 to 3.8), while the peer median stayed flat. |
| Could a model flag students early? | On public data from a university in Portugal, flagging the riskiest 20% after one semester finds **58%** of the students who later drop out. |
| What is it worth? | Reaching the expected rate would keep about **32 more students** in a class of 197, or roughly **$1.2 million** in net tuition over three years. |

**How solid is the gap?** The newest rate comes from one class of 129 students, which can swing about 8 points by luck. Pooling the last three classes gives 57.1% (95% CI 52.2% to 61.9%). That shrinks the gap to about 9 points, still larger than the model's typical miss of 7.

## How it works

### 1. Build a fair comparison

The peer group is every private nonprofit college that mainly grants bachelor's degrees, enrolls 300 to 1,500 undergraduates, is not online-only and reports a retention rate: 486 colleges, including Eureka. A tighter set of 15 "twins" matches Eureka most closely on size, Pell share, loan share, net price and admission rate. Their median is 64%.

### 2. Estimate the retention Eureka should expect

Colleges that enroll more students under financial pressure tend to have lower retention, so a raw comparison can mislead. A linear regression predicts each college's rate from seven facts about its students and market: size, Pell share, loan share, first-generation share, share aged 25+, admission rate and net price.

- **Trained on 877 colleges**, a wider group than the peers, because seven factors need more data.
- **Out-of-fold predictions.** Each college's expected rate comes from a model that never saw that college, so Eureka's own result can't pull its benchmark down.
- **Leaves out what a college controls**, such as spending, so the leftover gap is the part worth asking about.

The model explains 41% of the differences between colleges (R² = 0.41) and typically misses by 7.0 points. Only 6% of colleges have a worse gap than Eureka's.

<p align="center"><img src="figures/04_actual_vs_expected.png" width="560" alt="Scatter plot of actual against expected retention for 877 colleges. Eureka sits 16 points below the line."></p>

### 3. Try to break the trend

The trend uses IPEDS head counts rather than published percentages, so each class is weighted by its size and the uncertainty can be measured.

| Check | Result |
| --- | --- |
| Logistic regression on head counts, adjusted for overdispersion | −2.5 points a year (p = 0.003) |
| Mann-Kendall test with Sen's slope | −2.4 points a year (p = 0.020) |
| Drop each year in turn | −1.8 to −3.0 points a year |
| Start the trend in every year from 2007 to 2020 | −0.8 to −2.5 points a year |
| Same 453 peer colleges, every year | Median between 71% and 73% since 2015 |

The direction holds in every check. The size depends on the window: fall 2015 was unusually high, and since 2007 the decline is closer to 0.9 points a year.

### 4. Prototype an early-warning model

Eureka's student records are private, so the method is built on 4,424 anonymous students from a [public UCI dataset](https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success). A quarter of them are held out for testing.

| Model | What it knows | AUC | Leavers found when 20% are flagged | Flagged students who left |
| --- | --- | --- | --- | --- |
| A | Facts from around enrollment | 0.81 | 48% | 77% |
| **B** | **A plus first-semester courses and grades** | **0.91** | **58%** | **93%** |
| Random forest | Same facts as B | 0.90 | not measured | not measured |

- **Why recall, not accuracy:** a model that says "nobody leaves" is 68% accurate and finds no one.
- **Why logistic regression:** the random forest did no better, and an advisor can see why the simpler model flagged someone.
- **When to act:** Model A supports light outreach early in the fall. Model B is sharper, but arrives after some students may have already decided.

<p align="center"><img src="figures/08_recall_by_flag_share.png" width="620" alt="Line chart of the share of leavers reached as advisors contact more students. Model B is above Model A throughout."></p>

## What Eureka could do

I looked at how similar schools that beat their expected rate support first-year students. These practices sit alongside better retention. They don't prove what caused it.

| School | Actual vs expected | What it does |
| --- | --- | --- |
| Pennsylvania College of Art & Design | 85% vs 65% | A [Bridge Mentor](https://pcad.edu/mentors/) supports every new student through the first year |
| Keuka College | 73% vs 63% | Created eight [Success Advisors](https://eab.com/insights/blogs/student-success/proactive-caseload-academic-advising) with small caseloads. Its partner EAB reports a 3.8-point rise in retention |
| Villa Maria College | 76% vs 67% | Assigns every first-year a [staff mentor](https://thetowerfoundation.org/impact_stories/achieve-program/) |

**My recommendation:** pilot a peer version, with trained upperclassmen each mentoring a small group of first-years, and use early-warning data to decide who needs more help from staff.

Spending more is a weaker lead. Instruction spending per student has only a modest link with beating expectations (r = 0.29), and the share of full-time faculty has none.

## Limitations

- **Patterns, not causes.** The college data shows that Eureka has a gap. It can't show why individual students leave.
- **Missing factors.** The expected-rate model can't see athlete share, commuting or campus setting, and any of these could matter at Eureka.
- **The early-warning model is untested at Eureka.** It learned from a different country and a school where fewer students leave (32%).
- **Possible leakage.** Tuition status may have been recorded after day one, which would make Model A look better than a true enrollment-day model.
- **The dollar figure is an estimate.** It assumes three more years of tuition per student kept, uses the newest one-year rate, and leaves out the cost of any program. It also applies the rate to all 197 reported first-years in the fall 2025 class.
- **Fall 2024 data is provisional** and may be revised.

## Privacy

Everything here is public college-level data or anonymous research data. No Eureka student records were used. Running this on real students would need the college's approval under FERPA, de-identified data, a fairness check across student groups, and a rule that scores are used only to offer support.

## Run it yourself

**In Google Colab:** upload `eureka_retention_project.ipynb`, then choose Runtime → Run all.

**On your computer:**

```bash
git clone https://github.com/SolomonKMuliira/Eureka-Retention-Project.git
cd Eureka-Retention-Project
pip install -r requirements.txt
jupyter lab eureka_retention_project.ipynb
```

**Getting the data:**

- **College Scorecard:** download "Most Recent Institution-Level Data" from [collegescorecard.ed.gov/data](https://collegescorecard.ed.gov/data/) and put the zip next to the notebook, or in Google Drive if you use Colab. Without the file, Colab uses the Scorecard API. Save a free [api.data.gov](https://api.data.gov/signup/) key in Colab's Secrets panel as `SCORECARD_API_KEY`, because the shared demo key runs out before the download finishes.
- **IPEDS and UCI:** these download automatically. The newest IPEDS year needs [mdbtools](https://github.com/mdbtools/mdbtools), which the notebook installs in Colab. On your own computer, install it first or set `RUN_TREND = False` to skip the trend.

Results can shift slightly when the federal files are updated. The outputs saved in the notebook are from December 2026.

## What's in the repo

```
├── eureka_retention_project.ipynb   Full analysis, with outputs
├── figures/                         The nine charts from the notebook
├── requirements.txt                 Python packages
└── README.md
```

## Next steps

1. Add each college's athlete share from the federal Equity in Athletics data to the expected-rate model. Over 55% of Eureka's students are athletes, [according to the college](https://www.eureka.edu/blog/article/2024/01/board-of-trustee-statement).
2. Compare retention at Eureka for athletes, commuters, Pell recipients and first-generation students, using group totals only.
3. Retrain and test the early-warning model on past, de-identified Eureka students, with the college's approval.

## AI assistance

I directed this project, interpreted the results and developed the peer-mentoring recommendation. I used Claude, an AI assistant, to help write and debug the code, research other colleges and draft this README.

## Data sources

- [College Scorecard](https://collegescorecard.ed.gov/data/), US Department of Education
- [IPEDS](https://nces.ed.gov/ipeds/) fall enrollment files, National Center for Education Statistics
- [Predict Students' Dropout and Academic Success](https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success), UCI Machine Learning Repository
