# 🕸️ Web Scraping Project — Quotes Dataset

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=venom&height=180&color=0:101820,50:183A37,100:39FF14&text=WEB%20SCRAPING%20LAB&fontColor=FFFFFF&fontSize=38&fontAlignY=45&animation=twinkling&stroke=39FF14&strokeWidth=1" width="100%" alt="Web Scraping Lab banner" />
</p>

<p align="center">
  <strong>EXTRACT • PARSE • TRANSFORM • STORE</strong>
  <br />
  <sub>A Python web scraping project for collecting quotes and author information.</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Requests-HTTP%20Library-2CA5E0?style=flat-square" />
  <img src="https://img.shields.io/badge/BeautifulSoup-HTML%20Parsing-39FF14?style=flat-square" />
  <img src="https://img.shields.io/badge/Pandas-CSV%20Processing-150458?style=flat-square&logo=pandas" />
</p>

---

## `01` / Project Overview

This project demonstrates **web scraping using Python** to extract information from a public website and convert it into a structured dataset.

Using the `requests` library and `BeautifulSoup`, the program collects quotes and their respective authors from a practice website and stores the extracted information in a CSV file using `pandas`.

The project demonstrates the basic process of collecting, parsing, and organizing web data.

## `02` / Project Objective

The primary objective is to understand how information can be extracted from web pages and stored in a structured format for further analysis.

- Retrieve webpage content using HTTP requests.
- Parse HTML content using BeautifulSoup.
- Extract quote text and author names.
- Organize scraped information into structured records.
- Export the collected data into a CSV file.

## `03` / Technology Stack

| Technology | Role |
|:---|:---|
| Python | Core programming language |
| Requests | Sending HTTP requests |
| BeautifulSoup | Parsing and navigating HTML |
| Pandas | Structuring and exporting data |
| CSV | Storing extracted information |

## `04` / Data Source

<p align="center">
  <img src="https://img.shields.io/badge/SOURCE-QUOTES_TO_SCRAPE-183A37?style=for-the-badge&logo=googlechrome&logoColor=white" />
</p>

**Website:** [quotes.toscrape.com](https://quotes.toscrape.com/)

Quotes to Scrape is a practice website specifically designed for learning and experimenting with web scraping techniques.

## `05` / Scraping Pipeline

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&height=3&color=0:39FF14,50:183A37,100:101820" width="100%" alt="" />
</p>

```mermaid
flowchart LR
    A["🌐 Website"] --> B["📡 HTTP Request"]
    B --> C["📄 HTML Response"]
    C --> D["🔍 BeautifulSoup"]
    D --> E["📝 Extract Quotes"]
    D --> F["👤 Extract Authors"]
    E --> G["🐼 Pandas DataFrame"]
    F --> G
    G --> H["📁 quotes.csv"]

    style A fill:#183A37,color:#fff,stroke:#39FF14
    style H fill:#183A37,color:#fff,stroke:#39FF14
```

### Implementation Steps

**1. Send HTTP Request**

The `requests` library accesses the target webpage and retrieves its HTML content.

**2. Parse HTML Content**

BeautifulSoup processes the HTML and makes it easier to navigate the page structure.

**3. Extract Information**

The scraper collects:
- Quote text
- Author name

**4. Structure and Export Data**

Pandas organizes the extracted information into a DataFrame and exports it into a CSV file.

## `06` / Output

<pre>
📦 Web-Scraping-Project/
│
├── 📄 quotes.csv
├── 🐍 main.py
└── 📘 README.md
</pre>

The scraping process generates:

**`quotes.csv`**

| Quote | Author |
|:---|:---|
| Extracted quote text | Author name |
| Extracted quote text | Author name |
| ... | ... |

*The table illustrates the output structure, not actual scraped records.*

## `07` / Results

- Successfully retrieved webpage content.
- Extracted quotes and corresponding author names.
- Converted unstructured HTML information into structured records.
- Generated a CSV dataset using Pandas.
- Practiced fundamental Python web scraping techniques.

## `08` / Future Improvements

- [ ] Scrape multiple pages using pagination.
- [ ] Extract additional information such as tags.
- [ ] Analyze frequently appearing authors.
- [ ] Identify the most common words in quotes.
- [ ] Generate charts and visualizations.
- [ ] Add error handling and request management.

## `09` / Skills Developed

`Python` · `Web Scraping` · `BeautifulSoup` · `Requests` · `Pandas` · `HTML Parsing` · `Data Collection` · `CSV Processing`

---

<p align="center">
  <strong>BUILT BY JAHANGIR ALI</strong>
  <br />
  <sub>Data Science Enthusiast | Aspiring Machine Learning Engineer</sub>
  <br /><br />
  <a href="https://github.com/jahangir-zahid">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
  <a href="https://www.linkedin.com/in/jahangir-ali-51b8a036b/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
</p>

<p align="center">
  <sub>⚡ Turning web pages into structured data.</sub>
</p>
