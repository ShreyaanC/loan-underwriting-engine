# 🏦 Loan Underwriting Engine v2.0

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python)
![Flask](https://img.shields.io/badge/Flask-2.0-green?style=for-the-badge&logo=flask)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-purple?style=for-the-badge&logo=bootstrap)

## 📋 Overview
The **Loan Underwriting Engine** is a full-stack web application that simulates a bank's credit risk assessment process. It automates the generation of a **Credit Appraisal Memo (CAM)** by analyzing an applicant's financial health, credit history, and collateral.

This system replaces manual Excel calculations with a logic-based Python engine that calculates **FOIR**, **LTV**, and a custom **Underwriting Score** to instantly Approve or Reject loan applications.

## ✨ Key Features
* ** Automated Risk Scoring:** Calculates a credit score (0-100) based on CIBIL, Age, and Defaults.
* ** Financial Ratio Analysis:** Automatically computes **FOIR** (Fixed Obligation to Income Ratio) and **LTV** (Loan-to-Value) to ensure regulatory compliance.
* ** 📄 Dynamic Sanction Letters:** Generates an official, printable Sanction Letter for approved applicants with calculated EMI and Tenure.
* ** 📊 Interactive Dashboard:** A "Bank Dashboard" UI to view, search, and manage (delete) past applications.
* ** 🖨️ Printable CAM:** Generates a clean, printer-friendly Credit Appraisal Memo for internal bank records.

## 🛠️ Tech Stack
* **Backend:** Python (Flask)
* **Frontend:** HTML5, CSS3 (Custom "Bank Blue" Theme), Bootstrap 5
* **Templating:** Jinja2

## ⚙️ How It Works (The Logic)
The engine uses a weighted scoring model defined in `app.py`:

1.  **FOIR Check:** Checks if the applicant's current obligations exceed 60% of their income.
2.  **LTV Check:** Ensures the loan amount does not exceed 80% of the collateral value.
3.  **Scoring:**
    * **CIBIL > 750:** +30 Points
    * **FOIR < 40%:** +30 Points
    * **Age 23-55:** +10 Points
    * **Defaults:** -20 Points Penalty
4.  **Decision:**
    * **Score > 80:** Approved (Low Risk @ 10.5% ROI)
    * **Score 60-80:** Approved (Medium Risk @ 13.5% ROI)
    * **Score < 60:** Rejected

## 🚀 Installation & Setup

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/YourUsername/loan-underwriting-engine.git](https://github.com/YourUsername/loan-underwriting-engine.git)
    cd loan-underwriting-engine
    ```

2.  **Install dependencies:**
    ```bash
    pip install flask
    ```

3.  **Run the Application:**
    ```bash
    python app.py
    ```

4.  **Open in Browser:**
    Visit `http://127.0.0.1:5000/`

## 📸 Screenshots
*(Add your screenshots here: Dashboard, Result Page, Sanction Letter)*

## 👤 Author
**Shreyaan Chauhan**
* **Role:** Lead Developer
* **Copyright:** © 2025 Shreyaan Chauhan

---
*This project was built for educational purposes to demonstrate Fintech logic and Python web development.*
