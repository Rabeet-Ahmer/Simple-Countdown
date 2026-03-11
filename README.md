# Simple Python Countdown Timer

A lightweight command-line script that creates a real-time countdown timer in your terminal.

## 🚀 Features
*   **Live Updates:** Uses a carriage return (`\r`) to update the timer on a single line.
*   **MM:SS Formatting:** Automatically converts total seconds into a clean minute and second display.
*   **Zero Padding:** Ensures the time always displays as two digits (e.g., `05:09`).

## 🛠️ How It Works
The script utilizes Python's `time` module and the `divmod()` function to calculate time intervals and pause execution for one-second increments.

## 📋 Requirements
*   Python 3.x

## 🖥️ Usage
1. Run the script:
   ```bash
   python countdown.py
