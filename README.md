# 🎓 UIU CGPA Calculator

![C](https://img.shields.io/badge/Language-C-00599C?style=flat-square&logo=c&logoColor=white)
![Type](https://img.shields.io/badge/Type-CLI-lightgrey?style=flat-square)

A quick CGPA calculator for **United International University (UIU)** students. Enter your completed credits, your current CGPA and this trimester's courses, and it tells you your trimester GPA and your new overall CGPA.

No spreadsheet, no website, just run it in the terminal and get your number. ⚡

---

## ✨ Features

- 📊 Calculates **this trimester's GPA**
- 🧮 Calculates your **updated total CGPA** using your previous credits and CGPA
- 🆕 Works for first-trimester students too (just enter `0` completed credits)
- 🔢 Supports any number of courses with different credit values

## 🚀 Run it

```bash
gcc main.c -o cgpa
./cgpa
```

### Example

```text
Credits Completed: 30
Current CGPA: 3.50
Number of Courses in the Current Trimester: 3
1 Number Course Credits: 3
1 Number Course Grade: 4.00
2 Number Course Credits: 3
2 Number Course Grade: 3.67
3 Number Course Credits: 1
3 Number Course Grade: 3.33
CGPA of Current Trimester: 3.76
Total CGPA: 3.55
```

## 📐 How it works

```text
Trimester GPA = Σ(credit × grade) / Σ(credit)
Total CGPA    = (oldCredits × oldCGPA + Σ(credit × grade)) / (oldCredits + Σ(credit))
```

---

Made by **Abdullah Al Jubayer** · [GitHub](https://github.com/abdullahaljubayer-101) · [Portfolio](https://abdullahaljubayer.com)
