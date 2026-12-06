<div align="center">

<img src="assets/hero.svg" width="100%" alt="Md. Sakib Hasan — AI/ML Engineer"/>

<br/>

<a href="https://www.linkedin.com/in/md-sakib-hasan-356304272/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0D1117" alt="LinkedIn"/></a>
<a href="mailto:sakibmunshi013@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0D1117" alt="Email"/></a>
<a href="https://raw.githubusercontent.com/hasan-sakib/hasan-sakib/main/Md.%20Sakib%20Hasan.pdf"><img src="https://img.shields.io/badge/R%C3%A9sum%C3%A9-FF6B35?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=0D1117" alt="Résumé"/></a>
<a href="https://github.com/hasan-sakib"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white&labelColor=0D1117" alt="GitHub"/></a>
<a href="https://hasansakib.com/"><img src="https://img.shields.io/badge/Website-00D8A7?style=for-the-badge&logo=googlechrome&logoColor=white&labelColor=0D1117" alt="Website"/></a>

<img src="https://img.shields.io/badge/Dhaka%2C%20Bangladesh-26A69A?style=flat-square&logo=googlemaps&logoColor=white&labelColor=0D1117" alt="Location"/>
<img src="https://img.shields.io/badge/Remote-0077B6?style=flat-square&logo=protonvpn&logoColor=white&labelColor=0D1117" alt="Remote"/>
<img src="https://img.shields.io/badge/IEEE-Published-00629B?style=flat-square&logo=ieee&logoColor=white&labelColor=0D1117" alt="IEEE published"/>
<img src="https://komarev.com/ghpvc/?username=hasan-sakib&label=Profile%20views&color=0077B6&style=flat-square&labelColor=0D1117" alt="Profile views"/>

</div>

<br/>

<img src="assets/h-about.svg" width="100%" alt="01 — About"/>

```python
from dataclasses import dataclass, field


@dataclass
class SakibHasan:
    name: str = "Md. Sakib Hasan"
    role: str = "AI/ML Engineer"
    location: str = "Dhaka, Bangladesh"
    working_at: str = "Acciptra (Remote, Part-time)"
    education: tuple = (
        "M.Sc. AI & ML @ East West University (expected Oct 2027)",
        "B.Sc. CSE, Data Science major @ East West University (2025)",
    )

    focus: list = field(default_factory=lambda: [
        "Computer Vision",            # image classification · document understanding
        "Self-Supervised Learning",   # strong representations from unlabeled data
        "Model Engineering",          # architectures · fine-tuning · evaluation
        "Full Stack Delivery",        # FastAPI + React apps around trained models
    ])

    exploring: list = field(default_factory=lambda: [
        "RAG & GraphRAG",             # Neo4j knowledge graphs + open LLMs
    ])

    philosophy: str = (
        "Research-grade models only matter once they ship. "
        "I work on the seam between the two."
    )

    def ship(self, model):
        return model.train().evaluate().serve(api="FastAPI").wrap(ui="React")
```

<br/>

<img src="assets/h-focus.svg" width="100%" alt="02 — Where I Go Deep"/>
<img src="assets/focus.svg" width="100%" alt="Focus areas: Computer Vision, Self-Supervised Learning, Model Engineering, Full-Stack Delivery"/>

<h3>🔬 Featured Work</h3>

<table>
<tr>
<td width="50%" valign="top">

**🛡️ Self-Supervised Malware Classification + MalSentry**<br/>
<sub>B.Sc. Thesis · First-author manuscript in preparation</sub>

Converts executable binaries into grayscale images and pretrains a ResNet-50 encoder with **SimCLR**, adding multi-scale feature fusion and SE attention. Served through **MalSentry**, a FastAPI + React web app.

**99%** accuracy on Malimg · **98%** on Maldeb

<sub>`PyTorch` `SimCLR` `ResNet-50` `FastAPI` `React`</sub><br/>
<a href="https://github.com/acciptra/malsentry">→ Repository</a>

</td>
<td width="50%" valign="top">

**🧾 MY-RECEIPT — Japanese Receipt Extraction**<br/>
<sub>Acciptra · Visual Document Understanding</sub>

Fine-tuning the **Donut** OCR-free document transformer to extract structured fields from Japanese thermal-paper receipts, part of a system digitizing 10 years of receipt archives. Built the training set by annotating **300 receipts** with field-level labels.

<sub>`Donut` `Hugging Face Transformers` `PyTorch`</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

**🌾 KrishiRAG — GraphRAG vs. Vector RAG**<br/>
<sub>In progress</sub>

Building a knowledge-graph RAG pipeline on **Neo4j** and comparing it against a vector-retrieval baseline for farmer advisory question answering.

<sub>`Python` `Neo4j` `Qwen3-8B`</sub>

</td>
<td width="50%" valign="top">

**🎬 CreatorHandle — Creator Management Platform**<br/>
<sub>In progress</sub>

Full-stack platform with a private workspace dashboard and a public portfolio site, with JWT + Google OAuth, role-based access control, and modular CRUD APIs.

<sub>`React 19` `TypeScript` `FastAPI` `PostgreSQL` `Docker` `Traefik`</sub><br/>
<a href="https://github.com/hasan-sakib/creatorhandle">→ Repository</a>

</td>
</tr>
</table>

<h3>📄 Publication</h3>

**Freshwater Fish Species Classification Using Self-Supervised Learning**<br/>
ICCIT 2025 (28th Int. Conf. on Computer and Information Technology), IEEE · Second author · **99%** accuracy<br/>
<a href="https://doi.org/10.1109/ICCIT68739.2025.11491126">DOI: 10.1109/ICCIT68739.2025.11491126</a>

<br/>

<img src="assets/h-journey.svg" width="100%" alt="03 — Journey"/>
<img src="assets/journey.svg" width="100%" alt="AI/ML Engineer at Acciptra (Feb 2026 – present, remote, part-time); M.Sc. in AI & ML at East West University (May 2026 – expected Oct 2027); B.Sc. in CSE, Data Science major, East West University (2022 – 2025)"/>

<br/>

<img src="assets/h-pipeline.svg" width="100%" alt="04 — How I Work"/>
<img src="assets/pipeline.svg" width="100%" alt="Workflow: Research, Model, Serve, Product, with a feedback loop back to Research"/>

<br/>

<img src="assets/h-stack.svg" width="100%" alt="05 — Tech Stack"/>

<table>
<tr>
<td width="150" valign="top"><b>🤖 AI / ML</b></td>
<td>
<img src="https://skillicons.dev/icons?i=pytorch,tensorflow,opencv&perline=8&theme=dark" alt="PyTorch, TensorFlow, OpenCV"/><br/>
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white&labelColor=0D1117" alt="scikit-learn"/>
<img src="https://img.shields.io/badge/Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black&labelColor=0D1117" alt="Hugging Face Transformers"/>
<img src="https://img.shields.io/badge/Self--Supervised%20Learning-00D8A7?style=flat-square&labelColor=0D1117" alt="Self-Supervised Learning"/>
<img src="https://img.shields.io/badge/Donut-FF6B35?style=flat-square&labelColor=0D1117" alt="Donut document transformer"/>
</td>
</tr>
<tr>
<td valign="top"><b>🧠 LLM & RAG</b></td>
<td>
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white&labelColor=0D1117" alt="LangChain"/>
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white&labelColor=0D1117" alt="LangGraph"/>
<img src="https://img.shields.io/badge/Neo4j-4581C3?style=flat-square&logo=neo4j&logoColor=white&labelColor=0D1117" alt="Neo4j"/>
<img src="https://img.shields.io/badge/RAG%20%C2%B7%20GraphRAG-412991?style=flat-square&labelColor=0D1117" alt="RAG and GraphRAG"/>
<img src="https://img.shields.io/badge/Qwen3-615CED?style=flat-square&labelColor=0D1117" alt="Qwen3"/>
</td>
</tr>
<tr>
<td valign="top"><b>📊 Data</b></td>
<td>
<img src="https://skillicons.dev/icons?i=numpy,pandas,matplotlib&perline=8&theme=dark" alt="NumPy, pandas, Matplotlib"/><br/>
<img src="https://img.shields.io/badge/Seaborn-0C55AA?style=flat-square&logo=python&logoColor=white&labelColor=0D1117" alt="Seaborn"/>
<img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white&labelColor=0D1117" alt="Jupyter"/>
<img src="https://img.shields.io/badge/Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white&labelColor=0D1117" alt="Google Colab"/>
</td>
</tr>
<tr>
<td valign="top"><b>💬 Languages</b></td>
<td>
<img src="https://skillicons.dev/icons?i=py,ts,js&perline=8&theme=dark" alt="Python, TypeScript, JavaScript"/>
<img src="https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white&labelColor=0D1117" alt="SQL"/>
</td>
</tr>
<tr>
<td valign="top"><b>🔌 Backend</b></td>
<td>
<img src="https://skillicons.dev/icons?i=fastapi,postgres&perline=8&theme=dark" alt="FastAPI, PostgreSQL"/><br/>
<img src="https://img.shields.io/badge/REST-FF6B6B?style=flat-square&logo=json&logoColor=white&labelColor=0D1117" alt="REST"/>
<img src="https://img.shields.io/badge/SQLModel-7E56C2?style=flat-square&labelColor=0D1117" alt="SQLModel"/>
<img src="https://img.shields.io/badge/JWT%20%C2%B7%20OAuth-000000?style=flat-square&logo=jsonwebtokens&logoColor=white&labelColor=0D1117" alt="JWT and OAuth"/>
</td>
</tr>
<tr>
<td valign="top"><b>🎨 Frontend</b></td>
<td><img src="https://skillicons.dev/icons?i=react,tailwind,html,css&perline=8&theme=dark" alt="React, Tailwind, HTML, CSS"/></td>
</tr>
<tr>
<td valign="top"><b>☁️ Infra</b></td>
<td><img src="https://skillicons.dev/icons?i=docker,aws,git,linux&perline=8&theme=dark" alt="Docker, AWS, Git, Linux"/></td>
</tr>
</table>

<br/>

<img src="assets/h-stats.svg" width="100%" alt="06 — GitHub Stats"/>

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=hasan-sakib&show_icons=true&hide_border=true&bg_color=0D1117&title_color=00D8A7&icon_color=0077B6&text_color=C9D1D9&ring_color=00D8A7" height="165" alt="GitHub stats"/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=hasan-sakib&layout=compact&langs_count=8&hide_border=true&bg_color=0D1117&title_color=00D8A7&text_color=C9D1D9" height="165" alt="Top languages"/>

<img src="https://streak-stats.demolab.com?user=hasan-sakib&hide_border=true&background=0D1117&stroke=0D1117&ring=00D8A7&fire=FF6B35&currStreakLabel=00D8A7&sideLabels=C9D1D9&sideNums=FFFFFF&currStreakNum=FFFFFF&dates=8B949E" height="165" alt="Contribution streak"/>

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=hasan-sakib&theme=github_dark" height="150" alt="Profile details and contribution history"/>
<img src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=hasan-sakib&theme=github_dark&utcOffset=6" height="150" alt="Commits by hour of day"/>

</div>

<br/>

<img src="assets/h-snake.svg" width="100%" alt="07 — Contributions"/>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/hasan-sakib/hasan-sakib/output/github-snake-dark.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/hasan-sakib/hasan-sakib/output/github-snake.svg"/>
  <img alt="Contribution snake animation" src="https://raw.githubusercontent.com/hasan-sakib/hasan-sakib/output/github-snake-dark.svg" width="100%"/>
</picture>

</div>

<br/>

<img src="assets/h-currently.svg" width="100%" alt="08 — Currently"/>
<img src="assets/currently.svg" width="100%" alt="Fine-tuning Donut for Japanese receipt extraction at Acciptra; building KrishiRAG (GraphRAG vs. vector RAG); preparing a first-author manuscript on self-supervised malware classification; studying for an AWS certification"/>

<br/>

<img src="assets/h-contact.svg" width="100%" alt="09 — Contact"/>
<a href="mailto:sakibmunshi013@gmail.com"><img src="assets/contact.svg" width="100%" alt="Let's build something — sakibmunshi013@gmail.com"/></a>

<div align="center">

<a href="mailto:sakibmunshi013@gmail.com"><img src="https://img.shields.io/badge/Email%20me-EA4335?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0D1117" alt="Email"/></a>
<a href="https://www.linkedin.com/in/md-sakib-hasan-356304272/"><img src="https://img.shields.io/badge/Connect%20on%20LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0D1117" alt="LinkedIn"/></a>

<sub><i>Building intelligent systems, one model at a time.</i></sub>

<img src="https://capsule-render.vercel.app/api?type=venom&color=0:00D8A7,50:0077B6,100:0D1117&height=110&section=footer" width="100%" alt=""/>

</div>
