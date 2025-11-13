# 💤 Sleep Prediction using Machine Learning

This project predicts whether a person will **fall asleep within 30 minutes** after watching digital content, based on their lifestyle habits, emotional state, and viewing behavior.

---

## 📘 Project Overview

Many factors such as caffeine intake, screen time, emotional arousal, and the type of content we watch before bed influence how quickly we fall asleep.  
This project leverages **Machine Learning** to analyze those behaviors and predict if someone is likely to fall asleep within 30 minutes.

---

## 🧠 Model & Dataset

**Dataset:** `sleep_dataset.csv`  
- 600 entries  
- 16 features including:
  - `content_type`, `genre`, `time_of_day`
  - `duration_mins`, `caffeine_mg`, `screens_before_bed`
  - `emotional_arousal`, `excitement_level`
  - `prior_sleep_hours`, `age`, `device`, etc.

**Target Variable:**
- `fell_asleep_30min` → 1 (Yes) / 0 (No)

**Model Used:**
- Logistic Regression (Scikit-learn)
- Encoded categorical features using `OneHotEncoder`
- Pipeline serialized with `joblib` as `sleep_model.joblib`

---

## ⚙️ Project Structure

```
📂 Sleep Prediction
├── .gradio/                     # Temporary Gradio app files
├── .ipynb_checkpoints/          # Jupyter notebook checkpoints
├── Sleep_Prediction.ipynb       # Main Jupyter Notebook
├── sleep_dataset.csv            # Dataset used for training
├── sleep_model.joblib           # Trained ML model
└── README.md                    # Project documentation
```

---

## 🚀 Deployment

This app is built using **Gradio** — a lightweight tool to create and share ML web apps directly from Python.

LIVE-LINK : https://83c8ec2b48da026ae1.gradio.live/

To run locally:

```bash
pip install gradio joblib pandas scikit-learn
python app.py
```

Or from Jupyter Notebook:

```python
interface.launch(share=True)
```

### 🌐 Hosting Options
- **Temporary share link** using `share=True`
- **Permanent public deployment** via [Hugging Face Spaces](https://huggingface.co/spaces)

---

## 🧩 Features

✅ Predict sleep likelihood based on viewing and lifestyle data  
✅ Interactive Gradio web interface  
✅ Clean and intuitive UI  
✅ Easily deployable online  
✅ Built with open-source tools

---

## 🖥️ Tech Stack

| Tool | Purpose |
|------|----------|
| Python | Core programming |
| Pandas | Data manipulation |
| Matplotlib / Seaborn | Visualization |
| Scikit-learn | Model training |
| Gradio | Web deployment |
| Joblib | Model serialization |

---

## 📊 Sample Output

| Content Type | Caffeine (mg) | Screens Before Bed | Sleep Prediction |
|---------------|----------------|--------------------|------------------|
| Movie (Thriller) | 100 | 3 | 😴 Did NOT fall asleep within 30 mins |
| Anime (Comedy) | 0 | 1 | ✅ Fell asleep within 30 mins |

---

## ✨ Future Improvements

- Include sleep tracking data (wearables, smartwatches)
- Support multiple ML models and user comparison
- Deploy on Streamlit / Hugging Face Spaces for global access

---

## 👨‍💻 Author

**Subham**  
📧 *Developer | Data Science Enthusiast*  
🌐 [GitHub Profile](https://github.com/01Subham)

**Abhishek**  
📧 *Developer | Data Science Enthusiast*  
🌐 [GitHub Profile](https://github.com/abhishek2904yadav-debug/sleep-prediction)

---

## 📜 License

This project is licensed under the **MIT License** — feel free to use and modify it.

---

⭐ **If you like this project, don’t forget to star the repo!**
