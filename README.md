# Hi, I'm Christian 👋

I'm a data scientist and software builder in Visalia, California. I founded **CO³ Labs**, where I build AI applications and data workflows. I earned my **B.S. in Data Science, magna cum laude**, from Arizona State University. My Geek Squad background taught me to isolate failures, verify fixes, and explain what changed.

**Open to roles in applied AI, machine learning, data science, and Python engineering.**

[Portfolio](https://www.christianolivares.us/) · [CO³ Labs](https://co3labs.com/) · [LinkedIn](https://www.linkedin.com/in/christian-olivares-rodriguez/) · [Email](mailto:christianolivares@protonmail.com)

## Featured projects

### Lumitudy | AI study platform

Built and deployed a study app that turns textbook chapters into flashcards, server-graded exams, and live multiplayer quizzes.

- **AI output checks:** Validate response structure, requested item counts, and distinct exam choices. The server copies each flashcard’s selected passage directly from the extracted chapter. Regression tests use mocked responses to verify rejection of malformed or truncated output and invalid passage references. A copied passage does not establish that the answer is correct.
- **Exam and game integrity:** Keep answer keys and grading on the server, make duplicate score submissions safe to retry, and enforce quiz timing on the server over WebSockets.
- **Deployment:** Moved the SQLite database to persistent storage on Render and verified saved records survived a backend restart.

**Python · FastAPI · Next.js · SQLite · WebSockets · GitHub Actions**

[Project overview](https://co3labs.com/projects/lumitudy) · [Code and setup](https://github.com/Oli-Data/lumitudy)

### Ookla | California mobile broadband equity

Built a Python pipeline over **1,330,789 tile-quarter records** from overlapping 2020–2025 extracts. Required at least 20 speed tests per tile-quarter, deduplicated by quadkey/year/quarter, and joined Census geography to document **56,972 qualifying observations** across the Central Valley, Bay Area, and Southern California.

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
