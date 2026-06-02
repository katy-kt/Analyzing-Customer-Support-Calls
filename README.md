# 零售客服電話自動化分析系統(Analyzing-Customer-Support-Calls)
本專案旨在利用語音識別與自然語言處理（NLP）技術，自動化分析客戶服務電話。透過音訊指標提取、文字轉錄、情緒特徵工程、命名實體識別與語意相似度檢索，將大量破碎、非結構化的對話語音轉化為可量化的商業洞察。

## 🚀 STAR 專案概述

### 情境 (Situation)
零售公司希望全面提升客戶服務品質。目前正面臨著數位轉型的關鍵階段，公司雖然擁有大量的客服電話錄音與初步的逐字稿，但缺乏系統化、自動化的分析手段，因此急需引入語音識別與機器學習方法來活化這些非結構化資產。

### 任務 (Task)
* **目標**：扮演機器學習工程師（MLE），從 sample_customer_call.wav 提取音訊特徵並完成文字轉錄；同時基於 customer_call_transcriptions.csv 進行情緒、實體與語意相似度的端到端分析。
* **評估基準**：必須成功將語音轉譯為英文文本，並依據 Compound Score 分數（$\ge 0.05$ 為 Positive，$\le -0.05$ 為 Negative）精確篩選出真正正面（True Positive）的通話數量。
* **商業限制**：系統必須具備防禦性設計（Defensive Coding），動態偵測歷史資料集中的欄位名稱，避免因上游資料拼字或命名變更（如 label 與 sentiment）導致生產線程式碼中斷。

### 行動 (Action)
為了達成上述目標，使用 Python 進行了完整的音訊與自然語言處理流程：
* **音訊處理與文字轉錄 (Audio Pipeline)**：利用 `pydub` 的 `AudioSegment` 讀取音訊，自動擷取其採樣率（frame_rate）與聲道數（number_channels），並整合 `SpeechRecognition` 調用免費語音識別 API 進行文本異步轉譯。
* **情緒特徵工程 (Sentiment Analysis)**：初始化 NLTK 的 VADER 情緒分析器。在套用分類函式前，先進行動態欄位偵測以自動適應資料集結構，並透過布林遮罩（Mask）精準計算出符合 True Positive 的紀錄數量。
* **商業實體挖掘 (NER)**：載入 `spaCy` 的英文工業級預訓練模型（`en_core_web_sm`），將所有客服逐字稿串接為單一文本以優化 tokenization 效能，並利用 `pd.Series.value_counts()` 快速收斂出提及頻率最高的實體核心詞。
* **智慧語意檢索 (Semantic Similarity)**：將目標查詢語句 `"wrong package delivery"` 向量化，在迴圈中逐行跑餘弦相似度（Cosine Similarity）評估，比對並檢索出與目標語意最為相似的歷史通話文本。

### 結果 (Result)
* **模型表現優異**：音訊系統成功識別出採樣率 44100 Hz 與單聲道特徵，並產出高精確度的轉錄文本。情緒分析模組成功排除干擾，精準捕捉到 2 通真正正向的客服紀錄。
* **成功交付**：命名實體識別成功抓取 `'yesterday'` 等關鍵核心實體；語意檢索模組則在毫秒級時間內，精準匹配出與寄錯包裹最相關的客訴原文，順利產出專案要求的 5 個核心變數並通過系統測評。

---

## 📂 檔案結構

* **notebook.ipynb**：主要的音訊處理、情緒分析、實體識別與語意檢索 Python 程式碼。
* **sample_customer_call.wav**：客戶服務電話的錄音檔範例。
* **customer_call_transcriptions.csv**：已預先錄入之客服電話歷史文本與標籤資料集。
* **spaCy_Cheat_Sheet_final.pdf**：開發過程中所參考的 spaCy 技術文件速查表。

---

## ⚙️ 使用技術

* **Language**: Python
* **Libraries**: Pandas, Pydub, SpeechRecognition, NLTK (SentimentIntensityAnalyzer), spaCy (en_core_web_sm)
