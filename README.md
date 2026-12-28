<div align="center">

# 🎓 The Free Credential Index

Find tech courses that offer a free certificate, badge, or learning trophy.

![144 listings](https://img.shields.io/badge/Listings-144-blueviolet?style=for-the-badge&logo=academia&logoColor=white)
![Last Updated](https://img.shields.io/badge/Last%20Updated-December%202026-brightgreen?style=for-the-badge&logo=googlecalendar&logoColor=white)
![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-ff69b4?style=for-the-badge&logo=github&logoColor=white)

</div>

**Short on time?** Earn a badge with [Introduction to Generative AI](https://www.skills.google/course_templates/536), a 45-minute course. For a longer programming course with a free certificate, start with [Harvard’s CS50x](https://cs50.harvard.edu/x/).

The index lists courses whose providers offer both training and an award at no charge. A **badge** can cover a single quiz. A **trophy** records a completed learning path. **Certificates** can require graded projects, and **certifications** require an exam.

[Provider guide](#provider-legend) · [Report a broken link or fee](https://github.com/Troy-LL/The-Free-Credential-Index/issues/new) · [Suggest a course](#-contributing)

## 🗺️ Table of Contents

| # | Category | Listings |
|:--|:---------|:-----:|
| 1 | [🤖 Artificial Intelligence & LLMs](#1-artificial-intelligence--llms) | 10 |
| 2 | [🧠 Machine Learning & Deep Learning](#2-machine-learning--deep-learning) | 17 |
| 3 | [📊 Data Science & Big Data](#3-data-science--big-data) | 17 |
| 4 | [📈 Data Analytics & Visualization](#4-data-analytics--visualization) | 13 |
| 5 | [💻 Programming & Software Development](#5-programming--software-development) | 15 |
| 6 | [🌐 Web Development](#6-web-development-front-end--back-end) | 14 |
| 7 | [☁️ Cloud Computing](#7-cloud-computing-azure-aws-google-cloud) | 12 |
| 8 | [🔐 Cybersecurity & Ethical Hacking](#8-cybersecurity--ethical-hacking) | 12 |
| 9 | [⚙️ DevOps & SRE](#9-devops--site-reliability-engineering-sre) | 13 |
| 10 | [📱 Mobile App Development](#10-mobile-app-development) | 10 |
| ✨ | [🌟 Bonus: Anthropic & Agentic AI](#bonus-anthropic-ai--agentic-workflows) | 11 |
| 💡 | [Exam discounts and student offers](#exam-discounts-and-student-offers) | — |

---

## 📖 How to use this index

Open a course title to start. Links in the **Free award** column show the requirements or take you to the quiz. If a link breaks, search for the title in the catalogs below the table.

**Level** is a guide. **Time** estimates study time, excluding exam scheduling and grading. Weeks refer to CS50 units you can take at your own pace. A dash means we found no reliable estimate.

> [!IMPORTANT]
> Check which award you selected before paying. Some providers sell an exam or verified upgrade alongside a free course award. If you can't find the free option, [report it](https://github.com/Troy-LL/The-Free-Credential-Index/issues/new).

<a name="learning-map"></a>

## 🗺️ Suggested Learning Path for Beginners

Pick a goal at the top. The numbers match the shelves below. Follow a solid arrow for a suggested next step or a dotted one to switch fields. You can stop at any shelf and build something.

```mermaid
flowchart TD
    Start(["🚀 Start here<br/>Pick a goal"])
    Start --> Code["💻 5 · Learn to code<br/>CS50x or Python"]
    Start --> Data["📊 3 · Explore data<br/>Intro to Data Science"]
    Start --> AI["🤖 1 · Understand AI<br/>Elements of AI"]
    Start --> Cloud["☁️ 7 · Run systems<br/>Cloud concepts"]

    Code --> Web["🌐 6 · Web apps<br/>JavaScript → React"]
    Web --> Mobile["📱 10 · Mobile apps<br/>React Native"]
    Data --> Analytics["📈 4 · Analytics<br/>Pandas → SQL"]
    Analytics --> ML["🧠 2 · Machine learning<br/>Intro to ML"]
    Cloud --> Ops["⚙️ 9 · DevOps<br/>Linux → Docker"]
    Ops --> Security["🔐 8 · Security<br/>Network Defense"]
    AI --> Fluency["🧡 Bonus · AI fluency<br/>Claude 101"]
    Fluency --> Agents["🧡 Bonus · AI tools<br/>Build an MCP server"]
    Code -.-> Analytics
    Analytics -.-> Agents

    Mobile --> App["A booking app"]
    ML --> Report["A demand forecast"]
    Security --> System["A network diagram"]
    Agents --> Review["A catalog lookup tool"]

    App & Report & System & Review --> Portfolio(["🏅 Your portfolio<br/>Project + credential"])

    classDef start fill:#6d28d9,stroke:#4c1d95,color:#fff
    classDef build fill:#1d4ed8,stroke:#1e40af,color:#fff
    classDef data fill:#9d174d,stroke:#831843,color:#fff
    classDef cloud fill:#0e7490,stroke:#155e75,color:#fff
    classDef ai fill:#b45309,stroke:#92400e,color:#fff
    classDef done fill:#047857,stroke:#065f46,color:#fff
    class Start start
    class Code,Web,Mobile build
    class Data,Analytics,ML data
    class Cloud,Ops,Security cloud
    class AI,Fluency,Agents ai
    class Portfolio done
```

| If you want to… | Visit these shelves in order | What goes in your portfolio? |
| :--- | :--- | :--- |
| Build a booking app | [💻 Programming](#5-programming--software-development) → [🌐 Web](#6-web-development-front-end--back-end) → [📱 Mobile](#10-mobile-app-development) | A room calendar that prevents double bookings. Learn React before React Native, or go straight to Kotlin for Android. |
| Forecast demand | [📊 Data science](#3-data-science--big-data) → [📈 Analytics](#4-data-analytics--visualization) → [🧠 ML](#2-machine-learning--deep-learning) | A bakery's weekend sales forecast. Compare your model with a guess based on last Saturday. Pick up [Python](#5-programming--software-development) before Pandas. |
| Build a research assistant | [🤖 AI basics](#1-artificial-intelligence--llms) → [🧡 Claude Academy](#bonus-anthropic-ai--agentic-workflows) | A book lookup tool and five questions it should answer correctly. If you're new to Python and APIs, start with a checklist for spotting invented details in summaries. |
| Support a small business | [☁️ Cloud](#7-cloud-computing-azure-aws-google-cloud) → [⚙️ DevOps](#9-devops--site-reliability-engineering-sre) → [🔐 Security](#8-cybersecurity--ethical-hacking) | A network diagram showing how a café keeps guest Wi-Fi separate from staff devices. |

> [!TIP]
> **One project can visit more than one shelf.** Start with the bakery's sales spreadsheet. Add a Python script to clean it, a dashboard for the owner, and a forecast for the baker. Let one question guide the whole project. *How much bread should we make on Saturday?*

---

## Provider Legend

| Provider | How to claim the free award |
| :--- | :--- |
| [AWS Educate](https://aws.amazon.com/education/awseducate/) | Register with AWS Educate. The course links open its sign-in page. |
| [Cisco Networking Academy](https://www.netacad.com/catalogs/learn) | Choose the free self-paced option. Check each badge link for the passing requirements. |
| [Claude Academy](https://academy.claude.com/help/faq) | Pass every required quiz. Your free Claude account saves your badges. |
| [Cognitive Class](https://cognitiveclass.ai/badge-program) | A course can offer a badge even if it lists no certificate. Follow the badge link to check the criteria. |
| [Fortinet](https://helpdesk.training.fortinet.com/support/solutions/articles/73000524101-are-all-courses-available-online-) | Complete the self-paced course and its online exam. |
| [freeCodeCamp](https://www.freecodecamp.org/news/christmas-presents-from-the-freecodecamp-community-to-help-you-crush-it-in-2027/) | Register for a scheduled exam and pass it. Foundational C# has [separate requirements](https://www.freecodecamp.org/news/free-microsoft-c-sharp-certification). |
| [Google Developers](https://developers.google.com/profile/help/badges) | Sign in before the quiz. MLCC stands for [Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course). |
| [Google Skills](https://www.skills.google/catalog) | Complete the listed [AI](https://cloud.google.com/blog/topics/training-certifications/new-generative-ai-trainings-from-google-cloud) or [cloud](https://cloud.google.com/blog/topics/training-certifications/no-cost-google-cloud-skills-boost-for-summer-2023) course for a completion badge. |
| [Google Skillshop](https://support.google.com/skillshop/answer/14739859) | Sign in and pass the [Google Analytics certification assessment](https://support.google.com/skillshop/answer/14744470). |
| [Harvard CS50](https://cs50.harvard.edu/x/certificate/) | Follow the course's grading rules and claim the free CS50 certificate. The verified edX upgrade costs extra. |
| [Kaggle](https://www.kaggle.com/learn-course-certificates) | Complete the course exercises. Kaggle no longer maintains courses marked **Legacy**. Some exercises may fail because of outdated dependencies. |
| [Microsoft Learn](https://learn.microsoft.com/en-us/training/support/faq) | Sign in for a module badge or a learning path trophy. Microsoft certification exams are separate. |
| [University of Helsinki](https://fullstackopen.com/en/part0/general_info/) | Check the course rules. Full Stack Open offers a base certificate and separate certificates for the later topics. |

---

## 1. Artificial Intelligence & LLMs

For the free Elements of AI certificate, choose **Introduction to AI**. Helsinki [charges for the Building AI certificate](https://www.elementsofai.com/faq/i-have-passed-an-elements-of-ai-course-where-is-my-certificate-2).

| Course or path | Provider | Free award | Level | Time |
| :--- | :--- | :--- | :--- | ---: |
| [Elements of AI: Introduction to AI](https://course.elementsofai.com/) | Helsinki | [Certificate](https://www.elementsofai.com/faq/i-have-passed-an-elements-of-ai-course-where-is-my-certificate-2) | Beginner | 24–48h |
| [Ethics of AI](https://ethics-of-ai.mooc.fi/) | Helsinki | [Certificate](https://ethics-of-ai.mooc.fi/faq/) | Beginner | — |
| [Introduction to Generative AI](https://www.skills.google/course_templates/536) | Google Skills | Badge | Beginner | 45m |
| [Fundamentals of AI](https://cognitiveclass.ai/learn/fundamentals-of-ai) | Cognitive Class | Certificate | Beginner | 3h |
| [Intro to AI Ethics](https://www.kaggle.com/learn/intro-to-ai-ethics) | Kaggle (Legacy) | Certificate | Beginner | 4h |
| [Introduction to Modern AI](https://www.netacad.com/courses/introduction-to-modern-ai?courseLang=en-US) | Cisco | [Badge](https://www.credly.com/org/cisco/badge/introduction-to-modern-ai) | Beginner | 6h |
| [AI concepts for developers and technology professionals](https://learn.microsoft.com/en-us/training/paths/ai-concepts/) | Microsoft Learn | Trophy | Beginner | 3h 51m |
| [Introduction to Large Language Models](https://developers.google.com/machine-learning/crash-course/llm) | Google MLCC | [Badge](https://developers.google.com/machine-learning/crash-course/llm/test-your-knowledge) | Intermediate | 45m |
| [ML Fairness](https://developers.google.com/machine-learning/crash-course/fairness) | Google MLCC | [Badge](https://developers.google.com/machine-learning/crash-course/fairness/test-your-knowledge) | Intermediate | 1h 50m |
| [Introduction to Artificial Intelligence with Python](https://cs50.harvard.edu/ai/) | Harvard CS50 | [Certificate](https://cs50.harvard.edu/ai/certificate/) | Intermediate | 7 wk |

[Provider guide](#provider-legend) · [Cisco Networking Academy](https://www.netacad.com/catalogs/learn) · [Cognitive Class](https://cognitiveclass.ai/courses) · [Google ML Crash Course](https://developers.google.com/machine-learning/crash-course) · [Google Skills](https://www.skills.google/catalog) · [CS50](https://cs50.harvard.edu/) · [Kaggle](https://www.kaggle.com/learn) · [Microsoft Learn](https://learn.microsoft.com/en-us/training/browse/) · [Helsinki](https://www.mooc.fi/en/) · [Back to top](#-the-free-credential-index)

---

## 2. Machine Learning & Deep Learning

Each [Google Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course) module below has its own quiz badge. Start with linear regression if you know Python and basic algebra.

| Course or path | Provider | Free award | Level | Time |
| :--- | :--- | :--- | :--- | ---: |
| [Machine Learning with Python](https://cognitiveclass.ai/courses/machine-learning-with-python) | Cognitive Class | [Badge](https://cognitiveclass.ai/badges/machine-learning-python) | Beginner | 20h |
| [Deep Learning Fundamentals](https://cognitiveclass.ai/courses/introduction-deep-learning) | Cognitive Class | Certificate | Beginner | 3h |
| [Machine Learning Basics](https://cognitiveclass.ai/learn/machine-learning-basics) | Cognitive Class | Certificate | Beginner | 6h 30m |
| [Machine Learning with R](https://cognitiveclass.ai/courses/machine-learning-r) | Cognitive Class | Certificate | Beginner | 3h |
| [Intro to Machine Learning](https://www.kaggle.com/learn/intro-to-machine-learning) | Kaggle | Certificate | Beginner | 3h |
| [Introduction to machine learning operations (MLOps)](https://learn.microsoft.com/en-us/training/paths/introduction-machine-learn-operations/) | Microsoft Learn | Trophy | Beginner | 1h 58m |
| [Linear Regression](https://developers.google.com/machine-learning/crash-course/linear-regression) | Google MLCC | [Badge](https://developers.google.com/machine-learning/crash-course/linear-regression/test-your-knowledge) | Intermediate | 1h 20m |
| [Logistic Regression](https://developers.google.com/machine-learning/crash-course/logistic-regression) | Google MLCC | [Badge](https://developers.google.com/machine-learning/crash-course/logistic-regression/test-your-knowledge) | Intermediate | 35m |
| [Classification](https://developers.google.com/machine-learning/crash-course/classification) | Google MLCC | [Badge](https://developers.google.com/machine-learning/crash-course/classification/test-your-knowledge) | Intermediate | 1h 10m |
| [Neural Networks](https://developers.google.com/machine-learning/crash-course/neural-networks) | Google MLCC | [Badge](https://developers.google.com/machine-learning/crash-course/neural-networks/test-your-knowledge) | Intermediate | 1h 15m |
| [Embeddings](https://developers.google.com/machine-learning/crash-course/embeddings) | Google MLCC | [Badge](https://developers.google.com/machine-learning/crash-course/embeddings/test-your-knowledge) | Intermediate | 45m |
| [Datasets, Generalization, and Overfitting](https://developers.google.com/machine-learning/crash-course/overfitting) | Google MLCC | [Badge](https://developers.google.com/machine-learning/crash-course/overfitting/test-your-knowledge) | Intermediate | 1h 45m |
| [Intermediate Machine Learning](https://www.kaggle.com/learn/intermediate-machine-learning) | Kaggle (Legacy) | Certificate | Intermediate | 4h |
| [Machine Learning Explainability](https://www.kaggle.com/learn/machine-learning-explainability) | Kaggle (Legacy) | Certificate | Intermediate | 4h |
| [Intro to Game AI and Reinforcement Learning](https://www.kaggle.com/learn/intro-to-game-ai-and-reinforcement-learning) | Kaggle (Legacy) | Certificate | Intermediate | 4h |
| [Create machine learning models](https://learn.microsoft.com/en-us/training/paths/create-machine-learn-models/) | Microsoft Learn | Trophy | Intermediate | 6h 19m |
| [Computer Vision Hands-on with PyTorch](https://cognitiveclass.ai/learn/computer-vision-hands-on-with-pytorch) | Cognitive Class | Certificate | Advanced | 7h 45m |

[Provider guide](#provider-legend) · [Cognitive Class](https://cognitiveclass.ai/courses) · [Google ML Crash Course](https://developers.google.com/machine-learning/crash-course) · [Kaggle](https://www.kaggle.com/learn) · [Microsoft Learn](https://learn.microsoft.com/en-us/training/browse/) · [Back to top](#-the-free-credential-index)

---

## 3. Data Science & Big Data

The 30 hours for Data Science Fundamentals include Data Science 101, Data Science Methodology, and Data Science Tools. Each also has its own award.

| Course or path | Provider | Free award | Level | Time |
| :--- | :--- | :--- | :--- | ---: |
| [Data Science Fundamentals](https://cognitiveclass.ai/learn/data-science) | Cognitive Class | [Badge](https://cognitiveclass.ai/badges/data-science-foundations-graduate) | Beginner | 30h |
| [Data Science Tools](https://cognitiveclass.ai/courses/data-science-hands-open-source-tools-2) | Cognitive Class | [Badge](https://cognitiveclass.ai/badges/data-science-tools) | Beginner | 15h |
| [Big Data 101](https://cognitiveclass.ai/courses/what-is-big-data) | Cognitive Class | [Badge](https://cognitiveclass.ai/badges/big-data-foundations) | Beginner | 3h |
| [Hadoop 101](https://cognitiveclass.ai/courses/introduction-to-hadoop) | Cognitive Class | Certificate | Beginner | 20h |
| [Text Analytics 101](https://cognitiveclass.ai/courses/text-analytics-101) | Cognitive Class | Certificate | Beginner | 3h |
| [Data Science 101](https://cognitiveclass.ai/courses/data-science-101) | Cognitive Class | Certificate | Beginner | 11h |
| [Data Science Methodology](https://cognitiveclass.ai/courses/data-science-methodology-2) | Cognitive Class | [Badge](https://cognitiveclass.ai/badges/data-science-methodologies) | Beginner | 4h |
| [Introduction to Data Science](https://www.netacad.com/courses/introduction-data-science?courseLang=en-US) | Cisco | [Badge](https://www.credly.com/org/cisco/badge/introduction-to-data-science) | Beginner | 6h |
| [Introduction to Programming with R](https://cs50.harvard.edu/r/) | Harvard CS50 | [Certificate](https://cs50.harvard.edu/r/certificate/) | Beginner | 7 wk |
| [Working with Numerical Data](https://developers.google.com/machine-learning/crash-course/numerical-data) | Google MLCC | [Badge](https://developers.google.com/machine-learning/crash-course/numerical-data/test-your-knowledge) | Intermediate | 1h 25m |
| [Working with Categorical Data](https://developers.google.com/machine-learning/crash-course/categorical-data) | Google MLCC | [Badge](https://developers.google.com/machine-learning/crash-course/categorical-data/test-your-knowledge) | Intermediate | 50m |
| [Spark Fundamentals I](https://cognitiveclass.ai/courses/what-is-spark) | Cognitive Class | [Badge](https://cognitiveclass.ai/badges/spark) | Intermediate | 4h |
| [Feature Engineering](https://www.kaggle.com/learn/feature-engineering) | Kaggle (Legacy) | Certificate | Intermediate | 5h |
| [Time Series](https://www.kaggle.com/learn/time-series) | Kaggle (Legacy) | Certificate | Intermediate | 5h |
| [Geospatial Analysis](https://www.kaggle.com/learn/geospatial-analysis) | Kaggle (Legacy) | Certificate | Intermediate | 4h |
| [Data Science Essentials with Python](https://www.netacad.com/courses/data-science-essentials-with-python?courseLang=en-US) | Cisco | [Badge](https://www.credly.com/org/cisco/badge/data-science-essentials-with-python) | Intermediate | 40h |
| [Get started with data engineering on Azure](https://learn.microsoft.com/en-us/training/paths/get-started-data-engineering/) | Microsoft Learn | Trophy | Intermediate | 56m |

[Provider guide](#provider-legend) · [Cisco Networking Academy](https://www.netacad.com/catalogs/learn) · [Cognitive Class](https://cognitiveclass.ai/courses) · [Google ML Crash Course](https://developers.google.com/machine-learning/crash-course) · [CS50](https://cs50.harvard.edu/) · [Kaggle](https://www.kaggle.com/learn) · [Microsoft Learn](https://learn.microsoft.com/en-us/training/browse/) · [Back to top](#-the-free-credential-index)

---

## 4. Data Analytics & Visualization

For Google Analytics, sign in to Skillshop and pass the [certification assessment](https://support.google.com/analytics/answer/15068052?hl=en). The prep courses are optional.

| Course or path | Provider | Free award | Level | Time |
| :--- | :--- | :--- | :--- | ---: |
| [Data Visualization with Python](https://cognitiveclass.ai/courses/data-visualization-python) | Cognitive Class | [Badge](https://cognitiveclass.ai/badges/data-visualization-using-python) | Beginner | 10h |
| [SQL and Relational Databases 101](https://cognitiveclass.ai/courses/learn-sql-relational-databases) | Cognitive Class | Certificate | Beginner | 5h |
| [Data Analysis with Python](https://cognitiveclass.ai/courses/data-analysis-python) | Cognitive Class | [Badge](https://cognitiveclass.ai/badges/data-analysis-with-python) | Beginner | 15h |
| [Pandas](https://www.kaggle.com/learn/pandas) | Kaggle | Certificate | Beginner | 4h |
| [Data Visualization](https://www.kaggle.com/learn/data-visualization) | Kaggle (Legacy) | Certificate | Beginner | 4h |
| [Intro to SQL](https://www.kaggle.com/learn/intro-to-sql) | Kaggle (Legacy) | Certificate | Beginner | 3h |
| [Data Analytics Essentials](https://www.netacad.com/courses/data-analytics-essentials?courseLang=en-US) | Cisco | [Badge](https://www.credly.com/org/cisco/badge/data-analytics-essentials) | Beginner | 30h |
| [Introduction to Databases with SQL](https://cs50.harvard.edu/sql/) | Harvard CS50 | [Certificate](https://cs50.harvard.edu/sql/certificate/) | Beginner | 7 wk |
| [Prepare and visualize data with Microsoft Power BI](https://learn.microsoft.com/en-us/training/paths/prepare-visualize-data-power-bi/) | Microsoft Learn | Trophy | Beginner | 8h 12m |
| [Google Analytics Certification](https://skillshop.docebosaas.com/learn/courses/14810/google-analytics-certification) | Google Skillshop | Certification | Intermediate | — |
| [Advanced SQL](https://www.kaggle.com/learn/advanced-sql) | Kaggle (Legacy) | Certificate | Intermediate | 4h |
| [Data Cleaning](https://www.kaggle.com/learn/data-cleaning) | Kaggle (Legacy) | Certificate | Intermediate | 4h |
| [Get started with Microsoft data analytics](https://learn.microsoft.com/en-us/training/paths/data-analytics-microsoft/) | Microsoft Learn | Trophy | Intermediate | 1h 28m |

[Provider guide](#provider-legend) · [Cisco Networking Academy](https://www.netacad.com/catalogs/learn) · [Cognitive Class](https://cognitiveclass.ai/courses) · [Skillshop](https://skillshop.withgoogle.com/) · [CS50](https://cs50.harvard.edu/) · [Kaggle](https://www.kaggle.com/learn) · [Microsoft Learn](https://learn.microsoft.com/en-us/training/browse/) · [Back to top](#-the-free-credential-index)

---

## 5. Programming & Software Development

New to programming? Start with Scratch for visual projects or CS50x for a broader introduction. For C#, [complete six Microsoft Learn paths and pass the freeCodeCamp exam](https://www.freecodecamp.org/news/free-microsoft-c-sharp-certification).

| Course or path | Provider | Free award | Level | Time |
| :--- | :--- | :--- | :--- | ---: |
| [Python for Data Science](https://cognitiveclass.ai/courses/python-for-data-science) | Cognitive Class | [Badge](https://cognitiveclass.ai/badges/python-data-science) | Beginner | 18h |
| [Reactive Architecture: Introduction to Reactive Systems](https://cognitiveclass.ai/courses/reactive-architecture-introduction) | Cognitive Class | Certificate | Beginner | 5h |
| [Introduction to Open Source](https://cognitiveclass.ai/courses/introduction-to-open-source) | Cognitive Class | Certificate | Beginner | 4h |
| [Python](https://www.kaggle.com/learn/python) | Kaggle | Certificate | Beginner | 5h |
| [Intro to Programming](https://www.kaggle.com/learn/intro-to-programming) | Kaggle | Certificate | Beginner | 5h |
| [Python Essentials 1](https://www.netacad.com/courses/python-essentials-1?courseLang=en-US) | Cisco | [Badge](https://www.credly.com/org/cisco/badge/python-essentials-1.1) | Beginner | 30h |
| [C++ Essentials 1](https://www.netacad.com/courses/c-plus-plus-essentials-1?courseLang=en-US) | Cisco | [Badge](https://www.credly.com/org/cisco/badge/c-essentials-1) | Beginner | 42h |
| [Introduction to Programming with Scratch](https://cs50.harvard.edu/scratch/) | Harvard CS50 | [Certificate](https://cs50.harvard.edu/scratch/certificate/) | Beginner | 9 wk |
| [Introduction to Programming with Python](https://cs50.harvard.edu/python/) | Harvard CS50 | [Certificate](https://cs50.harvard.edu/python/certificate/) | Beginner | 10 wk |
| [Introduction to Computer Science](https://cs50.harvard.edu/x/) | Harvard CS50 | [Certificate](https://cs50.harvard.edu/x/certificate/) | Beginner | 11 wk |
| [Python Programming Fundamentals](https://www.freecodecamp.org/learn/python-programming-fundamentals) | freeCodeCamp | Certification | Beginner | — |
| [Foundational C# with Microsoft](https://www.freecodecamp.org/learn/foundational-c-sharp-with-microsoft) | freeCodeCamp | [Certification](https://www.freecodecamp.org/news/free-microsoft-c-sharp-certification) | Beginner | 35h |
| [Full Stack Open: TypeScript](https://courses.mooc.fi/org/uh-cs/courses/full-stack-open-typescript) | Helsinki | Certificate | Intermediate | — |
| [Python Essentials 2](https://www.netacad.com/courses/python-essentials-2?courseLang=en-US) | Cisco | [Badge](https://www.credly.com/org/cisco/badge/python-essentials-2) | Intermediate | 40h |
| [Data Structures and Algorithms with Python](https://www.freecodecamp.org/learn/algorithms-and-data-structures) | freeCodeCamp | Certification | Intermediate | — |

[Provider guide](#provider-legend) · [Cisco Networking Academy](https://www.netacad.com/catalogs/learn) · [Cognitive Class](https://cognitiveclass.ai/courses) · [freeCodeCamp](https://www.freecodecamp.org/learn) · [CS50](https://cs50.harvard.edu/) · [Kaggle](https://www.kaggle.com/learn) · [Helsinki](https://www.mooc.fi/en/) · [Back to top](#-the-free-credential-index)

---

## 6. Web Development (Front-end & Back-end)

Choose a [current freeCodeCamp exam](https://www.freecodecamp.org/news/christmas-presents-from-the-freecodecamp-community-to-help-you-crush-it-in-2027/) when you are ready. You can register for one exam every 30 days. For [Full Stack Open](https://fullstackopen.com/en/part0/general_info/), submit exercises to earn the certificate without taking the university exam.

| Course or path | Provider | Free award | Level | Time |
| :--- | :--- | :--- | :--- | ---: |
| [HTML Essentials](https://www.netacad.com/courses/html-essentials?courseLang=en-US) | Cisco | [Badge](https://www.credly.com/org/cisco/badge/html-essentials) | Beginner | 30h |
| [CSS Essentials](https://www.netacad.com/courses/css-essentials?courseLang=en-US) | Cisco | [Badge](https://www.credly.com/org/cisco/badge/css-essentials) | Beginner | 30h |
| [JavaScript Essentials 1](https://www.netacad.com/courses/javascript-essentials-1?courseLang=en-US) | Cisco | [Badge](https://www.credly.com/org/cisco/badge/javascript-essentials-1) | Beginner | 40h |
| [Web Design with HTML, CSS, and JavaScript](https://www.freecodecamp.org/learn/html-css-javascript) | freeCodeCamp | Certification | Beginner | — |
| [Build web apps with Blazor](https://learn.microsoft.com/en-us/training/paths/build-web-apps-with-blazor/) | Microsoft Learn | Trophy | Beginner | 4h 22m |
| [Build web apps with ASP.NET Core for beginners](https://learn.microsoft.com/en-us/training/paths/aspnet-core-web-app/) | Microsoft Learn | Trophy | Beginner | 3h |
| [Full Stack Open](https://fullstackopen.com/en/) | Helsinki | Certificate | Intermediate | — |
| [Full Stack Open: GraphQL](https://courses.mooc.fi/org/uh-cs/courses/full-stack-open-graphql) | Helsinki | Certificate | Intermediate | — |
| [Full Stack Open: Relational databases](https://courses.mooc.fi/org/uh-cs/courses/full-stack-open-relational-databases) | Helsinki | Certificate | Intermediate | — |
| [JavaScript Essentials 2](https://www.netacad.com/courses/javascript-essentials-2?courseLang=en-US) | Cisco | [Badge](https://www.credly.com/org/cisco/badge/javascript-essentials-2) | Intermediate | 50h |
| [Web Programming with Python and JavaScript](https://cs50.harvard.edu/web/) | Harvard CS50 | [Certificate](https://cs50.harvard.edu/web/certificate/) | Intermediate | 9 wk |
| [Front-End Development Libraries](https://www.freecodecamp.org/learn/front-end-development-libraries-v9) | freeCodeCamp | Certification | Intermediate | — |
| [Relational Databases](https://www.freecodecamp.org/learn/relational-databases-v9) | freeCodeCamp | Certification | Intermediate | — |
| [Back-End Development and APIs](https://www.freecodecamp.org/learn/back-end-development-and-apis-v9) | freeCodeCamp | Certification | Advanced | — |

[Provider guide](#provider-legend) · [Cisco Networking Academy](https://www.netacad.com/catalogs/learn) · [freeCodeCamp](https://www.freecodecamp.org/learn) · [CS50](https://cs50.harvard.edu/) · [Microsoft Learn](https://learn.microsoft.com/en-us/training/browse/) · [Helsinki](https://www.mooc.fi/en/) · [Back to top](#-the-free-credential-index)

---

## 7. Cloud Computing (Azure, AWS, Google Cloud)

[Create a free AWS Educate account](https://aws.amazon.com/education/awseducate/) before opening the AWS courses. Each badge requires its own assessment. Azure paths award Learn trophies. The AZ-900 exam is separate. [Live Azure exercises](https://learn.microsoft.com/en-us/training/support/faq) can require a subscription and incur charges.

| Course or path | Provider | Free award | Level | Time |
| :--- | :--- | :--- | :--- | ---: |
| [Digital Transformation with Google Cloud](https://www.skills.google/course_templates/266) | Google Skills | Badge | Beginner | 1h 15m |
| [Introduction to Cloud](https://cognitiveclass.ai/courses/introduction-to-cloud) | Cognitive Class | Certificate | Beginner | 6h |
| [Building Cloud Native and Multicloud Applications](https://cognitiveclass.ai/courses/building_cloud_native_and_multicloud_applications) | Cognitive Class | [Badge](https://cognitiveclass.ai/badges/building-cloud-native-and-multicloud-applications) | Beginner | 10h |
| [Getting Started with Storage](https://awseducate.instructure.com/courses/815) | AWS Educate | [Badge](https://www.credly.com/org/amazon-web-services/badge/aws-educate-getting-started-with-storage-training-b) | Beginner | — |
| [Getting Started with Compute](https://awseducate.instructure.com/courses/817) | AWS Educate | [Badge](https://www.credly.com/org/amazon-web-services/badge/aws-educate-getting-started-with-compute-training-b) | Beginner | — |
| [Getting Started with Networking](https://awseducate.instructure.com/courses/866) | AWS Educate | [Badge](https://www.credly.com/org/amazon-web-services/badge/aws-educate-getting-started-with-networking-trainin) | Beginner | — |
| [Getting Started with Databases](https://awseducate.instructure.com/courses/887) | AWS Educate | [Badge](https://www.credly.com/org/amazon-web-services/badge/aws-educate-getting-started-with-databases-training) | Beginner | — |
| [Describe cloud concepts](https://learn.microsoft.com/en-us/training/paths/microsoft-azure-fundamentals-describe-cloud-concepts/) | Microsoft Learn | Trophy | Beginner | 56m |
| [Describe Azure architecture and services](https://learn.microsoft.com/en-us/training/paths/azure-fundamentals-describe-azure-architecture-services/) | Microsoft Learn | Trophy | Beginner | 2h 48m |
| [Describe Azure management and governance](https://learn.microsoft.com/en-us/training/paths/describe-azure-management-governance/) | Microsoft Learn | Trophy | Beginner | 1h 21m |
| [Introduction to Containers, Kubernetes, and OpenShift](https://cognitiveclass.ai/courses/kubernetes-course) | Cognitive Class | [Badge](https://cognitiveclass.ai/badges/getting-started-with-containers-on-ibm-cloud) | Intermediate | 18h |
| [Active Directory Domain Services](https://learn.microsoft.com/en-us/training/paths/active-directory-domain-services/) | Microsoft Learn | Trophy | Intermediate | 4h 35m |

[Provider guide](#provider-legend) · [AWS Educate](https://aws.amazon.com/education/awseducate/) · [Cognitive Class](https://cognitiveclass.ai/courses) · [Google Skills](https://www.skills.google/catalog) · [Microsoft Learn](https://learn.microsoft.com/en-us/training/browse/) · [Back to top](#-the-free-credential-index)

---

## 8. Cybersecurity & Ethical Hacking

For [Fortinet NSE 1, 2, and 3](https://helpdesk.training.fortinet.com/support/solutions/articles/73000524101-are-all-courses-available-online-), pass the online exam included in each free course. Each certification lasts two years.

| Course or path | Provider | Free award | Level | Time |
| :--- | :--- | :--- | :--- | ---: |
| [Introduction to Cybersecurity](https://www.netacad.com/courses/introduction-to-cybersecurity?courseLang=en-US) | Cisco | [Badge](https://www.credly.com/org/cisco/badge/introduction-to-cybersecurity) | Beginner | 6h |
| [Endpoint Security](https://www.netacad.com/courses/endpoint-security?courseLang=en-US) | Cisco | [Badge](https://www.credly.com/org/cisco/badge/endpoint-security) | Beginner | 27h |
| [Network Defense](https://www.netacad.com/courses/network-defense?courseLang=en-US) | Cisco | [Badge](https://www.credly.com/org/cisco/badge/network-defense) | Beginner | 27h |
| [Cyber Threat Management](https://www.netacad.com/courses/cyber-threat-management?courseLang=en-US) | Cisco | [Badge](https://www.credly.com/org/cisco/badge/cyber-threat-management) | Beginner | 16h |
| [Cybersecurity and Cloud Fundamentals](https://training.fortinet.com/local/staticpage/view.php?page=library_cybersecurity-and-cloud-fundamentals) | Fortinet | [NSE 1 badge](https://training.fortinet.com/local/staticpage/view.php?page=nse_1) | Beginner | 11h |
| [Introduction to Next Generation Firewall](https://training.fortinet.com/local/staticpage/view.php?page=library_introduction-to-next-generation-firewall) | Fortinet | [NSE 2 badge](https://training.fortinet.com/local/staticpage/view.php?page=nse_2) | Beginner | 2h |
| [Introduction to Cybersecurity](https://cs50.harvard.edu/cybersecurity/) | Harvard CS50 | [Certificate](https://cs50.harvard.edu/cybersecurity/certificate/) | Beginner | 5 wk |
| [Introduction to security, compliance, and identity concepts](https://learn.microsoft.com/en-us/training/paths/describe-concepts-of-security-compliance-identity/) | Microsoft Learn | Trophy | Beginner | 1h 37m |
| [Introduction to Microsoft security solutions](https://learn.microsoft.com/en-us/training/paths/describe-capabilities-of-microsoft-security-solutions/) | Microsoft Learn | Trophy | Beginner | 3h 49m |
| [Ethical Hacker](https://www.netacad.com/courses/ethical-hacker?courseLang=en-US) | Cisco | [Badge](https://www.credly.com/org/cisco/badge/ethical-hacker) | Intermediate | 70h |
| [FortiGate Operator](https://training.fortinet.com/local/staticpage/view.php?page=library_fortigate-operator) | Fortinet | [NSE 3 badge](https://training.fortinet.com/local/staticpage/view.php?page=nse_3) | Intermediate | 8h |
| [Data Privacy Fundamentals](https://cognitiveclass.ai/courses/data-privacy) | Cognitive Class | Certificate | Advanced | 3h |

[Provider guide](#provider-legend) · [Cisco Networking Academy](https://www.netacad.com/catalogs/learn) · [Cognitive Class](https://cognitiveclass.ai/courses) · [Fortinet](https://training.fortinet.com/) · [CS50](https://cs50.harvard.edu/) · [Microsoft Learn](https://learn.microsoft.com/en-us/training/browse/) · [Back to top](#-the-free-credential-index)

---

## 9. DevOps & Site Reliability Engineering (SRE)

For the Linux badges, enroll through Cisco Networking Academy. [NDG’s standalone courses](https://www.netdevgroup.com/online/support/certificates-and-completion) offer the material without the badge. The IBM DevOps certificate covers the full 14-course path. The Kubernetes Operators labs require admin access to a cluster.

| Course or path | Provider | Free award | Level | Time |
| :--- | :--- | :--- | :--- | ---: |
| [Docker Essentials: A Developer Introduction](https://cognitiveclass.ai/courses/docker-essentials) | Cognitive Class | Certificate | Beginner | 3h |
| [IBM DevOps and Software Engineering Professional Certificate](https://cognitiveclass.ai/learn/ibm-devops-and-software-engineering-professional-certificate) | Cognitive Class | Certificate | Beginner | 195h |
| [Linux Unhatched](https://www.netacad.com/courses/linux-unhatched?courseLang=en-US) | Cisco / NDG | [Badge](https://www.credly.com/org/cisco/badge/linux-unhatched) | Beginner | 8h |
| [Getting Started with Cloud Operations](https://awseducate.instructure.com/courses/889) | AWS Educate | [Badge](https://www.credly.com/org/amazon-web-services/badge/aws-educate-getting-started-with-cloud-ops-training) | Beginner | — |
| [Automate development tasks by using GitHub Actions](https://learn.microsoft.com/en-us/training/modules/github-actions-automate-tasks/) | Microsoft Learn | Badge | Beginner | 49m |
| [Build continuous integration workflows by using GitHub Actions](https://learn.microsoft.com/en-us/training/modules/github-actions-ci/) | Microsoft Learn | Badge | Beginner | 1h 21m |
| [Full Stack Open: CI/CD](https://courses.mooc.fi/org/uh-cs/courses/full-stack-open-continuous-integration) | Helsinki | Certificate | Intermediate | — |
| [Full Stack Open: Containers](https://courses.mooc.fi/org/uh-cs/courses/full-stack-open-containers) | Helsinki | Certificate | Intermediate | — |
| [Production ML Systems](https://developers.google.com/machine-learning/crash-course/production-ml-systems) | Google MLCC | [Badge](https://developers.google.com/machine-learning/crash-course/production-ml-systems/test-your-knowledge) | Intermediate | 1h 10m |
| [Kubernetes Operators Intermediate](https://cognitiveclass.ai/courses/kubernetes-operators-intermediate) | Cognitive Class | [Badge](https://cognitiveclass.ai/badges/intermediate-kubernetes-operator) | Intermediate | 7h |
| [Linux Essentials](https://www.netacad.com/courses/linux-essentials?courseLang=en-US) | Cisco / NDG | [Badge](https://www.credly.com/org/cisco/badge/linux-essentials) | Intermediate | 70h |
| [Create and publish custom GitHub actions](https://learn.microsoft.com/en-us/training/modules/create-custom-github-actions/) | Microsoft Learn | Badge | Intermediate | 26m |
| [AZ-400: Implement CI with Azure Pipelines and GitHub Actions](https://learn.microsoft.com/en-us/training/paths/az-400-implement-ci-azure-pipelines-github-actions/) | Microsoft Learn | Trophy | Advanced | 6h 36m |

[Provider guide](#provider-legend) · [AWS Educate](https://aws.amazon.com/education/awseducate/) · [Cisco Networking Academy](https://www.netacad.com/catalogs/learn) · [Cognitive Class](https://cognitiveclass.ai/courses) · [Google ML Crash Course](https://developers.google.com/machine-learning/crash-course) · [Microsoft Learn](https://learn.microsoft.com/en-us/training/browse/) · [Helsinki](https://www.mooc.fi/en/) · [Back to top](#-the-free-credential-index)

---

## 10. Mobile App Development

For [Google developer badges](https://developers.google.com/profile/help/badges), sign in and pass the quiz at the end of the linked pathway. Start with **Introduction to programming in Kotlin** for Android or **Build apps with Flutter** for Dart.

| Course or path | Provider | Free award | Level | Time |
| :--- | :--- | :--- | :--- | ---: |
| [Introduction to programming in Kotlin](https://developer.android.com/courses/pathways/android-basics-compose-unit-1-pathway-1) | Google | Badge | Beginner | 3h |
| [Build a basic layout](https://developer.android.com/courses/pathways/android-basics-compose-unit-1-pathway-3) | Google | Badge | Beginner | 3h |
| [Interacting with UI and state](https://developer.android.com/courses/pathways/android-basics-compose-unit-2-pathway-3) | Google | Badge | Beginner | 7h |
| [Build apps with Flutter](https://developers.google.com/learn/pathways/intro-to-flutter) | Google | Badge | Beginner | — |
| [Build mobile and desktop apps with .NET MAUI](https://learn.microsoft.com/en-us/training/paths/build-apps-with-dotnet-maui/) | Microsoft Learn | Trophy | Beginner | 6h 39m |
| [Full Stack Open: React Native](https://courses.mooc.fi/org/uh-cs/courses/full-stack-open-react-native) | Helsinki | Certificate | Intermediate | — |
| [Compose essentials](https://developer.android.com/courses/pathways/jetpack-compose-for-android-developers-1) | Google | Badge | Intermediate | — |
| [Architecture and state](https://developer.android.com/courses/pathways/jetpack-compose-for-android-developers-3) | Google | Badge | Intermediate | — |
| [Material Design for Flutter](https://developers.google.com/learn/pathways/mdc-flutter) | Google | Badge | Intermediate | — |
| [Build engaging cross-platform experiences with Firebase and Flutter](https://developers.google.com/learn/pathways/firebase-flutter-realtime) | Google | Badge | Intermediate | — |

[Provider guide](#provider-legend) · [Android](https://developer.android.com/courses) · [Google pathways](https://developers.google.com/learn/pathways) · [Microsoft Learn](https://learn.microsoft.com/en-us/training/browse/) · [Helsinki](https://www.mooc.fi/en/) · [Back to top](#-the-free-credential-index)

---

## Bonus: Anthropic AI & Agentic Workflows

Sign in with a free Claude account and pass the required quizzes. [Claude Academy](https://academy.claude.com/help/faq) also lets you import Skilljar certificates as badges. Running the optional API examples or scheduled tasks can cost money.

| Course or path | Provider | Free award | Level | Time |
| :--- | :--- | :--- | :--- | ---: |
| [Claude 101](https://academy.claude.com/courses/claude-101) | Anthropic | Badge | Beginner | 1h 30m |
| [AI Fluency: Framework and foundations](https://academy.claude.com/courses/ai-fluency-framework-foundations) | Anthropic | Badge | Beginner | 4h |
| [AI capabilities and limitations](https://academy.claude.com/courses/ai-capabilities-and-limitations) | Anthropic | Badge | Beginner | 3h 30m |
| [AI Fluency for students](https://academy.claude.com/courses/ai-fluency-for-students) | Anthropic | Badge | Beginner | 3h |
| [AI Fluency for educators](https://academy.claude.com/courses/ai-fluency-for-educators) | Anthropic | Badge | Beginner | 1h 30m |
| [Building effective human-agent teams (beta)](https://academy.claude.com/courses/building-effective-human-agent-teams) | Anthropic | Badge | Beginner | 45m |
| [AI Fluency for builders](https://academy.claude.com/courses/ai-fluency-for-builders) | Anthropic | Badge | Intermediate | 3h |
| [Build an MCP server](https://academy.claude.com/courses/build-an-mcp-server) | Anthropic | Badge | Intermediate | 2h 30m |
| [Introduction to evals](https://academy.claude.com/courses/introduction-to-evals) | Anthropic | Badge | Intermediate | 1h |
| [Give Claude the right context](https://academy.claude.com/courses/give-claude-the-right-context) | Anthropic | Badge | Intermediate | 2h |
| [Claude Code in action](https://academy.claude.com/courses/claude-code-in-action) | Anthropic | Badge | Advanced | 1h |

[Provider guide](#provider-legend) · [Claude Academy](https://academy.claude.com/courses) · [Back to top](#-the-free-credential-index)

---

## Exam discounts and student offers

The [GitHub Student Developer Pack](https://education.github.com/pack) lists benefits for verified students. Check the terms of each offer for eligibility and expiration dates. The index excludes offers that depend on a voucher, event, or student status.

## 🤝 Contributing

[Open an issue](https://github.com/Troy-LL/The-Free-Credential-Index/issues/new) if a course moves, retires, or starts charging for its award. Include the course name, link, and the step where you ran into trouble. Leave out account details.

To add a course, submit a pull request with the official course link and a provider source for the free award. Check that a new learner can finish the required work and claim the award without a paid subscription, trial, or exam voucher. Update the category and overall counts.

---

<div align="center">

**Built with ❤️ for lifelong learners everywhere.**

*Reviewed December 28, 2026 using public course pages and award requirements.*

![GitHub stars](https://img.shields.io/github/stars/Troy-LL/The-Free-Credential-Index?style=social)

</div>

