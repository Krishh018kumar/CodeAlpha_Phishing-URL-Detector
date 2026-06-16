# Phishing URL Detector

## Project Objective

The objective of this project is to identify potentially malicious or phishing URLs using rule-based analysis techniques. The tool helps users determine whether a URL appears safe, suspicious, or potentially dangerous before visiting it.

---

## Description

Phishing URL Detector is a Python-based cybersecurity project that analyzes URLs and checks for common phishing indicators. It evaluates multiple security factors and classifies URLs based on their risk level.

This project demonstrates fundamental cybersecurity concepts and helps users understand how phishing websites can be identified through URL analysis.

---

## Features

- Checks HTTPS usage
- Detects suspicious keywords
- Detects '@' symbol usage
- Detects hyphens in domain names
- Detects unusually long URLs
- Provides reasons for detection
- Classifies URLs as:
  - Safe URL
  - Suspicious URL
  - Potential Phishing URL
- Lightweight and easy to use
- No external libraries required

---

## Technologies Used

- Python 3
- urllib.parse (Built-in Python Module)

---

## Source Code

```python
from urllib.parse import urlparse

def check_phishing_url(url):
    score = 0
    reasons = []

    suspicious_keywords = [
        "login", "verify", "secure",
        "account", "update", "bank",
        "signin", "confirm"
    ]

    parsed_url = urlparse(url)

    if len(url) > 75:
        score += 1
        reasons.append("URL is unusually long")

    if "@" in url:
        score += 1
        reasons.append("Contains '@' symbol")

    if "-" in parsed_url.netloc:
        score += 1
        reasons.append("Contains hyphen in domain")

    if parsed_url.scheme != "https":
        score += 1
        reasons.append("Not using HTTPS")

    for keyword in suspicious_keywords:
        if keyword in url.lower():
            score += 1
            reasons.append(f"Contains suspicious keyword: {keyword}")
            break

    if score >= 3:
        status = "⚠️ Potential Phishing URL"
    elif score >= 1:
        status = "🟡 Suspicious URL"
    else:
        status = "✅ Safe URL"

    return status, reasons

url = input("Enter URL: ")

result, reasons = check_phishing_url(url)

print("\\nAnalysis Result:")
print(result)

if reasons:
    print("\\nReasons:")
    for reason in reasons:
        print("-", reason)
```

---

## How to Run

1. Install Python 3.
2. Save the code as `phishing_url_detector.py`.
3. Open Terminal or Command Prompt.
4. Navigate to the project directory.
5. Run:

```bash
python phishing_url_detector.py
```

---

## Detection Criteria

| Security Check | Description |
|---------------|-------------|
| HTTPS Check | Detects unsecured HTTP URLs |
| URL Length | Identifies unusually long URLs |
| Suspicious Keywords | login, verify, secure, account, update, bank |
| @ Symbol Detection | Common phishing technique |
| Hyphen Detection | Suspicious domain naming pattern |

---

## Sample Output

### Example 1

Input:

```text
https://www.google.com
```

Output:

```text
✅ Safe URL
```

### Example 2

Input:

```text
http://secure-login-bank-update.com
```

Output:

```text
⚠️ Potential Phishing URL
```

Reasons:

```text
- Contains hyphen in domain
- Not using HTTPS
- Contains suspicious keyword: login
```

---

## Project Structure

```text
Phishing-URL-Detector/
│
├── phishing_url_detector.py
├── README.md
├── requirements.txt
└── screenshots/
    ├── output1.png
    └── output2.png
```

---

## Screenshots

Add screenshots of the program execution in the screenshots folder.

---

## Learning Outcomes

- Cybersecurity Fundamentals
- URL Analysis Techniques
- Phishing Detection Concepts
- Python Programming
- String Processing
- Risk Assessment Logic

---

## Future Enhancements

- Machine Learning-Based Detection
- WHOIS Domain Analysis
- Blacklist API Integration
- DNS Reputation Checks
- Browser Extension Version
- Advanced Risk Scoring System

---

## Internship Information

**Domain:** Cyber Security

**Organization:** CodeAlpha

**Task:** Phishing URL Detector

---

## Disclaimer

This project uses rule-based phishing detection and is intended for educational purposes only. It should not be considered a complete security solution.

---

## Author

Krishh
