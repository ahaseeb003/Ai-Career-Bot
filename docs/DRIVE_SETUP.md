# 📂 Google Drive Setup Guide

## Overview

This guide explains how to set up Google Drive for seamless dataset loading in Google Colab, eliminating upload timeouts and enabling instant access to your training data.

---

## Why Google Drive Integration?

### Problems Solved

❌ **Before (v2.0)**:
- Manual file upload via Colab interface
- Frequent timeouts with large datasets (>50MB)
- Need to re-upload if session disconnects
- Limited to ~100MB total upload size
- Slow upload speeds

✅ **After (v2.5 - Current)**:
- Direct access from Google Drive
- No timeouts regardless of file size
- Datasets persist across sessions
- Unlimited dataset size
- Instant loading

---

## Step-by-Step Setup

### 1. Create Dataset Folder Structure

Create this exact folder structure in your Google Drive:

```
My Drive/
└── dataset/
    ├── career_qa.csv
    ├── skills_mapping.csv
    ├── job_descriptions.csv
    └── books_recommendations.csv
```

#### Option A: Web Interface

1. Open [Google Drive](https://drive.google.com)
2. Click **"+ New"** → **"New folder"**
3. Name it **"dataset"** (exactly, case-sensitive)
4. Open the `dataset` folder
5. Click **"+ New"** → **"File upload"**
6. Upload your CSV files

#### Option B: Google Drive Desktop

1. Install Google Drive Desktop app
2. Navigate to your Google Drive folder
3. Create folder named **"dataset"**
4. Copy your CSV files into it
5. Wait for sync to complete

### 2. Prepare Your Datasets

All CSV files are **optional**. The system will use sample data for missing files.

#### Minimum Dataset (Quick Start)

Just create `career_qa.csv`:

```csv
role,question,answer
Data Scientist,"What does a Data Scientist do?","Analyzes data and builds ML models..."
Software Engineer,"What skills do I need?","Programming, algorithms, problem-solving..."
DevOps Engineer,"What is DevOps?","Automates deployment and infrastructure..."
```

**Requirements**:
- At least 50 rows
- 5+ unique roles
- Clean UTF-8 encoding

#### Full Dataset (Recommended)

Create all 4 CSV files for best results:

**1. career_qa.csv** (Primary dataset)
```csv
role,question,answer
Data Scientist,"What does a Data Scientist do?","Analyzes large datasets..."
Data Scientist,"What skills are required?","Python, ML, Statistics, SQL..."
Data Scientist,"What's the career path?","Junior → Senior → Lead → Principal..."
Software Engineer,"What is software engineering?","Designs and builds software systems..."
Software Engineer,"What tools do I need to learn?","Git, IDEs, testing frameworks..."
```

**2. skills_mapping.csv**
```csv
role,skills,description
Data Scientist,"Python, Machine Learning, Statistics, SQL, Data Visualization","Expert in analyzing data and building predictive models"
Software Engineer,"Java, Python, Git, Algorithms, System Design","Develops scalable software applications"
Frontend Developer,"React, JavaScript, CSS, HTML, TypeScript","Creates responsive user interfaces"
Backend Developer,"Node.js, Python, SQL, REST APIs, Microservices","Builds server-side applications and APIs"
```

**3. job_descriptions.csv**
```csv
role,description,requirements
Data Scientist,"Analyze complex datasets, build ML models, create visualizations, collaborate with stakeholders","Python, Machine Learning, 3+ years experience, Bachelor's in Computer Science"
Cloud Architect,"Design cloud infrastructure, ensure scalability and security, manage DevOps pipeline","AWS/Azure/GCP, Kubernetes, 5+ years experience, Cloud certifications"
```

**4. books_recommendations.csv**
```csv
role,book_title,author,description
Data Scientist,"Python for Data Analysis","Wes McKinney","Comprehensive guide to pandas library and data manipulation"
Data Scientist,"Hands-On Machine Learning","Aurélien Géron","Practical ML with Scikit-Learn, Keras & TensorFlow"
Software Engineer,"Clean Code","Robert C. Martin","Best practices for writing maintainable code"
Software Engineer,"Design Patterns","Gang of Four","Essential software design patterns"
```

### 3. Verify Your Setup

#### Check Files in Google Drive

1. Go to [Google Drive](https://drive.google.com)
2. Navigate to `/My Drive/dataset/`
3. Verify all your CSV files are there
4. Check file sizes (should be visible)

#### Validate CSV Format

**Common Issues to Avoid**:
- ❌ Extra spaces in column names
- ❌ Missing required columns
- ❌ Non-UTF-8 encoding
- ❌ Inconsistent quote characters
- ❌ Special characters not escaped

**Validation Checklist**:
```python
import pandas as pd

# Check career_qa.csv
df = pd.read_csv('career_qa.csv')
assert 'role' in df.columns
assert 'question' in df.columns
assert 'answer' in df.columns
assert len(df) >= 50  # Minimum 50 rows
assert df['role'].nunique() >= 5  # At least 5 unique roles

print("✅ career_qa.csv is valid!")
```

### 4. Mount Drive in Colab

In your Colab notebook:

```python
from google.colab import drive
import os

# Mount Google Drive
drive.mount('/content/drive', force_remount=False)

# Verify dataset folder exists
DATASET_PATH = '/content/drive/MyDrive/dataset'
if os.path.exists(DATASET_PATH):
    print(f"✅ Found dataset folder!")
    print(f"📄 Files: {os.listdir(DATASET_PATH)}")
else:
    print(f"❌ Dataset folder not found at: {DATASET_PATH}")
    print("Creating folder...")
    os.makedirs(DATASET_PATH, exist_ok=True)
```

**Expected Output**:
```
✅ Found dataset folder!
📄 Files: ['career_qa.csv', 'skills_mapping.csv', 'job_descriptions.csv', 'books_recommendations.csv']
```

---

## Dataset Guidelines

### File Size Recommendations

| File | Minimum Size | Recommended Size | Maximum Size |
|------|--------------|------------------|--------------|
| career_qa.csv | 10 KB (50 rows) | 500 KB (5,000 rows) | Unlimited |
| skills_mapping.csv | 5 KB | 100 KB | Unlimited |
| job_descriptions.csv | 5 KB | 100 KB | Unlimited |
| books_recommendations.csv | 5 KB | 50 KB | Unlimited |

### Data Quality Tips

#### 1. Diverse Roles
```csv
✅ GOOD - Diverse careers:
Data Scientist, Software Engineer, DevOps Engineer, 
Frontend Developer, Backend Developer, Cloud Architect,
Cybersecurity Analyst, Product Manager, UX Designer,
Machine Learning Engineer, Database Administrator

❌ BAD - Too similar:
Python Developer, Python Engineer, Python Programmer,
Python Specialist, Python Expert
```

#### 2. Detailed Answers
```csv
✅ GOOD - Detailed answer (50+ words):
"A Data Scientist analyzes complex datasets to extract insights,
builds predictive models using machine learning algorithms,
creates visualizations for stakeholders, and collaborates
with cross-functional teams to drive data-informed decisions..."

❌ BAD - Too short (< 20 words):
"Analyzes data and builds models."
```

#### 3. Varied Questions
```csv
✅ GOOD - Different question types:
"What does a Data Scientist do?"
"What skills are required for Data Science?"
"How do I become a Data Scientist?"
"What's the salary range for Data Scientists?"
"What tools do Data Scientists use?"

❌ BAD - Repetitive questions:
"What is Data Science?"
"What does Data Science mean?"
"Can you explain Data Science?"
```

### Encoding and Format

#### Save CSV with Correct Encoding

**Python (pandas)**:
```python
import pandas as pd

df = pd.DataFrame({
    'role': ['Data Scientist', 'Software Engineer'],
    'question': ['What does a Data Scientist do?', 'What is programming?'],
    'answer': ['Analyzes data...', 'Writing code...']
})

# Save with UTF-8 encoding
df.to_csv('career_qa.csv', encoding='utf-8', index=False)
```

**Excel**:
1. File → Save As
2. Choose "CSV UTF-8 (Comma delimited) (*.csv)"
3. Click Save

**Google Sheets**:
1. File → Download → Comma-separated values (.csv)
2. (Automatically saves as UTF-8)

---

## Troubleshooting

### Issue 1: "Drive folder not found"

**Solution**:
```python
from google.colab import drive
import os

drive.mount('/content/drive')

# Create folder if it doesn't exist
dataset_path = '/content/drive/MyDrive/dataset'
os.makedirs(dataset_path, exist_ok=True)
print(f"✅ Folder ready at: {dataset_path}")
```

### Issue 2: "CSV encoding error"

**Solution**:
```python
# Try reading with different encodings
import pandas as pd

encodings = ['utf-8', 'latin-1', 'iso-8859-1', 'cp1252']
for encoding in encodings:
    try:
        df = pd.read_csv('career_qa.csv', encoding=encoding)
        print(f"✅ Loaded with {encoding} encoding")
        break
    except:
        continue

# Re-save with UTF-8
df.to_csv('career_qa_fixed.csv', encoding='utf-8', index=False)
```

### Issue 3: "Missing columns"

**Solution**:
```python
import pandas as pd

df = pd.read_csv('career_qa.csv')
print("Current columns:", df.columns.tolist())

# Check for required columns
required = ['role', 'question', 'answer']
missing = [col for col in required if col not in df.columns]

if missing:
    print(f"❌ Missing columns: {missing}")
    print("Please add these columns to your CSV file")
else:
    print("✅ All required columns present")
```

### Issue 4: "File too large to upload"

**Solution**: Use Google Drive (the whole point of this guide!)
- ✅ With Drive: Load files of ANY size instantly
- ❌ Without Drive: Limited to ~100MB upload

### Issue 5: "Permission denied"

**Solution**:
```python
from google.colab import drive

# Force remount with full permissions
drive.mount('/content/drive', force_remount=True)

# Verify access
import os
dataset_path = '/content/drive/MyDrive/dataset'
print("Can access:", os.access(dataset_path, os.R_OK))
```

---

## Advanced Configuration

### Custom Dataset Location

If you want to use a different folder:

```python
# In the Colab notebook, change this line:
DRIVE_DATASET_PATH = '/content/drive/MyDrive/my_custom_folder'

# Or use a subfolder:
DRIVE_DATASET_PATH = '/content/drive/MyDrive/ML_Projects/career_bot/datasets'
```

### Multiple Dataset Versions

Keep different versions organized:

```
My Drive/
└── career_bot_datasets/
    ├── v1_small/
    │   └── career_qa.csv (100 samples)
    ├── v2_medium/
    │   └── career_qa.csv (1,000 samples)
    └── v3_large/
        └── career_qa.csv (10,000 samples)
```

Switch versions in notebook:
```python
# Use version 3
DRIVE_DATASET_PATH = '/content/drive/MyDrive/career_bot_datasets/v3_large'
```

### Automated Dataset Updates

Use Google Drive Desktop to auto-sync:

1. Install Google Drive Desktop
2. Add CSV files to synced folder
3. Edit files locally (Excel, Python, etc.)
4. Changes sync automatically
5. Re-run Colab training anytime

---

## Best Practices

### ✅ DO

- Use UTF-8 encoding for all CSV files
- Keep backups of your datasets in Drive
- Test with small dataset first (50-100 rows)
- Use descriptive, consistent role names
- Include diverse question types
- Write detailed answers (50+ words)
- Validate CSV format before uploading
- Organize datasets by version

### ❌ DON'T

- Use special characters in role names
- Mix encoding types in CSV files
- Create roles with only 1-2 samples
- Use very short answers (< 20 words)
- Upload corrupt or incomplete CSV files
- Change column names without updating code
- Delete dataset folder while training
- Use non-English column names

---

## Example Dataset Templates

### Template 1: Tech Careers (50 samples)

Download pre-made template:
- [tech_careers_template.csv](examples/tech_careers_template.csv)
- Contains 50 samples across 10 tech careers
- Ready to use immediately

### Template 2: Business Careers (50 samples)

Download pre-made template:
- [business_careers_template.csv](examples/business_careers_template.csv)
- Contains 50 samples across 10 business careers
- Ready to use immediately

### Template 3: Creative Careers (50 samples)

Download pre-made template:
- [creative_careers_template.csv](examples/creative_careers_template.csv)
- Contains 50 samples across 10 creative careers
- Ready to use immediately

---

## Summary Checklist

Before training, verify:

- [ ] Google Drive mounted successfully
- [ ] `/My Drive/dataset/` folder exists
- [ ] At least `career_qa.csv` file present
- [ ] CSV files have correct encoding (UTF-8)
- [ ] Required columns present
- [ ] At least 50 training samples
- [ ] At least 5 unique career roles
- [ ] No encoding errors when reading
- [ ] Files are not corrupted
- [ ] Folder permissions allow read access

**If all checked**, you're ready to train! 🚀

---

## Need Help?

- **Documentation**: Check [TRAINING.md](TRAINING.md)
- **Troubleshooting**: See [README.md](../README.md#troubleshooting)
- **Issues**: Open a GitHub issue
- **Examples**: See `examples/` folder for sample datasets

---

**Happy Training! 🎓**
