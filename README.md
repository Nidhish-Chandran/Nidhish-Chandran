<a name="top"></a>

<p align="center">
  <img src="./assets/hero-command-center.svg" alt="Nidhish Chandran — Developer Command Center" width="100%" />
</p>

<p align="center">
  <a href="#engineering-profile"><kbd>&nbsp;01 · PROFILE&nbsp;</kbd></a>&nbsp;
  <a href="#featured-projects"><kbd>&nbsp;02 · PROJECTS&nbsp;</kbd></a>&nbsp;
  <a href="#technical-arsenal"><kbd>&nbsp;03 · ARSENAL&nbsp;</kbd></a>&nbsp;
  <a href="#currently-exploring"><kbd>&nbsp;04 · ROADMAP&nbsp;</kbd></a>&nbsp;
  <a href="#github-activity"><kbd>&nbsp;05 · TELEMETRY&nbsp;</kbd></a>&nbsp;
  <a href="#connect-with-me"><kbd>&nbsp;06 · CONNECT&nbsp;</kbd></a>
</p>

<br />

<!-- ======================================================================= -->
<!-- 01. ENGINEERING PROFILE                                                 -->
<!-- ======================================================================= -->

<a name="engineering-profile"></a>

## `01` · Engineering Profile

<table>
  <tr>
    <td width="58%" valign="top">
      <p>
        I'm <strong>Nidhish Chandran</strong>, an <strong>MCA student at TKM College of Engineering, Kollam (2025–2027)</strong>, working at the intersection of <strong>AI/ML engineering</strong> and <strong>backend software development</strong>.
      </p>
      <p>
        I enjoy taking machine learning models and LLM workflows out of standalone notebooks and turning them into structured, reliable applications—combining model inference, deterministic validation, relational data modeling, and clean user interfaces.
      </p>
      <p>
        My current focus centers on <strong>Deep Learning</strong>, <strong>Computer Vision</strong>, and <strong>LLM-driven systems</strong> backed by Python web architectures (Django and Flask), with a long-term direction toward building production-grade AI software and scalable backend services.
      </p>
    </td>
    <td width="42%" valign="top">

```yaml
# system_identity.yml
engineer:   "Nidhish Chandran"
degree:     "MCA · 2025–2027"
institute:  "TKM College of Engineering, Kollam"

focus:
  - "AI/ML & Deep Learning"
  - "Computer Vision & LLM Workflows"
  - "Backend & Full-Stack Systems"

primary:    ["Python", "Django", "PyTorch", "SQL"]
approach:   "Model accuracy + clean system design"
```

  </td>
  </tr>
</table>

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

<!-- ======================================================================= -->
<!-- 02. FEATURED PROJECTS                                                   -->
<!-- ======================================================================= -->

<a name="featured-projects"></a>

## `02` · Featured Projects

> Selected repositories from my GitHub profile demonstrating applied Computer Vision, agentic LLM pipelines, interpretable clinical ML, and full-stack backend engineering.

<!-- FLAGSHIP PROJECT: VENOMWATCH -->
<table>
  <tr>
    <td width="100%" valign="top">
      <p>
        <code>FLAGSHIP · 01</code> &nbsp; <strong><a href="https://github.com/Nidhish-Chandran/Venom-Watch">VenomWatch</a></strong> &nbsp;·&nbsp; <em>AI-Powered Snake Incident Monitoring &amp; Public Safety Platform</em>
      </p>
      <p>
        End-to-end citizen reporting and authority response platform that assists with snake species identification, spatial hotspot mapping, and emergency responder coordination.
      </p>
      <p>
        <strong>Technical Contribution:</strong> Integrates a multi-class CNN classification pipeline (15 snake species plus a <code>NOT_SNAKE</code> rejection class with confidence scoring, using ResNet18 / EfficientNet architectures) with <strong>DBSCAN</strong> spatial clustering in Scikit-learn to detect geographic sighting hotspots without presetting cluster counts—alongside duplicate report detection, wound-screening support, and responder dispatch workflows in Django.
      </p>
      <p>
        <code>Python</code> <code>Django</code> <code>PyTorch</code> <code>TensorFlow / Keras</code> <code>Scikit-learn (DBSCAN)</code> <code>OpenCV</code> <code>SQLite</code> <code>HTML / CSS / JS</code>
      </p>
      <p>
        <a href="https://github.com/Nidhish-Chandran/Venom-Watch"><strong>Explore Repository &rarr;</strong></a>
      </p>
    </td>
  </tr>
</table>

<!-- 2x2 ASYMMETRIC PROJECT GRID -->
<table>
  <tr>
    <td width="50%" valign="top">
      <p>
        <code>02 · AGENTIC LLM</code> &nbsp; <strong><a href="https://github.com/Nidhish-Chandran/HealthReport-AI">HealthReport-AI</a></strong>
      </p>
      <p>
        Agentic AI web application that parses uploaded PDF laboratory reports, evaluates biomarkers against reference ranges, and produces plain-language educational summaries.
      </p>
      <p>
        <strong>Technical Contribution:</strong> Separates probabilistic LLM extraction from deterministic evaluation—combining <code>PyMuPDF</code> text extraction and <code>Google Gemini API</code> with <code>Pydantic</code> schemas, deterministic Python range checks (<em>Normal / Low / High / Unknown</em>), and a dedicated explanation agent inside Streamlit.
      </p>
      <p>
        <code>Python</code> <code>Streamlit</code> <code>Google Gemini API</code> <code>PyMuPDF</code> <code>Pydantic</code> <code>ReportLab</code>
      </p>
      <p>
        <a href="https://github.com/Nidhish-Chandran/HealthReport-AI"><strong>Explore Repository &rarr;</strong></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <p>
        <code>03 · CLINICAL ML</code> &nbsp; <strong><a href="https://github.com/Nidhish-Chandran/Sepsis-Prediction">SepsisLens (Sepsis-Prediction)</a></strong>
      </p>
      <p>
        Interpretable clinical decision-support prototype and reproducible ML pipeline for predicting ICU sepsis onset up to 6 hours prior to clinical criteria on the PhysioNet 2019 dataset.
      </p>
      <p>
        <strong>Technical Contribution:</strong> Engineers a 164-dimensional temporal feature pipeline from 40 sparse ICU variables under a strict patient-level split across 5,000 patients (<code>0.7834</code> test ROC-AUC with Random Forest) and renders local <strong>TreeSHAP</strong> risk-driver explanations in Django.
      </p>
      <p>
        <code>Python</code> <code>Django</code> <code>Scikit-learn</code> <code>SHAP</code> <code>SMOTE</code> <code>Pandas</code> <code>NumPy</code> <code>Chart.js</code>
      </p>
      <p>
        <a href="https://github.com/Nidhish-Chandran/Sepsis-Prediction"><strong>Explore Repository &rarr;</strong></a>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p>
        <code>04 · FULL-STACK</code> &nbsp; <strong><a href="https://github.com/Nidhish-Chandran/plyace">Plyace</a></strong>
      </p>
      <p>
        College Career Guidance &amp; Placement Unit (CGPU) portal unifying placement drives, real-time eligibility filtering, ATS resume scoring, and proctored skill tests.
      </p>
      <p>
        <strong>Technical Contribution:</strong> Implements a rule-driven eligibility engine (CGPA, backlogs, branch, and alumni passout window), an 18-month lifecycle state machine, and <strong>ExamGuard</strong>—fullscreen and browser-focus monitoring with a 3-strike auto-submission audit trail.
      </p>
      <p>
        <code>Next.js</code> <code>TypeScript</code> <code>React</code> <code>Tailwind CSS</code> <code>SQLite (better-sqlite3)</code>
      </p>
      <p>
        <a href="https://github.com/Nidhish-Chandran/plyace"><strong>Explore Repository &rarr;</strong></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <p>
        <code>05 · SECURITY</code> &nbsp; <strong><a href="https://github.com/Nidhish-Chandran/CA">Cybersecurity Threat Analyzer</a></strong>
      </p>
      <p>
        Modular Flask application for scanning suspicious files and URLs using cryptographic hashing, VirusTotal threat intelligence, and real-time folder monitoring.
      </p>
      <p>
        <strong>Technical Contribution:</strong> Pairs <code>Watchdog</code> multi-directory event hooks with MD5/SHA-256 hashing (<code>hashlib</code>), a local malware hash lookup database to reduce redundant external API calls, and SQLite scan history auditing.
      </p>
      <p>
        <code>Python</code> <code>Flask</code> <code>SQLite</code> <code>Watchdog</code> <code>VirusTotal API</code> <code>ReportLab</code>
      </p>
      <p>
        <a href="https://github.com/Nidhish-Chandran/CA"><strong>Explore Repository &rarr;</strong></a>
      </p>
    </td>
  </tr>
</table>

<details>
  <summary><code>MORE REPOSITORIES</code> — Additional foundations &amp; academic builds</summary>
  <br />
  <table>
    <tr>
      <td width="33%" valign="top">
        <strong><a href="https://github.com/Nidhish-Chandran/Deep-Learning-2-Day-Workshop">Deep-Learning-2-Day-Workshop</a></strong><br />
        Hands-on ANN, CNN, RNN, and LSTM implementations (sentiment analysis &amp; next-word prediction) in TensorFlow/Keras.<br />
        <code>Python</code> <code>TensorFlow</code> <code>Keras</code> <code>NumPy</code>
      </td>
      <td width="33%" valign="top">
        <strong><a href="https://github.com/Nidhish-Chandran/SkillNest">SkillNest</a></strong><br />
        Team-built professional networking web application with user profiles, connections, updates feed, and relational persistence.<br />
        <code>Python</code> <code>HTML / CSS / JS</code> <code>SQLite</code>
      </td>
      <td width="34%" valign="top">
        <strong><a href="https://github.com/Nidhish-Chandran/turfkick_turfbookingplatform">TurfKick</a></strong><br />
        Slot-based turf booking and owner inventory management platform with conflict checks and admin reporting.<br />
        <code>PHP</code> <code>MySQL</code> <code>JavaScript</code> <code>HTML / CSS</code>
      </td>
    </tr>
  </table>
</details>

<br />

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

<!-- ======================================================================= -->
<!-- 03. TECHNICAL ARSENAL                                                   -->
<!-- ======================================================================= -->

<a name="technical-arsenal"></a>

## `03` · Technical Arsenal

<table>
  <tr>
    <td width="30%" valign="middle">
      <strong>Languages</strong><br />
      <sub>Core programming &amp; query foundations</sub>
    </td>
    <td width="70%" valign="middle">
      <img src="https://img.shields.io/badge/Python-0B1120?style=flat-square&logo=python&logoColor=22D3EE" alt="Python" />
      <img src="https://img.shields.io/badge/Java-0B1120?style=flat-square&logo=openjdk&logoColor=22D3EE" alt="Java" />
      <img src="https://img.shields.io/badge/C-0B1120?style=flat-square&logo=c&logoColor=22D3EE" alt="C" />
      <img src="https://img.shields.io/badge/PHP-0B1120?style=flat-square&logo=php&logoColor=22D3EE" alt="PHP" />
      <img src="https://img.shields.io/badge/JavaScript-0B1120?style=flat-square&logo=javascript&logoColor=22D3EE" alt="JavaScript" />
      <img src="https://img.shields.io/badge/TypeScript-0B1120?style=flat-square&logo=typescript&logoColor=22D3EE" alt="TypeScript" />
      <img src="https://img.shields.io/badge/SQL-0B1120?style=flat-square&logo=sqlite&logoColor=22D3EE" alt="SQL" />
    </td>
  </tr>
  <tr>
    <td width="30%" valign="middle">
      <strong>Backend &amp; App Development</strong><br />
      <sub>Web frameworks, APIs &amp; cross-platform UI</sub>
    </td>
    <td width="70%" valign="middle">
      <img src="https://img.shields.io/badge/Django-0B1120?style=flat-square&logo=django&logoColor=22D3EE" alt="Django" />
      <img src="https://img.shields.io/badge/Flask-0B1120?style=flat-square&logo=flask&logoColor=22D3EE" alt="Flask" />
      <img src="https://img.shields.io/badge/REST_APIs-0B1120?style=flat-square&logo=postman&logoColor=22D3EE" alt="REST APIs" />
      <img src="https://img.shields.io/badge/Next.js-0B1120?style=flat-square&logo=nextdotjs&logoColor=22D3EE" alt="Next.js" />
      <img src="https://img.shields.io/badge/Flutter-0B1120?style=flat-square&logo=flutter&logoColor=22D3EE" alt="Flutter" />
      <img src="https://img.shields.io/badge/HTML5-0B1120?style=flat-square&logo=html5&logoColor=22D3EE" alt="HTML5" />
      <img src="https://img.shields.io/badge/CSS3-0B1120?style=flat-square&logo=css&logoColor=22D3EE" alt="CSS3" />
    </td>
  </tr>
  <tr>
    <td width="30%" valign="middle">
      <strong>AI &amp; Machine Learning</strong><br />
      <sub>Neural networks, classical ML &amp; LLM tooling</sub>
    </td>
    <td width="70%" valign="middle">
      <img src="https://img.shields.io/badge/Machine_Learning-0B1120?style=flat-square&logo=scikitlearn&logoColor=22D3EE" alt="Machine Learning" />
      <img src="https://img.shields.io/badge/Deep_Learning-0B1120?style=flat-square&logo=pytorch&logoColor=22D3EE" alt="Deep Learning" />
      <img src="https://img.shields.io/badge/TensorFlow-0B1120?style=flat-square&logo=tensorflow&logoColor=22D3EE" alt="TensorFlow" />
      <img src="https://img.shields.io/badge/PyTorch-0B1120?style=flat-square&logo=pytorch&logoColor=22D3EE" alt="PyTorch" />
      <img src="https://img.shields.io/badge/Scikit--learn-0B1120?style=flat-square&logo=scikitlearn&logoColor=22D3EE" alt="Scikit-learn" />
      <img src="https://img.shields.io/badge/NumPy-0B1120?style=flat-square&logo=numpy&logoColor=22D3EE" alt="NumPy" />
      <img src="https://img.shields.io/badge/Gemini_API-0B1120?style=flat-square&logo=googlegemini&logoColor=22D3EE" alt="Gemini API" />
    </td>
  </tr>
  <tr>
    <td width="30%" valign="middle">
      <strong>Databases</strong><br />
      <sub>Relational storage &amp; schema design</sub>
    </td>
    <td width="70%" valign="middle">
      <img src="https://img.shields.io/badge/MySQL-0B1120?style=flat-square&logo=mysql&logoColor=22D3EE" alt="MySQL" />
      <img src="https://img.shields.io/badge/SQLite-0B1120?style=flat-square&logo=sqlite&logoColor=22D3EE" alt="SQLite" />
    </td>
  </tr>
  <tr>
    <td width="30%" valign="middle">
      <strong>Tools &amp; Platforms</strong><br />
      <sub>Version control, API testing &amp; prototyping</sub>
    </td>
    <td width="70%" valign="middle">
      <img src="https://img.shields.io/badge/Git-0B1120?style=flat-square&logo=git&logoColor=22D3EE" alt="Git" />
      <img src="https://img.shields.io/badge/GitHub-0B1120?style=flat-square&logo=github&logoColor=22D3EE" alt="GitHub" />
      <img src="https://img.shields.io/badge/VS_Code-0B1120?style=flat-square&logo=vscodium&logoColor=22D3EE" alt="VS Code" />
      <img src="https://img.shields.io/badge/Postman-0B1120?style=flat-square&logo=postman&logoColor=22D3EE" alt="Postman" />
      <img src="https://img.shields.io/badge/Streamlit-0B1120?style=flat-square&logo=streamlit&logoColor=22D3EE" alt="Streamlit" />
    </td>
  </tr>
</table>

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

<!-- ======================================================================= -->
<!-- 04. CURRENTLY EXPLORING                                                 -->
<!-- ======================================================================= -->

<a name="currently-exploring"></a>

## `04` · Currently Exploring

<p align="center">
  <img src="./assets/engineering-roadmap.svg" alt="Currently Exploring — Evolving Engineering Roadmap" width="100%" />
</p>

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Neural &amp; Visual Systems</strong><br />
      <sub>
        • <strong>Deep Learning:</strong> Strengthening intuition across CNNs, RNNs, LSTMs, and transfer learning workflows in PyTorch &amp; TensorFlow.<br />
        • <strong>Computer Vision:</strong> Image classification pipelines, confidence thresholding, and pairing CV predictions with spatial analysis.
      </sub>
    </td>
    <td width="50%" valign="top">
      <strong>LLMs, AI Apps &amp; Backend Engineering</strong><br />
      <sub>
        • <strong>Large Language Models:</strong> Structured schema outputs, multi-stage agentic workflows, and grounding LLM responses with deterministic logic.<br />
        • <strong>AI Applications &amp; Backends:</strong> Clean Django/Flask APIs, relational persistence, validation, and explainable interfaces.
      </sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

<!-- ======================================================================= -->
<!-- 05. GITHUB ACTIVITY                                                     -->
<!-- ======================================================================= -->

<a name="github-activity"></a>

## `05` · GitHub Activity

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Nidhish-Chandran&theme=github_dark" alt="Nidhish Chandran GitHub Profile Summary & Contribution Graph" width="100%" />
</p>

<table>
  <tr>
    <td width="50%" align="center" valign="middle">
      <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Nidhish-Chandran&theme=github_dark" alt="GitHub Profile Statistics" width="100%" />
    </td>
    <td width="50%" align="center" valign="middle">
      <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=Nidhish-Chandran&theme=github_dark" alt="Top Languages by Repository" width="100%" />
    </td>
  </tr>
</table>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Nidhish-Chandran&background=0D1117&border=2E343B&stroke=2E343B&ring=06B6D4&fire=22D3EE&currStreakNum=F1F5F9&sideNums=22D3EE&currStreakLabel=22D3EE&sideLabels=8B949E&dates=8B949E&border_radius=5" alt="GitHub Contribution Streak" width="68%" />
</p>

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

<!-- ======================================================================= -->
<!-- 06. CONNECT WITH ME                                                     -->
<!-- ======================================================================= -->

<a name="connect-with-me"></a>

## `06` · Connect With Me

<table>
  <tr>
    <td width="25%" align="center" valign="middle">
      <a href="https://www.linkedin.com/in/nidhish-chandran/">
        <img src="https://img.shields.io/badge/LinkedIn-Connect-0B1120?style=for-the-badge&labelColor=0E7490" alt="LinkedIn" />
      </a><br />
      <sub><a href="https://www.linkedin.com/in/nidhish-chandran/">/in/nidhish-chandran</a></sub>
    </td>
    <td width="25%" align="center" valign="middle">
      <a href="https://nidhish-chandran.github.io/Portfolio/">
        <img src="https://img.shields.io/badge/Portfolio-Visit-0B1120?style=for-the-badge&labelColor=0F766E" alt="Portfolio" />
      </a><br />
      <sub><a href="https://nidhish-chandran.github.io/Portfolio/">nidhish-chandran.github.io</a></sub>
    </td>
    <td width="25%" align="center" valign="middle">
      <a href="https://github.com/Nidhish-Chandran">
        <img src="https://img.shields.io/badge/GitHub-Profile-0B1120?style=for-the-badge&logo=github&logoColor=22D3EE&labelColor=1E293B" alt="GitHub" />
      </a><br />
      <sub><a href="https://github.com/Nidhish-Chandran">@Nidhish-Chandran</a></sub>
    </td>
    <td width="25%" align="center" valign="middle">
      <a href="mailto:nidhishchandran24@gmail.com">
        <img src="https://img.shields.io/badge/Email-Contact-0B1120?style=for-the-badge&logo=gmail&logoColor=22D3EE&labelColor=1E293B" alt="Email" />
      </a><br />
      <sub><a href="mailto:nidhishchandran24@gmail.com">nidhishchandran24@gmail.com</a></sub>
    </td>
  </tr>
</table>

<br />

<!-- ======================================================================= -->
<!-- SIGNATURE FOOTER                                                        -->
<!-- ======================================================================= -->

<p align="center">
  <img src="./assets/footer-command.svg" alt="Build systems that are understandable before they are clever — and ship work that holds up beyond the notebook." width="100%" />
</p>
