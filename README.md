# Hi, I'm Christian 👋

I'm a data scientist and software builder in Visalia, California. I founded **CO³ Labs**, where I build AI applications and data workflows. I earned my **B.S. in Data Science, magna cum laude**, from Arizona State University. My Geek Squad background taught me to isolate failures, verify fixes, and explain what changed.

**Open to roles in applied AI, machine learning, data science, and Python engineering.**

[Portfolio](https://www.christianolivares.us/) · [CO³ Labs](https://co3labs.com/) · [LinkedIn](https://www.linkedin.com/in/christian-olivares-rodriguez/) · [Email](mailto:christianolivares@protonmail.com)

## Featured projects

### Lumitudy | AI study platform

Built and deployed a study app that turns textbook chapters into flashcards, server-graded exams, and live multiplayer quizzes.

- **AI output checks:** Validate generated study materials and copy flashcard quotes from the extracted source passage. Regression tests cover malformed or truncated model output. A matching source quote does not guarantee a correct answer.
- **Exam and game integrity:** Keep answer keys and grading on the server, make duplicate score submissions safe to retry, and enforce quiz timing on the server over WebSockets.
- **Deployment:** Moved the SQLite database to persistent storage on Render and verified saved records survived a backend restart.

**Python · FastAPI · Next.js · SQLite · WebSockets · GitHub Actions**

[Project overview](https://co3labs.com/projects/lumitudy) · [Code and setup](https://github.com/Oli-Data/lumitudy)

### Ookla | California mobile broadband equity

Built a Python pipeline to filter and deduplicate overlapping Ookla mobile speed-test extracts from 2020–2025. Joined tiles to Census geography and documented **56,972 qualifying tile-quarter observations** across the Central Valley, Bay Area, and Southern California.

In the 2022–2024 Central Valley sample, median download speeds were about **119 Mbps in rural areas vs. 186 Mbps in urban areas**. That describes sampled mobile performance, not a causal estimate or a measure of home broadband availability.

**Python · GeoPandas · Census ACS · AWS S3 · Matplotlib**

[Analysis, charts, and methodology](https://github.com/Oli-Data/Ookla-Data)

### Chicago | Recorded-arrest classification

Explored a sample of **192,082 crime records** and built a four-layer PyTorch network to classify whether an arrest was recorded.

- **86% accuracy** on 38,417 held-out test records, compared with an approximately **75% majority-class baseline**.
- Arrest-class **precision: 0.78**, **recall: 0.59**, and **F1: 0.67**.
- Used weighted sampling to address class imbalance; the minority-class results show where the model still misses cases.

**PyTorch · pandas · scikit-learn · Folium**

[Notebook, evaluation, and limitations](https://github.com/Oli-Data/Data-Science-Machine-Learning-Projects/tree/main/Chicago%20Crime%20Project)

## More work

- [Selah](https://co3labs.com/projects/selah): Windows alpha for preparing church livestreams and reviewing the handoff from Facebook Live to OBS.
- [Fraud detection on GCP](https://github.com/Oli-Data/Data-Engineering-Infrastructure-Projects/tree/main/Google%20Cloud%20Project): ASU coursework comparing classifiers with PySpark MLlib and Dataproc.
- [Bank marketing classification](https://github.com/Oli-Data/Data-Science-Machine-Learning-Projects/tree/main/Bank%20Marketing%20ML): Model comparisons for term-deposit subscription prediction.

## Tools I use

- **Data and ML:** Python, SQL, pandas, GeoPandas, PyTorch, scikit-learn, PySpark
- **Applications:** FastAPI, Next.js, React, TypeScript, SQLite, WebSockets
- **Infrastructure and visualization:** GitHub Actions, Render, Vercel, AWS S3, Google Cloud Dataproc, Tableau, Matplotlib
