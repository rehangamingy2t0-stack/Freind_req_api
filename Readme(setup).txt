━━━━━━━━━━━━━━━━━━━━━━━
FRIEN D REQUEST API SETUP GUIDE
━━━━━━━━━━━━━━━━━━━━━━━

API NAME:
FRIEND REQUEST API BY GHOST_XOFC

This API allows automatic friend request of Free Fire using:
• UID & Password
• JWT Token

━━━━━━━━━━━━━━━━━━━━━━━
📁 Project Structure
━━━━━━━━━━━━━━━━━━━━━━━

your-repo/
│
├── main.py
├── requirements.txt
├── vercel.json
└── Procfile

━━━━━━━━━━━━━━━━━━━━━━━
⚙️ Requirements
━━━━━━━━━━━━━━━━━━━━━━━

• Python 3.9 or higher
• GitHub or GitLab Account
• Vercel or Render Account
• Internet connection

━━━━━━━━━━━━━━━━━━━━━━━
🚀 VERCEL DEPLOYMENT GUIDE
━━━━━━━━━━━━━━━━━━━━━━━

STEP 1:
Create a GitHub or GitLab repository.

STEP 2:
Upload all project files:

• main.py
• requirements.txt
• vercel.json
• Procfile (optional)

STEP 3:
Login to Vercel
https://vercel.com

STEP 4:
Click "Add New Project"

STEP 5:
Import your repository.

STEP 6:
Vercel will automatically detect Python.

STEP 7:
Click Deploy.

STEP 8:
After deployment, your API will be live.

━━━━━━━━━━━━━━━━━━━━━━━
🚀 RENDER DEPLOYMENT GUIDE
━━━━━━━━━━━━━━━━━━━━━━━

STEP 1:
Login to Render
https://render.com

STEP 2:
Click "New Web Service"

STEP 3:
Connect your GitHub / GitLab repository.

STEP 4:
Set Configuration:

Environment:
Python 3

Build Command:
pip install -r requirements.txt

Start Command:
gunicorn main:app

STEP 5:
Click Deploy.

STEP 6:
Wait until deployment completes.

━━━━━━━━━━━━━━━━━━━━━━━
📌 API USAGE
━━━━━━━━━━━━━━━━━━━━━━━

Endpoint:
/accept

METHOD:
GET

━━━━━━━━━━━━━━━━━━━━━━━
Method 1 (UID + PASSWORD)

Example:
/accept?uid=YOUR_UID&password=YOUR_PASS&taruid=TARGET_UID

━━━━━━━━━━━━━━━━━━━━━━━
Method 2 (JWT TOKEN)

Example:
/accept?jwt=YOUR_TOKEN&taruid=TARGET_UID

━━━━━━━━━━━━━━━━━━━━━━━
📌 Parameters
━━━━━━━━━━━━━━━━━━━━━━━

uid = Your account UID
password = Your account password
jwt = Auth Token
taruid = Target friend UID

━━━━━━━━━━━━━━━━━━━━━━━
⚠️ Notes
━━━━━━━━━━━━━━━━━━━━━━━

• Server must stay online.
• Account restrictions may affect success.
• Use valid credentials only.
• Do not spam requests.

━━━━━━━━━━━━━━━━━━━━━━━
👨‍💻 Credits
━━━━━━━━━━━━━━━━━━━━━━━

Original Tool:
GHOST_RG
Join: @GHOST_RG

Created By:
IG:-@rehan_gaming_2.0_
Redesigned By:
RG BOSS

━━━━━━━━━━━━━━━━━━━━━━━