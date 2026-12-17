# Executive Summary — Multi-Class Email Classification & Hybrid GenAI Triage

## 1. Champion ML Model Overview
- **Selected Champion:** `LogisticRegression`
- **Champion Metrics:** `{"Model": "LogisticRegression", "Fraud_Recall": 1.0, "Test_Macro_F1": 1.0, "Train_Macro_F1": 1.0, "Overfit_Gap": 0.0}`

## 2. Hybrid Routing Workload Split
- **GENAI_TRIAGE_QUEUE:** 10 emails (50.0%)
- **FAST_ML_PATH:** 10 emails (50.0%)

## 3. Error-Pattern Taxonomy Breakdown
- **FRAUD_FN_RECOVERED_BY_GENAI:** 0 (0.0%)
- **PERSISTENT_FRAUD_FALSE_NEGATIVE:** 0 (0.0%)
- **ML_ERROR_CORRECTED_BY_GENAI:** 0 (0.0%)
- **ML_CORRECT_GENAI_OVERRIDE:** 0 (0.0%)
- **SHARED_ML_AND_GENAI_ERROR:** 0 (0.0%)
- **AGREED CLASSIFICATION:** 10 (100.0%)

## 4. Artifact Audit (`/content/artifacts/`)
| Artifact Path | Size (KB) | Non-Empty |
|---|---:|:---:|
| `/content/artifacts/champion_logisticregression_pipeline.joblib` | 26.56 | YES |
| `/content/artifacts/emails_step1_cleaned_features.csv` | 52.43 | YES |
| `/content/artifacts/manifest.json` | 1.65 | YES |
| `/content/artifacts/model_comparison.csv` | 0.19 | YES |
| `/content/artifacts/per_class_metrics.csv` | 0.34 | YES |
| `/content/artifacts/pipeline_executive_summary.md` | 2.60 | YES |
| `/content/artifacts/pipeline_final_signoff.json` | 1.35 | YES |
| `/content/artifacts/step3_manifest.json` | 1.65 | YES |
| `/content/artifacts/step3_model_comparison.csv` | 0.19 | YES |
| `/content/artifacts/step3_per_class_metrics.csv` | 0.34 | YES |
| `/content/artifacts/step3_test_predictions.csv` | 4.65 | YES |
| `/content/artifacts/step4_2_error_pattern_summary.csv` | 0.23 | YES |
| `/content/artifacts/step4_2_triaged_error_cases.csv` | 0.20 | YES |
| `/content/artifacts/step4_3_hybrid_routing_plan.csv` | 6.63 | YES |
| `/content/artifacts/step4_genai_triage_results.csv` | 4.95 | YES |
| `/content/artifacts/step4_manifest.json` | 1.06 | YES |
| `/content/artifacts/test_predictions.csv` | 4.65 | YES |
| `/content/artifacts/charts/class_distribution.png` | 32.69 | YES |
| `/content/artifacts/charts/feature_correlation.png` | 212.53 | YES |
| `/content/artifacts/charts/feature_spread_outliers.png` | 69.80 | YES |
| `/content/artifacts/charts/step2.5_class_distribution.png` | 32.69 | YES |
| `/content/artifacts/charts/step3.7confusion_matrix.png` | 36.26 | YES |
| `/content/artifacts/charts/step3.8model_comparison.png` | 69.67 | YES |
