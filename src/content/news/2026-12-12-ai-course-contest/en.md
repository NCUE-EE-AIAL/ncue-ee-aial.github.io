---
title: "Students from the AI and Its Applications course take first and second place in NCUE's AI project contest"
date: 2026-12-12
summary: "Two teams recommended from Prof. Wen-Ren Yang's AI and Its Applications course won first and second place school-wide in NCUE's spring 2026 AI self-directed project contest."
---

<!-- source: Brian, 2026-12-12 (both teams' posters, entry descriptions and recommendation forms) -->
Two teams recommended from Prof. Wen-Ren Yang's course 人工智慧及其應用 (AI and Its Applications) won first and second place school-wide in the AI and Its Applications Self-Directed Project Contest, held by NCUE's General Education Center in the spring 2026 semester (academic year 114, term 2). Both projects grew out of the lab's project teaching combined with the course.

## First place: Focus Study Buddy (專注學習夥伴), by 羅煒博 and 楊博鈞

"Let AI understand how you study, and turn reminders into company." An ESP32-CAM photographs the desk and Gemini Vision sorts what it sees into five states: studying, using a phone, dozing, resting in the seat, and away from the desk. A NodeMCU-32S then drives a desk pet, an OLED screen and a buzzer to remind or encourage. The states are logged in the cloud (Cloudflare Worker and D1); parents get graded LINE notifications and can ask in plain language, "How did studying go today?". The system also suggests a walk after 90 minutes of focus, switches state only after three matching readings, and keeps a local cache when the network drops.

![The Focus Study Buddy contest poster: icons for the five study states, the hardware prototype topped with a bubble-tea plush, and the four-step flow of sensing, response, sync and sharing.](./champion-poster.jpg)

## Second place: Hand of Wall Street (華爾街之手), an AI-powered personal finance assistant, by 吳胤騰 and 黃冠睿

A LINE bot running on Render gives Taiwan and US stock quotes, trend and candlestick charts, and a 7:30 a.m. summary of the previous night's major US indices. It pulls prices, institutional trading, EPS and P/E ratios from FinMind to estimate a fair price, and Gemini with Google Search writes a short report on the company. Trades are placed by hand gesture. The students collected their own images and trained a gesture model in Edge Impulse, then deployed it on the [Grove Vision AI V2 board](/join/#facilities) with its Himax WiseEye2 chip, which the lab uses in its teaching. An ESP32 sends the buy or sell gesture over Wi-Fi to the LINE bot, which starts a simulated trade.

![The Hand of Wall Street contest poster: panels on the bot's basic functions, Render cloud deployment, AI-generated reports and gesture trading, with QR codes for the LINE bot and the slides.](./runner-up-poster.jpg)

Congratulations to all four students!
