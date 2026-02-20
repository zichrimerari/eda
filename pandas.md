# DATA PRACTICE PROBLEMS
## Complete 6-Month Progressive Learning Path

**How to use this guide:**
- Work through problems sequentially within each phase
- Each problem references specific datasets and book chapters
- Mark completion date and difficulty rating (1-5) as you go
- Time estimates are guidelines - take what you need
- Reference books only when stuck or want deeper understanding

**Legend:**
- 📖 = Book reference
- 📊 = Dataset required
- ⏱️ = Estimated time
- 🎯 = Learning objective

---

## PHASE 3: PYTHON PANDAS FUNDAMENTALS (Weeks 7-9)

### Week 7: DataFrame Basics & Data Loading

#### Problem 7.1: Getting Started with Titanic
📊 **Dataset:** titanic.csv  
⏱️ **Time:** 45 mins  
📖 **Reference:** Python for Data Analysis Ch. 5

**Tasks:**
1. Load CSV into DataFrame
2. Display first/last 10 rows
3. Get DataFrame info (dtypes, memory usage)
4. Display summary statistics
5. Select single column (as Series vs DataFrame)
6. Select multiple columns
7. Filter rows: survived == 1
8. Filter: age > 30 AND pclass == 1
9. Sort by fare (ascending, descending)
10. Create new column: family_size = sibsp + parch
11. Rename columns to lowercase
12. Check for missing values in each column

**Learning Check:** Basic DataFrame operations, boolean indexing

---

## Problem 7.2: Netflix Data Cleaning
📊 **Dataset:** netflix-shows.csv  
⏱️ **Time:** 60 mins  
📖 **Reference:** Python for Data Analysis Ch. 5, 7

**Tasks:**
1. Load data and examine structure
2. Handle missing values:
   - Fill missing director with 'Unknown'
   - Drop rows with missing rating
   - Forward fill missing cast
3. Convert date_added to datetime
4. Extract year, month from date_added
5. Split listed_in column into separate genres (create list)
6. Create binary columns: is_movie, is_TV_show
7. Clean duration column: extract numeric values
8. Standardize country names (strip whitespace, title case)
9. Create age rating categories: Kids, Teens, Adults
10. Export cleaned data to new CSV

**Learning Check:** Data cleaning, type conversion, string operations

---

#### Problem 7.3: Stack Overflow - Initial Exploration
📊 **Dataset:** stackoverflow-survey.csv  
⏱️ **Time:** 60 mins  
📖 **Reference:** Python for Data Analysis Ch. 5, 7

**Tasks:**
1. Load survey data
2. Display column names and sample data
3. Identify columns with missing data
4. Create missing data summary (% missing per column)
5. Convert salary to numeric (handle different formats)
6. Parse comma-separated languages into lists
7. Create experience level categories
8. Filter to specific country or role
9. Create boolean columns for popular languages (Python, JavaScript, etc.)
10. Save cleaned subset for further analysis

**Learning Check:** Handling messy real-world data

---

### Week 8: Grouping, Aggregation & Merging

#### Problem 8.1: Titanic - Group Analysis
📊 **Dataset:** titanic.csv  
⏱️ **Time:** 60 mins  
📖 **Reference:** Python for Data Analysis Ch. 10

**Tasks:**
1. Group by Pclass, calculate survival rate
2. Group by Sex, get mean age and fare
3. Group by Pclass AND Sex, multiple aggregations
4. Create pivot table: rows=Pclass, columns=Sex, values=Survived
5. Use crosstab for Survived vs Pclass
6. Group by age bins (0-18, 19-30, 31-50, 50+), calculate survival
7. Custom aggregation: count, mean, min, max for each group
8. Group by Embarked, calculate statistics
9. Multi-level grouping: Pclass → Sex → Embarked
10. Apply custom function to groups

**Learning Check:** groupby, pivot_table, crosstab, custom aggregations

---

#### Problem 8.2: Superstore - Sales Analytics
📊 **Dataset:** superstore-sales.csv  
⏱️ **Time:** 75 mins  
📖 **Reference:** Python for Data Analysis Ch. 10

**Tasks:**
1. Load and parse dates
2. Group by Category, sum sales and profit
3. Create monthly sales aggregation (resample)
4. Calculate profit margin by Sub-Category
5. Find top 10 customers by total sales
6. Create pivot table: rows=Category, columns=Region, values=Sales
7. Calculate year-over-year growth
8. Group by customer segment, get multiple metrics
9. Find product-region combinations with the highest profit
10. Create quarterly summary report
11. Calculate cumulative sum of sales over time
12. Identify best and worst performing months

**Learning Check:** Time series grouping, resample, complex aggregations

---

#### Problem 8.3: Multi-Dataset Merging Challenge
📊 **Datasets:** imdb-movies.csv + Create actors.csv + Create directors.csv  
⏱️ **Time:** 90 mins  
📖 **Reference:** Python for Data Analysis Ch. 8

**Setup:**
1. From IMDb data, extract actors to separate DataFrame
2. Extract directors to separate DataFrame
3. Create movie_id, actor_id, director_id

**Tasks:**
1. Merge movies with directors (left join)
2. Merge movies with actors (many-to-many via junction table)
3. Find directors with most movies
4. Calculate average rating per actor (min 3 movies)
5. Join movies with genre reference table
6. Concatenate multiple years of data (if split)
7. Handle merge conflicts and missing data
8. Create comprehensive movie report with all joins
9. Identify actors who worked with most directors
10. Find actor-director pairs with the highest average ratings

**Learning Check:** merge, join, concat, different join types

---

### Week 9: Advanced Pandas Operations

#### Problem 9.1: COVID-19 Time Series Transformation
📊 **Dataset:** covid-19-data.csv  
⏱️ **Time:** 90 mins  
📖 **Reference:** Python for Data Analysis Ch. 11

**Tasks:**
1. Load time series data (likely wide format)
2. Melt from wide to long format
3. Calculate daily new cases (diff)
4. Calculate 7-day rolling average
5. Reshape data: pivot longer format back to wide
6. Calculate growth rate (pct_change)
7. Identify peak dates per country
8. Create week-over-week comparison
9. Stack/unstack multi-index operations
10. Handle missing dates (reindex with date range)
11. Interpolate missing values
12. Create lag features (previous day, previous week)

**Learning Check:** reshape operations, time series methods, rolling windows

---

#### Problem 9.2: Netflix - Advanced Text Analysis
📊 **Dataset:** netflix-shows.csv  
⏱️ **Time:** 90 mins  
📖 **Reference:** Python for Data Analysis Ch. 7, Pandas Cookbook

**Tasks:**
1. Parse cast column (split by comma)
2. Create exploded DataFrame (one row per cast member)
3. Find most frequent actors
4. Use str methods to clean text columns
5. Extract year from duration (regex)
6. Create indicator variables for genres (get_dummies)
7. Find content with specific keywords in description
8. Calculate average words in title by content type
9. Create full-text search function
10. Parse and analyze multi-value columns (listed_in)
11. Find co-occurrence patterns (actors appearing together)
12. Create tag cloud data (word frequency in descriptions)

**Learning Check:** String methods, explode, regex, text analysis

---

#### Problem 9.3: Superstore - Apply & Custom Functions
📊 **Dataset:** superstore-sales.csv  
⏱️ **Time:** 90 mins  
📖 **Reference:** Python for Data Analysis Ch. 10, 14

**Tasks:**
1. Apply custom discount categorization function
2. Use lambda to create calculated columns
3. Apply function to groups (transform)
4. Create customer segmentation using apply
5. Write function to calculate shipping cost based on rules
6. Use applymap for DataFrame-wide operations
7. Create conditional columns with np.where vs apply
8. Write aggregation function for groupby
9. Use pipe for method chaining
10. Create custom business logic functions
11. Optimize apply operations (vectorization where possible)
12. Benchmark apply vs vectorized operations

**Learning Check:** apply, lambda, custom functions, optimization

---

## PHASE 5: INTEGRATED PROJECTS (Weeks 13-20)

### Project 1: E-Commerce Analytics Platform (Weeks 13-14)
📊 **Datasets:** superstore-sales.csv + synthetic customer behavior data  
⏱️ **Time:** 20-30 hours  
📖 **Reference:** All books

**Deliverables:**
1. **Data Pipeline:**
   - Ingest raw sales data (PySpark)
   - Clean and transform (Pandas)
   - Load to SQLite database
   
2. **Analytics Queries (SQL):**
   - Customer segmentation (RFM)
   - Product affinity analysis
   - Sales forecasting queries
   - Cohort retention analysis

3. **Python Analysis (Pandas):**
   - Time series decomposition
   - Customer lifetime value calculation
   - Churn prediction features
   - Seasonal pattern detection

4. **Dashboard Queries:**
   - KPI summary queries
   - Drill-down capability
   - Alert logic for anomalies

**Documentation:**
- README with setup instructions
- Data dictionary
- Query documentation
- Performance benchmarks

---

### Project 2: Content Recommendation Engine (Weeks 15-16)
📊 **Datasets:** netflix-shows.csv + imdb-movies.csv  
⏱️ **Time:** 20-30 hours  
📖 **Reference:** Python for Data Analysis, Pandas Cookbook

**Deliverables:**
1. **Data Integration:**
   - Merge Netflix and IMDb data
   - Create unified content database
   - Handle duplicates and conflicts

2. **Feature Engineering (Pandas):**
   - Extract genres and tags
   - Create content similarity matrix
   - Build user preference profiles

3. **SQL Recommendation Queries:**
   - Similar content queries
   - Collaborative filtering queries
   - Content-based filtering

4. **Analysis:**
   - Content gap analysis
   - Genre trend analysis
   - Rating distribution studies

---

### Project 3: Public Health Data Pipeline (Weeks 17-18)
📊 **Datasets:** covid-19-data.csv + census-data.csv  
⏱️ **Time:** 25-35 hours  
📖 **Reference:** All books + PySpark repos

**Deliverables:**
1. **PySpark ETL:**
   - Ingest multiple data sources
   - Normalize and join datasets
   - Create time series features
   - Handle data quality issues

2. **SQL Analytics:**
   - Epidemiological rate calculations
   - Geographic aggregations
   - Temporal trend queries
   - Comparative analysis queries

3. **Pandas Analysis:**
   - Statistical significance tests
   - Correlation analysis
   - Visualization data prep
   - Report generation

4. **Automation:**
   - Incremental update logic
   - Data validation checks
   - Error handling
   - Logging and monitoring

---

### Project 4: Developer Survey Insights (Week 19)
📊 **Dataset:** stackoverflow-survey.csv  
⏱️ **Time:** 15-20 hours  
📖 **Reference:** Python for Data Analysis

**Deliverables:**
1. **Data Cleaning Pipeline (Pandas):**
   - Handle multi-response questions
   - Parse complex string fields
   - Normalize salary across currencies
   - Create derived features

2. **SQL Analysis Queries:**
   - Salary by experience/location
   - Technology adoption trends
   - Satisfaction correlations
   - Skill combination analysis

3. **Statistical Analysis:**
   - Hypothesis testing
   - Regression analysis prep
   - Clustering segmentation
   - Outlier detection

---

### Project 5: Capstone - Custom Business Intelligence System (Week 20+)
📊 **Datasets:** Choose 3-4 datasets that tell a story  
⏱️ **Time:** 30-40 hours  
📖 **Reference:** All resources

**Requirements:**
1. **Architecture:**
   - Multi-source data ingestion
   - Staging → Transform → Serve layers
   - Both batch and incremental updates

2. **Technologies:**
   - PySpark for large-scale processing
   - Pandas for analysis
   - SQL for serving layer
   - Python for orchestration

3. **Deliverables:**
   - Complete ETL codebase
   - SQL query library (50+ queries)
   - Analysis notebooks
   - Documentation
   - Performance benchmarks
   - Deployment guide

4. **Advanced Features:**
   - Automated data quality checks
   - Alerting for anomalies
   - Trend detection
   - Forecast models
   - Interactive query interface

**This becomes your portfolio centerpiece**

---

## BONUS: ALGORITHM CHALLENGES (Ongoing)

### From Introduction to Algorithms - Key Chapters to Practice

#### Sorting & Searching (Ch. 2, 6-9)
📊 **Dataset:** Any numeric columns from datasets  
⏱️ **Time:** 2-3 hours per algorithm

**Implement in Python:**
1. Binary search on sorted Titanic ages
2. Quicksort on movie ratings
3. Merge sort on sales data
4. Heap operations for top-K products
5. Compare performance on different data sizes

---

#### Data Structures (Ch. 10-14)
📊 **Dataset:** Create synthetic or use real data  
⏱️ **Time:** 3-4 hours per structure

**Implement:**
1. Hash table for customer lookup
2. Binary search tree for product catalog
3. Graph for customer referral network
4. Trie for product name autocomplete
5. Priority queue for order processing

---

#### Dynamic Programming (Ch. 15)
📊 **Dataset:** Sequence data from any dataset  
⏱️ **Time:** 4-5 hours per problem

**Problems:**
1. Longest increasing subsequence in stock prices
2. Knapsack problem for order packing
3. Edit distance for fuzzy product matching
4. Optimal task scheduling

---

## PROGRESS TRACKING TEMPLATE

```
Date: ___________
Problem: ___________
Time Spent: ___________
Difficulty (1-5): ___________
Completed: [ ]
Book References Used: ___________
Key Learnings: ___________
Challenges Faced: ___________
Need to Review: ___________
```

---

## WEEKLY REVIEW CHECKLIST

**Every Sunday:**
- [ ] Review week's completed problems
- [ ] Identify patterns in struggles
- [ ] Notebook sections to re-read
- [ ] Plan next week's focus areas
- [ ] Update portfolio repository
- [ ] Write reflection notes

---

## ADDITIONAL PRACTICE RESOURCES (Offline)

### From Pandas Exercises Repo Structure:
1. **01_Getting_&_Knowing_Your_Data** - Chipotle, Occupation, WorldCups
2. **02_Filtering_&_Sorting** - Chipotle, Euro12, Fictional Army
3. **03_Grouping** - Alcohol Consumption, Occupation, Regiment
4. **04_Apply** - Students Alcohol Consumption, US_Crime_Rates
5. **05_Merge** - Auto_MPG, Housing, Fictitous Names
6. **06_Stats** - US_Baby_Names, Wind_Stats
7. **07_Visualization** - Chipotle, Titanic, Scores, Online Retail
8. **08_Creating_Series_and_DataFrames** - Pokémon, Iris
9. **09_Time_Series** - Apple_Stock, Getting_Financial_Data
10. **10_Deleting** - Iris, Wine

Work through all 100+ exercises from this repo!

---

## DAILY PRACTICE RHYTHM

**Weekdays (2-3 hours):**
- 0:00-0:45 → One focused problem
- 0:45-1:00 → Break / document learnings
- 1:00-1:45 → Second problem or continue first
- 1:45-2:00 → Read relevant book section
- 2:00-3:00 → (Optional) Explore related concepts

**Weekends (4-6 hours):**
- Morning: Project work
- Afternoon: Challenging problems or review
- Evening: Document week's learnings

---

## EXPECTED OUTCOMES BY PHASE END

**After Phase 1 (SQL):** 
- Comfortable with complex JOINs, window functions
- Can design normalized databases
- Write optimized queries

**After Phase 2 (Advanced SQL):**
- Handle any analytical SQL query
- Understand query optimization
- Ready for SQL interviews

**After Phase 3 (Pandas):**
- Efficient data manipulation
- Clean real-world messy data
- Create analytical pipelines

**After Phase 4 (PySpark):**
- Think in distributed computing
- Optimize Spark jobs
- Handle large-scale data

**After Phase 5 (Projects):**
- Portfolio-ready projects
- End-to-end data pipelines
- Interview-ready skills

---

## FINAL NOTES

- **Don't skip the basics** - solid foundations matter
- **Document everything** - your future self will thank you
- **Focus on understanding, not completion speed**
- **Revisit struggles** - they indicate learning opportunities
- **Build in public** - keep a GitHub repo of your work
- **Take breaks** - burnout helps no one

Good luck! You have everything you need to become proficient in 6 months.

The offline approach will actually make you stronger because you'll develop true problem-solving skills rather than relying on immediate Google/ChatGPT answers.

## 📖 Reading Progress

[[Fundamentals of Data Engineering]]
- Progress: 85/435 pages (20%)
- Best insight this week: The concept of "undercurrents" - made me realize we need better data governance
- Applied at work: Used the batch vs streaming decision framework for the new analytics pipeline
- Next: Focus on Ch 3 (Architecture) and Ch 4 (Data Storage)
```

## Folder Structure Example
```
📁 Books/
├── 📁 Reading/
│   ├── Fundamentals of Data Engineering.md ← Main book note
│   └── Designing Data-Intensive Applications.md
├── 📁 Finished/
│   └── The Phoenix Project.md
├── 📁 To Read/
│   └── Data Mesh.md
└── 📊 Reading Dashboard.md ← Dataview dashboard

📁 Notes/
├── 📁 Permanent Notes/
│   ├── Data Engineering Lifecycle.md ← Atomic concept note
│   ├── Batch vs Stream Processing.md
│   └── Data Quality Framework.md
└── 📁 Literature Notes/
    └── (Optional: one note per chapter)

