# Amazon Prime Video Content & Catalog Analysis (EDA)

An end-to-end Exploratory Data Analysis (EDA) of the Amazon Prime Video catalog using Python. This project synthesizes title-level metadata and granular cast and crew records to investigate content format splits, release velocity, genre dominance, regional production hubs, IMDb/TMDB performance, and talent ROI—translating raw catalog data into actionable insights for content acquisition and audience engagement strategy.

---

## 🎯 Core Objectives & Business Questions

This analysis examines **125,242 merged records** across **19 features** to answer six strategic questions:
1. **Catalog Composition:** How is the library balanced between Movies and TV Shows, and what does that mean for viewer retention?
2. **Release Velocity:** How has catalog growth accelerated across decades, particularly in the post-2015 digital era?
3. **Genre & Market Gaps:** Which genres dominate the catalog, and where do underserved high-engagement niches exist?
4. **Ratings vs. Popularity:** How do IMDb/TMDB critical scores compare against mass-market popularity metrics?
5. **Geographic Footprint:** Which countries drive content production, and which emerging regions represent expansion opportunities?
6. **Talent Performance & Creative ROI:** Which actors and directors statistically correlate with higher audience scores and catalog impact?

---

## 📂 Dataset Architecture & Schema

The investigation merges two relational CSV datasets on the common `id` key:

| File | Records | Description | Key Fields |
| :--- | :--- | :--- | :--- |
| `titles.csv` | 9,871 titles | Title-level catalog metadata, release year, age certification, and global ratings | `id`, `title`, `type`, `release_year`, `runtime`, `genres`, `production_countries`, `imdb_score`, `imdb_votes`, `tmdb_popularity`, `tmdb_score` |
| `credits.csv` | 124,235 records | Cast and crew mapping linking actors and directors to specific titles | `person_id`, `id`, `name`, `character`, `role` (`ACTOR` / `DIRECTOR`) |
| **Merged Master DataFrame** | **125,242 rows × 19 cols** | Relational join linking talent records directly to title performance | Combined title & talent attributes |

---

## 🧹 Data Refinement & Preparation Protocol

To preserve sample integrity and prevent statistical distortion, the preprocessing pipeline executed three steps:
* **Deduplication:** Identified and removed **56 duplicate rows** in `credits.csv` and **3 duplicate rows** in `titles.csv`.
* **Categorical Missing-Value Handling:** Replaced missing values in high-sparsity columns (`character`, `age_certification`) with explicit `'Unknown'` placeholders rather than dropping valid titles.
* **Numerical Imputation:** Applied median imputation for missing rating scores and `-1` sentinel flags for non-applicable fields (such as `seasons` on feature films) to maintain dataset completeness.

---

## 📊 Analytical Pillars & Strategic Findings

### 1. Catalog Composition: Feature Films vs. Episodic Series
* **Finding:** The catalog is heavily skewed toward standalone Movies rather than multi-season TV Shows.
* **Strategic Recommendation:** While movies capture quick-view demand, episodic series drive long-term subscriber retention ("stickiness"). Increasing investment in original and licensed TV series can help reduce churn against series-heavy competitors.

### 2. Library Growth & Temporal Dynamics
* **Finding:** Title additions exhibit an exponential surge after **2015**, marking a clear shift into a digital-first streaming expansion phase.
* **Strategic Recommendation:** Align recommendation engine scaling, storage capacity, and promotional release calendars with this accelerated post-2015 content velocity.

### 3. Market Gaps & Genre Penetration
* **Finding:** **Drama**, **Comedy**, and **Action** dominate catalog volume, creating intense internal competition, while **Documentary**, **Family**, and **Anime** remain underrepresented.
* **Strategic Recommendation:** Expand acquisition in underserved niches like Anime and Documentaries to capture loyal, high-engagement demographics with lower acquisition competition.

### 4. Performance Benchmarking: Ratings vs. Popularity
* **Finding:** Cross-referencing IMDb/TMDB scores with popularity metrics reveals a distinct high-performing cluster in **Action** and **Thriller** titles that balance critical quality with broad viewership.
* **Strategic Recommendation:** Target acquisition and marketing spend toward titles hitting the intersection of high critical scores (retention driver) and high popularity (new subscriber driver).

### 5. Geographic Distribution & Regional Imbalance
* **Finding:** Content supply relies heavily on the **United States**, followed by **India** and the **United Kingdom**, leaving other global regions sparsely represented.
* **Strategic Recommendation:** Scale local production partnerships across **Latin America, Africa, and Southeast Asia** to capture emerging international subscriber markets.

### 6. Talent Performance & Creative ROI
* **Finding:** Joining `credits.csv` with `titles.csv` isolates recurring directors and actors whose titles consistently achieve **IMDb scores above 7.5**.
* **Strategic Recommendation:** Pair creative scouting with historical talent-performance benchmarks to de-risk greenlighting decisions and identify high-upside sleeper hits.

---

## 🛠️ Tech Stack & Workflow

* **Language:** Python 3
* **Data Manipulation:** Pandas, NumPy
* **Visualization:** Matplotlib, Seaborn
* **Environment:** Jupyter Notebook / Google Colab

### Execution Pipeline
1. **Data Ingestion & Inspection:** Load `titles.csv` and `credits.csv`, audit schemas, row counts, and data types.
2. **Cleaning & Deduplication:** Strip duplicate entries, impute missing numerical values, and standardize multi-value lists (`genres`, `production_countries`).
3. **Relational Merging & Feature Engineering:** Join datasets on `id`, parse release decades, and engineer runtime and rating tiers.
4. **Univariate & Multivariate EDA:** Evaluate distributions, correlations, and segment comparisons across formats, regions, and talent.
5. **Visualization & Insight Synthesis:** Produce clear charts and translate statistical patterns into business recommendations.

---

## 📁 Repository Structure

Getting Started
Option 1: Run in Google Colab

Upload Amazon_Prime_Video_EDA.ipynb along with titles.csv and credits.csv to Google Colab and run all cells sequentially.
Option 2: Run Locally

    Clone the repository: git clone https://github.com/aadhiee/amazon-prime-video-eda.git and cd amazon-prime-video-eda

    Install dependencies: pip install pandas numpy matplotlib seaborn jupyter

    Launch Jupyter Notebook: jupyter notebook Amazon_Prime_Video_EDA.ipynb

Future Enhancements

    Interactive BI Dashboard: Export cleaned summary tables to Power BI or Tableau for dynamic filtering by genre, decade, country, and IMDb score.

    Cross-Platform Benchmarking: Compare Prime Video's genre and rating profile against Netflix and Disney+ catalogs.

    Content-Based Recommender: Build a TF-IDF and cosine similarity engine using title descriptions, genres, and cast metadata.

Author

Adith Rajeev
BCA (AI & ML) | Generative AI Engineer
GitHub: @aadhiee

Disclaimer: This project is for educational and analytical purposes only. Amazon Prime Video is a trademark of Amazon.com, Inc., and this project is not affiliated with or endorsed by Amazon.

