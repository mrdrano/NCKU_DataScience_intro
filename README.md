# NCKU Introduction to Data Science（成大資料科學導論）

本專案整合了國立成功大學（NCKU）**資料科學導論（Introduction to Data Science）** 課程中的 8 個實作專題，內容涵蓋資料探索與分析（EDA）、經典機器學習演算法實作（分群與分類），以及銀行客戶流失預測專案，皆使用 Python 與 Jupyter Notebook 開發。

---

## 專案總覽

### 1. 資料探索與分析（Exploratory Data Analysis）

| 資料夾 | 主題說明 |
| :--- | :--- |
| [Movie-Data-Analysis](./Movie-Data-Analysis) | 針對電影 CSV 資料集進行多條件統計與圖搜尋分析（高分電影、演員票房與跨年幅、導演合作人數、演員間直接／間接合作關係等） |
| [In-Game-Purchase-Data-Analysis](./In-Game-Purchase-Data-Analysis) | 分析遊戲玩家內購行為，依性別與年齡層統計活躍人數、消費總額與平均消費力 |
| [Online-Shoppers-Intention-Analysis](./Online-Shoppers-Intention-Analysis) | 使用 NumPy 對線上購物者的瀏覽與購買意圖資料進行分析 |

### 2. 機器學習演算法實作（ML Algorithms Implementation）

| 資料夾 | 主題說明 |
| :--- | :--- |
| [kmeans_implementation](./kmeans_implementation) | 不使用現成 ML 套件，從零實作 K-Means 分群演算法並以標籤驗證分群結果 |
| [DBSCAN_implementation](./DBSCAN_implementation) | 實作基於密度的分群演算法 DBSCAN |
| [knn_implementation](./knn_implementation) | 實作 K-Nearest Neighbors（KNN）分類演算法 |
| [Decision-Tree-Implementation](./Decision-Tree-Implementation) | 基於 Information Gain（資訊增益）實作決策樹（Decision Tree）演算法 |

### 3. 預測建模專案（Predictive Modeling）

| 資料夾 | 主題說明 |
| :--- | :--- |
| [Churn-Prediction-of-Bank-Customers](./Churn-Prediction-of-Bank-Customers) | 運用數百項銀行客戶金融行為特徵，建立模型預測客戶未來是否會流失（停止往來） |

---

## 使用方式

### 1. 下載專案
```bash
git clone https://github.com/mrdrano/NCKU_DataScience_intro.git
cd NCKU_DataScience_intro
```

### 2. 安裝相依套件
建議使用 Python 3（或 Anaconda 環境），安裝常用資料科學套件：
```bash
pip install jupyter numpy pandas matplotlib seaborn scikit-learn
```

### 3. 開啟與執行 Notebook
```bash
jupyter notebook
```
或直接使用 **VS Code**（搭配 Jupyter 擴充套件）開啟任一子資料夾內的 `.ipynb` 檔案即可檢視與執行；各子資料夾內亦保留原本的 `README.md` 與對應資料檔說明。
