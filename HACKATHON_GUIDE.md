# 🛡️ CryptoShield AI: Hackathon Code Guide

This document provides a comprehensive technical breakdown of the **CryptoShield AI** platform. Use this for main round questioning to explain how the AI, Blockchain, and Security layers interact.

---

## 🏗️ 1. System Architecture

CryptoShield AI is built using a **Modular Security Architecture**:
1.  **Backend (FastAPI)**: Serves the API and coordinates between the database, ML models, and blockchain services.
2.  **Frontend (HTML/JS)**: Provides the user interface for scanning addresses and viewing risk reports.
3.  **ML Layer (Random Forest)**: Performs local, real-time fraud detection based on 8 key behavioral features.
4.  **Blockchain Core**: A custom Proof-of-Work (PoW) blockchain with integrated ML transaction filtering.
5.  **AI Oracle (Gemini)**: Acts as a high-level reasoning engine to verify community reports and explain complex risk factors.

---

## 🧠 2. Machine Learning & AI Logic

### ML Model Training (`backend/services/ml_model.py`)
-   **Model**: Random Forest Classifier (`RandomForestClassifier`).
-   **Function `train_model()`**: 
    -   Loads the `transactions_dataset.csv`.
    -   Uses `class_weight="balanced"` to handle the minority of fraud cases.
    -   Evaluates performance using Accuracy and Classification Reports.
-   **Features Used (The "8-Feature Set")**:
    1.  `tx_amount`: Average transaction value.
    2.  `time_since_last_tx_seconds`: How recently the wallet was active.
    3.  `degree_centrality`: Number of unique wallet interactions.
    4.  `historical_tx_count`: Total transaction history volume.
    5.  `in_out_ratio`: Balance of incoming vs. outgoing funds.
    6.  `sent_tnx` / `received_tnx`: Directional counts.
    7.  `time_diff_mins`: Total lifespan of the wallet activity.

### AI Feedback Loop (`backend/services/analysis.py`)
-   **Function `analyze_wallet()`**: 
    -   First, it runs the **Local ML Model** (`load_and_predict`) to get a heuristic score.
    -   If a Gemini API key is present, it sends the stats to **Gemini Flash**.
    -   **Dynamic Learning**: The AI's conclusion is appended back to the training dataset via `append_feedback()`, allowing the local model to "learn" from the AI's reasoning over time.

---

## ⛓️ 3. Blockchain Core (`backend/services/blockchain_core.py`)

### Proof-of-Work (PoW)
-   **Function `proof_of_work()`**: Implements the mining logic.
-   **Function `valid_proof()`**: Requires the hash of (`last_proof` + `proof` + `last_hash`) to start with `"0000"`.

### Security & Integrity
-   **ECDSA Signatures**: Uses the `ecdsa` library for wallet security.
-   **Function `verify_signature()`**: Ensures that only the owner of a private key can initiate a transaction.
-   **ML mempool Filtering**: The `new_transaction()` function calls `self.ml_predictor`. If the ML model detects >90% fraud probability, the transaction is **rejected before it is even mined**.

---

## 🌐 4. API Endpoints (`backend/routers/`)

### Authentication (`auth.py`)
-   **`POST /login`**: Uses `bcrypt` for password hashing and issues **JWT tokens** for secure session management.
-   **`POST /signup`**: Creates new users and generates a verification token.

### Security Scanning (`scan.py`)
-   **`GET /scan`**: 
    -   Calls `fetch_chain_history` (Blockchain layer).
    -   Calls `analyze_wallet` (ML & Analysis layer).
    -   Uses **Rate Limiting** (`5/minute`) to prevent API abuse.
-   **`GET /graph`**: Generates a relationship graph of wallet interactions for visual forensics.

### Community Reporting (`report.py`)
-   **`POST /report`**: 
    -   Allows users to flag suspicious addresses.
    -   Uses **AI-Verification**: The report's text descriptions are cross-referenced with transaction history using Gemini to filter out false or malicious reports.

---

## 🛡️ 5. Anti-Forensics & Honeypot Logic
-   **`backend/services/honeypot.py`**: If an unauthenticated user (attacker or bot) tries to scan the API, the system returns randomized "Success" data to obscure the true security logic and waste the attacker's resources.

---

## 🏆 Hackathon Quick-Pitch
> "CryptoShield AI isn't just a scanner; it's an **Adaptive Defense System**. We combine traditional **Blockchain integrity** (PoW/ECDSA) with a **Self-Learning ML Model** that filters the mempool, all while using **LLM reasoning** to verify community intelligence. It's security that thinks."
