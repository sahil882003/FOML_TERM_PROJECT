# Traffic sign recognition results

**Official GTSDB test** — The final pipeline localized 322 signs and
correctly located and labeled 319 of 361 signs. It reached **91.67% F1**.

| File | What it shows |
|---|---|
| [01 — Feature comparison](01_GTSRB_feature_comparison.csv) | The majority baseline and four representations on GTSRB validation. HOG had the highest accuracy. |
| [02 — Model comparison](02_GTSRB_model_comparison.csv) | Validation and official-test scores for five classical classifiers and two CNNs. The plain CNN reached 94.73% test accuracy. |
| [03 — Whole photo vs. crop](03_GTSDB_whole_photo_vs_crop.csv) | Each classifier recognized 5 of 52 signs from full photos and 49 of 52 from annotated crops. The last two rows cover all 168 validation crops. |
| [04 — Sliding windows](04_sliding_window_comparison.csv) | The fine-tuning follow-up reduced false boxes from 24.77 to 21.17 per photo, found two fewer signs and barely changed F1. The crops, training duration and threshold-selection rule changed together. |
| [05 — Final pipeline](05_final_pipeline.csv) | YOLOv8n localization and end-to-end results with both classifiers. Validation F1 selected the plain CNN. Test settings were 1,280 pixels and 0.75 confidence. |
| [Examples](Examples/) | One final prediction and examples of sliding-window false alarms. |

Scores are fractions. The final test used 300 road photos and 335 predicted
boxes. A localization match requires IoU of at least 0.50. An end-to-end
match also requires the correct sign type. Matched-crop accuracy is
calculated on localization matches. Detector mAP scores the boxes alone.

These tables summarize the saved runs used in the report, including the
separate classical-model test evaluations. The full submission archive
retains the raw JSON, training logs and extra plots.
