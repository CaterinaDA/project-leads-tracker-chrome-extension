# Project: Leads Tracker (Chrome Extension)

## Description
This project was created as part of the *Frontend Developer Career Path* on Scrimba.  
It is a **Chrome extension** that lets users save website URLs or the current browser tab, display them as clickable links, and delete them when no longer needed.  
The project focuses on working with the **DOM**, **localStorage**, and the **Chrome Tabs API**.

---

## Features
- Save URLs manually from an input field
- Save the current browser tab automatically
- Display saved leads as clickable links
- Persist data using `localStorage`
- Delete all saved leads with one click
- Includes a working **Chrome Extension Manifest v3** setup

---

## Technologies Used
- HTML5
- CSS3 (basic layout and styling)
- JavaScript (DOM manipulation, Chrome API, localStorage)
- Chrome Extensions Manifest V3

---

## Project Structure
project-leads-tracker/
├── index.html
├── index.css
├── index.js
├── manifest.json
└── icon.png


---

## Screenshot
![Leads Tracker Screenshot](./preview.png)

---

## How It Works
1. Enter a URL in the input field and click **SAVE INPUT**,  
   or click **SAVE TAB** to store the current active tab.
2. Saved URLs appear below as clickable links.
3. Click **DELETE ALL** to clear stored leads from `localStorage`.

---

## What I Learned
- How to create and configure a **Chrome extension** using Manifest v3.
- How to use `localStorage` to persist data between sessions.
- How to interact with the Chrome Tabs API.
- How to dynamically update and render HTML lists with JavaScript.
- How to package a project for use as a browser extension.

---

## Demo (Local)
1. Open **Chrome** and go to: `chrome://extensions`
2. Enable **Developer mode**
3. Click **Load unpacked** and select the project folder
4. The extension icon will appear in the toolbar  
   (click it to open the popup and test functionality)

---

## Author
Caterina De Ambrosis  
Frontend Developer Student – Aulab & Scrimba  
GitHub: https://github.com/CaterinaDA
