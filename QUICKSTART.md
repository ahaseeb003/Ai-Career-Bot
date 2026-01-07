# 🚀 Quick Start Guide

Get your AI Career Bot running in under 10 minutes!

---

## Prerequisites Check

Before starting, ensure you have:

- [ ] Google account (for Google Drive & Colab)
- [ ] Web browser (Chrome, Firefox, Safari, Edge)
- [ ] 15-20 minutes of time
- [ ] (Optional) Your own datasets prepared

---

## Method 1: Google Colab Training (Recommended)

### ⏱️ Estimated Time: 10-15 minutes

#### Step 1: Prepare Google Drive (2 min)

1. Open [Google Drive](https://drive.google.com)
2. Create a new folder named **"dataset"**
3. Upload your CSV files (or skip to use default data)

**Folder structure**:
```
My Drive/
└── dataset/
    └── career_qa.csv (optional - will use default if missing)
```

#### Step 2: Open in Colab (1 min)

1. Download: `Enhanced_Training_Google_Drive.ipynb`
2. Go to [Google Colab](https://colab.research.google.com)
3. Click **File** → **Upload notebook**
4. Select the downloaded `.ipynb` file

#### Step 3: Select GPU Runtime (30 sec)

1. Click **Runtime** → **Change runtime type**
2. Hardware accelerator: **GPU**
3. Click **Save**

#### Step 4: Run Training (10 min)

1. Click **Runtime** → **Run all**
2. Authorize Google Drive access when prompted
3. Wait for training to complete (10-15 min)
4. Download `trained_models.zip` (auto-downloads at end)

**Alternative**: File is also saved to `/My Drive/trained_models.zip`

#### Step 5: Deploy App (2 min)

```bash
# Extract the enhanced package
unzip AI_Career_Bot_Enhanced.zip
cd AI_Career_Bot_Enhanced/streamlit_app

# Install dependencies
pip install -r requirements.txt

# Extract trained models
unzip path/to/trained_models.zip -d models/

# Run the app
streamlit run app.py
```

Open browser to: `http://localhost:8501`

**🎉 Done! Your AI Career Bot is running!**

---

## Method 2: Quick Demo (No Training)

### ⏱️ Estimated Time: 2 minutes

Want to try the app immediately without training?

#### Step 1: Extract Package

```bash
unzip AI_Career_Bot_Enhanced.zip
cd AI_Career_Bot_Enhanced/streamlit_app
```

#### Step 2: Install Dependencies

```bash
pip install -r requirements.txt
```

#### Step 3: Run with Default Model

```bash
streamlit run app.py
```

**Note**: This uses a pre-trained small model with limited capabilities. For production use, train your own model with your data.

---

## Method 3: Streamlit Cloud Deploy

### ⏱️ Estimated Time: 5 minutes

Deploy for free on Streamlit Cloud (no local setup needed):

#### Step 1: Prepare Repository

1. Create a GitHub account if you don't have one
2. Create a new repository
3. Upload these files:
   - `streamlit_app/` folder
   - `requirements.txt`
   - Trained models in `models/` folder

#### Step 2: Deploy on Streamlit Cloud

1. Go to [share.streamlit.io](https://share.streamlit.io)
2. Sign in with GitHub
3. Click **New app**
4. Select your repository
5. Main file path: `streamlit_app/app.py`
6. Click **Deploy!**

**🎉 Your app is now live with a public URL!**

---

## Configuration

### API Keys Setup

#### OpenRouter API Key (for AI Coach feature)

1. Go to [openrouter.ai](https://openrouter.ai)
2. Click **Sign up** (free)
3. Go to **Dashboard** → **API Keys**
4. Click **Create Key**
5. Copy your API key
6. Enter in app sidebar

**Free Credits**: OpenRouter provides $5 free credits to start!

### Customization

Edit `streamlit_app/app.py` to customize:

```python
# Near the top of app.py

CONFIG = {
    'num_recommendations': 5,  # Number of career suggestions
    'confidence_threshold': 0.5,  # Minimum confidence (0.0-1.0)
    'default_ai_model': 'anthropic/claude-3.5-sonnet'  # AI coach model
}
```

---

## Verification Steps

### 1. Check Model Files

Verify these files exist in `streamlit_app/models/`:

```bash
ls -lh streamlit_app/models/
```

Expected output:
```
career_model_cpu.pth       (80 MB)
label_encoder.pkl          (5 KB)
career_embeddings.npy      (2 MB)
model_metadata.json        (2 KB)
```

### 2. Test Model Loading

```python
# In Python shell
import torch
import pickle

# Load model
model = torch.load('models/career_model_cpu.pth')
print("✅ Model loaded successfully!")

# Load label encoder
with open('models/label_encoder.pkl', 'rb') as f:
    encoder = pickle.load(f)
print(f"✅ Encoder loaded! {len(encoder.classes_)} careers")
```

### 3. Test App Startup

```bash
streamlit run app.py
```

Check browser console (F12) for any errors.

---

## Troubleshooting

### Issue: "Module not found"

```bash
# Solution: Install all dependencies
pip install -r requirements.txt

# If still fails, install individually:
pip install streamlit torch transformers sentence-transformers pandas numpy
```

### Issue: "Model file not found"

```bash
# Solution: Ensure models are in correct location
cd streamlit_app
mkdir -p models
cd models
# Extract trained_models.zip here
```

### Issue: "CUDA out of memory" (during training)

```python
# In training notebook, reduce batch size:
CONFIG['batch_size'] = 16  # or even 8
```

### Issue: "Slow loading in Streamlit"

```python
# In app.py, enable caching:
@st.cache_resource
def load_model():
    # Your model loading code
    pass
```

### Issue: "Google Drive mount failed"

```python
# In Colab, force remount:
from google.colab import drive
drive.mount('/content/drive', force_remount=True)
```

---

## Common Workflows

### Workflow 1: Train → Deploy Locally

```bash
# 1. Train in Colab (get trained_models.zip)
# 2. Extract locally
unzip AI_Career_Bot_Enhanced.zip
cd AI_Career_Bot_Enhanced/streamlit_app

# 3. Add trained models
unzip ~/Downloads/trained_models.zip -d models/

# 4. Install & run
pip install -r requirements.txt
streamlit run app.py
```

### Workflow 2: Train → Deploy to Cloud

```bash
# 1. Train in Colab
# 2. Push to GitHub
git init
git add .
git commit -m "Initial deployment"
git push origin main

# 3. Deploy on Streamlit Cloud
# (Follow Streamlit Cloud steps above)
```

### Workflow 3: Update Model → Redeploy

```bash
# 1. Train new model in Colab with updated data
# 2. Download new trained_models.zip
# 3. Replace old models
rm -rf streamlit_app/models/*
unzip new_trained_models.zip -d streamlit_app/models/

# 4. Restart app
# Streamlit Cloud: Push to GitHub (auto-redeploys)
# Local: Ctrl+C and restart `streamlit run app.py`
```

---

## Performance Tips

### Speed Up Training

1. **Use GPU**: Select GPU runtime in Colab
2. **Enable mixed precision**: `CONFIG['use_amp'] = True`
3. **Increase batch size**: `CONFIG['batch_size'] = 64` (if GPU has memory)
4. **Reduce epochs**: `CONFIG['num_epochs'] = 5` for quick testing

### Speed Up Inference

1. **Use CPU model**: `career_model_cpu.pth` (optimized)
2. **Enable caching**: Use `@st.cache_resource` in Streamlit
3. **Pre-compute embeddings**: Already included in trained models
4. **Reduce max_length**: Lower for faster tokenization

### Reduce Memory Usage

1. **Smaller batch size**: `CONFIG['batch_size'] = 16`
2. **Shorter sequences**: `CONFIG['max_length'] = 64`
3. **CPU inference**: Don't load CUDA tensors
4. **Clear cache**: Restart Streamlit when needed

---

## Next Steps

After successful setup:

1. **Explore Features**:
   - Try career matching
   - Check career roadmaps
   - Use AI career coach (with API key)
   - Browse book recommendations

2. **Customize**:
   - Add more career categories
   - Train with your own data
   - Adjust UI/UX in `app.py`
   - Add new features

3. **Share**:
   - Deploy to Streamlit Cloud
   - Share your public URL
   - Get feedback from users

4. **Monitor**:
   - Check model accuracy
   - Gather user feedback
   - Retrain with more data

---

## Resources

- **Documentation**: `docs/` folder
- **Training Guide**: [TRAINING.md](docs/TRAINING.md)
- **Drive Setup**: [DRIVE_SETUP.md](docs/DRIVE_SETUP.md)
- **Full README**: [README.md](README.md)

---

## Support

Need help? Check:

1. **Troubleshooting section** above
2. **Full documentation** in `docs/` folder
3. **GitHub Issues** for known problems
4. **README.md** for comprehensive guide

---

## Success Checklist

Before considering setup complete:

- [ ] Models trained successfully
- [ ] App runs without errors
- [ ] Career recommendations work
- [ ] (Optional) AI coach configured with API key
- [ ] (Optional) Deployed to cloud

**All checked? Congratulations! 🎉**

---

**Ready to help people find their perfect career! 🚀**
