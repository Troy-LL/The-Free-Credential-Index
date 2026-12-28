<div align="center">

# 🎓 The Free Credential Index

### *Your Public Library of Knowledge Badges*

> Think of this repo as your **librarian**. Pick a shelf, find a free credential, and leave with an idea for what to build next.

<br>

![155 free credentials](https://img.shields.io/badge/Free%20Credentials-155-blueviolet?style=for-the-badge&logo=academia&logoColor=white)
![Last Updated](https://img.shields.io/badge/Last%20Updated-December%202026-brightgreen?style=for-the-badge&logo=googlecalendar&logoColor=white)
![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-ff69b4?style=for-the-badge&logo=github&logoColor=white)
![Awesome](https://img.shields.io/badge/Awesome-%E2%9C%94-orange?style=for-the-badge)

<br>

**Free to learn. Free to earn. No "audit-only" traps.**

Every shelf lists the award you can earn at no charge. Some providers also sell an upgrade or a separate exam.

</div>

---

## 🗺️ Table of Contents

| # | Category | Credentials |
|:--|:---------|:-----:|
| 🚀 | [Suggested Learning Path for Beginners](#learning-map) | — |
| 1 | [🤖 Artificial Intelligence & LLMs](#1-artificial-intelligence--llms) | 10 |
| 2 | [🧠 Machine Learning & Deep Learning](#2-machine-learning--deep-learning) | 17 |
| 3 | [📊 Data Science & Big Data](#3-data-science--big-data) | 17 |
| 4 | [📈 Data Analytics & Visualization](#4-data-analytics--visualization) | 13 |
| 5 | [💻 Programming & Software Development](#5-programming--software-development) | 18 |
| 6 | [🌐 Web Development](#6-web-development-front-end--back-end) | 15 |
| 7 | [☁️ Cloud Computing](#7-cloud-computing-azure-aws-google-cloud) | 12 |
| 8 | [🔐 Cybersecurity & Ethical Hacking](#8-cybersecurity--ethical-hacking) | 12 |
| 9 | [⚙️ DevOps & SRE](#9-devops--site-reliability-engineering-sre) | 14 |
| 10 | [📱 Mobile App Development](#10-mobile-app-development) | 13 |
| ✨ | [🌟 Bonus: Anthropic & Agentic AI](#bonus-anthropic-ai--agentic-workflows) | 14 |
| 📖 | [Provider Legend](#provider-legend) | — |
| 💡 | [Pro-Tip · Exam discounts and student offers](#exam-discounts-and-student-offers) | — |

---

<a name="-how-to-use-this-index"></a>

## 📖 How to Use This Repo (The Librarian's Guide)

You wouldn't read the whole library in alphabetical order. You don't have to start at shelf 1, either.

1. **🎯 Pick your shelf.** Have a goal in mind? Jump straight to it. Still deciding? Follow the [learning map](#learning-map).
2. **📋 Scan the table.** Match the difficulty and study time to your schedule. A dash means we couldn't verify a time estimate. CS50 weeks are self-paced units.
3. **🔗 Open the title** to start the course. Links in **Free Award** take you to the provider's requirements, badge page, or quiz.
4. **🏅 Claim your award.** A badge can cover a single skill. A trophy records a learning path. Certificates can require projects, and certifications require an exam.
5. **📚 Put it to work.** Open a shelf’s **Field guide** for a project you can try with each credential. These are ideas for your portfolio, separate from the provider’s assignments.

> [!TIP]
> **New to tech?** Try [Harvard's CS50x](https://cs50.harvard.edu/x/) if you want to know how computers work. Only have a lunch break? [Introduction to Generative AI](https://www.skills.google/course_templates/536) takes about 45 minutes.

> [!IMPORTANT]
> **Found a broken link or a checkout screen?** Use the **Quick Hub Access** links under that shelf and search for the title. Check the [Provider Legend](#provider-legend) for the free option. If it's gone, [tell the librarian](https://github.com/Troy-LL/The-Free-Credential-Index/issues/new).

---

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

The icons follow each provider around the library. If a course moves, use **Quick Hub Access** under its table to search the catalog.

| Icon | Provider | How to claim the free award |
| :---: | :--- | :--- |
| 🟧 | [AWS Educate](https://aws.amazon.com/education/awseducate/) | Register with AWS Educate. The course links open its sign-in page. |
| 🔴 | [Cisco Networking Academy](https://www.netacad.com/catalogs/learn) | Choose the free self-paced option. Check each badge link for the passing requirements. |
| 🧡 | [Claude Academy](https://academy.claude.com/help/faq) | Pass every required quiz. Your free Claude account saves your badges. |
| 🟦 | [Cognitive Class](https://cognitiveclass.ai/badge-program) (IBM and partners) | A course can offer a badge even if it lists no certificate. Follow the badge link to check the criteria. |
| 🔘 | [Fortinet](https://helpdesk.training.fortinet.com/support/solutions/articles/73000524101-are-all-courses-available-online-) | Complete the self-paced course and its online exam. |
| 💠 | [freeCodeCamp](https://www.freecodecamp.org/news/christmas-presents-from-the-freecodecamp-community-to-help-you-crush-it-in-2027/) | Register for a scheduled exam and pass it. Foundational C# has [separate requirements](https://www.freecodecamp.org/news/free-microsoft-c-sharp-certification). |
| 🟨 | [Google Developers](https://developers.google.com/profile/help/badges) | Sign in before the quiz. MLCC stands for [Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course). |
| 🟨 | [Google Skills](https://www.skills.google/catalog) | Complete the listed [AI](https://cloud.google.com/blog/topics/training-certifications/new-generative-ai-trainings-from-google-cloud) or [cloud](https://cloud.google.com/blog/topics/training-certifications/no-cost-google-cloud-skills-boost-for-summer-2023) course for a completion badge. |
| 🟨 | [Google Skillshop](https://support.google.com/skillshop/answer/14739859) | Sign in and pass the [Google Analytics certification assessment](https://support.google.com/skillshop/answer/14744470). |
| 🟣 | [Harvard CS50](https://cs50.harvard.edu/x/certificate/) | Follow the course's grading rules and claim the free CS50 certificate. The verified edX upgrade costs extra. |
| 🎓 | [Kaggle](https://www.kaggle.com/learn-course-certificates) | Complete the course exercises. Kaggle no longer maintains courses marked **Legacy**. Some exercises may fail because of outdated dependencies. |
| 🟩 | [Microsoft Learn](https://learn.microsoft.com/en-us/training/support/faq) | Sign in for a module badge or a learning path trophy. Microsoft certification exams are separate. |
| 🔘 | [University of Helsinki](https://fullstackopen.com/en/part0/general_info/) | Check the course rules. Full Stack Open offers a base certificate and separate certificates for the later topics. |

---

## 1. Artificial Intelligence & LLMs

> [!TIP]
> 🌟 **Most Valuable Pick** · **[Elements of AI](https://course.elementsofai.com/)**
>
> Wondering whether an AI feature belongs in your product at all? Start here. Then take **Ethics of AI** and write down who could be left out if the feature gets it wrong.

| Provider | 🔗 Credential Name | Difficulty | Est. Time | Free Award |
| :--- | :--- | :---: | :---: | :--- |
| 🔘 Helsinki | [Elements of AI: Introduction to AI](https://course.elementsofai.com/) | 🟢 Beginner | 24–48h | [Certificate](https://www.elementsofai.com/faq/i-have-passed-an-elements-of-ai-course-where-is-my-certificate-2) |
| 🔘 Helsinki | [Ethics of AI](https://ethics-of-ai.mooc.fi/) | 🟢 Beginner | — | [Certificate](https://ethics-of-ai.mooc.fi/faq/) |
| 🟨 Google Skills | [Introduction to Generative AI](https://www.skills.google/course_templates/536) | 🟢 Beginner | 45m | [Badge](https://cloud.google.com/blog/topics/training-certifications/new-generative-ai-trainings-from-google-cloud) |
| 🟦 Cognitive Class | [Fundamentals of AI](https://cognitiveclass.ai/learn/fundamentals-of-ai) | 🟢 Beginner | 3h | Certificate |
| 🎓 Kaggle (Legacy) | [Intro to AI Ethics](https://www.kaggle.com/learn/intro-to-ai-ethics) | 🟢 Beginner | 4h | [Certificate](https://www.kaggle.com/learn-course-certificates) |
| 🔴 Cisco | [Introduction to Modern AI](https://www.netacad.com/courses/introduction-to-modern-ai?courseLang=en-US) | 🟢 Beginner | 6h | [Badge](https://www.credly.com/org/cisco/badge/introduction-to-modern-ai) |
| 🟩 Microsoft Learn | [AI concepts for developers and technology professionals](https://learn.microsoft.com/en-us/training/paths/ai-concepts/) | 🟢 Beginner | 3h 51m | [Trophy](https://learn.microsoft.com/en-us/training/support/faq) |
| 🟨 Google MLCC | [Introduction to Large Language Models](https://developers.google.com/machine-learning/crash-course/llm) | 🟡 Intermediate | 45m | [Badge](https://developers.google.com/machine-learning/crash-course/llm/test-your-knowledge) |
| 🟨 Google MLCC | [ML Fairness](https://developers.google.com/machine-learning/crash-course/fairness) | 🟡 Intermediate | 1h 50m | [Badge](https://developers.google.com/machine-learning/crash-course/fairness/test-your-knowledge) |
| 🟣 Harvard CS50 | [Introduction to Artificial Intelligence with Python](https://cs50.harvard.edu/ai/) | 🟡 Intermediate | 7 wk | [Certificate](https://cs50.harvard.edu/ai/certificate/) |

> **Quick Hub Access** · [🔴 Cisco Networking Academy](https://www.netacad.com/catalogs/learn) · [🟦 Cognitive Class](https://cognitiveclass.ai/courses) · [🟨 Google ML Crash Course](https://developers.google.com/machine-learning/crash-course) · [🟨 Google Skills](https://www.skills.google/catalog) · [🟣 CS50](https://cs50.harvard.edu/) · [🎓 Kaggle](https://www.kaggle.com/learn) · [🟩 Microsoft Learn](https://learn.microsoft.com/en-us/training/browse/) · [🔘 Helsinki](https://www.mooc.fi/en/)

For the free Elements of AI certificate, choose **Introduction to AI**. Helsinki [charges for the Building AI certificate](https://www.elementsofai.com/faq/i-have-passed-an-elements-of-ai-course-where-is-my-certificate-2).

<details>
<summary>📚 <strong>Field guide</strong> · See where these 10 credentials can take you</summary>

| Credential | Field | How to use it |
| :--- | :--- | :--- |
| Elements of AI: Introduction to AI | Library services | Sketch how a library could recommend books using patterns in anonymous borrowing records. |
| Ethics of AI | Museum curation | Decide when a museum should label restored photographs that contain AI-generated details. |
| Introduction to Generative AI | Event marketing | Draft three festival announcements from the same lineup and check each for invented details. |
| Fundamentals of AI | Customer support | Identify which questions a hotel chatbot could answer and which need a receptionist. |
| Intro to AI Ethics | Product research | Check whose opinions a review summarizer misses when it ignores short comments. |
| Introduction to Modern AI | Community organizing | Turn a messy list of volunteer tasks into a weekend schedule with an AI assistant. |
| AI concepts for developers and technology professionals | Oral history | Sketch a tool that transcribes interviews and highlights mentions of local landmarks. |
| Introduction to Large Language Models | Copy editing | Compare likely endings for a sentence before and after adding context. |
| ML Fairness | Accessibility | Compare captioning errors across accents using recordings of the same short passage. |
| Introduction to Artificial Intelligence with Python | Puzzle design | Write a Python solver that finds the shortest way through a maze. |

</details>

[↑ Back to the library](#-the-free-credential-index)

---

## 2. Machine Learning & Deep Learning

> [!TIP]
> 🌟 **Most Valuable Pick** · **[Intro to Machine Learning](https://www.kaggle.com/learn/intro-to-machine-learning)**
>
> Try Kaggle's three-hour course if you know a little Python. Make your first prediction, then use **Datasets, Generalization, and Overfitting** to see whether it holds up on new data.

| Provider | 🔗 Credential Name | Difficulty | Est. Time | Free Award |
| :--- | :--- | :---: | :---: | :--- |
| 🟦 Cognitive Class | [Machine Learning with Python](https://cognitiveclass.ai/courses/machine-learning-with-python) | 🟢 Beginner | 20h | [Badge](https://cognitiveclass.ai/badges/machine-learning-python) |
| 🟦 Cognitive Class | [Deep Learning Fundamentals](https://cognitiveclass.ai/courses/introduction-deep-learning) | 🟢 Beginner | 3h | Certificate |
| 🟦 Cognitive Class | [Machine Learning Basics](https://cognitiveclass.ai/learn/machine-learning-basics) | 🟢 Beginner | 6h 30m | Certificate |
| 🟦 Cognitive Class | [Machine Learning with R](https://cognitiveclass.ai/courses/machine-learning-r) | 🟢 Beginner | 3h | Certificate |
| 🎓 Kaggle | [Intro to Machine Learning](https://www.kaggle.com/learn/intro-to-machine-learning) | 🟢 Beginner | 3h | [Certificate](https://www.kaggle.com/learn-course-certificates) |
| 🟩 Microsoft Learn | [Introduction to machine learning operations (MLOps)](https://learn.microsoft.com/en-us/training/paths/introduction-machine-learn-operations/) | 🟢 Beginner | 1h 58m | [Trophy](https://learn.microsoft.com/en-us/training/support/faq) |
| 🟨 Google MLCC | [Linear Regression](https://developers.google.com/machine-learning/crash-course/linear-regression) | 🟡 Intermediate | 1h 20m | [Badge](https://developers.google.com/machine-learning/crash-course/linear-regression/test-your-knowledge) |
| 🟨 Google MLCC | [Logistic Regression](https://developers.google.com/machine-learning/crash-course/logistic-regression) | 🟡 Intermediate | 35m | [Badge](https://developers.google.com/machine-learning/crash-course/logistic-regression/test-your-knowledge) |
| 🟨 Google MLCC | [Classification](https://developers.google.com/machine-learning/crash-course/classification) | 🟡 Intermediate | 1h 10m | [Badge](https://developers.google.com/machine-learning/crash-course/classification/test-your-knowledge) |
| 🟨 Google MLCC | [Neural Networks](https://developers.google.com/machine-learning/crash-course/neural-networks) | 🟡 Intermediate | 1h 15m | [Badge](https://developers.google.com/machine-learning/crash-course/neural-networks/test-your-knowledge) |
| 🟨 Google MLCC | [Embeddings](https://developers.google.com/machine-learning/crash-course/embeddings) | 🟡 Intermediate | 45m | [Badge](https://developers.google.com/machine-learning/crash-course/embeddings/test-your-knowledge) |
| 🟨 Google MLCC | [Datasets, Generalization, and Overfitting](https://developers.google.com/machine-learning/crash-course/overfitting) | 🟡 Intermediate | 1h 45m | [Badge](https://developers.google.com/machine-learning/crash-course/overfitting/test-your-knowledge) |
| 🎓 Kaggle (Legacy) | [Intermediate Machine Learning](https://www.kaggle.com/learn/intermediate-machine-learning) | 🟡 Intermediate | 4h | [Certificate](https://www.kaggle.com/learn-course-certificates) |
| 🎓 Kaggle (Legacy) | [Machine Learning Explainability](https://www.kaggle.com/learn/machine-learning-explainability) | 🟡 Intermediate | 4h | [Certificate](https://www.kaggle.com/learn-course-certificates) |
| 🎓 Kaggle (Legacy) | [Intro to Game AI and Reinforcement Learning](https://www.kaggle.com/learn/intro-to-game-ai-and-reinforcement-learning) | 🟡 Intermediate | 4h | [Certificate](https://www.kaggle.com/learn-course-certificates) |
| 🟩 Microsoft Learn | [Create machine learning models](https://learn.microsoft.com/en-us/training/paths/create-machine-learn-models/) | 🟡 Intermediate | 6h 19m | [Trophy](https://learn.microsoft.com/en-us/training/support/faq) |
| 🟦 Cognitive Class | [Computer Vision Hands-on with PyTorch](https://cognitiveclass.ai/learn/computer-vision-hands-on-with-pytorch) | 🔴 Advanced | 7h 45m | Certificate |

> **Quick Hub Access** · [🟦 Cognitive Class](https://cognitiveclass.ai/courses) · [🟨 Google ML Crash Course](https://developers.google.com/machine-learning/crash-course) · [🎓 Kaggle](https://www.kaggle.com/learn) · [🟩 Microsoft Learn](https://learn.microsoft.com/en-us/training/browse/)

Each [Google Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course) module below has its own quiz badge. Start with linear regression if you know Python and basic algebra.

<details>
<summary>📚 <strong>Field guide</strong> · See where these 17 credentials can take you</summary>

| Credential | Field | How to use it |
| :--- | :--- | :--- |
| Machine Learning with Python | Bike sharing | Cluster bike stations by when riders pick up and return bikes. |
| Deep Learning Fundamentals | Wildlife monitoring | Explain how a convolutional network could spot deer in trail camera photos. |
| Machine Learning Basics | Botany | Train a classifier to identify iris species from petal and sepal measurements. |
| Machine Learning with R | Sports analytics | Use R to predict race finish times from runners’ halfway splits. |
| Intro to Machine Learning | Hospitality | Train a decision tree to estimate nightly room rates from hotel listings. |
| Introduction to machine learning operations (MLOps) | Demand forecasting | Track changes to a sales model so teammates can reproduce last month’s forecast. |
| Linear Regression | Print production | Estimate how much longer a print job takes for every hundred extra copies. |
| Logistic Regression | Event planning | Estimate the probability that a workshop sells out based on first-week registrations. |
| Classification | Email operations | Adjust a spam filter’s threshold and count how many genuine messages it blocks. |
| Neural Networks | Postal services | Train a neural network to recognize handwritten digits on sample envelopes. |
| Embeddings | Book discovery | Use embeddings to find novels with similar plots even when their blurbs share few words. |
| Datasets, Generalization, and Overfitting | Agriculture | Test whether a crop yield model trained on one farm works on another. |
| Intermediate Machine Learning | Used car sales | Compare ways to handle missing mileage when predicting used car prices. |
| Machine Learning Explainability | Delivery logistics | Find which inputs most influence a model’s delivery time estimates. |
| Intro to Game AI and Reinforcement Learning | Game design | Build a board game opponent and measure how often it beats random play. |
| Create machine learning models | Energy analytics | Compare two models for predicting a building’s electricity use from weather records. |
| Computer Vision Hands-on with PyTorch | Recycling | Train a PyTorch model to distinguish plastic bottles from aluminum cans in photos. |

</details>

[↑ Back to the library](#-the-free-credential-index)

---

## 3. Data Science & Big Data

> [!TIP]
> 🌟 **Most Valuable Pick** · **[Data Science Fundamentals](https://cognitiveclass.ai/learn/data-science)**
>
> Follow one question from start to finish. A bakery wants to know why it throws away bread on Fridays. What would you measure before you change how many loaves to bake?

| Provider | 🔗 Credential Name | Difficulty | Est. Time | Free Award |
| :--- | :--- | :---: | :---: | :--- |
| 🟦 Cognitive Class | [Data Science Fundamentals](https://cognitiveclass.ai/learn/data-science) | 🟢 Beginner | 30h | [Badge](https://cognitiveclass.ai/badges/data-science-foundations-graduate) |
| 🟦 Cognitive Class | [Data Science Tools](https://cognitiveclass.ai/courses/data-science-hands-open-source-tools-2) | 🟢 Beginner | 15h | [Badge](https://cognitiveclass.ai/badges/data-science-tools) |
| 🟦 Cognitive Class | [Big Data 101](https://cognitiveclass.ai/courses/what-is-big-data) | 🟢 Beginner | 3h | [Badge](https://cognitiveclass.ai/badges/big-data-foundations) |
| 🟦 Cognitive Class | [Hadoop 101](https://cognitiveclass.ai/courses/introduction-to-hadoop) | 🟢 Beginner | 20h | Certificate |
| 🟦 Cognitive Class | [Text Analytics 101](https://cognitiveclass.ai/courses/text-analytics-101) | 🟢 Beginner | 3h | Certificate |
| 🟦 Cognitive Class | [Data Science 101](https://cognitiveclass.ai/courses/data-science-101) | 🟢 Beginner | 11h | Certificate |
| 🟦 Cognitive Class | [Data Science Methodology](https://cognitiveclass.ai/courses/data-science-methodology-2) | 🟢 Beginner | 4h | [Badge](https://cognitiveclass.ai/badges/data-science-methodologies) |
| 🔴 Cisco | [Introduction to Data Science](https://www.netacad.com/courses/introduction-data-science?courseLang=en-US) | 🟢 Beginner | 6h | [Badge](https://www.credly.com/org/cisco/badge/introduction-to-data-science) |
| 🟣 Harvard CS50 | [Introduction to Programming with R](https://cs50.harvard.edu/r/) | 🟢 Beginner | 7 wk | [Certificate](https://cs50.harvard.edu/r/certificate/) |
| 🟨 Google MLCC | [Working with Numerical Data](https://developers.google.com/machine-learning/crash-course/numerical-data) | 🟡 Intermediate | 1h 25m | [Badge](https://developers.google.com/machine-learning/crash-course/numerical-data/test-your-knowledge) |
| 🟨 Google MLCC | [Working with Categorical Data](https://developers.google.com/machine-learning/crash-course/categorical-data) | 🟡 Intermediate | 50m | [Badge](https://developers.google.com/machine-learning/crash-course/categorical-data/test-your-knowledge) |
| 🟦 Cognitive Class | [Spark Fundamentals I](https://cognitiveclass.ai/courses/what-is-spark) | 🟡 Intermediate | 4h | [Badge](https://cognitiveclass.ai/badges/spark) |
| 🎓 Kaggle (Legacy) | [Feature Engineering](https://www.kaggle.com/learn/feature-engineering) | 🟡 Intermediate | 5h | [Certificate](https://www.kaggle.com/learn-course-certificates) |
| 🎓 Kaggle (Legacy) | [Time Series](https://www.kaggle.com/learn/time-series) | 🟡 Intermediate | 5h | [Certificate](https://www.kaggle.com/learn-course-certificates) |
| 🎓 Kaggle (Legacy) | [Geospatial Analysis](https://www.kaggle.com/learn/geospatial-analysis) | 🟡 Intermediate | 4h | [Certificate](https://www.kaggle.com/learn-course-certificates) |
| 🔴 Cisco | [Data Science Essentials with Python](https://www.netacad.com/courses/data-science-essentials-with-python?courseLang=en-US) | 🟡 Intermediate | 40h | [Badge](https://www.credly.com/org/cisco/badge/data-science-essentials-with-python) |
| 🟩 Microsoft Learn | [Get started with data engineering on Azure](https://learn.microsoft.com/en-us/training/paths/get-started-data-engineering/) | 🟡 Intermediate | 56m | [Trophy](https://learn.microsoft.com/en-us/training/support/faq) |

> **Quick Hub Access** · [🔴 Cisco Networking Academy](https://www.netacad.com/catalogs/learn) · [🟦 Cognitive Class](https://cognitiveclass.ai/courses) · [🟨 Google ML Crash Course](https://developers.google.com/machine-learning/crash-course) · [🟣 CS50](https://cs50.harvard.edu/) · [🎓 Kaggle](https://www.kaggle.com/learn) · [🟩 Microsoft Learn](https://learn.microsoft.com/en-us/training/browse/)

The 30 hours for Data Science Fundamentals include Data Science 101, Data Science Methodology, and Data Science Tools. Each also has its own award.

<details>
<summary>📚 <strong>Field guide</strong> · See where these 17 credentials can take you</summary>

| Credential | Field | How to use it |
| :--- | :--- | :--- |
| Data Science Fundamentals | Parks management | Investigate whether rainy weekends change how many people visit a local park. |
| Data Science Tools | Open science | Create a notebook that lets other birders reproduce your monthly sighting counts. |
| Big Data 101 | Streaming media | Estimate how much viewing data a streaming service collects during a live concert. |
| Hadoop 101 | Digital archives | Use Hadoop to count place names across a collection of digitized newspapers. |
| Text Analytics 101 | Arts journalism | Extract venue names and performance dates from local concert listings. |
| Data Science 101 | Food service | List the data a bakery needs to investigate why bread goes unsold. |
| Data Science Methodology | Visitor research | Design a study to test whether later museum hours attract more first-time visitors. |
| Introduction to Data Science | Community recreation | Compare class attendance by time slot to find gaps in the weekly schedule. |
| Introduction to Programming with R | Marine biology | Write an R function that summarizes tide pool species counts by survey site. |
| Working with Numerical Data | Environmental monitoring | Flag unusual rainfall readings and put every station’s measurements in the same units. |
| Working with Categorical Data | Apparel retail | Encode clothing sizes in order and give each fabric type its own indicator. |
| Spark Fundamentals I | Transportation | Use Spark to find the busiest pickup hour in each taxi zone. |
| Feature Engineering | Restaurant operations | Test whether days between booking and arrival help predict missed reservations. |
| Time Series | Theater management | Forecast next weekend’s ticket sales using past sales and seasonal patterns. |
| Geospatial Analysis | Urban planning | Map which neighborhoods lack a public playground within a kilometer. |
| Data Science Essentials with Python | Sports reporting | Use Python to compare home and away scoring averages for each team. |
| Get started with data engineering on Azure | Data engineering | Sketch a storage layout that separates inventory files by warehouse and date. |

</details>

[↑ Back to the library](#-the-free-credential-index)

---

## 4. Data Analytics & Visualization

> [!TIP]
> 🌟 **Most Valuable Picks** · **[CS50 SQL](https://cs50.harvard.edu/sql/) and [Power BI](https://learn.microsoft.com/en-us/training/paths/prepare-visualize-data-power-bi/)**
>
> Which products sell out before lunch? Join the sales and inventory tables in **SQL**, then use **Power BI** to show the shop owner when to restock.

| Provider | 🔗 Credential Name | Difficulty | Est. Time | Free Award |
| :--- | :--- | :---: | :---: | :--- |
| 🟦 Cognitive Class | [Data Visualization with Python](https://cognitiveclass.ai/courses/data-visualization-python) | 🟢 Beginner | 10h | [Badge](https://cognitiveclass.ai/badges/data-visualization-using-python) |
| 🟦 Cognitive Class | [SQL and Relational Databases 101](https://cognitiveclass.ai/courses/learn-sql-relational-databases) | 🟢 Beginner | 5h | Certificate |
| 🟦 Cognitive Class | [Data Analysis with Python](https://cognitiveclass.ai/courses/data-analysis-python) | 🟢 Beginner | 15h | [Badge](https://cognitiveclass.ai/badges/data-analysis-with-python) |
| 🎓 Kaggle | [Pandas](https://www.kaggle.com/learn/pandas) | 🟢 Beginner | 4h | [Certificate](https://www.kaggle.com/learn-course-certificates) |
| 🎓 Kaggle (Legacy) | [Data Visualization](https://www.kaggle.com/learn/data-visualization) | 🟢 Beginner | 4h | [Certificate](https://www.kaggle.com/learn-course-certificates) |
| 🎓 Kaggle (Legacy) | [Intro to SQL](https://www.kaggle.com/learn/intro-to-sql) | 🟢 Beginner | 3h | [Certificate](https://www.kaggle.com/learn-course-certificates) |
| 🔴 Cisco | [Data Analytics Essentials](https://www.netacad.com/courses/data-analytics-essentials?courseLang=en-US) | 🟢 Beginner | 30h | [Badge](https://www.credly.com/org/cisco/badge/data-analytics-essentials) |
| 🟣 Harvard CS50 | [Introduction to Databases with SQL](https://cs50.harvard.edu/sql/) | 🟢 Beginner | 7 wk | [Certificate](https://cs50.harvard.edu/sql/certificate/) |
| 🟩 Microsoft Learn | [Prepare and visualize data with Microsoft Power BI](https://learn.microsoft.com/en-us/training/paths/prepare-visualize-data-power-bi/) | 🟢 Beginner | 8h 12m | [Trophy](https://learn.microsoft.com/en-us/training/support/faq) |
| 🟨 Google Skillshop | [Google Analytics Certification](https://skillshop.docebosaas.com/learn/courses/14810/google-analytics-certification) | 🟡 Intermediate | — | [Certification](https://support.google.com/analytics/answer/15068052?hl=en) |
| 🎓 Kaggle (Legacy) | [Advanced SQL](https://www.kaggle.com/learn/advanced-sql) | 🟡 Intermediate | 4h | [Certificate](https://www.kaggle.com/learn-course-certificates) |
| 🎓 Kaggle (Legacy) | [Data Cleaning](https://www.kaggle.com/learn/data-cleaning) | 🟡 Intermediate | 4h | [Certificate](https://www.kaggle.com/learn-course-certificates) |
| 🟩 Microsoft Learn | [Get started with Microsoft data analytics](https://learn.microsoft.com/en-us/training/paths/data-analytics-microsoft/) | 🟡 Intermediate | 1h 28m | [Trophy](https://learn.microsoft.com/en-us/training/support/faq) |

> **Quick Hub Access** · [🔴 Cisco Networking Academy](https://www.netacad.com/catalogs/learn) · [🟦 Cognitive Class](https://cognitiveclass.ai/courses) · [🟨 Skillshop](https://skillshop.withgoogle.com/) · [🟣 CS50](https://cs50.harvard.edu/) · [🎓 Kaggle](https://www.kaggle.com/learn) · [🟩 Microsoft Learn](https://learn.microsoft.com/en-us/training/browse/)

For Google Analytics, sign in to Skillshop and pass the [certification assessment](https://support.google.com/analytics/answer/15068052?hl=en). The prep courses are optional.

<details>
<summary>📚 <strong>Field guide</strong> · See where these 13 credentials can take you</summary>

| Credential | Field | How to use it |
| :--- | :--- | :--- |
| Data Visualization with Python | Public transit | Plot bus arrival delays by route and hour in a Python heatmap. |
| SQL and Relational Databases 101 | Equipment rental | Join rental and inventory tables to find which tools never leave the shop. |
| Data Analysis with Python | Automotive research | Use Python to explore how vehicle weight relates to fuel consumption. |
| Pandas | Publishing | Merge book sales spreadsheets in pandas and total copies sold by imprint. |
| Data Visualization | Travel planning | Chart the wettest months across several cities to help travelers pick dates. |
| Intro to SQL | Music programming | Query a radio station’s playlists to find its most frequently repeated songs. |
| Data Analytics Essentials | Nonprofit operations | Compare volunteer signups with actual turnout to spot shifts with frequent absences. |
| Introduction to Databases with SQL | Costume design | Build a database that tracks which costumes each production borrowed and returned. |
| Prepare and visualize data with Microsoft Power BI | Retail analytics | Build a Power BI report showing which products sell out fastest at each store. |
| Google Analytics Certification | Digital marketing | Find which campaign brings the most visitors who complete a newsletter signup. |
| Advanced SQL | Inventory management | Use a SQL window function to calculate running stock levels after each transaction. |
| Data Cleaning | Local history | Standardize dates and street names before combining two decades of town records. |
| Get started with Microsoft data analytics | Sales operations | Create a Power BI dashboard comparing monthly orders against targets for each region. |

</details>

[↑ Back to the library](#-the-free-credential-index)

---

## 5. Programming & Software Development

> [!TIP]
> 🌟 **Most Valuable Pick** · **[Harvard's CS50x](https://cs50.harvard.edu/x/)**
>
> Want to understand what happens between clicking a button and seeing a result? Start with **Introduction to Computer Science**. If you want to automate a weekly report, go straight to **Introduction to Programming with Python**.

| Provider | 🔗 Credential Name | Difficulty | Est. Time | Free Award |
| :--- | :--- | :---: | :---: | :--- |
| 🟦 Cognitive Class | [Python for Data Science](https://cognitiveclass.ai/courses/python-for-data-science) | 🟢 Beginner | 18h | [Badge](https://cognitiveclass.ai/badges/python-data-science) |
| 🟦 Cognitive Class | [Reactive Architecture: Introduction to Reactive Systems](https://cognitiveclass.ai/courses/reactive-architecture-introduction) | 🟢 Beginner | 5h | Certificate |
| 🟦 Cognitive Class | [Introduction to Open Source](https://cognitiveclass.ai/courses/introduction-to-open-source) | 🟢 Beginner | 4h | Certificate |
| 🎓 Kaggle | [Python](https://www.kaggle.com/learn/python) | 🟢 Beginner | 5h | [Certificate](https://www.kaggle.com/learn-course-certificates) |
| 🎓 Kaggle | [Intro to Programming](https://www.kaggle.com/learn/intro-to-programming) | 🟢 Beginner | 5h | [Certificate](https://www.kaggle.com/learn-course-certificates) |
| 🔴 Cisco | [Python Essentials 1](https://www.netacad.com/courses/python-essentials-1?courseLang=en-US) | 🟢 Beginner | 30h | [Badge](https://www.credly.com/org/cisco/badge/python-essentials-1.1) |
| 🔴 Cisco | [C++ Essentials 1](https://www.netacad.com/courses/c-plus-plus-essentials-1?courseLang=en-US) | 🟢 Beginner | 42h | [Badge](https://www.credly.com/org/cisco/badge/c-essentials-1) |
| 🟣 Harvard CS50 | [Introduction to Programming with Scratch](https://cs50.harvard.edu/scratch/) | 🟢 Beginner | 9 wk | [Certificate](https://cs50.harvard.edu/scratch/certificate/) |
| 🟣 Harvard CS50 | [Introduction to Programming with Python](https://cs50.harvard.edu/python/) | 🟢 Beginner | 10 wk | [Certificate](https://cs50.harvard.edu/python/certificate/) |
| 🟣 Harvard CS50 | [Introduction to Computer Science](https://cs50.harvard.edu/x/) | 🟢 Beginner | 11 wk | [Certificate](https://cs50.harvard.edu/x/certificate/) |
| 💠 freeCodeCamp | [Python Programming Fundamentals](https://www.freecodecamp.org/learn/python-programming-fundamentals) | 🟢 Beginner | — | [Certification](https://www.freecodecamp.org/news/christmas-presents-from-the-freecodecamp-community-to-help-you-crush-it-in-2027/) |
| 💠 freeCodeCamp + 🟩 Microsoft | [Foundational C# with Microsoft](https://www.freecodecamp.org/learn/foundational-c-sharp-with-microsoft) | 🟢 Beginner | 35h | [Certification](https://www.freecodecamp.org/news/free-microsoft-c-sharp-certification) |
| 🟩 Microsoft Learn | [Introduction to Git](https://learn.microsoft.com/en-us/training/modules/intro-to-git/) | 🟢 Beginner | 1h 26m | [Badge](https://learn.microsoft.com/en-us/training/support/faq) |
| 🟣 Harvard CS50 | [Computer Science for Business](https://cs50.harvard.edu/business/) | 🟢 Beginner | 9 wk | [Certificate](https://cs50.harvard.edu/business/certificate/) |
| 🟣 Harvard CS50 | [Computer Science for Lawyers](https://cs50.harvard.edu/law/) | 🟢 Beginner | 10 wk | [Certificate](https://cs50.harvard.edu/law/certificate/) |
| 🔘 Helsinki | [Full Stack Open: TypeScript](https://courses.mooc.fi/org/uh-cs/courses/full-stack-open-typescript) | 🟡 Intermediate | — | [Certificate](https://fullstackopen.com/en/part0/general_info/) |
| 🔴 Cisco | [Python Essentials 2](https://www.netacad.com/courses/python-essentials-2?courseLang=en-US) | 🟡 Intermediate | 40h | [Badge](https://www.credly.com/org/cisco/badge/python-essentials-2) |
| 💠 freeCodeCamp | [Data Structures and Algorithms with Python](https://www.freecodecamp.org/learn/algorithms-and-data-structures) | 🟡 Intermediate | — | [Certification](https://www.freecodecamp.org/news/christmas-presents-from-the-freecodecamp-community-to-help-you-crush-it-in-2027/) |

> **Quick Hub Access** · [🔴 Cisco Networking Academy](https://www.netacad.com/catalogs/learn) · [🟦 Cognitive Class](https://cognitiveclass.ai/courses) · [💠 freeCodeCamp](https://www.freecodecamp.org/learn) · [🟣 CS50](https://cs50.harvard.edu/) · [🎓 Kaggle](https://www.kaggle.com/learn) · [🔘 Helsinki](https://www.mooc.fi/en/)

For C#, [complete six Microsoft Learn paths and pass the freeCodeCamp exam](https://www.freecodecamp.org/news/free-microsoft-c-sharp-certification).

<details>
<summary>📚 <strong>Field guide</strong> · See where these 18 credentials can take you</summary>

| Credential | Field | How to use it |
| :--- | :--- | :--- |
| Python for Data Science | Library services | Use Python to find which genres had the most checkouts last summer. |
| Reactive Architecture: Introduction to Reactive Systems | Ticketing systems | Sketch how a ticketing site could queue requests when a concert goes on sale. |
| Introduction to Open Source | Open source maintenance | Write a sample issue that helps a volunteer reproduce a documentation error. |
| Python | Food service | Write a Python function that scales a recipe to the number of guests. |
| Intro to Programming | Book retail | Calculate how many full display tables you can stock with a shipment of books. |
| Python Essentials 1 | Theater production | Write a loop that prints a numbered prop checklist for each scene. |
| C++ Essentials 1 | Recreation management | Build a console program that tallies laps and reports each swimmer’s total. |
| Introduction to Programming with Scratch | Museum education | Animate a Scratch exhibit where visitors click a fossil to reveal its story. |
| Introduction to Programming with Python | Audio production | Write and test a Python script that sorts recording filenames by session date. |
| Introduction to Computer Science | Community recreation | Build a searchable catalog so a game club can find games by player count. |
| Python Programming Fundamentals | Event operations | Group a list of workshop signups by session and count the occupied seats. |
| Foundational C# with Microsoft | Equipment rental | Build a console tool that flags overdue rentals from a set of sample records. |
| Introduction to Git | Document editing | Compare two versions of a handbook and restore one deleted paragraph with Git. |
| Computer Science for Business | Product management | Compare the costs of building a reservation system and licensing an existing one. |
| Computer Science for Lawyers | Legal technology | Use SQL to find duplicate documents in a fictional case archive. |
| Full Stack Open: TypeScript | Publishing software | Define TypeScript types that catch missing bylines before an article reaches the editor. |
| Python Essentials 2 | Photography | Write a script that reads a shot list and flags rows with missing filenames. |
| Data Structures and Algorithms with Python | Transit planning | Represent bus stops as a graph and find the route with the fewest stops. |

</details>

[↑ Back to the library](#-the-free-credential-index)

---

## 6. Web Development (Front-end & Back-end)

> [!TIP]
> 🌟 **Most Valuable Pick** · **[Full Stack Open](https://fullstackopen.com/en/)**
>
> Comfortable with JavaScript? Build a small service with React and a backend. Starting from scratch? Take **HTML Essentials → CSS Essentials → JavaScript Essentials 1** first.

| Provider | 🔗 Credential Name | Difficulty | Est. Time | Free Award |
| :--- | :--- | :---: | :---: | :--- |
| 🔴 Cisco | [HTML Essentials](https://www.netacad.com/courses/html-essentials?courseLang=en-US) | 🟢 Beginner | 30h | [Badge](https://www.credly.com/org/cisco/badge/html-essentials) |
| 🔴 Cisco | [CSS Essentials](https://www.netacad.com/courses/css-essentials?courseLang=en-US) | 🟢 Beginner | 30h | [Badge](https://www.credly.com/org/cisco/badge/css-essentials) |
| 🔴 Cisco | [JavaScript Essentials 1](https://www.netacad.com/courses/javascript-essentials-1?courseLang=en-US) | 🟢 Beginner | 40h | [Badge](https://www.credly.com/org/cisco/badge/javascript-essentials-1) |
| 💠 freeCodeCamp | [Web Design with HTML, CSS, and JavaScript](https://www.freecodecamp.org/learn/html-css-javascript) | 🟢 Beginner | — | [Certification](https://www.freecodecamp.org/news/christmas-presents-from-the-freecodecamp-community-to-help-you-crush-it-in-2027/) |
| 🟩 Microsoft Learn | [Build web apps with Blazor](https://learn.microsoft.com/en-us/training/paths/build-web-apps-with-blazor/) | 🟢 Beginner | 4h 22m | [Trophy](https://learn.microsoft.com/en-us/training/support/faq) |
| 🟩 Microsoft Learn | [Build web apps with ASP.NET Core for beginners](https://learn.microsoft.com/en-us/training/paths/aspnet-core-web-app/) | 🟢 Beginner | 3h | [Trophy](https://learn.microsoft.com/en-us/training/support/faq) |
| 🟩 Microsoft Learn | [Learn the basics of web accessibility](https://learn.microsoft.com/en-us/training/modules/web-development-101-accessibility/) | 🟢 Beginner | 15m | [Badge](https://learn.microsoft.com/en-us/training/support/faq) |
| 🔘 Helsinki | [Full Stack Open](https://fullstackopen.com/en/) | 🟡 Intermediate | — | [Certificate](https://fullstackopen.com/en/part0/general_info/) |
| 🔘 Helsinki | [Full Stack Open: GraphQL](https://courses.mooc.fi/org/uh-cs/courses/full-stack-open-graphql) | 🟡 Intermediate | — | [Certificate](https://fullstackopen.com/en/part0/general_info/) |
| 🔘 Helsinki | [Full Stack Open: Relational databases](https://courses.mooc.fi/org/uh-cs/courses/full-stack-open-relational-databases) | 🟡 Intermediate | — | [Certificate](https://fullstackopen.com/en/part0/general_info/) |
| 🔴 Cisco | [JavaScript Essentials 2](https://www.netacad.com/courses/javascript-essentials-2?courseLang=en-US) | 🟡 Intermediate | 50h | [Badge](https://www.credly.com/org/cisco/badge/javascript-essentials-2) |
| 🟣 Harvard CS50 | [Web Programming with Python and JavaScript](https://cs50.harvard.edu/web/) | 🟡 Intermediate | 9 wk | [Certificate](https://cs50.harvard.edu/web/certificate/) |
| 💠 freeCodeCamp | [Front-End Development Libraries](https://www.freecodecamp.org/learn/front-end-development-libraries-v9) | 🟡 Intermediate | — | [Certification](https://www.freecodecamp.org/news/christmas-presents-from-the-freecodecamp-community-to-help-you-crush-it-in-2027/) |
| 💠 freeCodeCamp | [Relational Databases](https://www.freecodecamp.org/learn/relational-databases-v9) | 🟡 Intermediate | — | [Certification](https://www.freecodecamp.org/news/christmas-presents-from-the-freecodecamp-community-to-help-you-crush-it-in-2027/) |
| 💠 freeCodeCamp | [Back-End Development and APIs](https://www.freecodecamp.org/learn/back-end-development-and-apis-v9) | 🔴 Advanced | — | [Certification](https://www.freecodecamp.org/news/christmas-presents-from-the-freecodecamp-community-to-help-you-crush-it-in-2027/) |

> **Quick Hub Access** · [🔴 Cisco Networking Academy](https://www.netacad.com/catalogs/learn) · [💠 freeCodeCamp](https://www.freecodecamp.org/learn) · [🟣 CS50](https://cs50.harvard.edu/) · [🟩 Microsoft Learn](https://learn.microsoft.com/en-us/training/browse/) · [🔘 Helsinki](https://www.mooc.fi/en/)

Choose a [current freeCodeCamp exam](https://www.freecodecamp.org/news/christmas-presents-from-the-freecodecamp-community-to-help-you-crush-it-in-2027/) when you are ready. You can register for one exam every 30 days. For [Full Stack Open](https://fullstackopen.com/en/part0/general_info/), submit exercises to earn the certificate without taking the university exam.

<details>
<summary>📚 <strong>Field guide</strong> · See where these 15 credentials can take you</summary>

| Credential | Field | How to use it |
| :--- | :--- | :--- |
| HTML Essentials | Community publishing | Mark up a neighborhood newsletter with headings, article links and descriptive image captions. |
| CSS Essentials | Restaurant marketing | Style a menu so dish names and prices stay aligned on narrow screens. |
| JavaScript Essentials 1 | Sports administration | Write a JavaScript function that awards league points for wins, losses and draws. |
| Web Design with HTML, CSS, and JavaScript | Festival production | Build a festival schedule that lets visitors filter performances by stage. |
| Build web apps with Blazor | Volunteer coordination | Build a Blazor signup page that updates available shifts as volunteers select them. |
| Build web apps with ASP.NET Core for beginners | Facilities management | Create a web form for logging room repairs and displaying outstanding requests. |
| Learn the basics of web accessibility | Public services | Check a library website for unclear link text and missing image descriptions. |
| Full Stack Open | Community gardening | Build a garden plot directory where members can update what they planted. |
| Full Stack Open: GraphQL | Arts publishing | Write a GraphQL query that returns an exhibition title and its participating artists. |
| Full Stack Open: Relational databases | Film programming | Model films, venues and screenings so one film can play at several locations. |
| JavaScript Essentials 2 | Media production | Use JavaScript promises to load several caption files and report any missing ones. |
| Web Programming with Python and JavaScript | Community education | Build a class registration site where learners can join or leave a waiting list. |
| Front-End Development Libraries | Radio production | Create a React playlist editor where a producer can rearrange songs before airtime. |
| Relational Databases | Collection management | Query a sample collection database to find objects scheduled for two exhibitions at once. |
| Back-End Development and APIs | Community information | Create an API that returns a neighborhood market’s hours and address by name. |

</details>

[↑ Back to the library](#-the-free-credential-index)

---

## 7. Cloud Computing (Azure, AWS, Google Cloud)

> [!TIP]
> 🌟 **Most Valuable Pick** · **[Getting Started with Storage](https://awseducate.instructure.com/courses/815)**
>
> Imagine running a photo archive. **Getting Started with Storage** helps you decide where to keep originals. Follow it with **Getting Started with Compute** to plan how you'll generate thumbnails.

| Provider | 🔗 Credential Name | Difficulty | Est. Time | Free Award |
| :--- | :--- | :---: | :---: | :--- |
| 🟨 Google Skills | [Digital Transformation with Google Cloud](https://www.skills.google/course_templates/266) | 🟢 Beginner | 1h 15m | [Badge](https://cloud.google.com/blog/topics/training-certifications/no-cost-google-cloud-skills-boost-for-summer-2023) |
| 🟦 Cognitive Class | [Introduction to Cloud](https://cognitiveclass.ai/courses/introduction-to-cloud) | 🟢 Beginner | 6h | Certificate |
| 🟦 Cognitive Class | [Building Cloud Native and Multicloud Applications](https://cognitiveclass.ai/courses/building_cloud_native_and_multicloud_applications) | 🟢 Beginner | 10h | [Badge](https://cognitiveclass.ai/badges/building-cloud-native-and-multicloud-applications) |
| 🟧 AWS Educate | [Getting Started with Storage](https://awseducate.instructure.com/courses/815) | 🟢 Beginner | — | [Badge](https://www.credly.com/org/amazon-web-services/badge/aws-educate-getting-started-with-storage-training-b) |
| 🟧 AWS Educate | [Getting Started with Compute](https://awseducate.instructure.com/courses/817) | 🟢 Beginner | — | [Badge](https://www.credly.com/org/amazon-web-services/badge/aws-educate-getting-started-with-compute-training-b) |
| 🟧 AWS Educate | [Getting Started with Networking](https://awseducate.instructure.com/courses/866) | 🟢 Beginner | — | [Badge](https://www.credly.com/org/amazon-web-services/badge/aws-educate-getting-started-with-networking-trainin) |
| 🟧 AWS Educate | [Getting Started with Databases](https://awseducate.instructure.com/courses/887) | 🟢 Beginner | — | [Badge](https://www.credly.com/org/amazon-web-services/badge/aws-educate-getting-started-with-databases-training) |
| 🟩 Microsoft Learn | [Describe cloud concepts](https://learn.microsoft.com/en-us/training/paths/microsoft-azure-fundamentals-describe-cloud-concepts/) | 🟢 Beginner | 56m | [Trophy](https://learn.microsoft.com/en-us/training/support/faq) |
| 🟩 Microsoft Learn | [Describe Azure architecture and services](https://learn.microsoft.com/en-us/training/paths/azure-fundamentals-describe-azure-architecture-services/) | 🟢 Beginner | 2h 48m | [Trophy](https://learn.microsoft.com/en-us/training/support/faq) |
| 🟩 Microsoft Learn | [Describe Azure management and governance](https://learn.microsoft.com/en-us/training/paths/describe-azure-management-governance/) | 🟢 Beginner | 1h 21m | [Trophy](https://learn.microsoft.com/en-us/training/support/faq) |
| 🟦 Cognitive Class | [Introduction to Containers, Kubernetes, and OpenShift](https://cognitiveclass.ai/courses/kubernetes-course) | 🟡 Intermediate | 18h | [Badge](https://cognitiveclass.ai/badges/getting-started-with-containers-on-ibm-cloud) |
| 🟩 Microsoft Learn | [Active Directory Domain Services](https://learn.microsoft.com/en-us/training/paths/active-directory-domain-services/) | 🟡 Intermediate | 4h 35m | [Trophy](https://learn.microsoft.com/en-us/training/support/faq) |

> **Quick Hub Access** · [🟧 AWS Educate](https://aws.amazon.com/education/awseducate/) · [🟦 Cognitive Class](https://cognitiveclass.ai/courses) · [🟨 Google Skills](https://www.skills.google/catalog) · [🟩 Microsoft Learn](https://learn.microsoft.com/en-us/training/browse/)

[Create a free AWS Educate account](https://aws.amazon.com/education/awseducate/) before opening the AWS courses. Each badge requires its own assessment. Azure paths award Learn trophies. The AZ-900 exam is separate. [Live Azure exercises](https://learn.microsoft.com/en-us/training/support/faq) can require a subscription and incur charges.

<details>
<summary>📚 <strong>Field guide</strong> · See where these 12 credentials can take you</summary>

| Credential | Field | How to use it |
| :--- | :--- | :--- |
| Digital Transformation with Google Cloud | Retail operations | Outline how shared stock data could help two shops coordinate customer pickups. |
| Introduction to Cloud | Arts administration | Compare cloud service models for a small gallery that needs a shared catalog. |
| Building Cloud Native and Multicloud Applications | Web development | Package a small web service and document how to run it across cloud platforms. |
| Getting Started with Storage | Digital archiving | Choose storage classes for a photo collection with working copies and seldom requested originals. |
| Getting Started with Compute | Animation production | Compare compute options for rendering a batch of animation frames overnight. |
| Getting Started with Networking | Network administration | Draw a network diagram showing how visitors reach a public events website. |
| Getting Started with Databases | Book distribution | Choose a database for tracking books, shipments and the stores receiving them. |
| Describe cloud concepts | Business operations | Make a responsibility chart for a team considering a hosted scheduling app. |
| Describe Azure architecture and services | Exhibition technology | Diagram the Azure services needed to host an online exhibit and store its images. |
| Describe Azure management and governance | IT administration | Draft an Azure tagging policy that links shared resources to the teams managing them. |
| Introduction to Containers, Kubernetes, and OpenShift | Software operations | Containerize a small catalog service and describe how Kubernetes would replace a failed instance. |
| Active Directory Domain Services | School IT | Design directory groups that give faculty and library staff access to their shared folders. |

</details>

[↑ Back to the library](#-the-free-credential-index)

---

## 8. Cybersecurity & Ethical Hacking

> [!TIP]
> 🌟 **Most Valuable Pick** · **[Cisco's Introduction to Cybersecurity](https://www.netacad.com/courses/introduction-to-cybersecurity?courseLang=en-US)**
>
> Start with the mistakes that put everyday accounts at risk. Then pick **Endpoint Security** for devices or **Network Defense** for the connections between them.

| Provider | 🔗 Credential Name | Difficulty | Est. Time | Free Award |
| :--- | :--- | :---: | :---: | :--- |
| 🔴 Cisco | [Introduction to Cybersecurity](https://www.netacad.com/courses/introduction-to-cybersecurity?courseLang=en-US) | 🟢 Beginner | 6h | [Badge](https://www.credly.com/org/cisco/badge/introduction-to-cybersecurity) |
| 🔴 Cisco | [Endpoint Security](https://www.netacad.com/courses/endpoint-security?courseLang=en-US) | 🟢 Beginner | 27h | [Badge](https://www.credly.com/org/cisco/badge/endpoint-security) |
| 🔴 Cisco | [Network Defense](https://www.netacad.com/courses/network-defense?courseLang=en-US) | 🟢 Beginner | 27h | [Badge](https://www.credly.com/org/cisco/badge/network-defense) |
| 🔴 Cisco | [Cyber Threat Management](https://www.netacad.com/courses/cyber-threat-management?courseLang=en-US) | 🟢 Beginner | 16h | [Badge](https://www.credly.com/org/cisco/badge/cyber-threat-management) |
| 🔘 Fortinet | [Cybersecurity and Cloud Fundamentals](https://training.fortinet.com/local/staticpage/view.php?page=library_cybersecurity-and-cloud-fundamentals) | 🟢 Beginner | 11h | [NSE 1 badge](https://training.fortinet.com/local/staticpage/view.php?page=nse_1) |
| 🔘 Fortinet | [Introduction to Next Generation Firewall](https://training.fortinet.com/local/staticpage/view.php?page=library_introduction-to-next-generation-firewall) | 🟢 Beginner | 2h | [NSE 2 badge](https://training.fortinet.com/local/staticpage/view.php?page=nse_2) |
| 🟣 Harvard CS50 | [Introduction to Cybersecurity](https://cs50.harvard.edu/cybersecurity/) | 🟢 Beginner | 5 wk | [Certificate](https://cs50.harvard.edu/cybersecurity/certificate/) |
| 🟩 Microsoft Learn | [Introduction to security, compliance, and identity concepts](https://learn.microsoft.com/en-us/training/paths/describe-concepts-of-security-compliance-identity/) | 🟢 Beginner | 1h 37m | [Trophy](https://learn.microsoft.com/en-us/training/support/faq) |
| 🟩 Microsoft Learn | [Introduction to Microsoft security solutions](https://learn.microsoft.com/en-us/training/paths/describe-capabilities-of-microsoft-security-solutions/) | 🟢 Beginner | 3h 49m | [Trophy](https://learn.microsoft.com/en-us/training/support/faq) |
| 🔴 Cisco | [Ethical Hacker](https://www.netacad.com/courses/ethical-hacker?courseLang=en-US) | 🟡 Intermediate | 70h | [Badge](https://www.credly.com/org/cisco/badge/ethical-hacker) |
| 🔘 Fortinet | [FortiGate Operator](https://training.fortinet.com/local/staticpage/view.php?page=library_fortigate-operator) | 🟡 Intermediate | 8h | [NSE 3 badge](https://training.fortinet.com/local/staticpage/view.php?page=nse_3) |
| 🟦 Cognitive Class | [Data Privacy Fundamentals](https://cognitiveclass.ai/courses/data-privacy) | 🔴 Advanced | 3h | Certificate |

> **Quick Hub Access** · [🔴 Cisco Networking Academy](https://www.netacad.com/catalogs/learn) · [🟦 Cognitive Class](https://cognitiveclass.ai/courses) · [🔘 Fortinet](https://training.fortinet.com/) · [🟣 CS50](https://cs50.harvard.edu/) · [🟩 Microsoft Learn](https://learn.microsoft.com/en-us/training/browse/)

For [Fortinet NSE 1, 2, and 3](https://helpdesk.training.fortinet.com/support/solutions/articles/73000524101-are-all-courses-available-online-), pass the online exam included in each free course. Each certification lasts two years.

<details>
<summary>📚 <strong>Field guide</strong> · See where these 12 credentials can take you</summary>

| Credential | Field | How to use it |
| :--- | :--- | :--- |
| Introduction to Cybersecurity (Cisco) | Office administration | Make a pocket guide for spotting and reporting suspicious invoice emails. |
| Endpoint Security | Library services | Create a security checklist for laptops that patrons can borrow. |
| Network Defense | Hospitality | Sketch a network that keeps hotel guests separate from front desk computers. |
| Cyber Threat Management | Incident response | Use sample alerts to reconstruct a timeline for a suspicious account login. |
| Cybersecurity and Cloud Fundamentals | Photography | Decide who can view, edit, or share a studio’s cloud photo albums. |
| Introduction to Next Generation Firewall | School IT | Draft a firewall policy that allows classroom video calls but blocks file sharing. |
| Introduction to Cybersecurity (Harvard CS50) | Community organizing | Plan how club officers can recover a shared account when the treasurer leaves. |
| Introduction to security, compliance, and identity concepts | Volunteer coordination | Match each volunteer role to the files it needs for an event. |
| Introduction to Microsoft security solutions | Security operations | Explain how Microsoft Sentinel could group related alerts into one incident. |
| Ethical Hacker | Security consulting | Turn a fictional security assessment into a list of fixes ranked by urgency. |
| FortiGate Operator | Network support | Read sample FortiGate logs to explain why a training video was blocked. |
| Data Privacy Fundamentals | Audience research | Trim a museum visitor survey to collect only what the exhibit team needs. |

</details>

[↑ Back to the library](#-the-free-credential-index)

---

## 9. DevOps & Site Reliability Engineering (SRE)

> [!TIP]
> 🌟 **Most Valuable Pick** · **[Continuous integration with GitHub Actions](https://learn.microsoft.com/en-us/training/modules/github-actions-ci/)**
>
> Already have a project on GitHub? Make your tests run on every pull request. Include the test results in your README so contributors can see what passed.

| Provider | 🔗 Credential Name | Difficulty | Est. Time | Free Award |
| :--- | :--- | :---: | :---: | :--- |
| 🟦 Cognitive Class | [Docker Essentials: A Developer Introduction](https://cognitiveclass.ai/courses/docker-essentials) | 🟢 Beginner | 3h | Certificate |
| 🟦 Cognitive Class | [IBM DevOps and Software Engineering Professional Certificate](https://cognitiveclass.ai/learn/ibm-devops-and-software-engineering-professional-certificate) | 🟢 Beginner | 195h | Certificate |
| 🔴 Cisco / NDG | [Linux Unhatched](https://www.netacad.com/courses/linux-unhatched?courseLang=en-US) | 🟢 Beginner | 8h | [Badge](https://www.credly.com/org/cisco/badge/linux-unhatched) |
| 🟧 AWS Educate | [Getting Started with Cloud Operations](https://awseducate.instructure.com/courses/889) | 🟢 Beginner | — | [Badge](https://www.credly.com/org/amazon-web-services/badge/aws-educate-getting-started-with-cloud-ops-training) |
| 🟩 Microsoft Learn | [Automate development tasks by using GitHub Actions](https://learn.microsoft.com/en-us/training/modules/github-actions-automate-tasks/) | 🟢 Beginner | 49m | [Badge](https://learn.microsoft.com/en-us/training/support/faq) |
| 🟩 Microsoft Learn | [Build continuous integration workflows by using GitHub Actions](https://learn.microsoft.com/en-us/training/modules/github-actions-ci/) | 🟢 Beginner | 1h 21m | [Badge](https://learn.microsoft.com/en-us/training/support/faq) |
| 🟩 Microsoft Learn | [Introduction to GitHub](https://learn.microsoft.com/en-us/training/modules/introduction-to-github/) | 🟢 Beginner | 1h 38m | [Badge](https://learn.microsoft.com/en-us/training/support/faq) |
| 🔘 Helsinki | [Full Stack Open: CI/CD](https://courses.mooc.fi/org/uh-cs/courses/full-stack-open-continuous-integration) | 🟡 Intermediate | — | [Certificate](https://fullstackopen.com/en/part0/general_info/) |
| 🔘 Helsinki | [Full Stack Open: Containers](https://courses.mooc.fi/org/uh-cs/courses/full-stack-open-containers) | 🟡 Intermediate | — | [Certificate](https://fullstackopen.com/en/part0/general_info/) |
| 🟨 Google MLCC | [Production ML Systems](https://developers.google.com/machine-learning/crash-course/production-ml-systems) | 🟡 Intermediate | 1h 10m | [Badge](https://developers.google.com/machine-learning/crash-course/production-ml-systems/test-your-knowledge) |
| 🟦 Cognitive Class | [Kubernetes Operators Intermediate](https://cognitiveclass.ai/courses/kubernetes-operators-intermediate) | 🟡 Intermediate | 7h | [Badge](https://cognitiveclass.ai/badges/intermediate-kubernetes-operator) |
| 🔴 Cisco / NDG | [Linux Essentials](https://www.netacad.com/courses/linux-essentials?courseLang=en-US) | 🟡 Intermediate | 70h | [Badge](https://www.credly.com/org/cisco/badge/linux-essentials) |
| 🟩 Microsoft Learn | [Create and publish custom GitHub actions](https://learn.microsoft.com/en-us/training/modules/create-custom-github-actions/) | 🟡 Intermediate | 26m | [Badge](https://learn.microsoft.com/en-us/training/support/faq) |
| 🟩 Microsoft Learn | [AZ-400: Implement CI with Azure Pipelines and GitHub Actions](https://learn.microsoft.com/en-us/training/paths/az-400-implement-ci-azure-pipelines-github-actions/) | 🔴 Advanced | 6h 36m | [Trophy](https://learn.microsoft.com/en-us/training/support/faq) |

> **Quick Hub Access** · [🟧 AWS Educate](https://aws.amazon.com/education/awseducate/) · [🔴 Cisco Networking Academy](https://www.netacad.com/catalogs/learn) · [🟦 Cognitive Class](https://cognitiveclass.ai/courses) · [🟨 Google ML Crash Course](https://developers.google.com/machine-learning/crash-course) · [🟩 Microsoft Learn](https://learn.microsoft.com/en-us/training/browse/) · [🔘 Helsinki](https://www.mooc.fi/en/)

For the Linux badges, enroll through Cisco Networking Academy. [NDG’s standalone courses](https://www.netdevgroup.com/online/support/certificates-and-completion) offer the material without the badge. The IBM DevOps certificate covers the full 14-course path. The Kubernetes Operators labs require admin access to a cluster.

<details>
<summary>📚 <strong>Field guide</strong> · See where these 14 credentials can take you</summary>

| Credential | Field | How to use it |
| :--- | :--- | :--- |
| Docker Essentials: A Developer Introduction | Web development | Package a recipe website in Docker so contributors can run it locally. |
| IBM DevOps and Software Engineering Professional Certificate | Product engineering | Take a bug in a sample booking app from issue report to automated regression test. |
| Linux Unhatched | Digital archives | Use Linux commands to sort scanned postcards into folders by year. |
| Getting Started with Cloud Operations | Cloud operations | Design an alert that warns a podcast team when storage runs low. |
| Automate development tasks by using GitHub Actions | Open source maintenance | Create a GitHub workflow that welcomes contributors on their first pull request. |
| Build continuous integration workflows by using GitHub Actions | Quality assurance | Run an online shop’s checkout tests whenever a contributor opens a pull request. |
| Introduction to GitHub | Team collaboration | Open a sample issue, fix a typo on a branch, and request review. |
| Full Stack Open: CI/CD | Web publishing | Build a pipeline that deploys a magazine site only after its tests pass. |
| Full Stack Open: Containers | Software development | Use Docker Compose to launch a book catalog and its database together. |
| Production ML Systems | Retail analytics | Chart weekly forecast errors to spot when a store’s demand model needs retraining. |
| Kubernetes Operators Intermediate | Platform engineering | Sketch how a Kubernetes operator could keep a demo app running after a restart. |
| Linux Essentials | Media production | Write a shell script to back up each day’s audio recordings. |
| Create and publish custom GitHub actions | Technical writing | Create a reusable GitHub action that checks documentation for broken links. |
| AZ-400: Implement CI with Azure Pipelines and GitHub Actions | Build engineering | Plan a pipeline that tests a desktop app on both Windows and Linux. |

</details>

[↑ Back to the library](#-the-free-credential-index)

---

## 10. Mobile App Development

> [!TIP]
> 🌟 **Most Valuable Pick** · **[Build a basic layout](https://developer.android.com/courses/pathways/android-basics-compose-unit-1-pathway-3)**
>
> Make a concert poster you can open on your phone. Follow it with **Interacting with UI and state** so fans can tap a button to save the show.

| Provider | 🔗 Credential Name | Difficulty | Est. Time | Free Award |
| :--- | :--- | :---: | :---: | :--- |
| 🟨 Google | [Introduction to programming in Kotlin](https://developer.android.com/courses/pathways/android-basics-compose-unit-1-pathway-1) | 🟢 Beginner | 3h | [Badge](https://developers.google.com/profile/help/badges) |
| 🟨 Google | [Build a basic layout](https://developer.android.com/courses/pathways/android-basics-compose-unit-1-pathway-3) | 🟢 Beginner | 3h | [Badge](https://developers.google.com/profile/help/badges) |
| 🟨 Google | [Interacting with UI and state](https://developer.android.com/courses/pathways/android-basics-compose-unit-2-pathway-3) | 🟢 Beginner | 7h | [Badge](https://developers.google.com/profile/help/badges) |
| 🟨 Google | [Build apps with Flutter](https://developers.google.com/learn/pathways/intro-to-flutter) | 🟢 Beginner | — | [Badge](https://developers.google.com/profile/help/badges) |
| 🟩 Microsoft Learn | [Build mobile and desktop apps with .NET MAUI](https://learn.microsoft.com/en-us/training/paths/build-apps-with-dotnet-maui/) | 🟢 Beginner | 6h 39m | [Trophy](https://learn.microsoft.com/en-us/training/support/faq) |
| 🔘 Helsinki | [Full Stack Open: React Native](https://courses.mooc.fi/org/uh-cs/courses/full-stack-open-react-native) | 🟡 Intermediate | — | [Certificate](https://fullstackopen.com/en/part0/general_info/) |
| 🟨 Google | [Compose essentials](https://developer.android.com/courses/pathways/jetpack-compose-for-android-developers-1) | 🟡 Intermediate | — | [Badge](https://developers.google.com/profile/help/badges) |
| 🟨 Google | [Architecture and state](https://developer.android.com/courses/pathways/jetpack-compose-for-android-developers-3) | 🟡 Intermediate | — | [Badge](https://developers.google.com/profile/help/badges) |
| 🟨 Google | [Material Design for Flutter](https://developers.google.com/learn/pathways/mdc-flutter) | 🟡 Intermediate | — | [Badge](https://developers.google.com/profile/help/badges) |
| 🟨 Google | [Build engaging cross-platform experiences with Firebase and Flutter](https://developers.google.com/learn/pathways/firebase-flutter-realtime) | 🟡 Intermediate | — | [Badge](https://developers.google.com/profile/help/badges) |
| 🟨 Google | [Navigation in Jetpack Compose](https://developer.android.com/courses/pathways/android-basics-compose-unit-4-pathway-2) | 🟡 Intermediate | 6h | [Badge](https://developers.google.com/profile/help/badges) |
| 🟨 Google | [Adapt for different screen sizes](https://developer.android.com/courses/pathways/android-basics-compose-unit-4-pathway-3) | 🟡 Intermediate | 13h | [Badge](https://developers.google.com/profile/help/badges) |
| 🟨 Google | [Use Room for data persistence](https://developer.android.com/courses/pathways/android-basics-compose-unit-6-pathway-2) | 🟡 Intermediate | 6h | [Badge](https://developers.google.com/profile/help/badges) |

> **Quick Hub Access** · [🟨 Android](https://developer.android.com/courses) · [🟨 Google pathways](https://developers.google.com/learn/pathways) · [🟩 Microsoft Learn](https://learn.microsoft.com/en-us/training/browse/) · [🔘 Helsinki](https://www.mooc.fi/en/)

For [Google developer badges](https://developers.google.com/profile/help/badges), sign in and pass the quiz at the end of the linked pathway.

<details>
<summary>📚 <strong>Field guide</strong> · See where these 13 credentials can take you</summary>

| Credential | Field | How to use it |
| :--- | :--- | :--- |
| Introduction to programming in Kotlin | Event planning | Write a Kotlin function that prints a place card from a guest’s name. |
| Build a basic layout | Arts marketing | Lay out a concert announcement with a poster image, venue name and showtime. |
| Interacting with UI and state | Visitor services | Build a tap counter that updates the displayed attendance as visitors enter a gallery. |
| Build apps with Flutter | Tourism | Build a Flutter walking guide with a short description and photo for each stop. |
| Build mobile and desktop apps with .NET MAUI | Equipment services | Build a gear checklist that runs on the workshop computer and a technician’s phone. |
| Full Stack Open: React Native | Cultural journalism | Create a React Native app where reviewers can browse venues and rate recent shows. |
| Compose essentials | Audio publishing | Build a reusable Compose episode card with a title, duration and expandable description. |
| Architecture and state | Volunteer coordination | Keep a volunteer’s selected shift visible when they rotate the signup screen. |
| Material Design for Flutter | Travel publishing | Style a Flutter city guide with Material cards, consistent type and a destination filter. |
| Build engaging cross-platform experiences with Firebase and Flutter | Community events | Build a shared event guestbook that shows new messages as attendees post them. |
| Navigation in Jetpack Compose | Transit apps | Let commuters tap a route, view its stops, and return to their search. |
| Adapt for different screen sizes | Digital publishing | Show a reading list and article side by side on a tablet. |
| Use Room for data persistence | Field research | Store wildlife sightings on a phone so researchers can log observations offline. |

</details>

[↑ Back to the library](#-the-free-credential-index)

---

## Bonus: Anthropic AI & Agentic Workflows

> [!TIP]
> 🌟 **Most Valuable Pick** · **[AI Fluency: Framework and foundations](https://academy.claude.com/courses/ai-fluency-framework-foundations)**
>
> Before you build an agent, decide what you'd trust it to do. Try **Introduction to evals** next and write five questions that would catch a bad answer.

| Provider | 🔗 Credential Name | Difficulty | Est. Time | Free Award |
| :--- | :--- | :---: | :---: | :--- |
| 🧡 Anthropic | [Claude 101](https://academy.claude.com/courses/claude-101) | 🟢 Beginner | 1h 30m | [Badge](https://academy.claude.com/help/faq) |
| 🧡 Anthropic | [AI Fluency: Framework and foundations](https://academy.claude.com/courses/ai-fluency-framework-foundations) | 🟢 Beginner | 4h | [Badge](https://academy.claude.com/help/faq) |
| 🧡 Anthropic | [AI capabilities and limitations](https://academy.claude.com/courses/ai-capabilities-and-limitations) | 🟢 Beginner | 3h 30m | [Badge](https://academy.claude.com/help/faq) |
| 🧡 Anthropic | [AI Fluency for students](https://academy.claude.com/courses/ai-fluency-for-students) | 🟢 Beginner | 3h | [Badge](https://academy.claude.com/help/faq) |
| 🧡 Anthropic | [AI Fluency for educators](https://academy.claude.com/courses/ai-fluency-for-educators) | 🟢 Beginner | 1h 30m | [Badge](https://academy.claude.com/help/faq) |
| 🧡 Anthropic | [Building effective human-agent teams (beta)](https://academy.claude.com/courses/building-effective-human-agent-teams) | 🟢 Beginner | 45m | [Badge](https://academy.claude.com/help/faq) |
| 🧡 Anthropic | [AI Fluency for creative work](https://academy.claude.com/courses/ai-fluency-for-creative-work) | 🟢 Beginner | 5h | [Badge](https://academy.claude.com/help/faq) |
| 🧡 Anthropic | [AI Fluency for small businesses](https://academy.claude.com/courses/ai-fluency-for-small-businesses) | 🟢 Beginner | 3h 30m | [Badge](https://academy.claude.com/help/faq) |
| 🧡 Anthropic | [AI Fluency for nonprofits](https://academy.claude.com/courses/ai-fluency-for-nonprofits) | 🟢 Beginner | 4h | [Badge](https://academy.claude.com/help/faq) |
| 🧡 Anthropic | [AI Fluency for builders](https://academy.claude.com/courses/ai-fluency-for-builders) | 🟡 Intermediate | 3h | [Badge](https://academy.claude.com/help/faq) |
| 🧡 Anthropic | [Build an MCP server](https://academy.claude.com/courses/build-an-mcp-server) | 🟡 Intermediate | 2h 30m | [Badge](https://academy.claude.com/help/faq) |
| 🧡 Anthropic | [Introduction to evals](https://academy.claude.com/courses/introduction-to-evals) | 🟡 Intermediate | 1h | [Badge](https://academy.claude.com/help/faq) |
| 🧡 Anthropic | [Give Claude the right context](https://academy.claude.com/courses/give-claude-the-right-context) | 🟡 Intermediate | 2h | [Badge](https://academy.claude.com/help/faq) |
| 🧡 Anthropic | [Claude Code in action](https://academy.claude.com/courses/claude-code-in-action) | 🔴 Advanced | 1h | [Badge](https://academy.claude.com/help/faq) |

> **Quick Hub Access** · [🧡 Claude Academy](https://academy.claude.com/courses)

Sign in with a free Claude account and pass the required quizzes. [Claude Academy](https://academy.claude.com/help/faq) also lets you import Skilljar certificates as badges. Running the optional API examples or scheduled tasks can cost money.

<details>
<summary>📚 <strong>Field guide</strong> · See where these 14 credentials can take you</summary>

| Credential | Field | How to use it |
| :--- | :--- | :--- |
| Claude 101 | Event planning | Turn workshop notes into an invitation with Claude, then double-check the dates. |
| AI Fluency: Framework and foundations | Editorial management | Brief AI on a newsletter draft and assign a human editor to verify claims. |
| AI capabilities and limitations | Local journalism | Check an AI summary of a council meeting against the published minutes. |
| AI Fluency for students | Language learning | Ask AI to quiz you on irregular verbs and revisit the ones you miss. |
| AI Fluency for educators | Teaching | Use AI to adapt a fractions lesson for students who learn best through diagrams. |
| Building effective human-agent teams (beta) | Customer support | Agree on which tickets an agent can sort and when staff should step in. |
| AI Fluency for creative work | Creative writing | Compare two revisions of a scene and mark where the narrator's voice changes. |
| AI Fluency for small businesses | Small business | Draft answers to common shop questions and check them against the return policy. |
| AI Fluency for nonprofits | Fundraising | Turn a public impact report into a donor update and verify every figure. |
| AI Fluency for builders | Product design | Give AI a booking form brief and test whether its prototype prevents double bookings. |
| Build an MCP server | Library technology | Build a local MCP tool that looks up books by ISBN in a sample catalog. |
| Introduction to evals | Online retail | Compare two prompts by counting how many sample products each categorizes correctly. |
| Give Claude the right context | Visitor services | Give Claude a trail guide and request page references for each suggested walk. |
| Claude Code in action | Software maintenance | Draft project rules that let Claude Code run tests but require approval before deleting files. |

</details>

[↑ Back to the library](#-the-free-credential-index)

---

<a name="exam-discounts-and-student-offers"></a>
<a name="-pro-tip-how-to-get-paid-certifications-for-free-in-2026"></a>

## 💡 Pro-Tip: Where to Look for Exam Discounts

The library's free awards stand on their own. If you want a separate professional exam, check these offers before you pay. Eligibility and deadlines vary, so these offers stay outside the count.

### 🟩 1. Microsoft Learn Challenges

Check the [challenge rules](https://learn.microsoft.com/en-us/challenges/) for the prize, eligible regions, and deadline. A completed challenge only earns a voucher if the event terms say so.

### 🟧 2. AWS Certification Benefits

Already AWS Certified? Check your [certification benefits](https://aws.amazon.com/certification/benefits/) for a 50% discount voucher for another exam or recertification. For a free first badge, start with [AWS Educate](https://aws.amazon.com/education/awseducate/).

### 🎓 3. GitHub Student Developer Pack

Verified students can browse the [Student Developer Pack](https://education.github.com/pack). Read each offer's terms to see whether it covers the lessons, the exam, or both.

---

## 🤝 Contributing

Found a dead link? Got a free credential worth a spot on the shelf?

- **Report a problem.** [Open an issue](https://github.com/Troy-LL/The-Free-Credential-Index/issues/new) with the course title, link, and the step where you got stuck. Leave out account details.
- **Recommend a course.** Fork the repo and add a row to the right shelf. Include a field and a project idea in the shelf's field guide. Update the shelf count and the total at the top.
- **Send a pull request.** Include the provider's page showing how a new learner can earn the award for free.

> [!IMPORTANT]
> **The library rule** 📚 Both the coursework and the award must be free. A paid subscription, trial, or limited voucher can't be the only way to finish.

---

## ⭐ Star This Repo

If this library saved you a few hours or a few dollars, give it a star so the next learner can find it.

<div align="center">

**Built with ❤️ for lifelong learners everywhere.**

*Last updated December 29, 2026*

![GitHub stars](https://img.shields.io/github/stars/Troy-LL/The-Free-Credential-Index?style=social)

</div>
