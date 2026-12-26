# Automated Media Quality Checker

A Python & OpenCV script that batch-validates image assets against configurable technical quality standards (resolution, aspect ratio, sharpness, and exposure) and exports a reproducible CSV audit report.

## Features
- **Resolution & Aspect Ratio Validation:** Flags images below target dimensions (default `1280x720`).
- **Blur Detection:** Uses Laplacian variance to detect out-of-focus or soft images.
- **Exposure Check:** Measures mean luminance to flag underexposed or overexposed frames.
- **Automated Reporting:** Outputs a structured `quality_report.csv` with `PASS`/`FAIL` status and issue summaries.

## Setup & Usage
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
