RESULTS GUIDE
Traffic Sign Recognition for Driver Assistance

These files document the saved experiments reported in the six-page report.
CSV scores between 0 and 1 are fractions. For example, 0.9473 is 94.73%.
Accuracy is the fraction of correctly labeled signs. Macro-F1 averages F1
across sign classes, giving each class equal weight. IoU measures how much a
predicted box overlaps an annotated box relative to their combined area.

1. GTSRB CROP CLASSIFICATION

feature_validation.csv
Compares grayscale pixels, Sobel features, HOG, and HOG with colour using
the same logistic regression setup on 7,830 validation crops. HOG had the
highest validation accuracy at 91.51%. Accuracy, macro-F1 and sample count
are recorded for each representation. The seconds column is historical timing.

classical_validation.csv
Compares logistic regression, linear SVM, decision tree, random forest
and Extra Trees on the selected HOG representation. Random forest led
the classical validation comparison with 94.73% accuracy.

GTSRB_model_comparison.csv
The seven rows behind Table III, including both CNN variants. Validation
determined the shortlist. The 12,630-image official test measured
performance on held-out crops. The plain CNN led test accuracy at 94.73%.
The augmented CNN had slightly higher test macro-F1 (0.9237 vs 0.9226).

phase1_metrics.json
Detailed saved GTSRB scores. validation_scores includes the majority
baseline (5.75% validation accuracy), feature experiments and both CNNs.
classical_scores records validation performance of the classical models.
official_test_scores records the test evaluations exported in that run.

additional_classical_metrics.json
Separate full-data evaluations for linear SVM, decision tree, Extra Trees
and logistic regression. These supply extra official test rows in Table III.
The validation_matches_original flag records agreement with the saved
validation scores. The final notebook evaluates all seven models directly.

2. MOVING FROM SIGN CROPS TO ROAD PHOTOGRAPHS

GTSDB_paired_inputs.csv
Table IV in machine-readable form. Each frozen classifier received the same
52 single-sign validation photos and their corresponding annotated crops.
Each identified 5 signs from full photos and 49 from crops. Both inputs were
resized to 32 by 32. The comparison measures the combined changes in sign
size, background and aspect ratio. It does not measure detector performance.

3. SLIDING-WINDOW DETECTION

sliding_window_pilot_metrics.json
Baseline binary CNN settings, six window sizes, the cutoff sweep on 24
tuning photos, and the score on 30 separate validation photos. At cutoff
0.99 the detector found 14 of 36 signs, with 743 false boxes (24.77 per
photo) and 3.53% box F1. Grid coverage counts signs with a candidate window
at IoU of at least 0.50 before the CNN scores the windows.

random_negative_control.json
Saved results for the fine-tuning follow-up. The original filename is
retained. Five extra epochs used additional sign crops and 1,145 background
crops. The threshold-selection rule also changed, yielding a cutoff of 0.85.
On the same 30 photos, the follow-up found 12 signs and produced 635 false
boxes (21.17 per photo), giving 3.51% box F1. The comparison measures the
combined changes. The error counts distinguish background detections from
poorly aligned boxes and duplicate matches.

Examples/sliding_window_false_alarms.png
Sample high-scoring windows that failed to match an annotated sign.
The image illustrates false alarms and is not a count of every error.

4. YOLOV8N AND FINAL RECOGNITION

yolo_training.csv
Per-epoch history from the saved one-class YOLOv8n run. It includes
training and validation losses, validation box precision and recall,
mAP at IoU 0.50 and across IoU thresholds 0.50 to 0.95, plus learning rates.
These are training diagnostics. The official test scores are stored separately.

final_metrics.json
Summary of the saved experiments. It covers the GTSRB crop test, the
GTSDB annotated-crop comparison (168 validation signs), and both
classifiers evaluated on the same YOLOv8n boxes. The GTSDB section records
validation and test scores, selected settings, detector mAP, and pooled
class-correct AP. Detector mAP measures localization. End-to-end F1
requires a matching box and the correct sign type at the selected cutoff.

GTSDB_reported_pipeline.csv
One-row summary derived from final_metrics.json. The selected plain CNN
and YOLOv8n used 1,280-pixel input and a 0.75 detector cutoff for the 300
official test scenes. At IoU 0.50 there were 335 predictions, 361 annotated
signs, 322 localization matches and 319 matches with the correct sign type.
End-to-end F1 is 2 x 319 / (335 + 361), or 91.67%. Location and class-correct
matches are counted in separate passes. These headline scores were also
reproduced by evaluating the saved checkpoints included in Models/.

Examples/gtsdb_recall_by_sign_size.png
Detector recall grouped by annotated sign size. It helps show where
localization is harder. It does not measure sign-type accuracy.

Examples/gtsdb_test_scene_00601_prediction.png
Example output on official test scene 00601. The box and displayed class
illustrate what the detector and crop classifier return for one road photo.

Full retraining of the final notebook revision was not performed. Running
it produces fresh tables, which may differ from these saved outputs.
