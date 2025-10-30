# Browser_Extension_Audit.md
 🔒 Browser Extension Security Audit Report


## 🧭 1. Open Browser’s Extension/Add-ons Manager
**Action Taken:**  
Opened Chrome → Settings → Extensions → *Manage Extensions*.

📸 **Screenshot Example:**  
![Step 1 – Open Extensions Manager](assets/step1_extensions_manager.png)

---

## 🔍 2. Review All Installed Extensions
**Installed Extensions Found:**

| # | Extension Name        | Developer / Publisher | Description                          |
|---|-----------------------|-----------------------|--------------------------------------|
| 1 | Grammarly for Chrome  | Grammarly, Inc.       | Writing assistant tool               |
| 2 | uBlock Origin         | Raymond Hill          | Ad & tracker blocker                 |
| 3 | Google Docs Offline   | Google LLC            | Offline access for Google Docs       |
| 4 | Free PDF Converter    | Unknown               | PDF file converter (unused)          |

📸 **Screenshot Example:**  
![Step 2 – List of Installed Extensions](assets/step2_installed_extensions.png)

---

## ⚙️ 3. Check Permissions and Reviews
**Action Taken:**  
Reviewed each extension’s permissions and verified user reviews from the Chrome Web Store.

| Extension | Permissions Summary | Reviews / Reputation |
|------------|---------------------|-----------------------|
| Grammarly  | Read/write on docs.google.com only | Positive – trusted developer |
| uBlock Origin | Access to all sites (required for blocking) | Positive – widely used |
| Google Docs Offline | Access Google Docs data | Trusted Google product |
| Free PDF Converter | Access all site data, file system access | Poor reviews, reports of ads & tracking |

📸 **Screenshot Example:**  
![Step 3 – Checking Permissions](assets/step3_permissions.png)

---

## 🧩 4. Identify Unused or Suspicious Extensions
**Identified Suspicious/Unused Extension:**  
- **Free PDF Converter** → Unknown developer, unnecessary permissions, not used recently, poor reviews.

📸 **Screenshot Example:**  
![Step 4 – Suspicious Extension Identified](assets/step4_suspicious_extension.png)

---

## 🗑️ 5. Remove Suspicious or Unnecessary Extensions
**Action Taken:**  
Removed *Free PDF Converter* via Chrome’s *Manage Extensions* panel.  

✅ Confirmed successful removal.

📸 **Screenshot Example:**  
![Step 5 – Removing Extension](assets/step5_removal.png)

---

## 🔁 6. Restart Browser and Check Performance
**Action Taken:**  
Restarted Chrome after removal.  

**Results:**  
- Faster browser startup  
- Smoother tab switching  
- Fewer pop-ups and ads  

📸 **Screenshot Example:**  
![Step 6 – Restart Browser](assets/step6_restart_browser.png)

---

## ⚠️ 7. Research How Malicious Extensions Can Harm Users
**Findings:**
Malicious browser extensions can:
- Steal cookies, passwords, and session data  
- Inject unwanted ads or redirect websites  
- Record keystrokes and browsing behavior  
- Degrade system and browser performance  
- Install additional malware or spyware  

**Sources:**  
- [Google Safety Center – Protect against harmful extensions](https://safety.google/)  
- [Mozilla Add-ons Blog – Detecting Malicious Add-ons](https://blog.mozilla.org/addons/)  

📸 **Screenshot Example:**  
![Step 7 – Research on Extension Security](assets/step7_research.png)

---

## 📝 8. Document Steps Taken and Extensions Removed
**Summary of Audit:**

| Step | Description | Result |
|------|--------------|---------|
| 1 | Opened extension manager | ✅ Done |
| 2 | Reviewed all installed extensions | ✅ Done |
| 3 | Checked permissions and reviews | ✅ Done |
| 4 | Identified suspicious extensions | ✅ “Free PDF Converter” flagged |
| 5 | Removed unnecessary extensions | ✅ Removed |
| 6 | Restarted and verified performance | ✅ Improved |
| 7 | Researched malicious risks | ✅ Documented |
| 8 | Completed report | ✅ Ready for submission |

📸 **Screenshot Example:**  
![Step 8 – Final Summary](assets/step8_summary.png)

---

## 🧾 Final Notes
Browser now runs more efficiently and securely.  
All remaining extensions are verified as **trusted** and **necessary** for productivity.
