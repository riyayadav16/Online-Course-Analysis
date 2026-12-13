# Online Course & EdTech Market Analysis (Power BI)

An end-to-end Business Intelligence and data cleaning project analyzing online course offerings, learner engagement, instructor ratings, and content strategy to help an EdTech startup expand into recorded lectures.

---

## Dataset Overview
* **Source:** [Online Courses Dataset on Kaggle](https://www.kaggle.com/datasets/khaledatef1/online-courses) (`khaledatef1/online-courses`)
* **Scale & Coverage:** ~10,000 multi-platform online courses aggregated across **Coursera**, **Udacity**, **Simplilearn**, and **FutureLearn** (45 raw attributes covering course formats, categories, sub-categories, languages, subtitle availability, skills, instructors, ratings, viewer counts, and completion duration).

---

## Business Problem & Objectives
An EdTech startup planning to launch recorded lecture series collected multi-platform course catalog data and needed category-level insights to guide content production and instructor recruitment. Specifically, the analysis addresses nine core business questions:

1. **Course Format Demand:** Distribution of course types (`Course`, `Specialization`, `Professional Certificate`, `Guided Project`) across categories and sub-categories.
2. **Viewer Engagement Benchmarks:** Average viewership broken down by category, sub-category, and course language.
3. **In-Demand Skills:** Most frequently taught skills by category to align curriculum with current job market trends.
4. **Course Language Distribution:** Share of courses published across primary instruction languages.
5. **Top-5 Category Language Preferences:** Viewer language preferences within the top five highest-performing categories.
6. **Subtitle Accessibility Impact:** Relationship between the number of available subtitle languages and average viewership.
7. **Top Instructor Identification:** Static ranking of the top three highest-rated instructors per category and sub-category for content partnerships.
8. **Course Duration vs. Viewership:** Impact of course length (standardized to hours) on learner engagement across categories.
9. **Skill Breadth vs. Engagement:** Whether offering a wider variety of skills within a course measurably influences viewership and course duration.

---

## Tech Stack & Tools
* **Power BI Desktop:** Interactive dashboard design, drill-down hierarchies, custom visual filtering, and cross-filtering interactions.
* **Power Query (M Language):** Schema cleanup, null handling, text parsing, custom conditional duration conversion, and table unpivoting.
* **DAX (Data Analysis Expressions):** Dynamic `RANKX` measures for top-N category and instructor filtering.

---

## Data Cleaning & Transformation Pipeline (Power Query & DAX)
The raw Kaggle dataset (`Online Courses`, 45 columns) required heavy preprocessing before modeling:

* **Schema Pruning & Null Filtering:** Removed 100% empty columns (`Program Type`, `Courses`, `Level`), dropped duplicate/error rows, and filtered out records missing `Category` labels to preserve category-level integrity.
* **Numeric Rating Extraction:** Stripped text suffixes (`" stars"`) from the `Rating` column using delimiter extraction and converted values to decimal format.
* **Subtitle Count Engineering:** Cleaned noisy text entries and computed subtitle availability per course in Power Query using M:
  ```powerquery
  List.Count(Text.Split([Subtitle Languages], ","))
