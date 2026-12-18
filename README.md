# Udemy Courses — Analysis & Power BI Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power%20Query-217346)

End-to-end analysis of **3,600+ Udemy courses**: cleaning the raw data, transforming it in Power Query, and presenting the insights in an interactive Power BI dashboard.

## Dataset

`udemy.csv` with one row per course:

| Column | Meaning |
|---|---|
| `course_title`, `subject`, `level` | What the course is and who it's for |
| `is_paid`, `price` | Free or paid, and its price |
| `num_subscribers`, `num_reviews` | Popularity |
| `num_lectures`, `content_duration` | Course length |
| `published_timestamp` | Publish date |

Subjects covered: Web Development (1,200 courses), Business Finance (1,199), Musical Instruments (680) and Graphic Design (603).

## Dashboard pages

| Page | What it shows |
|---|---|
| **Overview** | Number of courses, subscribers, reviews and lectures; subscribers by subject; courses by level; courses published per year |
| **Price Analysis** | Average, minimum and maximum price; paid vs free; price categories; how duration, lectures and reviews relate to price |
| **Details** | Drill-through table of individual courses by subject, level and payment type |

Data was cleaned and reshaped in Power Query (types, duration in hours, price categories) before modelling.

## Files

| File | Description |
|---|---|
| `udemy.csv` | Raw dataset |
| `UDEMY Dash.pbix` | Power BI dashboard |

## How to open

Open `UDEMY Dash.pbix` in [Power BI Desktop](https://powerbi.microsoft.com/desktop/).

---

**Author:** [Mostafa Mohamed](https://www.linkedin.com/in/mostafa-mohamed-561633276)
