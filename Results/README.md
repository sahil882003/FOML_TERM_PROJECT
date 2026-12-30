# Traffic sign recognition results

On the official GTSDB test, YOLOv8n with the plain RGB CNN localized **325** signs and correctly located and labeled **321 of 361**. The system returned 339 boxes across 300 photos and achieved **91.71% end-to-end F1** at 1,280 px and a 0.75 confidence cutoff. Validation selected the detector settings and the plain CNN.

| File | Contents | Notebook cells |
|---|---|---|
| [01 — Feature comparison](01_GTSRB_feature_comparison.csv) | Majority baseline and four input representations on 7,830 GTSRB validation crops. HOG had the highest accuracy. | 28, 34 |
| [02 — Model comparison](02_GTSRB_model_comparison.csv) | Validation and official-test scores for four classical classifiers and two CNNs. The augmented CNN reached 95.08% test accuracy and the plain CNN reached 94.69%. | 42, 50, 51, 55 |
| [03 — Whole photo vs. crop](03_GTSDB_whole_photo_vs_crop.csv) | Paired evaluation on 52 single-sign photos, plus classification on all 168 annotated validation crops. | 62, 64 |
| [04 — Sliding windows](04_sliding_window_comparison.csv) | Both variants found 13 of 36 signs. False boxes per photo rose from 23.10 to 23.43 after follow-up training and cutoff selection. | 73, 75, 79 |
| [05 — Final pipeline](05_final_pipeline.csv) | YOLO localization and end-to-end performance with both crop classifiers. | 91, 96, 99, 103–106 |

Scores are fractions. Values transcribed from notebook tables retain the displayed precision. Counts from those tables were used to compute ratios where possible. The follow-up sliding-window cutoff is blank because the saved outputs do not show the selected value. A localization match requires box IoU of at least 0.50. End-to-end matches also require the correct sign class. Detector mAP comes from the separate Ultralytics test evaluation.

The [sliding-window false alarms](Examples/sliding_window_false_alarms.png) come from cell 77. In [scene 00601](Examples/gtsdb_test_scene_00601_prediction.png), the pipeline localized a 100 km/h sign and incorrectly labeled it 120 km/h (cells 106 and 108).

Source: [saved notebook outputs at commit ab4f266](https://github.com/sahil882003/FOML_TERM_PROJECT/blob/ab4f26609d41ece65f631430e0461b4f276677c3/Code/Traffic_sign_detection.ipynb).
