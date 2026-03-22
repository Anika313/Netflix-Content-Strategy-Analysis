📺 Netflix Content Strategy Analysis
RF 78.5% hit prediction + clustering → optimize content type, language, release timing

🎯 Key Results
✅ Shows > Movies: 13.35M vs 8.11M avg hours viewed

✅ Random Forest: 78.46% accuracy predicting hits (top 25%)

✅ Best release: Saturday December (peak viewership)

✅ Top languages: Korean, Russian, English lead viewership

✅ Global releases: 11.33M vs 10.12M regional avg

✅ DNN Regressor: R² 0.1550, RMSE 27.38M hours

📊 Live Demo
Click netflix_analysis.ipynb to see:

Viewership distribution + top content (Night Agent: 812M hours!)

K-Means 5 content clusters + hit prediction models

Release timing heatmaps (Saturday/December peaks)

Language performance + global vs regional comparison

💼 Production Strategy
text
✅ PRIORITIZE: Shows (2x Movies viewership)
✅ RELEASE: Saturday December  
✅ LANGUAGES: Korean/Russian/English
✅ GLOBAL: Always (11% viewership boost)
✅ HIT PREDICTOR: RF 78.5% accuracy
🛠️ Tech Stack
text
🐍 Python | 📚 Pandas/NumPy | 🌲 RandomForest/GradientBoosting
🤖 DNN + LSTM | 🤖 K-Means | 📊 Plotly/Seaborn
🚀 Run Locally
bash
pip install -r requirements.txt
jupyter notebook netflix_analysis.ipynb