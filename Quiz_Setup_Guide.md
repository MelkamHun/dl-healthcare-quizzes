# Quiz Setup & QR Code Hosting Guide

**Deep Learning Algorithms in Healthcare — Guest Lecture**
**Dr. Melkamu Hunegnaw Asmare | BINUS University | April 25, 2026**

---

## Overview

This guide explains how to host the three interactive quizzes so students can scan QR codes during the lecture and answer on their phones. Each quiz is a **self-contained HTML file** — no server, database, or backend required.

---

## What You Received

| File | Description | When Used |
|------|-------------|-----------|
| `quiz1_baseline.html` | 5 questions on DL/NN foundations | Slide 3 (0:05) |
| `quiz2_architecture.html` | 5 questions matching architectures to clinical scenarios | Slide 16 (1:12) |
| `quiz3_synthesis.html` | 5 questions on deployment challenges | Slide 25 (1:56) |
| `DL_Healthcare_Lecture.pptx` | Full 27-slide presentation with embedded QR codes | Entire lecture |

---

## Option A: GitHub Pages (Recommended — Free, 5 Minutes)

This is the simplest way to host the quizzes with permanent URLs.

### Step 1: Create a GitHub Repository

1. Go to [github.com](https://github.com) and sign in (or create a free account)
2. Click **"New repository"**
3. Name it: `dl-healthcare-quizzes`
4. Set to **Public**
5. Check **"Add a README file"**
6. Click **"Create repository"**

### Step 2: Upload Quiz Files

1. In your new repository, click **"Add file" → "Upload files"**
2. Drag and drop all three HTML files:
   - `quiz1_baseline.html`
   - `quiz2_architecture.html`
   - `quiz3_synthesis.html`
3. Click **"Commit changes"**

### Step 3: Enable GitHub Pages

1. Go to **Settings → Pages** (left sidebar)
2. Under "Source", select **"Deploy from a branch"**
3. Branch: **main**, Folder: **/ (root)**
4. Click **Save**
5. Wait 1-2 minutes for deployment

### Step 4: Your Quiz URLs

Your quizzes are now live at:

```
https://YOUR-USERNAME.github.io/dl-healthcare-quizzes/quiz1_baseline.html
https://YOUR-USERNAME.github.io/dl-healthcare-quizzes/quiz2_architecture.html
https://YOUR-USERNAME.github.io/dl-healthcare-quizzes/quiz3_synthesis.html
```

Replace `YOUR-USERNAME` with your GitHub username.

### Step 5: Update QR Codes in the Presentation

The QR codes currently embedded in the PPTX point to placeholder URLs. You need to regenerate them with your actual GitHub Pages URLs.

**Quick method using any QR code generator:**

1. Go to [qr-code-generator.com](https://www.qr-code-generator.com/) or [qrcode-monkey.com](https://www.qrcode-monkey.com/)
2. Paste your Quiz 1 URL → Download as PNG (400×400px minimum)
3. Repeat for Quiz 2 and Quiz 3
4. Open `DL_Healthcare_Lecture.pptx` in PowerPoint
5. On slides 3, 16, and 25: right-click the QR code image → **"Change Picture"** → select your new PNG
6. Save the presentation

**Color suggestion:** Use `#00407A` (KU Leuven dark blue) as the QR code foreground color for brand consistency.

---

## Option B: Share Directly via Zoom Chat

If you cannot host online, share the HTML files directly during the lecture:

1. **Before the lecture:** Upload all three HTML files to a cloud drive (Google Drive, OneDrive)
2. **During the lecture:** At each quiz point, paste the shareable link in the Zoom chat
3. Students download and open the file in their phone's browser
4. The quiz works entirely offline — no internet needed after download

---

## Option C: Embed in Microsoft Forms (For Response Tracking)

If you want to **collect and analyze student responses**, recreate the quizzes in Microsoft Forms:

### Quiz 1: Baseline Assessment

| # | Question | Correct Answer |
|---|----------|---------------|
| 1 | Which statement best distinguishes deep learning from traditional ML? | B) DL automatically learns hierarchical feature representations from raw data |
| 2 | In a CNN, what is the primary role of the convolutional layer? | B) Extracting local spatial features using learnable filters |
| 3 | Why is transfer learning particularly important in medical imaging? | C) Labeled medical datasets are typically small and expensive to create |
| 4 | What does the "depth" in deep learning refer to? | B) The number of hidden layers in the network |
| 5 | Which activation function is most commonly used in hidden layers? | D) ReLU (Rectified Linear Unit) |

### Quiz 2: Architecture Matching

| # | Question | Correct Answer |
|---|----------|---------------|
| 1 | Outline liver tumors on CT for radiation planning? | B) U-Net for pixel-level segmentation |
| 2 | Extract drug-disease relationships from 500K PubMed abstracts? | C) BioBERT fine-tuned for relation extraction |
| 3 | Rural clinic, no internet, basic Android — TB screening? | A) Quantized MobileNet via TensorFlow Lite |
| 4 | ICU cardiac arrest prediction from ECG/vitals? | C) 1D-CNN or LSTM for time-series prediction |
| 5 | Classify histopathology tissue as malignant vs. benign? | B) CNN (DenseNet) with transfer learning |

### Quiz 3: Final Synthesis (Deployment)

| # | Question | Correct Answer |
|---|----------|---------------|
| 1 | Chest X-ray AI performance drops after 6 months — cause? | B) Data distribution shift |
| 2 | Best deployment strategy for rural Indonesian clinic? | B) Quantized MobileNet + on-device + simple UI + periodic sync |
| 3 | Dermatology AI: 95% overall but 75% on darker skin — action? | C) Diversify training data + report stratified metrics |
| 4 | Why is Grad-CAM important for clinical CNN adoption? | A) Shows clinicians which regions influenced the prediction |
| 5 | Primary advantage of federated learning? | C) Hospitals collaborate without sharing patient data |

### Steps for Microsoft Forms:

1. Go to [forms.microsoft.com](https://forms.microsoft.com)
2. Create a new quiz form for each quiz
3. Add the questions above as "Choice" type with quiz mode enabled
4. Mark correct answers and assign points
5. Copy the form URL → Generate QR code → Replace in PowerPoint

---

## Quiz Timing During the Lecture

| Quiz | Slide | Time | Duration | Purpose |
|------|-------|------|----------|---------|
| Quiz 1 | 3 | 0:05 | ~3 min | Baseline: gauge DL/NN understanding |
| Quiz 2 | 16 | 1:12 | ~3 min | Application: match architecture to data |
| Quiz 3 | 25 | 1:56 | ~3 min | Synthesis: deployment & real-world challenges |

### Facilitation Tips

- **Before showing the QR code:** Say "Take out your phones — we're going to do a quick 5-question quiz."
- **Give 2-3 minutes** for students to scan, enter their name, and complete all 5 questions.
- **While waiting:** Monitor completion by asking "Has everyone submitted?" in the chat.
- **After each quiz:** Spend 1-2 minutes debriefing — highlight the most-missed question and explain why.
- **Track progress:** "In Quiz 1, most of you got 3/5. Let's see if that improves by Quiz 3."

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| QR code won't scan | Zoom in on the QR code slide; ensure good screen brightness |
| Student can't open HTML file | They may need to open it in Chrome/Safari specifically (not a file manager) |
| GitHub Pages not showing | Wait 2-3 minutes after enabling; check that the branch is `main` |
| Want to edit questions | Open the HTML files in any text editor; questions are in plain HTML |
| Need student response data | Use Option C (Microsoft Forms) instead of the HTML files |

---

## Customizing the Quizzes

Each HTML quiz file is self-contained and editable. To modify:

1. Open the `.html` file in any text editor (VS Code, Notepad++, etc.)
2. Questions are in `<div class="question">` blocks
3. Correct answers are set in the `correctAnswers` array in the `<script>` section
4. Explanations are in the `explanations` array
5. Save and re-upload to GitHub Pages

---

*Guide prepared for the Deep Learning in Healthcare guest lecture, April 25, 2026.*
