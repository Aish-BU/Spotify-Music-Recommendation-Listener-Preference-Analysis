# 🎵 Spotify-Music-Recommendation-Listener-Preference-Analysis
## 📌 Introduction  

The Spotify dataset used in this project contains **2,017 songs**, each described by **17 numerical and categorical variables** such as **danceability, energy, acousticness, valence, tempo, speechiness, and liveness**. The target variable `target` indicates whether a listener named *George* liked the song (`1`) or did not like it (`0`). The dataset is balanced, with **1,020 liked songs (50.6%)** and **997 disliked songs (49.4%)**, making it well-suited for supervised classification tasks.  

The primary objective was to predict whether George would like a new song using the **K-Nearest Neighbors (KNN) algorithm**.  

### 🔎 Feature Selection  

To reduce noise and focus on meaningful predictors, **Welch’s two-sample t-tests** were performed to compare average feature values between liked and disliked songs.  

- **Significant predictors (p < 0.05):**  
  - Danceability → p < 2.3e-10 (mean liked = 0.643 vs disliked = 0.586)  
  - Speechiness → p < 7.7e-08 (mean liked = 0.104 vs disliked = 0.077)  
  - Valence → p < 7.1e-05 (mean liked = 0.527 vs disliked = 0.471)  
  - Acousticness → p < 3.7e-07 (mean liked = 0.146 vs disliked = 0.221)  

- **Non-significant predictors (removed):**  
  - Tempo  
  - Energy  
  - Liveness  

### ⚙️ Preprocessing  

- Selected variables were **normalized** (centered and scaled) to ensure equal weight in distance computations.  
- Data was partitioned into:  
  - **Training set (60%) → 1,211 songs**  
  - **Validation set (40%) → 806 songs**  
- KNN models were evaluated for **k = 1 to 35**, with accuracy recorded for each value.  

---

## 📌 Conclusion  

The Spotify KNN experiment demonstrated that **song preference can be partially predicted from acoustic features**.  

- The **optimal model was at k = 31**, achieving **~65.6% validation accuracy**, a significant improvement over the **50% baseline (random guessing)**.  
- Accuracy trends:  
  - **55.9% at k = 1**  
  - Increasing steadily to **65%–66% for larger k values**  
- This indicates George’s preferences are best captured when considering a **broader neighborhood of similar songs** rather than individual neighbors.  

### 🎯 Key Findings  

- **Songs George liked** were:  
  - More **danceable** (+0.058 on average)  
  - More **positive in valence** (+0.056)  
  - Slightly **more speech-heavy** (+0.027)  

- **Songs George disliked** had higher **acousticness** (+0.076), suggesting a preference for more electronic/produced tracks over acoustic-heavy ones.  

### Example Prediction  

The track *“Enemy – from the series Arcane League of Legends”* by Imagine Dragons was predicted as **liked**:  

| Feature       | Value |
|---------------|-------|
| Danceability  | 0.73  |
| Energy        | 0.74  |
| Valence       | 0.54  |
| Speechiness   | 0.23  |
| Acousticness  | 0.23  |
| Liveness      | 0.41  |

This aligns with George’s historical preferences for energetic and danceable songs.  

---

## ✅ Final Takeaway  

While **musical features alone cannot fully explain human taste**, KNN improved prediction accuracy by **~15% over baseline**, showing its usefulness as a **foundation for recommender systems**. With further enrichment (e.g., adding **lyrics, genre, or listening context**), such models could achieve even stronger predictive performance and personalization.  
