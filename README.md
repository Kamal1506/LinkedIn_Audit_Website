# ElevateIn: LinkedIn Audit Landing Page
 
A responsive landing page for ElevateIn, a LinkedIn personal branding service. Visitors can claim a growth plan through a lead form, or book a ₹1 expert audit through a Cashfree payment link.
 
**Live site:** https://linkedinauditwebsite.vercel.app/
 
---
 
## Features
 
- Seven sections built from the Figma design: hero, achievements, lead form, Rupee 1 audit offer, client reviews, FAQ, and footer
- Lead form that collects **name, email, and phone** and saves each submission to a Google Sheet
- **₹1 audit** button that opens the Cashfree payment page
- Responsive layout for desktop, tablet, and mobile
- Single `index.html` file with no build step or framework
## Tech Stack
 
| Layer | Tool |
|---|---|
| Design | Figma (layout and components), Google Stitch (early concepts and UI exploration) |
| Code generation | Claude, prompted with the Figma design details |
| Frontend | HTML, CSS, vanilla JavaScript |
| Lead storage | Google Sheets + Google Apps Script (Web App) |
| Payments | Cashfree Payment Gateway (payment link) |
| Version control | GitHub |
| Hosting | Vercel |
 
---
 
## How This Project Was Built
 
### 1. Designing in Figma and Stitch
 
The page started as a design in Figma. Each section, such as the hero, cards, and FAQ accordion, was organized into named frames. This made it easier to describe each part accurately when asking for code. Stitch was used to explore layout and visual direction before settling on the final Figma version.
 
Key things learned:
- Naming frames and components clearly makes the generated code easier to map to the design
- Spacing, font sizes, and colors should be read from the design, not guessed
- The design should be reviewed section by section before moving on to code
### 2. Prompting Claude for Code
 
Claude converted the Figma design into HTML and CSS. The prompts worked best when they were specific:
 
- Name the exact sections and components to include, so nothing is skipped
- State the constraints clearly, such as "keep only three form fields" or "no build tools"
- Ask for one step at a time, for example the backend script first, then the frontend after the script URL is ready
- Review the output against the design, then ask for targeted fixes rather than a full rewrite
### 3. Lead Capture with Google Apps Script
 
Form submissions are saved to a Google Sheet through a small Apps Script Web App (`Code.gs`).
 
To deploy it:
1. Open the Google Sheet and go to **Extensions → Apps Script**
2. Paste the contents of `Code.gs` and save
3. Click **Deploy → New deployment**, choose **Web app**
4. Set **Execute as: Me** and **Who has access: Anyone**
5. Copy the URL ending in `/exec` and paste it into `SCRIPT_URL` in `index.html`
Each submission is appended to the **Responses** tab with a timestamp, name, email, and phone number. The tab and its bold headers are created automatically if they don't exist.
 
The form sends a `GET` request with `mode: "no-cors"`. This means the browser cannot confirm that the save succeeded, so check the sheet after a test submission.
 
### 4. Payment Integration with Cashfree
 
The **Book My Audit Now** button links to a Cashfree payment link for the ₹1 audit:
 
Paid transactions are not stored in the Google Sheet. They are viewed in the Cashfree Merchant Dashboard:
 
- **Payment Gateway → Transactions → Payments** shows all payments, with customer name, email, and phone
- **Reports → Payment Link Transactions** exports a report for a date range
- **Payment Links** shows whether each link's payments are received, awaited, or expired
Cashfree menu names can change, so check the current dashboard if something looks different.
 
### 5. Version Control with GitHub
 
The project is stored in a GitHub repository.
 
```bash
git init
git add index.html README.md
git commit -m "Initial landing page"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```
 
### 6. Deployment with Vercel
 
1. Log in to Vercel and choose **Add New → Project**
2. Import the GitHub repository
3. Keep the default settings. Since this is a static site, no build command is needed
4. Click **Deploy**
Vercel publishes the site at a `*.vercel.app` URL. Each push to `main` triggers a new deployment automatically.
 
