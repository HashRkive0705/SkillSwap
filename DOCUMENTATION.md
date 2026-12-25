# SkillSwap — Development Documentation

**Candidate:** Harshita Sinha  
**Assessment:** Web Developer  
**Repository:** https://github.com/HashRkive0705/SkillSwap  
**Live website:** Add the HostPeppy URL after deployment.

## Project overview
SkillSwap is a responsive peer-to-peer learning website where students discover skills, share what they can teach, and express what they want to learn.

## Design approach
The interface uses a warm neutral background, deep green accents, rounded cards and clear typography. The homepage introduces the concept, the skills directory supports discovery, and the join form gives visitors a clear next step.

## Tools and technologies
- HTML5 for semantic page structure and form fields.
- CSS3 for responsive layouts, visual styling and mobile breakpoints.
- Vanilla JavaScript for live search, category filtering, validation and form confirmation.
- Visual Studio Code and browser developer tools for editing and testing.
- ChatGPT as an AI development assistant for planning and implementation ideas.

## Features implemented
- Responsive homepage and navigation for desktop and mobile.
- Nine sample skill cards across Technology, Creative, Communication and Business.
- Live keyword search and category filters.
- Form collecting name, email, skill to teach and skill to learn.
- Required-field validation and an on-page confirmation message.

## Hosting and deployment
The requested hosting platform is HostPeppy. This is a static HTML/CSS/JavaScript project and requires no build step. Upload `index.html` to the correct website document root (commonly `public_html`) using HostPeppy File Manager or FTP. Confirm the domain root and SSL settings, then test the public HTTPS URL on desktop and mobile.

**Deployment status:** Not yet deployed. Add the live HostPeppy URL after upload.

## Challenges and limitations
The assessment makes a database optional, so this version is dependency-free. The form validates entries and displays confirmation in the browser, but does not store or email submissions. A production version would need a backend endpoint, database or form service, spam protection and an appropriate privacy notice.

## Use of AI
AI was used as a development assistant to help plan the page structure, draft implementation code and consider responsive and interactive patterns. The generated implementation was reviewed and should be personally tested before submission.

## Testing checklist
- [ ] Test desktop, tablet and mobile layouts.
- [ ] Search for a skill and verify unrelated cards disappear.
- [ ] Test each category filter and All skills.
- [ ] Submit with missing fields and verify browser validation.
- [ ] Submit valid details and verify the success message.
- [ ] Deploy to HostPeppy and verify the live HTTPS URL.
- [ ] Confirm the GitHub repository contains the final source.
