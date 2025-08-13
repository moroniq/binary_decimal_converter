\# Binary ↔ Decimal Converter 🔄



A Python program that converts:

\- a binary number to its decimal equivalent

\- a decimal number to its binary equivalent



Includes input validation for both modes.



---



\## 📌 How it works



1\. The user chooses:

&nbsp;  - `'d'` → binary to decimal

&nbsp;  - `'b'` → decimal to binary

2\. In `'d'` mode:

&nbsp;  - the user enters a binary number (only 0 and 1 are allowed)

&nbsp;  - the program converts it to a decimal integer

3\. In `'b'` mode:

&nbsp;  - the user enters a decimal number

&nbsp;  - the program converts it to binary (without the `0b` prefix)



---



\## 💬 Example interaction



Do you want to convert binary to decimal ('d') or decimal to binary ('b')? d

Enter a binary number: 1011

11



Kopiuj

Edytuj

Do you want to convert binary to decimal ('d') or decimal to binary ('b')? b

Enter a decimal number: 11

1011



---



\## 🛠 Technologies used



\- Python 3

\- `int(..., base)` for binary → decimal conversion

\- `bin()` for decimal → binary conversion

\- `if` statements for input validation



---



\## 🧠 What this project demonstrates



\- Handling and validating user input

\- Converting between number systems

\- Using set operations for character validation

\- String manipulation (removing `0b` prefix)



---



Created with 💡 by Olga

