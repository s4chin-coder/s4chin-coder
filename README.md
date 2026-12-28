<div align="center">

<h1>Hi, I'm SACHIN</h1>

<h3>Full-Stack Developer &amp; Applied AI/ML Builder</h3>

<p>Building production-minded web applications, resilient backend APIs, and explainable ML systems.</p>

<br/>

</div>

---

## Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/s4chin-coder/prepnexa-ai">PrepNexa AI</a></h3>
      <p><strong>Resume-grounded AI mock interview platform</strong> with Technical, HR &amp; Mixed modes, voice I/O, rubric-calibrated scoring, and coaching reports.</p>
      <ul>
        <li><strong>Grounded LLM &amp; voice pipeline:</strong> PDF resume parsing (<code>pdfjs-dist</code>), Web Speech API voice capture with keyboard fallback, and an OpenRouter gateway with Zod validation, 1 repair pass, and prompt-injection guards.</li>
        <li><strong>Hardened MERN architecture:</strong> React 19, Express 5, MongoDB Atlas (<code>sanitizeFilter</code>), Firebase Auth + JWT, idempotent Razorpay verification/webhooks, and <strong>56 automated tests passing</strong>.</li>
      </ul>
      <p>
        <a href="https://prepnexa-ai.vercel.app"><img src="https://img.shields.io/badge/Live_Demo-000000?style=flat-square&logo=vercel&logoColor=white" alt="PrepNexa AI Live Demo" /></a>
        <a href="https://github.com/s4chin-coder/prepnexa-ai"><img src="https://img.shields.io/badge/Source_Code-181717?style=flat-square&logo=github&logoColor=white" alt="PrepNexa AI Source Code" /></a>
      </p>
      <sub><em>Render free-tier backend may take ~30–50s to wake on first request.</em></sub>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/s4chin-coder/slotcare">SlotCare</a></h3>
      <p><strong>Full-stack clinic scheduling platform</strong> with role-isolated Patient, Doctor &amp; Admin portals, live UTC slot holds, and automated waitlists.</p>
      <ul>
        <li><strong>Transactional concurrency &amp; payments:</strong> 10-minute atomic MongoDB slot holds with <code>Idempotency-Key</code> replay safety, FIFO waitlist offers, and dual-path Razorpay verification (Checkout API + raw-body HMAC webhook).</li>
        <li><strong>Production readiness &amp; testing:</strong> Express 5, Mongoose 9, Zod v4, Pino redaction, Cloudinary uploads, one-click demo access, GitHub Actions CI, and <strong>10 Vitest suites / 57 tests</strong>.</li>
      </ul>
      <p>
        <a href="https://slotcare.vercel.app"><img src="https://img.shields.io/badge/Patient_Portal-000000?style=flat-square&logo=vercel&logoColor=white" alt="SlotCare Patient Portal" /></a>
        <a href="https://slotcare-egb8.vercel.app"><img src="https://img.shields.io/badge/Staff_Portal-2563EB?style=flat-square&logo=vercel&logoColor=white" alt="SlotCare Staff Portal" /></a>
        <a href="https://github.com/s4chin-coder/slotcare"><img src="https://img.shields.io/badge/Source_Code-181717?style=flat-square&logo=github&logoColor=white" alt="SlotCare Source Code" /></a>
      </p>
      <sub><em>Render free-tier backend may take ~30–50s to wake on first request.</em></sub>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h3><a href="https://github.com/s4chin-coder/creditlens-explainable-credit-risk">CreditLens — Explainable Credit Risk Assessment</a></h3>
      <p><strong>Leak-free default risk workbench</strong> trained on 32,409 USD loans with interactive What-If sensitivity, fairness auditing, and FastAPI serving.</p>
      <ul>
        <li><strong>Modeling &amp; calibration:</strong> Removed target leakage (<code>loan_grade</code>, <code>loan_int_rate</code>) for honest held-out performance (<code>ROC-AUC 0.9096</code> · <code>PR-AUC 0.8244</code>) with 5-fold Platt-calibrated <strong>XGBoost</strong> and 5:1 cost-sensitive Bayes thresholding (<code>0.1660</code>, <code>Cost/App 0.3445</code>).</li>
        <li><strong>Explainability &amp; delivery:</strong> Bit-exact 5-fold <strong>TreeSHAP</strong> (<code>0.0</code> max diff vs <code>pred_contribs=True</code>), Age/Income fairness audit, zero-PII <code>sqlite3</code> history, Docker + Render Blueprint, GitHub Actions CI, and <strong>10 offline pytest tests</strong>.</li>
      </ul>
      <p>
        <a href="https://github.com/s4chin-coder/creditlens-explainable-credit-risk"><img src="https://img.shields.io/badge/Source_Code-181717?style=flat-square&logo=github&logoColor=white" alt="CreditLens Source Code" /></a>
        <img src="https://img.shields.io/badge/Status-Docker_%26_CI_Ready-0F766E?style=flat-square&logo=docker&logoColor=white" alt="CreditLens Status" />
      </p>
      <sub><em>Local &amp; Docker ready; Render live deployment pending.</em></sub>
    </td>
  </tr>
</table>

---

## Tech Stack

<table>
  <tr>
    <th align="left" width="22%">Category</th>
    <th align="left">Technologies</th>
  </tr>
  <tr>
    <td><strong>Languages</strong></td>
    <td>
      <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java" />
      <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
    </td>
  </tr>
  <tr>
    <td><strong>Full-Stack &amp; Web</strong></td>
    <td>
      <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React" />
      <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
      <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" alt="Express" />
      <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB" />
      <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
      <img src="https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black" alt="Firebase" />
      <img src="https://img.shields.io/badge/Razorpay-02042B?style=flat-square&logo=razorpay&logoColor=3395FF" alt="Razorpay" />
    </td>
  </tr>
  <tr>
    <td><strong>AI / ML &amp; Data</strong></td>
    <td>
      <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
      <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangGraph" />
      <img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="Scikit-learn" />
      <img src="https://img.shields.io/badge/XGBoost-EB5B26?style=flat-square" alt="XGBoost" />
      <img src="https://img.shields.io/badge/SHAP-1D4ED8?style=flat-square" alt="SHAP" />
    </td>
  </tr>
  <tr>
    <td><strong>Testing &amp; Infra</strong></td>
    <td>
      <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
      <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
      <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" />
      <img src="https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white" alt="Vitest" />
      <img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="pytest" />
      <img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white" alt="Vercel" />
      <img src="https://img.shields.io/badge/Render-46E3B7?style=flat-square&logo=render&logoColor=black" alt="Render" />
    </td>
  </tr>
</table>

---

## Problem Solving

**700+ DSA problems solved** primarily in **Java** (LeetCode, Codeforces, CodeSignal).

---

## Connect

Open to engineering opportunities and collaborations across full-stack web, backend systems, and applied AI/ML.
