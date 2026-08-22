# 🔐 Password Strength Checker

A beginner-friendly **Python password strength checker** that evaluates passwords using common security criteria such as length, character variety, numbers, and special characters.

The project was built to understand basic password-security concepts and Python's regular-expression capabilities.

> ⚠️ **Privacy & Security:** This tool processes the password locally. Do not enter real passwords, reused passwords, or sensitive credentials while demonstrating the project.

## 🎯 What I Learned

This project helped me practice:

- Python conditional logic
- User input handling
- Regular expressions with Python's `re` module
- Password-security fundamentals
- Character-pattern validation
- Basic security automation

## ✨ Features

The checker evaluates whether a password contains:

- At least **8 characters**
- Uppercase letters
- Lowercase letters
- Numbers
- Selected special characters

It then calculates a simple score and classifies the password as:

- 🔴 **Weak**
- 🟡 **Medium**
- 🟢 **Strong**

## 🛠️ Technologies

- **Python 3**
- **Regular Expressions (`re`)**
- Conditional statements

## 📁 Project Structure

```text
password-strength-checker/
├── password_checker.py
├── README.md
└── screenshots/
    └── password-checker-output.png
```

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/gourav-kumar1830/password-strength-checker.git
cd password-strength-checker
```

### 2. Run the Program

**On Linux/Kali:**

```bash
python3 password_checker.py
```

**On Windows:**

```bash
python password_checker.py
```

### 3. Enter a Test Password

The program will ask:

```text
Enter your password:
```

For demonstration, use a **fake test password** rather than a real password.

### Example

```text
Enter your password: CyberTest@123
Strong Password
```

## 📸 Example Output

![Password Strength Checker Output](screenshots/password-checker-output.png)

## 🔬 How It Works

The program assigns one point for each satisfied criterion:

| Criterion | Score |
|---|---:|
| At least 8 characters | +1 |
| Contains uppercase letter | +1 |
| Contains lowercase letter | +1 |
| Contains a number | +1 |
| Contains selected special character | +1 |

The final score determines the result:

| Score | Result |
|---:|---|
| 0–2 | Weak Password |
| 3–4 | Medium Password |
| 5 | Strong Password |

## ⚠️ Important Limitation

This project is a **basic educational password-strength checker**.

It does **not**:

- Check passwords against known breached-password databases
- Estimate real-world password cracking time
- Detect common passwords or dictionary words
- Detect predictable patterns
- Measure entropy
- Replace a professional password-security system

Therefore, a password classified as **Strong** by this program should not automatically be considered secure in real-world use.

## 📚 What I Plan to Improve

Future versions may include:

- Detection of common passwords
- Dictionary-based checks
- Password entropy estimation
- More comprehensive special-character support
- Better user feedback
- Secure handling of password input
- Unit tests
- Improved scoring logic

## 📌 Learning Context

Built as part of my cybersecurity learning journey toward an **entry-level SOC / Cybersecurity Analyst** role.

The project focuses on understanding basic password-security concepts while strengthening Python programming skills.

## ⚠️ Responsible Use

This project is intended for **educational purposes only**.

Never use real passwords when testing or demonstrating this application.

## 👨‍💻 Author

**Gourav Kumar**

- GitHub: [@gourav-kumar1830](https://github.com/gourav-kumar1830)
- LinkedIn: [Gaurav Kumar](https://www.linkedin.com/in/gaurav-bca/)
