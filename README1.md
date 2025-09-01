🌲 Cyber Forest - Beginner Web Security CTF Challenge

Welcome to Cyber Forest! This is a beginner-friendly Capture The Flag (CTF) challenge designed to introduce students to basic web security concepts. The challenge focuses on SQL Injection and is hosted in a single HTML file for easy setup.
🚀 Challenge Overview

Challenge Name: Forest Guardian Login
Category: Web Security
Difficulty: Easy
Goal: Bypass the login form to retrieve the flag.
📁 Files Included

    forest_guardian_login.html - The vulnerable login page (all-in-one HTML/JS)

🧩 How to Play

    Download the forest_guardian_login.html file.

    Open it in any web browser (Chrome, Firefox, etc.).

    You will see a login form with a nature-themed interface.

    Your task is to bypass the login using SQL injection.

    The flag will be displayed once you succeed.

💡 Hint

    The admin’s password is the flag. Think about how you can trick the login logic.

🛠️ Solution

To solve this challenge, use the classic SQL injection payload:
text

Username: ' OR '1'='1' --
Password: [anything]

This will bypass the authentication and reveal the flag.
📚 Learning Objectives

    Understand how SQL injection works.

    Learn about input sanitization and why it matters.

    Practice using basic injection techniques in a safe environment.

👥 intended Audience

    Network and cybersecurity students

    Beginners in web penetration testing

    Anyone new to CTFs

📝 Notes

    This challenge is entirely client-side and simulated — no real database is used.

    It is safe to run and perfect for classrooms or personal practice.

🎯 Flag Format

The flag is in the format:
FLAG{...}
