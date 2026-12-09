<div align="center">

# AI Candidate CV Comparison & Scoring — Frontend

**Next.js & TypeScript web interface for candidate CV upload, client-side OCR (`Tesseract.js`), weighted scoring breakdown, and comparison matrix visualization.**

![Next.js](https://img.shields.io/badge/Next.js-App_Router-0F172A?style=flat-square&logo=nextdotjs&logoColor=FFFFFF)
![TypeScript](https://img.shields.io/badge/TypeScript-0F172A?style=flat-square&logo=typescript&logoColor=38BDF8)
![Tesseract.js](https://img.shields.io/badge/Tesseract.js-OCR-0F172A?style=flat-square&logo=tesseract&logoColor=22D3EE)

</div>

---

## Overview

A structured recruitment evaluation frontend built with Next.js and TypeScript to evaluate and rank candidate CVs against assignment criteria.

## Key Capabilities
- **Client-Side OCR Support:** Integrates `tesseract.js` for extracting text from image-based or scanned CV documents.
- **Structured Multi-Criteria Scoring:** Evaluates candidates across weighted categories:
  - *General Qualifications* (education, years of experience)
  - *Adequacy for Assignment* (relevant project, donor, and regional experience)
  - *Specific Skills & Competencies* (technical skills, language proficiency, certifications)
- **Comparison Matrix & Justification:** Displays ranked comparison tables, strengths/weaknesses summaries, per-criterion score justifications, and final candidate recommendations with export support via `file-saver`.

## Getting Started

```bash
npm install
npm run dev
```

Open `http://localhost:3000` in your browser.