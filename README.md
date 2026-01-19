
# 🛡️ Phishing URL Detection Tool (ML Based)

A clean and beginner-friendly **Machine Learning based phishing URL detection tool** built in Python.  
It analyzes a URL using multiple security-focused features (length, suspicious keywords, special characters, HTTPS usage, IP-based URLs, etc.) and predicts whether the URL is **Phishing/Malicious** or **Legit/Safe**.

✅ Works perfectly in **Google Colab**  
✅ Includes **confidence score + pie chart visualization**  
✅ Handles blank inputs & normalizes URLs automatically

---

## 🚀 Features

- 🔍 **Phishing vs Legit classification** using ML (Random Forest)
- 🧠 Extracts multiple **URL security features**
- 📊 Shows **confidence percentage**
- 🥧 Displays a **pie chart** of confidence
- ✨ Clean CLI-style output (looks like a real security tool)
- ✅ Handles:
  - blank URL input
  - missing `http://` / `https://` (auto adds)
  - invalid URL formats

---

## 🧰 Tech Stack

- **Python 3**
- **scikit-learn** (ML model)
- **pandas, numpy** (data handling)
- **tldextract** (domain parsing)
- **matplotlib** (visualization)

---

## 📦 Installation

### Option 1: Google Colab (Recommended)
Just paste the full code into a single Colab cell and run.

### Option 2: Local Machine

```bash
pip install tldextract scikit-learn pandas numpy matplotlib
````

---

## ▶️ Usage

Run the script (Colab or local):

* Enter a URL when prompted
* Type `exit` to stop the program

Example:

```
Enter URL ➜ https://github.com
✅ RESULT : LEGIT / SAFE
📌 Confidence : 92.11%
```

Phishing example (testing URL):

```
Enter URL ➜ http://secure-login-paypal.com/update
🚨 RESULT : PHISHING / MALICIOUS
📌 Confidence : 87.45%
```

---

## 🥧 Output Preview

For each scanned URL, the tool provides:

* URL
* Classification result (Safe / Phishing)
* Confidence score
* Confidence pie chart (Phishing vs Safe)

---

## 🧠 How It Works (Quick Explanation)

1. **URL Normalization**
   Adds `http://` if missing and checks blank input

2. **Feature Extraction**
   Extracts security-focused features such as:

   * URL length
   * number of dots, hyphens, slashes
   * presence of IP address
   * HTTPS usage
   * suspicious keyword count (`login`, `verify`, `secure`, etc.)

3. **Machine Learning Model**
   Uses a **Random Forest Classifier** to predict the URL class.

---

## ⚠️ Important Note

This tool currently uses a small **demo training dataset** for fast execution and learning.
For production-level accuracy, you should train on a larger real-world dataset (50k+ URLs).

---

## ✅ Safe Testing URLs

### Legit (Safe)

* `https://google.com`
* `https://github.com`
* `https://amazon.com`

### Phishing-style (for testing only)

> These are dummy URLs used only for testing patterns.

* `http://secure-login-paypal.com/update`
* `http://account-verify-bank.com/login`
* `http://update-facebook-security.com/login`


## 👨‍💻 Author

**Yash Bhosale**
Cybersecurity | Ethical Hacker | Python Developer

📌 GitHub: `https://github.com/yashbhosale2403`

---
