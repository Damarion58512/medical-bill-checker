# Global Medical Bill Checker & Action Guide

A single-file, privacy-first web application that helps anyone check a hospital bill against their insurance statement (EOB), spot common errors (duplicates, charges not on the EOB, balance mismatches), generate ready-to-send dispute or refund emails, and find next steps for appeals and escalation — anywhere in the world.

## Features
- Interactive bill vs. EOB comparison with automatic error flagging
- Auto-save of your data privately in the browser (localStorage)
- Multi-language support (English, Spanish, Chinese, French, German, Swahili, Japanese, Korean, Vietnamese)
- Mobile-friendly card layout (no sideways scrolling)
- Photo upload with rotate & zoom for paper bills
- One-click email generation + “Open in Email App”
- Negotiation scripts and insurance appeal letter template
- Region-specific escalation contacts
- Large text option and print-friendly

## How to Use
1. Open Medicalbillone https://ai.studio/apps/5d3246a7-8b74-4d5f-bcbe-e8c99f49b833?fullscreenApplet=true in any modern browser (Chrome, Safari, Firefox, Edge, or on your phone).
2. It loads demo data so you can see how it works. Click **Clear & Enter My Own Bill** to start with your numbers.
3. Enter line items from your itemized bill and the amounts your insurance says you owe.
4. Review the flags and generated email.
5. Copy or open the email, follow the insurance and escalation steps as needed.

Everything runs locally in your browser. No data is sent to any server.

## Hosting as a Website
This is a static single-file app. Easy ways to share it:

- **GitHub Pages**: Put this file in a repository and enable Pages (set the file as the index or rename it to `index.html`).
- **Netlify / Vercel / Cloudflare Pages**: Drag-and-drop the file (or the folder).
- **Local**: Just double-click the file or serve the folder with any static server.

## Privacy
All calculations, saved drafts, and photos stay on your device. Nothing leaves your browser.

---
This is general information and a tool to help organize and communicate about bills. It is not legal or medical advice.
