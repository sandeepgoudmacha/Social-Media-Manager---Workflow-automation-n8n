# 📱 Automated Shorts & Reels Publisher (n8n Workflow)

This project is an **automation workflow built in n8n** that manages the scheduling, posting, and logging of **YouTube Shorts, Instagram Reels, Facebook Posts, and LinkedIn Updates**.  
It enables **hands-free content distribution** from a central Google Sheet.

---

## 🚀 Features
- **Scheduled Posting** – Runs automatically at **9 AM** and **7 PM** daily.  
- **Multi-Platform Support** – YouTube Shorts, Instagram Reels, Facebook Posts, LinkedIn Updates.  
- **Centralized Content Management** – Source videos and captions from **Google Sheets**.  
- **Google Drive Integration** – Fetches videos via file ID & moves posted videos to a “Posted Shorts” folder.  
- **Status Updates** – Updates Google Sheet `Status` column after posting (`Posted`), preventing duplicates.  
- **Airtable Logging** – Logs metadata such as Name, Caption, and URL.

---

## 📂 Workflow Overview
1. **Trigger**  
   - Scheduled triggers at **9 AM** and **7 PM**.
2. **Fetch Content**  
   - Reads rows from **Google Sheets** with status `post` or `Ready`.  
   - Extracts video `Gdrive ID`, title, and caption.
3. **Google Drive**  
   - Finds and downloads video file.  
   - Generates direct download link.
4. **Publishing**  
   - **YouTube** → Uploads as Shorts with metadata.  
   - **Instagram** → Uploads Reel → waits → publishes.  
   - **Facebook** → Posts with message + image (if provided).  
   - **LinkedIn** → Shares update with optional image.
5. **Logging & Cleanup**  
   - Logs content in **Airtable**.  
   - Moves video to “Posted Shorts” folder.  
   - Updates Google Sheets `Status` to `Posted`.

---

## 🛠️ Tech Stack
- [n8n](https://n8n.io/) – Workflow automation  
- Google Sheets – Content source  
- Google Drive – Video storage  
- YouTube Data API – Shorts publishing  
- Meta Graph API – Instagram + Facebook publishing  
- LinkedIn API – Post publishing  
- Airtable – Logging and metadata tracking  

---

## ⚙️ Setup Instructions
1. Import this workflow JSON into your **n8n instance**.  
2. Configure credentials for:  
   - Google Sheets  
   - Google Drive  
   - YouTube Data API  
   - Instagram (Meta Graph API)  
   - Facebook (Meta Graph API)  
   - LinkedIn API  
   - Airtable  
3. Prepare Google Sheets with the following columns:  
   - `Status`, `Title`, `Caption`, `Gdrive ID`  
4. Create two Google Drive folders:  
   - `Source Shorts` (for unposted videos)  
   - `Posted Shorts` (for processed videos)  
5. Activate the workflow ✅  

---

## ⚠️ Known Limitations
- **Instagram Reels delay** → Currently uses a fixed **15-second wait**. API polling would be more reliable.  
- **Crash safety** → If n8n stops mid-run, video may repost (status updated only at the end).  
- **YouTube upload mapping** → Ensure video file is correctly linked in the upload node.  

---

## 📌 Future Improvements
- Replace fixed wait with **status polling** for Instagram uploads.  
- Add a **“Processing” status** in Google Sheets at workflow start to avoid duplicates.  
- Add better error handling and retries.  

---

## 📸 Workflow Diagram
<img width="997" height="584" alt="image" src="https://github.com/user-attachments/assets/f46aa605-a1b9-43cd-ab3b-bc8dc2a101ac" />

