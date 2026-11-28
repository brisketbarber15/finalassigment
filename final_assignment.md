# GCI World 2026 Winter Final Assignment
## Assignment overview and analytical scope

### Business context

Company A supplied two customer-level datasets, `Client.csv` and `Record.csv`, containing demographic, account, equipment, usage, revenue, and churn information. The files are joined on `Customer_ID` after key checks, with a one-to-one merge producing 100,000 customer observations.

The supplied documentation defines the binary `churn` label as whether a customer discontinued service during days 31–60 after the observation date. The dataset contains 49,562 churn labels (49.562%). Because the sampling design and population coverage are undocumented, this is a sample-level label share—not an estimate of Company A's population churn rate.

**Business question:** How can Company A prioritize retention efforts by combining predicted churn risk with customer value when intervention capacity is limited?

### Analytical objectives

1. Validate the structure, quality, definitions, and limitations of the supplied customer data.
2. Explore customer demographics, tenure, equipment, service usage, revenue, and relationships with the churn label.
3. Assess candidate business problems and define a retention-prioritization use case supported by the available data.
4. Develop and compare predictive approaches, including LightGBM and TabPFN, while distinguishing cross-validation results from independent holdout results.
5. Combine out-of-fold churn-risk estimates with a revenue-based customer-value proxy to examine risk–value segments and capacity-constrained selection strategies.
6. Estimate illustrative business scenarios under explicit intervention-effectiveness assumptions and identify the validation required before operational use.

### Methodology and proposed solution

The analysis proceeds through data retrieval and key validation, data understanding and provenance assessment, exploratory and multivariate analysis, feature preparation and engineering, model development and evaluation, risk–value segmentation, and retrospective capacity and scenario analysis.

LightGBM is assessed using stratified outer-fold validation, with early-stopping iteration selection confined to an inner split of each outer training fold. A separate sampled holdout experiment compares LightGBM, TabPFN, and a probability-averaging blend. These holdout metrics are a separate experiment and must not be conflated with full-sample out-of-fold results.

The proposed solution is a **Risk–Value-Based Customer Retention Prioritization System**. It uses predicted churn risk and average monthly revenue (`rev_Mean`) as separate decision dimensions to help rank customers when retention capacity is constrained. The revenue measure is a proxy for relative customer value, not customer lifetime value or profitability.

## Assumptions, interpretations, and limitations

### Dataset and sampling
- The supplied files are assumed to describe the same customer population and observation period because their customer keys match and the merge validates as one-to-one. This structural agreement does not independently establish provenance, sampling design, or population coverage.
- The 49.562% churn-label share describes this supplied sample only. The sampling process is undocumented, so the proportion must not be presented as Company A's actual customer churn rate.
- The label concerns service discontinuation during days 31–60 after an observation date. The exact observation date and the measurement windows used to construct all predictors are not fully documented.

### Feature interpretation and temporal validity
- Several categorical encodings and abbreviated variable definitions remain unresolved. Interpretations based on observed patterns or external documentation are hypotheses unless confirmed by Company A's authoritative data dictionary.
- Predictor measurement windows and feature-availability timestamps are incomplete. The analysis cannot conclusively establish that every predictor would have been available at the intended scoring time. Potential temporal leakage remains a material deployment risk; production use requires a documented prediction timestamp and a feature-level availability audit.
- Removing the `ethnic` field reduces direct use of that sensitive attribute but does not guarantee fairness or eliminate proxy effects. Other variables may correlate with protected characteristics. Operational deployment requires appropriate legal review and segment-level fairness and outcome monitoring.
- Missingness is uneven across variables and may reflect data-collection or source-availability processes rather than random absence.

### Modeling and evaluation
- Stratified cross-validation estimates performance under the observed sampling and split design. It does not establish temporal generalization, population representativeness, or performance on current Company A customers.
- The LightGBM outer-fold procedure selects boosting iterations using inner training data. The independent holdout experiment uses a separate 10,000-observation sample; its metrics must be interpreted separately from full-sample out-of-fold results.
- TabPFN requires the appropriate library version, a valid `TABPFN_TOKEN` Colab secret, and acceptance of the applicable model license. Results may depend on the model/service version and execution environment.
- Model selection should consider discrimination, calibration, stability, runtime, licensing, integration, and monitoring—not a single holdout metric. No temporal validation against a verified observation date is available.

### Customer value and prioritization
- `rev_Mean` is used as a relative monthly revenue proxy because its currency/unit is not specified. It is not contribution margin, profitability, or customer lifetime value. Costs, discounts, acquisition expenses, and future cash flows are unavailable.
- Median-based risk and value thresholds are sample-relative analytical choices, not validated business cutoffs. Thresholds and segment policies must be recalibrated using Company A's operational data and retention capacity.
- The 77.3% comparison refers to mean monthly revenue per selected customer; the 80.5% comparison refers to total sample monthly revenue represented by the selected groups. These are different statistics. Neither is revenue protected.

### Intervention and business-impact assumptions
- The 5%, 10%, and 20% intervention-effectiveness values are hypothetical sensitivity assumptions. They are not estimated treatment effects.
- Retained-customer counts and monthly/annualized revenue proxies are illustrative arithmetic scenarios. They assume associated average monthly revenue persists and exclude contribution margins, campaign costs, discounts, servicing costs, revenue changes, and the possibility that targeted customers would remain without intervention.
- Capacity simulations measure retrospective selection and churn-label concentration. They do not establish that the policy causes lower churn or higher revenue. Actual impact must be measured through controlled experiments, preferably randomized within risk–value segments, using incremental retention and contribution margin after intervention costs.

### Generalizability and deployment
- The feature environment appears historical, but the exact collection period is unverified. Contemporary industry context is business framing, not evidence that this dataset represents current market behavior.
- Findings should not be generalized to all Company A customers, other carriers, or present-day wireless markets without validation on representative, temporally appropriate company data.
- The proposed system is a decision-support pilot concept, not a production-ready retention policy. Deployment requires verified feature timing, representative validation data, calibrated probabilities, legal/privacy review, operational capacity definitions, intervention testing, and ongoing data/model/business monitoring.

## Consolidated source register

The following list consolidates works and reports named in the market-analysis discussion. The source notes did not consistently include stable URLs, DOIs, page numbers, or complete publication metadata. Those details have not been invented and should be verified against the original documents before submission.

- **[R1]** CTIA. Historical wireless industry survey data cited for U.S. wireless connections, service revenue, ARPU, and cell-site counts. Exact survey edition and publication details were not recorded; verify the underlying edition and tables.
- **[R2]** Federal Communications Commission. (2008). *Trends in Telephone Service*. Verify report version and table/page references.
- **[R3]** Federal Communications Commission. (2010). *Fourteenth Report: Annual Report and Analysis of Competitive Market Conditions With Respect to Mobile Wireless, Including Commercial Mobile Services* (FCC 10-81).
- **[R4]** Federal Communications Commission. (2011). *Fifteenth Report: Annual Report and Analysis of Competitive Market Conditions With Respect to Mobile Wireless, Including Commercial Mobile Services* (FCC 11-103).
- **[R5]** Federal Communications Commission. (2013). *Sixteenth Report: Annual Report and Analysis of Competitive Market Conditions With Respect to Mobile Wireless, Including Commercial Mobile Services* (FCC 13-34).
- **[R6]** U.S. Government Accountability Office. (2009). *Telecommunications: FCC Needs to Improve Oversight of Wireless Phone Service* (GAO-10-34).
- **[R7]** U.S. Government Accountability Office. (2010). *Telecommunications: Enhanced Data Collection Could Help FCC Better Analyze Effects of Market Changes* (GAO-10-779).
- **[R8]** Pew Research Center. (2010). *Mobile Access 2010*.
- **[R9]** Pew Research Center. (2010). *Cell Phones and American Adults*.
- **[R10]** Pew Research Center. (2011). *Americans and Their Cell Phones*.
- **[R11]** Pew Research Center. (2012). *Privacy and Data Management on Mobile Devices*.
- **[R12]** Federal Communications Commission. (2013). *Declaratory Ruling on Customer Proprietary Network Information* (FCC 13-89).
- **[R13]** Federal Communications Commission. (2009). *Annual Assessment of the Status of Competition in the Market for Commercial Mobile Radio Services* (FCC 09-93).
- **[R14]** Congressional Research Service. (2005). *Wireless Technology and Spectrum Demand: Third Generation (3G) and Beyond*.
- **[R15]** CTIA. *The 4G Decade: Quantifying the Benefits*. Publication year and full report details should be confirmed.
- **[R16]** Federal Communications Commission. (2014). *Annual Report and Analysis of Competitive Market Conditions With Respect to Mobile Wireless, Including Commercial Mobile Services* (FCC 14-63).
- **[R17]** CTIA. (2026). *2026 Annual Survey Highlights*.
- **[R18]** CTIA. (2026). *2026 Wireless Affordability Tracker*.
- **[R19]** Federal Communications Commission. (2026). *2026 Section 706 Report* (FCC 26-55).
- **[R20]** Federal Communications Commission. (2024). *2024 Communications Marketplace Report* (FCC 24-136).
- **[R21]** AT&T. (2025). *2025 Annual Report*.
- **[R22]** J.D. Power. (2025). *U.S. Wireless Retail Experience Study—Volume 1*.
- **[R23]** J.D. Power. (2026). *U.S. Wireless Carrier Satisfaction Study—Volume 1*.
- **[R24]** American Customer Satisfaction Index. (2026). *Telecommunications, Cell Phone, and Smartwatch Study*.
- **[R25]** T-Mobile. (2025). *2025 Annual Report*.
- **[R26]** Federal Communications Commission. (2026). *FCC Clears the Way for American Leadership in Next-Gen, Direct-to-Device Connectivity*. Verify release date and document identifier.
- **[R27]** Mozer, M. C., Wolniewicz, R., Grimes, D. B., Johnson, E., & Kaushansky, H. (2000). “Predicting Subscriber Dissatisfaction and Improving Retention in the Wireless Telecommunications Industry.” *IEEE Transactions on Neural Networks, 11*(3), 690–696. https://doi.org/10.1109/72.846740.

## Synchronization note

This file is a readable companion to the Colab-generated Python export. The Jupyter notebook remains the canonical deliverable and must be synchronized with the corresponding content and code changes before submission. No model results have been regenerated as part of this documentation pass.
