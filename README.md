<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:120b14,45:7f1d1d,100:ef4444&height=200&section=header&text=Resume%20Correct%20App&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=38" alt="Resume Correct App banner" />

<img src="https://readme-typing-svg.demolab.com?font=Outfit&weight=600&size=22&duration=3000&pause=900&color=F87171&center=true&vCenter=true&width=720&lines=Build+stronger%2C+ATS-ready+resumes;Analyze.+Improve.+Get+noticed.;Your+next+career+move+starts+here." alt="Animated project tagline" />

<p><strong>An ATS-focused resume analyzer, editor, and export toolkit.</strong></p>

<p>
  <a href="https://github.com/saravanavel07/Resume-Creator"><img src="https://img.shields.io/badge/Project-Resume%20Correct-ef4444?style=for-the-badge&logo=readme&logoColor=white" alt="Project" /></a>
  <img src="https://img.shields.io/badge/TypeScript-99%25-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript 99 percent" />
  <img src="https://img.shields.io/badge/Status-Open%20Source-22c55e?style=for-the-badge" alt="Open source" />
</p>

<p><code>✦ · · ✧ · · ✦ · · ✧ · · ✦ · · ✧ · · ✦</code></p>

</div>

## ✨ About

Resume Correct App helps job seekers evaluate and improve resumes for applicant tracking systems (ATS). Compare a resume with a target job description, review actionable feedback, edit content, track score history, and export a polished document.

## 🚀 Features

- **ATS analysis:** Review resume quality, keyword alignment, and common ATS issues.
- **Job-description matching:** Compare resume content with a target role.
- **Guided improvements:** Find weak phrases and get suggestions for stronger, measurable bullet points.
- **Resume editor:** Update contact details, summary, work experience, education, skills, and projects.
- **Company-focused guidance:** Explore ATS best practices and format recommendations.
- **Score history:** Keep snapshots as you refine a resume.
- **Preview and export:** Prepare ATS-conscious layouts and export documents.
- **Animated interface:** Motion-powered floating symbols, glowing rings, and small drifting particles decorate the app background.

## 🧰 Tech stack

The icons below use the original logos and are intentionally displayed at a larger size.

<div align="center">

<a href="https://react.dev/"><img src="https://skillicons.dev/icons?i=react&theme=dark" width="84" height="84" alt="React" /></a>
<a href="https://www.typescriptlang.org/"><img src="https://skillicons.dev/icons?i=ts&theme=dark" width="84" height="84" alt="TypeScript" /></a>
<a href="https://vite.dev/"><img src="https://skillicons.dev/icons?i=vite&theme=dark" width="84" height="84" alt="Vite" /></a>
<a href="https://tailwindcss.com/"><img src="https://skillicons.dev/icons?i=tailwind&theme=dark" width="84" height="84" alt="Tailwind CSS" /></a>
<a href="https://nodejs.org/"><img src="https://skillicons.dev/icons?i=nodejs&theme=dark" width="84" height="84" alt="Node.js" /></a>
<a href="https://expressjs.com/"><img src="https://skillicons.dev/icons?i=express&theme=dark" width="84" height="84" alt="Express" /></a>

<br />

<img src="https://img.shields.io/badge/Motion-Animations-8B5CF6?style=for-the-badge" alt="Motion animations" />
<img src="https://img.shields.io/badge/Google%20Gemini-AI%20SDK-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Google Gemini SDK" />
<img src="https://img.shields.io/badge/PDF%20%2B%20DOCX-Export-B91C1C?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="PDF and DOCX export" />

</div>

**Also used:** React 19, Express, Vite, Tailwind CSS 4, Motion, Lucide React, Recharts, `@google/genai`, `docx`, `html2pdf.js`, `pdfjs-dist`, and Mammoth.

## 🏁 Getting started

### Requirements

- Node.js 18 or later
- npm or Bun
- A Gemini API key if using Gemini-powered functionality

### Install and run

```bash
# Install dependencies
npm install

# Start the development server
npm run dev
```

### Build and run in production

```bash
npm run build
npm run start
```

### Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Build the frontend and bundle the server |
| `npm run start` | Start the production server |
| `npm run preview` | Preview the Vite production build |
| `npm run lint` | Run the TypeScript checks |
| `npm run clean` | Remove generated build artifacts |

## 🔐 Environment variables

Copy `env.example` to `.env` and set values required by your environment:

```env
GEMINI_API_KEY=your_gemini_api_key
APP_URL=http://localhost:3000
```

Keep secrets out of source control. The Gemini key is only needed for Gemini API calls; local resume analysis is also available in the app.

## 🗂️ Main modules

| Module | Responsibility |
| --- | --- |
| `App.tsx` | Main app shell and workflow state |
| `atsParser.ts` | Local resume analysis and text formatting |
| `ResumeEditor.tsx` | Resume editing experience |
| `AnalysisResults.tsx` | Analysis scores and improvement feedback |
| `ATSPreviewExport.tsx` | Resume preview and export workflow |
| `MotionBackground.tsx` | Animated background symbols and mini particles |
| `server.ts` | Express server entry point |
| `resumeTemplates.ts` | Resume template definitions |
| `sampleResumes.ts` | Example resume data |

## 🌌 Animated details

The application itself includes live Motion animations: subtle floating icons, rotating outline rings, and tiny red particles drifting across a dark background. The animated heading and large technology logos above add a lively README presentation; GitHub README rendering does not execute custom page CSS or JavaScript.

<div align="center">

<code>· ✦ · · ✧ · ✦ · · ✧ · · ✦ · · ✧ · ✦ ·</code>

</div>

## 🤝 Contributing

Contributions are welcome. Ideas include improving ATS analysis, adding templates, refining editing and export workflows, and expanding document parsing. Open an issue or pull request with a clear description of the proposed change.

## 📄 License

This repository does not currently include an explicit license. Please contact the repository owner before redistributing or using it commercially.

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:ef4444,55:7f1d1d,100:120b14&height=100&section=footer" alt="Red animated-style footer" />

<sub>Built with care for clearer resumes and better career opportunities.</sub>

</div>
