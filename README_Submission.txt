GCI WORLD 2026 FINAL ASSIGNMENT — SUBMISSION PACKAGE

Files:
1. CompanyA_Predictive_Retention_Proposal.pdf
   - 15-slide business proposal, within the assignment maximum of 15 slides.
   - Includes market context, dataset validation, EDA, model methodology and results, targeting strategy, illustrative economics, implementation, risks and references.
   - PDF size is below 1 MB (well below the 10 MB limit).

2. CompanyA_Churn_Retention_Analysis.ipynb
   - Reproducible notebook for Google Colab.
   - Upload the Client CSV and Record CSV when prompted.
   - Run all cells from top to bottom.
   - Installs CatBoost and reproduces data checks, EDA, model training, holdout metrics, risk targeting and scenario economics.

3. References_and_AI_Disclosure.txt
   - Full references to paste into the Omnicampus References field.
   - Draft AI-use disclosure. Review it for accuracy.
   - Assignment instructions request a chat-history URL if generative AI was used. Create and add your ChatGPT share link if required and if you are comfortable sharing it.

VERIFIED RESULTS FROM THE SUPPLIED FILES
- Client CSV: 100,000 rows × 50 columns.
- Record CSV: 100,000 rows × 51 columns.
- Unique, non-null Customer_ID values in both files; all 100,000 IDs overlap.
- Validated one-to-one merge: 100,000 rows × 100 columns.
- Churn = 1: 49,562 (49.56%); churn = 0: 50,438 (50.44%).
- CatBoost final holdout (15,000 customers): accuracy 63.15%, precision 62.30%, recall 64.92%, F1 63.58%, ROC-AUC 0.6846, PR-AUC 0.6694.
- Logistic Regression benchmark on the same holdout: accuracy 59.49%, ROC-AUC 0.6336, PR-AUC 0.6128.
- Top-risk 10% of test customers: 1,158 of 1,500 were churners (77.2% precision); this is retrospective prediction precision, NOT a retention save rate.

IMPORTANT LIMITATIONS
- The dataset does not identify Company A's country, operator, observation date or revenue currency.
- Malawi market statistics are external context only; do not claim the anonymous dataset is from Malawi.
- Financial impact figures are scenario estimates in unspecified dataset revenue units. The assumed save rate, campaign cost and retention horizon are not measured treatment effects.
- Review and understand the work before submission. Do not claim to have performed steps you have not reviewed.
- If the Omnicampus README requires the account username in filenames, rename the two submission files using your exact Omnicampus account name before uploading.
- Submit the PDF and notebook as separate files in their required fields. Enter the references in the References field. Check whether the AI-use survey is required.
