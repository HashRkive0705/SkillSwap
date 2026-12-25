# SkillSwap

A responsive peer-to-peer skill discovery website built for the Web Developer Assessment.

## Features
- Responsive homepage and navigation
- Nine sample skill cards across Technology, Creative, Communication and Business
- Live keyword search
- Category filtering
- Join form with name, email, teach skill and learn skill
- Required-field and email validation with an on-page confirmation

## Tech stack
- HTML5
- CSS3
- Vanilla JavaScript

## Run locally
No build tools or dependencies are required. Open `index.html` in a browser, or run a local static server:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

## Form limitation
This assessment version is frontend-only. The form validates the submitted details and displays a confirmation in the browser. It does not transmit or store personal information. A production version should connect a backend or form service and include spam protection and a privacy notice.

## Deployment
Upload `index.html` to the website document root in HostPeppy (commonly `public_html`) using its File Manager or FTP. Then test the deployed URL on desktop and mobile.
