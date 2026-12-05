# Football Data Summit 2026 – Tactical Analysis from Video

Presentation for Football Data Summit 2026: a computer vision and machine learning framework for reconstructing football match dynamics from single-camera video, combining player tracking, team classification, ball trajectory estimation, pitch calibration, and probabilistic tactical analysis.

This repository contains the presentation of my project, **“From Optimal Trajectory Assignment to Probabilistic Modeling of Game Dynamics: A Framework for Tactical and Behavioral Analysis of Football Matches”**, presented at the [Football Data Summit 2026](https2F%2Fcdn.jpg) in Turin, Italy.

The work introduces an end-to-end pipeline to transform raw football footage into structured tactical data:

1. **Player Tracking and Team Classification:** YOLO and ByteTrack for player detection and tracking, combined with ResNet50, SVM, and memory-based voting for team assignment.
2. **Ball Tracking:** A Three-Phase LookAhead Tracker to retrieve low-confidence candidates, validate trajectories through temporal look-ahead, and handle missing positions through post-processing and interpolation.
3. **Pitch Detection and Calibration:** Field reconstruction using 19 pitch keypoints and homography to convert image coordinates into pitch coordinates.
4. **Data Processing:** Outlier correction, interpolation, mirroring, and feature engineering to build an enriched tactical database.
5. **Tactical Analysis:** Descriptive statistics, probabilistic models (Markov chains and Kaplan-Meier), and unsupervised clustering using PCA and PAM to identify recurring offensive patterns and characterize team playing styles.

The framework is evaluated through a case study on the Torino vs Venezia match, comparing offensive behaviors, spatial distributions, ball progression, and tactical patterns.

The presentation summarizes the project's motivation, technical methodology, complete pipeline, experimental analysis, results, and future developments.

For the presentation: [Football Data Summit 2026 – Arcangeli Giovanni (PDF)](ArcangeliGiovanni_FootballDataSummit.pdf)
