# 🧪 Pandas Self-Quiz — Weeks 7, 8 & 9
### Phase 3: Pandas Fundamentals · Data Practice Problems

> **How to use this file:**
> Read each question, write your answer in your head (or on paper), then expand the answer block.
> Mark each question **✅ Got it / ⚠️ Shaky / ❌ Missed it** so you know what to revisit.
> Re-attempt any ❌ question after 48 hours.

---

## 🗂️ WEEK 7 — DataFrame Basics & Data Cleaning

### Week 7.1 — Titanic: Fundamentals

---

**Q1.** You run `df["Fare"]` and `df[["Fare"]]` on the same DataFrame. What is the type of each result, and when would you need each?

<details>
<summary>Answer</summary>

`df["Fare"]` → **`pd.Series`** (1D). Use for calculations, boolean masking, plotting a single variable.

`df[["Fare"]]` → **`pd.DataFrame`** (2D, single column). Use when a function requires a DataFrame input (e.g., sklearn estimators, `.merge()` targets, displaying with column headers).

**The rule:** Single brackets = Series. Double brackets = DataFrame. The extra set of brackets is a list of column names, not magic syntax.

</details>

---

**Q2.** What is wrong with this filter, and how do you fix it?

```python
df[df["Age"] > 30 & df["Pclass"] == 1]
```

<details>
<summary>Answer</summary>

**Bug:** Python's operator precedence evaluates `&` before `>` and `==`. The expression is parsed as `df["Age"] > (30 & df["Pclass"]) == 1` — completely wrong.

**Fix:** Wrap every condition in parentheses:

```python
df[(df["Age"] > 30) & (df["Pclass"] == 1)]
```

**Rule:** In Pandas boolean indexing, always use `&` (AND), `|` (OR), `~` (NOT) — never Python's `and`, `or`, `not`. And **always parenthesise each condition**.

</details>

---

**Q3.** Name two differences between `df.sort_values("Fare")` and `df.sort_values("Fare", inplace=True)`.

<details>
<summary>Answer</summary>

1. **Return value:** `sort_values()` without `inplace` returns a **new DataFrame** — the original `df` is unchanged. With `inplace=True` it modifies `df` and returns `None`.

2. **Modern best practice:** `inplace=True` is being progressively deprecated across pandas. Prefer reassignment: `df = df.sort_values("Fare")`. This is also safer in method chains.

**Bonus edge case:** If you write `df.sort_values("Fare")` without reassigning, the result is discarded. Classic silent bug.

</details>

---

**Q4.** You create `df["family_size"] = df["SibSp"] + df["Parch"]`. Some rows have `NaN` in the result even though both source columns have values. Why?

<details>
<summary>Answer</summary>

If **either** source column has a `NaN` in that row, the sum also becomes `NaN` — this is **NaN propagation**. Arithmetic on NaN always returns NaN.

**Fix options:**
```python
# Option A — fill NaN before summing
df["family_size"] = df["SibSp"].fillna(0) + df["Parch"].fillna(0)

# Option B — use .add() with fill_value
df["family_size"] = df["SibSp"].add(df["Parch"], fill_value=0)
```

</details>

---

**Q5.** Write a one-liner that produces a DataFrame showing: the count of missing values, the percentage missing, and the dtype — for every column that has at least one missing value. Sort by percentage descending.

<details>
<summary>Answer</summary>

```python
(
    pd.DataFrame({
        "missing_count": df.isnull().sum(),
        "missing_pct":   (df.isnull().sum() / len(df) * 100).round(2),
        "dtype":         df.dtypes
    })
    .query("missing_count > 0")
    .sort_values("missing_pct", ascending=False)
)
```

**Why this matters:** Raw counts without percentages give no context. A column with 177 missing values in a 891-row dataset (20%) is very different from 177 missing in 1,000,000 rows (0.02%).

</details>

---

**Q6.** After filtering `df` to only survivors and resetting nothing, what happens to the index? How do you get a clean 0-based index?

<details>
<summary>Answer</summary>

The **original index labels are preserved** after boolean filtering. If row 5, 18, 42 were survivors, your new DataFrame has index `[5, 18, 42, ...]` — not `[0, 1, 2, ...]`.

This causes bugs when you do positional access with `.iloc` later or try to align with another DataFrame.

**Fix:**
```python
df_survivors = df[df["survived"] == 1].reset_index(drop=True)
# drop=True prevents the old index from becoming a column
```

</details>

---

### Week 7.2 — Netflix: Data Cleaning

---

**Q7.** What is the difference between `fillna("Unknown")` and `replace("N/A", "Unknown")`? When would you need both?

<details>
<summary>Answer</summary>

- `fillna("Unknown")` targets **actual NaN** values — cells that Pandas recognised as missing on load (i.e., `np.nan`, `None`, empty cells in CSV).
- `replace("N/A", "Unknown")` targets the **string `"N/A"`** — a value that loaded as a real string, not as NaN.

**When you need both:** Excel and survey exports often have a mix — some cells are truly empty (→ NaN), others are filled with placeholder strings like `"N/A"`, `"-"`, `"Unknown"`, `"n/a"`. You'd do:

```python
df["col"].replace(["N/A", "-", "n/a", "none"], np.nan).fillna("Unknown")
```

</details>

---

**Q8.** You convert `date_added` to datetime using `pd.to_datetime(df["date_added"])`. It raises an error. What argument do you add, and what do you check afterward?

<details>
<summary>Answer</summary>

Add `errors='coerce'`:
```python
df["date_added"] = pd.to_datetime(df["date_added"], errors="coerce")
```

`errors='coerce'` converts unparseable values to **`NaT`** (Not a Time) instead of raising an error.

**Always check afterward:**
```python
print(df["date_added"].isnull().sum())   # count NaT values introduced
```
If NaTs are unexpected, inspect the raw values that failed: `df[df["date_added"].isnull()]["date_added_raw"]`.

</details>

---

**Q9.** What does `.dt.strftime("%B %Y")` produce? Give an example output.

<details>
<summary>Answer</summary>

It formats a datetime as a **human-readable string** using strftime format codes.

`%B` = full month name, `%Y` = 4-digit year.

Example: a date of `2021-03-15` → `"March 2021"`.

Useful for reporting labels, x-axis ticks, and groupby keys that need to display as readable month labels.

</details>

---

**Q10.** You want to check if the `duration` column `"90 min"` or `"3 Seasons"` is a Movie or Show entry. Write the regex to extract just the number, and explain what you must do after `str.extract()`.

<details>
<summary>Answer</summary>

```python
df["duration_value"] = df["duration"].str.extract(r"(\d+)")[0].astype(float)
```

**Breaking it down:**
- `r"(\d+)"` — regex with a capture group `(...)` matching one or more digits
- `str.extract()` returns a **DataFrame** (one column per capture group) — index `[0]` gets the first group as a Series
- `.astype(float)` — the extracted value is still a **string** (`object` dtype). You **must cast it** to numeric before doing any arithmetic

**Edge case:** If no match, `str.extract()` returns `NaN` for that row — which is why `astype(float)` works (NaN is valid in float columns but not int).

</details>

---

**Q11.** You use `df["rating"].map(rating_map)` where `rating_map` is a dict. Three ratings in the data aren't in the dict. What happens, and how do you handle it?

<details>
<summary>Answer</summary>

Unmapped keys return **`NaN`** silently — pandas won't raise an error. Your result has unexpected NaN values.

**Handle it:**
```python
df["age_category"] = df["rating"].map(rating_map).fillna("Unknown")
```

**Best practice:** Always call `df["rating"].unique()` before building your mapping dict, so you know every value that exists. This prevents silent NaN leakage.

</details>

---

**Q12.** Why is `ffill()` (forward fill) on the `cast` column of the Netflix dataset semantically wrong, even though it works without errors?

<details>
<summary>Answer</summary>

`ffill()` propagates the **previous row's cast** into a missing cast field. But adjacent rows in the Netflix dataset are **different shows** — their casts have nothing to do with each other.

Forward fill is only semantically correct when consecutive rows belong to the same entity and a missing value should logically inherit from the prior time step (e.g., filling missing sensor readings in a time series for a single device).

**Correct approach for Netflix:** `df["cast"].fillna("Unknown Cast")`.

This is a great reminder: **a function running without errors doesn't mean it's doing the right thing.**

</details>

---

### Week 7.3 — Stack Overflow: Messy Real-World Data

---

**Q13.** A DataFrame has 90 columns. What's a better way to inspect it than `df.head()`?

<details>
<summary>Answer</summary>

```python
df.head(3).T   # Transpose — each column becomes a row, much more readable
```

Other useful patterns for wide DataFrames:
```python
df.iloc[:5, :10]           # First 5 rows, first 10 columns
df.dtypes.to_string()      # All dtypes without truncation
df.columns.tolist()        # Full list of column names
```

</details>

---

**Q14.** What are the two operators to use for multi-select boolean indicator columns, and why can't you use `pd.get_dummies()` for them?

<details>
<summary>Answer</summary>

Use `.str.contains()` to create boolean indicators for multi-select fields:
```python
df["uses_python"] = df["languages"].str.contains("Python", na=False, case=False).astype(int)
```

**Why not `pd.get_dummies()`:** `get_dummies` treats each unique value in a column as a separate category. A cell value like `"Python;JavaScript;SQL"` is treated as one unique string — not three separate categories. It won't split it.

`get_dummies` works correctly for **single-value categoricals** (e.g., `"Consumer"` / `"Corporate"`). For multi-select, you must use `.str.contains()` or split+explode+get_dummies+groupby.max().

</details>

---

**Q15.** You use `pd.cut()` to bin `YearsCodePro`. Some values are `"Less than 1 year"` strings. What do they become after `pd.to_numeric(errors='coerce')`, and what `pd.cut` argument ensures age=0 is captured?

<details>
<summary>Answer</summary>

`pd.to_numeric(errors='coerce')` converts `"Less than 1 year"` (and any non-numeric string) to **`NaN`** — coercion silently turns bad values into NaN.

To handle these, parse them before binning:
```python
def parse_years(val):
    if "less than 1" in str(val).lower(): return 0.5
    if "more than 50" in str(val).lower(): return 51
    return pd.to_numeric(val, errors="coerce")
```

For `pd.cut`, use `include_lowest=True` to ensure the **first bin captures its lower boundary** (e.g., `(0, 2]` by default excludes 0 — `include_lowest=True` makes it `[0, 2]`).

</details>

---

## 🗂️ WEEK 8 — Grouping, Aggregation & Merging

### Week 8.1 — Titanic: GroupBy & Pivot Tables

---

**Q16.** What is the conceptual model behind every `.groupby()` call?

<details>
<summary>Answer</summary>

**Split → Apply → Combine:**

1. **Split:** The DataFrame is divided into groups based on the groupby key(s)
2. **Apply:** A function is run independently on each group
3. **Combine:** Results are stacked back into a single DataFrame/Series

Understanding this model makes `.apply()`, `.transform()`, and `.agg()` all intuitive — they differ only in what the applied function returns and how the combine step handles it.

</details>

---

**Q17.** You groupby `"pclass"` and call `.mean()` on the `"survived"` column. What does the result represent, and why does this work on a 0/1 column?

<details>
<summary>Answer</summary>

The result is the **survival rate per class** — expressed as a proportion between 0 and 1.

It works because the mean of a binary (0/1) column is mathematically equal to the proportion of 1s:

`mean = sum(values) / count(values) = count_of_1s / total = proportion survived`

Multiply by 100 for a percentage:
```python
df.groupby("pclass")["survived"].mean().mul(100).round(1)
```

</details>

---

**Q18.** What is the modern syntax for named aggregations in pandas (post-0.25)? Write an example that produces `survival_rate`, `mean_age`, and `count` columns.

<details>
<summary>Answer</summary>

```python
df.groupby("pclass").agg(
    count         = ("survived", "count"),
    survival_rate = ("survived", "mean"),
    mean_age      = ("age",      "mean")
).round(3)
```

**Syntax:** `new_col_name = ("source_column", "aggregation_function")`

**Why this is better than the old dict syntax:** It produces a **flat column index** directly — no MultiIndex to flatten afterward. The old `{"col": ["mean", "sum"]}` syntax creates a MultiIndex.

</details>

---

**Q19.** What is the difference between `pivot_table` and `crosstab`? When would you use each?

<details>
<summary>Answer</summary>

| | `pivot_table` | `crosstab` |
|---|---|---|
| Default behaviour | Aggregates a values column | Counts frequency of combinations |
| `aggfunc` | Any (mean, sum, etc.) | count by default, or `normalize` for % |
| Input | One DataFrame | Two or more arrays/columns |
| Use case | Sales by region, survival rate by class | Frequency tables, contingency tables |

**Use `crosstab` when:** you want to count how many rows fall into each combination of two categorical variables, and optionally normalise to proportions.

**Use `pivot_table` when:** you want to aggregate a third variable (like mean fare, sum of sales) across two dimensions.

</details>

---

**Q20.** You use `pd.cut()` with `bins=[0, 18, 30, 50, 100]`. A passenger aged exactly 18 — which bin does they fall into? How do you control this?

<details>
<summary>Answer</summary>

With default `right=True`, bins are **left-open, right-closed**: `(0, 18]`, `(18, 30]`, etc.

A passenger aged exactly **18 falls into the `(0, 18]` bin** (the first bin — 18 is included because the right edge is closed).

**To include the left edge of the first bin** (for age=0): use `include_lowest=True`, which makes the first bin `[0, 18]` instead of `(0, 18]`.

**To make all bins left-closed, right-open:** use `right=False`.

</details>

---

**Q21.** What is the difference between `.agg()`, `.transform()`, and `.apply()` after a `groupby`? Write one sentence for each.

<details>
<summary>Answer</summary>

- **`.agg()`** — collapses each group to a **scalar** (one value per group); the result has fewer rows than the input.
- **`.transform()`** — returns a result with the **same shape and index** as the input; use this to add group-level information back to every row of the original DataFrame.
- **`.apply()`** — most flexible; the function can return a scalar, Series, or DataFrame; slowest option and should be used only when `.agg()` or `.transform()` can't express the logic.

**Classic use of transform:**
```python
# Add the group mean to each row (for z-score, comparison, etc.)
df["class_mean_fare"] = df.groupby("pclass")["fare"].transform("mean")
```

</details>

---

### Week 8.2 — Superstore: Time Series Grouping

---

**Q22.** `resample()` requires a DatetimeIndex. What is the correct modern frequency alias for month-end, quarter-end, and year-end aggregation in pandas ≥ 2.2?

<details>
<summary>Answer</summary>

| Period | Old (deprecated) | New (pandas ≥ 2.2) |
|---|---|---|
| Month end | `"M"` | `"ME"` |
| Quarter end | `"Q"` | `"QE"` |
| Year end | `"A"` or `"Y"` | `"YE"` |

The `E` suffix stands for **end-of-period** anchoring. Using the old aliases in pandas ≥ 2.2 raises a `FutureWarning`.

</details>

---

**Q23.** You want the top 10 customers by total sales. What is wrong with this code?

```python
df.groupby("customer_name")["sales"].sum().nlargest(10)
```

<details>
<summary>Answer</summary>

Actually — nothing is wrong with this specific case. `nlargest(10)` works on a Series returned by `.sum()`.

**The pattern that *does* break:** trying to use `nlargest` after a multi-column `.agg()` that returns a DataFrame. You must `.reset_index()` first:

```python
# ❌ Breaks — nlargest on a grouped DataFrameGroupBy object
df.groupby("customer_name").agg(...).nlargest(10, "total_sales")  # may work but fragile

# ✅ Safe — reset_index first, then nlargest on the flat DataFrame
df.groupby("customer_name").agg(...).reset_index().nlargest(10, "total_sales")
```

**Also watch for:** use `nunique()` for order count — `count()` counts rows including duplicates.

</details>

---

**Q24.** Walk through the steps to calculate year-over-year revenue growth from daily transaction data.

<details>
<summary>Answer</summary>

```python
# 1. Set DatetimeIndex
df_ts = df.set_index("order_date").sort_index()

# 2. Resample to yearly totals
yearly = df_ts["sales"].resample("YE").sum()

# 3. Simplify index to year integer (optional, for readability)
yearly.index = yearly.index.year

# 4. pct_change gives YoY growth rate
yoy = pd.DataFrame({
    "total_sales":  yearly,
    "yoy_growth_%": (yearly.pct_change() * 100).round(1)
})
```

**Edge case:** The first year has `NaN` for YoY (no prior year). This is correct — do not fill with 0.

</details>

---

**Q25.** What does `cumsum()` do, and what is the one thing you must do before applying it to a time series?

<details>
<summary>Answer</summary>

`cumsum()` computes the **running total** — each value in the result is the sum of all preceding values (including the current one).

**You must sort by date first:**
```python
df_ts = df.set_index("order_date").sort_index()
cumulative = df_ts["sales"].resample("D").sum().fillna(0).cumsum()
```

If the data is unsorted, `cumsum()` produces a nonsensical running total — it accumulates in whatever order the rows happen to be in.

</details>

---

### Week 8.3 — IMDb: Merging

---

**Q26.** Explain the four join types in `pd.merge()`. Which one should be your default starting point and why?

<details>
<summary>Answer</summary>

| Join | Keeps |
|---|---|
| `inner` | Only rows where the key exists in **both** DataFrames |
| `left` | All rows from the **left** DataFrame; NaN where no match in right |
| `right` | All rows from the **right** DataFrame; NaN where no match in left |
| `outer` | All rows from **both**; NaN where no match on either side |

**Start with `left` join** as your default. Reasoning: you almost always have a primary table (all the rows you want to keep) that you're enriching with data from a secondary table. Left join ensures you never lose primary table rows due to missing data in the secondary table.

After a left join, always check: `merged["right_key_col"].isnull().sum()` to see how many left rows had no match.

</details>

---

**Q27.** You merge two DataFrames and the result has 3x more rows than expected. What most likely happened?

<details>
<summary>Answer</summary>

The join key is **not unique** in one or both DataFrames — causing a **cartesian explosion** (fan-out).

Example: if a movie appears 3 times in the left table and 4 times in the right table with the same key, the merge produces 12 rows for that key.

**How to diagnose:**
```python
pd.merge(df_left, df_right, on="movie_id", validate="1:1")
# validate raises ValueError if the join isn't truly 1-to-1
# Use "1:m", "m:1", or "m:m" to match your actual relationship
```

**Fix:** Deduplicate the relevant table before merging, or choose the correct validate type so you understand the intended relationship.

</details>

---

**Q28.** Both DataFrames have a column called `"rating"`. After merging, what happens? How do you control this explicitly?

<details>
<summary>Answer</summary>

Pandas automatically appends `_x` and `_y` suffixes to differentiate them:
- `rating_x` = left DataFrame's rating
- `rating_y` = right DataFrame's rating

**Control it explicitly with `suffixes`:**
```python
pd.merge(df_left, df_right, on="movie_id", suffixes=("_internal", "_external"))
```

**After merging, resolve the conflict:**
```python
merged["rating_final"] = merged["rating_internal"].fillna(merged["rating_external"])
merged = merged.drop(columns=["rating_internal", "rating_external"])
```

**Pro tip:** Always use `indicator=True` to add a `_merge` column showing `"left_only"`, `"right_only"`, or `"both"` — invaluable for debugging merge issues.

</details>

---

**Q29.** What is a **junction table** (bridge table), and when do you need one?

<details>
<summary>Answer</summary>

A junction table (also called a bridge or associative table) stores the **many-to-many relationship** between two entities.

**You need it when:** one entity can relate to many of another, and vice versa. Example: a movie can have many actors, and an actor can appear in many movies.

Structure:
```
movies: movie_id, title, ...
actors: actor_id, actor_name
movie_actors: movie_id, actor_id   ← junction table
```

To get movies with their actors:
```python
movies.merge(movie_actors, on="movie_id").merge(actors, on="actor_id")
```

Each movie row is duplicated N times (once per actor) — this is correct and expected.

</details>

---

**Q30.** What does `pd.concat([df1, df2], ignore_index=True)` do differently from `pd.concat([df1, df2])`?

<details>
<summary>Answer</summary>

Without `ignore_index=True`, the original index labels from both DataFrames are preserved. If both had a `0-N` range index, you get **duplicate index values** in the result — two rows with index 0, two with index 1, etc. This breaks `.loc[]` lookups and causes subtle alignment bugs.

With `ignore_index=True`, the concatenated result gets a **fresh, sequential integer index** starting from 0.

**Always use `ignore_index=True`** when stacking DataFrames vertically unless you have a specific reason to preserve the original index (e.g., date-based index from different years).

</details>

---

## 🗂️ WEEK 9 — Advanced Pandas Operations

### Week 9.1 — COVID: Time Series Transformation

---

**Q31.** What is the difference between wide format and long format data? Which does Pandas prefer for computation, and why?

<details>
<summary>Answer</summary>

**Wide format:** One row per entity, one column per time point/category. Easy for humans to read, hard to compute on.
```
country | Jan | Feb | Mar
US      | 100 | 200 | 350
India   | 50  | 120 | 300
```

**Long format:** One row per (entity, time point) combination. Hard to read, easy to compute.
```
country | date | cases
US      | Jan  | 100
US      | Feb  | 200
India   | Jan  | 50
```

**Pandas prefers long format** for computation because:
- `groupby`, `plot`, `resample`, `pivot_table` all work on a single column of values + identifier columns
- Wide format requires column iteration (slow, fragile)
- Tidy data principle: one variable per column, one observation per row

`melt()` = wide → long. `pivot()` / `pivot_table()` = long → wide.

</details>

---

**Q32.** What is the argument signature for `pd.melt()`, and what does each argument do?

<details>
<summary>Answer</summary>

```python
pd.melt(
    df,
    id_vars=["country", "province"],   # columns to keep as identifier (not melted)
    value_vars=["1/22/20", "1/23/20"], # columns to melt into rows (omit = all non-id cols)
    var_name="date",                   # name for the new "variable" column
    value_name="cases"                 # name for the new "value" column
)
```

- `id_vars` — the column(s) that identify each row (don't get melted)
- `value_vars` — the columns whose headers become values in `var_name` (if omitted, all non-id columns are melted)
- `var_name` — what to call the column that holds the former column headers
- `value_name` — what to call the column that holds the former cell values

</details>

---

**Q33.** You calculate daily new COVID cases with `df["daily"] = df["cumulative"].diff()`. Some values are negative. Why, and what do you do?

<details>
<summary>Answer</summary>

**Why negative:** Some countries corrected (downward) their historical cumulative counts — data restatements. The diff() sees the decrease and returns a negative number.

Also, **without groupby**: `diff()` applied to the entire column will subtract the last row of country A from the first row of country B — crossing group boundaries — producing nonsensical negatives.

**Fix 1 — always diff within groups:**
```python
df["daily"] = df.groupby("country")["cumulative"].diff()
```

**Fix 2 — handle corrections:**
```python
df["daily_clipped"] = df["daily"].clip(lower=0)   # treat corrections as 0 new cases
# OR keep negatives for transparency and flag them
df["is_correction"] = df["daily"] < 0
```

</details>

---

**Q34.** Why must you use `groupby().rolling()` or `groupby().transform(lambda x: x.rolling(7).mean())` instead of just `df["col"].rolling(7).mean()` for multi-country COVID data?

<details>
<summary>Answer</summary>

`df["col"].rolling(7).mean()` treats the entire column as one continuous sequence. When it crosses from the last row of country A to the first row of country B, it averages values across countries — producing completely wrong results at every country boundary.

**Correct pattern:**
```python
df["rolling_7d"] = (
    df.groupby("country")["daily"]
    .transform(lambda x: x.rolling(7, min_periods=1).mean())
)
```

`transform` applies the rolling within each country group and returns a same-length Series with the original index preserved.

</details>

---

**Q35.** What is the difference between `stack()` and `melt()`?

<details>
<summary>Answer</summary>

Both move data from wide to long, but they operate on different things:

| | `melt()` | `stack()` |
|---|---|---|
| Operates on | Arbitrary columns you specify | Column **index levels** |
| Requires | Any DataFrame | MultiIndex columns |
| Output | Long DataFrame with new id column | DataFrame/Series with row MultiIndex |
| Reversal | `pivot()` / `pivot_table()` | `unstack()` |

**`melt`** — the workhorse for standard wide→long conversion (date columns → rows).

**`stack/unstack`** — for reshaping when you already have a MultiIndex column structure (e.g., after a multi-value `pivot_table` or after `groupby` with multiple aggregations).

</details>

---

**Q36.** What is a lag feature? Write the code to create a 7-day lag for COVID daily cases, correctly handling multiple countries.

<details>
<summary>Answer</summary>

A **lag feature** is the value of a variable from N time steps in the past. It's used in time series analysis to model autocorrelation and in ML to give models access to historical context.

- `shift(1)` = yesterday's value
- `shift(7)` = same day last week

```python
df["lag_7d"] = df.groupby("country")["daily_cases"].shift(7)
```

**Critical:** Use `groupby().shift()` — not just `.shift()`. Without groupby, `shift(7)` would pull values from the previous country's rows at country boundaries, creating data leakage.

**In ML:** lag features must be created before the train/test split. Creating them after splitting on the full DataFrame leaks future information into training data.

</details>

---

**Q37.** `interpolate()` fills interior NaN gaps in a Series. What does it NOT fill, and how do you handle those?

<details>
<summary>Answer</summary>

`interpolate()` does **not fill leading NaNs** (NaN at the start before any valid value) **or trailing NaNs** (NaN at the end after the last valid value). It can only interpolate *between* two known values.

```python
# Series: [NaN, NaN, 3, NaN, 7, NaN]
# After interpolate: [NaN, NaN, 3, 5, 7, NaN]
#                     ↑↑ not filled            ↑ not filled
```

**Handle leading NaN:** `bfill()` — fill from the next valid value backward.
**Handle trailing NaN:** `ffill()` — propagate the last valid value forward.

```python
series.interpolate().ffill().bfill()
```

</details>

---

### Week 9.2 — Netflix: Advanced Text

---

**Q38.** You explode the `cast_list` column. The result has 50,000 rows instead of the original 8,000. Is this a bug?

<details>
<summary>Answer</summary>

**No — it's correct and expected.**

`explode()` creates one row per element in each list. If the average show has ~6 cast members, 8,000 × 6 ≈ 48,000 rows.

After exploding you have a **normalised** representation: one row per (show, actor) pair. This is exactly what you need for actor frequency counts, filtering, and join operations.

**Always verify** the explosion made sense:
```python
# Average list length should match the row multiplication factor
avg_len = netflix["cast_list"].dropna().apply(len).mean()
print(f"Avg cast size: {avg_len:.1f} → expected rows ≈ {len(netflix) * avg_len:.0f}")
```

</details>

---

**Q39.** Name four `.str` accessor methods and give a one-line use case for each.

<details>
<summary>Answer</summary>

```python
# 1. .str.strip() — remove leading/trailing whitespace
df["country"] = df["country"].str.strip()

# 2. .str.contains(pat, na=False) — boolean mask for filtering
mask = df["description"].str.contains("heist", case=False, na=False)

# 3. .str.split(sep) — create a list from a delimited string
df["genres"] = df["listed_in"].str.split(", ")

# 4. .str.len() — count characters in each string
df["title_length"] = df["title"].str.len()

# Bonus:
# .str.replace(pat, repl, regex=True) — regex-powered find-and-replace
# .str.extract(r"(\d+)") — pull out first capture group match
# .str.count(pat) — count occurrences of a pattern per string
```

**Key rule:** All `.str` methods return `NaN` for `NaN` input cells — they don't raise errors. Always use `na=False` in `.str.contains()` to get `False` instead of `NaN`.

</details>

---

**Q40.** Why is `pd.get_dummies()` wrong for a multi-genre column like `"listed_in"`, and what is the correct pattern?

<details>
<summary>Answer</summary>

`get_dummies()` treats each **unique cell value** as one category. A cell containing `"Documentaries, International Movies"` is treated as one category — not two. You'd get a column for the exact string `"Documentaries, International Movies"` rather than separate columns for each genre.

**Correct pattern:**
```python
# 1. Explode — one genre per row, preserving show_id
genre_exploded = (
    netflix[["show_id", "listed_in"]]
    .assign(genre=lambda x: x["listed_in"].str.split(", "))
    .explode("genre")
)

# 2. get_dummies on the single-value genre column
genre_dummies = pd.get_dummies(genre_exploded.set_index("show_id")["genre"])

# 3. Collapse back to one row per show — max() on 0/1 = 1 if appeared at all
genre_indicators = genre_dummies.groupby("show_id").max()
```

</details>

---

**Q41.** When doing a full-text search with `.str.contains()`, what two arguments should you always pass, and why?

<details>
<summary>Answer</summary>

```python
df["col"].str.contains("search term", na=False, regex=False)
```

1. **`na=False`** — without it, NaN cells return `NaN` (not `False`), which propagates through boolean filtering and causes `ValueError` or unexpected results.

2. **`regex=False`** — without it, special regex characters in your search term (`.`, `*`, `(`, `[`) are interpreted as regex metacharacters. Searching for `"C++"` without `regex=False` raises an error (unbalanced `+`). For literal string search, always set `regex=False`.

</details>

---

**Q42.** What is the itertools pattern for finding actor co-occurrences, and why not use a join?

<details>
<summary>Answer</summary>

```python
from itertools import combinations
from collections import Counter

co_occurrence = Counter()
for cast_list in netflix["cast_list"].dropna():
    for pair in combinations(sorted(cast_list), 2):
        co_occurrence[pair] += 1

co_occurrence.most_common(10)
```

**Why not a self-join:** A self-join on the exploded cast table (`cast_exploded.merge(cast_exploded, on="show_id")`) would work but produces an enormous intermediate DataFrame: if a show has 10 actors, you get 100 rows (10×10), then you'd filter out self-pairs. For 50,000 exploded rows, the self-join cartesian product is ~2.5 billion pairs — memory death.

**The `combinations` approach** directly generates only the unique unordered pairs (n choose 2), which is `n*(n-1)/2` — far more efficient.

</details>

---

### Week 9.3 — Superstore: apply & Optimisation

---

**Q43.** What is the performance hierarchy for data transformation operations in Pandas, from fastest to slowest?

<details>
<summary>Answer</summary>

**Fastest → Slowest:**

1. **NumPy vectorised operations** — direct array arithmetic, C speed: `df["a"] * df["b"]`
2. **Pandas built-in methods** — `.sum()`, `.mean()`, `.str.replace()` — optimised in C/Cython
3. **`apply()` with a built-in function** — `df["col"].apply(sum)` — slightly slower than direct
4. **`apply()` with a custom Python function** — pure Python loop over rows: slow
5. **Python `for` loop over rows** — `for idx, row in df.iterrows()` — worst possible, never use in production

**Rule:** Always try vectorisation first. Use `apply()` only for logic you genuinely cannot express as column arithmetic or string methods.

</details>

---

**Q44.** When does `.apply(func, axis=1)` receive a scalar vs a Series?

<details>
<summary>Answer</summary>

- **`Series.apply(func)`** (no axis argument) → `func` receives each **cell value** as a **scalar**
- **`DataFrame.apply(func, axis=1)`** → `func` receives each **row** as a **`pd.Series`** (with column names as the index)
- **`DataFrame.apply(func, axis=0)`** → `func` receives each **column** as a **`pd.Series`** (with row index as the index)

```python
# Scalar input (Series.apply)
df["discount_tier"] = df["discount"].apply(categorise_discount)   # func(0.15) → "Medium"

# Row Series input (DataFrame.apply axis=1)
df["margin"] = df.apply(lambda row: row["profit"] / row["sales"], axis=1)
#                                    ↑ row is a Series: {"profit": 50, "sales": 200, ...}
```

Confusing these is the most common `apply` bug.

</details>

---

**Q45.** What is the difference between `np.where()` and `np.select()`? Write a two-condition example of each.

<details>
<summary>Answer</summary>

**`np.where(condition, true_val, false_val)`** — binary (two outcomes):
```python
df["is_profitable"] = np.where(df["profit"] > 0, 1, 0)
```

**`np.select(conditions, choices, default)`** — multiple conditions/outcomes:
```python
conditions = [df["profit"] > 1000, df["profit"] > 0, df["profit"] == 0]
choices    = ["High Profit",        "Profitable",     "Break Even"]

df["profit_category"] = np.select(conditions, choices, default="Loss")
```

Conditions are evaluated in order — the **first matching condition wins**. Always include a `default` to handle unmatched rows.

Both are **vectorised** and far faster than an `apply()` with if/elif chains.

</details>

---

**Q46.** What does `.pipe(func)` do, and what is the key constraint on every function used in a pipe chain?

<details>
<summary>Answer</summary>

`.pipe(func)` passes the DataFrame as the **first argument** to `func`, returning whatever `func` returns. It enables method chaining for multi-step transformations:

```python
df_result = (
    df
    .pipe(add_profit_metrics)
    .pipe(add_time_features)
    .pipe(filter_valid_orders, min_sales=1)   # extra args passed after df
)
```

**Key constraint:** Every pipe function **must return a DataFrame** (or the correct type for the next step). If any function returns `None` (e.g., because it uses `inplace=True` internally), the chain breaks with a `NoneType has no attribute` error.

</details>

---

**Q47.** What is the `include_groups=False` argument and when is it required?

<details>
<summary>Answer</summary>

When you use `groupby().apply(func)`, the grouping columns are included in the group DataFrame passed to `func` by default. In pandas ≥ 2.2, this raises a `DeprecationWarning` and will eventually be removed.

`include_groups=False` tells pandas to **exclude the groupby key columns from the group DataFrame** passed to `func`:

```python
df.groupby("pclass").apply(my_func, include_groups=False)
```

**Always include it** in any `groupby().apply()` call to be forward-compatible and suppress warnings.

</details>

---

**Q48.** You suspect `.apply()` is slowing your pipeline. How do you benchmark two implementations to confirm?

<details>
<summary>Answer</summary>

```python
import timeit

N = 1000   # number of iterations

def apply_version():
    return df.apply(lambda r: r["profit"] / r["sales"], axis=1)

def vectorised_version():
    return df["profit"] / df["sales"]

t_apply = timeit.timeit(apply_version, number=N)
t_vec   = timeit.timeit(vectorised_version, number=N)

print(f"apply:       {t_apply:.3f}s  ({t_apply/N*1000:.2f}ms avg)")
print(f"vectorised:  {t_vec:.3f}s  ({t_vec/N*1000:.2f}ms avg)")
print(f"Speedup:     {t_apply/t_vec:.1f}x")
```

In Jupyter you can also use `%%timeit` cell magic for quick comparisons.

**Typical results:** For simple arithmetic, vectorised is **10–100x faster**. On 1M+ rows, `apply(axis=1)` can take minutes; vectorised takes milliseconds.

</details>

---

## 🗂️ MIXED / TRICKY — Edge Cases Across All Weeks

---

**Q49.** You `groupby("country")` and call `.diff()`. Some countries only have 1 row. What does `diff()` return for them?

<details>
<summary>Answer</summary>

`diff()` returns **`NaN`** for the first row of every group (since there's no prior row to subtract from). For countries with only one row, that row's diff is `NaN`.

This is correct and expected — you can't compute a difference with no prior value. Handle it with:
```python
df["daily"].fillna(0)      # treat as 0 new cases (appropriate for cumulative diff)
# or
df.dropna(subset=["daily"])  # drop if the NaN row is meaningless
```

</details>

---

**Q50.** `pct_change()` returns `inf` on some rows. Why, and how do you clean it?

<details>
<summary>Answer</summary>

`pct_change()` computes `(current - previous) / previous`. When `previous = 0`:

`x / 0 = inf` (Python float division by zero returns `inf`, not an error)

**Clean it:**
```python
df["growth"] = df["col"].pct_change().replace([np.inf, -np.inf], np.nan)
```

Or with `np.where`:
```python
df["growth"] = np.where(df["col"].shift(1) == 0, np.nan, df["col"].pct_change())
```

**Context matters:** `inf` growth could mean "went from 0 to some value" — which is a real event (first case in a country). Sometimes you want to keep it as NaN, sometimes you want to flag it as a "new onset" event.

</details>

---

**Q51.** What is the `validate` parameter in `pd.merge()` and what does `"1:1"` do?

<details>
<summary>Answer</summary>

`validate` checks the cardinality of the merge and **raises a `MergeError`** if the join doesn't match the expected relationship:

```python
pd.merge(df_left, df_right, on="movie_id", validate="1:1")   # both sides must be unique on key
pd.merge(df_left, df_right, on="movie_id", validate="1:m")   # left unique, right can repeat
pd.merge(df_left, df_right, on="movie_id", validate="m:1")   # left can repeat, right unique
pd.merge(df_left, df_right, on="movie_id", validate="m:m")   # no uniqueness check
```

**Use this in production pipelines.** Unexpected fan-out (cartesian explosion) is one of the most common and hard-to-spot data pipeline bugs. `validate` catches it immediately with a clear error rather than silently producing millions of wrong rows.

</details>

---

**Q52.** `groupby` by default drops rows where the groupby key is `NaN`. How do you keep them?

<details>
<summary>Answer</summary>

Use `dropna=False` (available since pandas ≥ 1.1):

```python
df.groupby("embarked", dropna=False)["survived"].mean()
```

Without `dropna=False`, passengers with missing `Embarked` values are silently excluded from the analysis — which is fine sometimes, but can skew your aggregate if the missingness is systematic (e.g., all missing Embarked passengers are first class).

**Always document** how you handle NaN keys in groupby operations.

</details>

---

## 📊 Progress Tracker

| # | Topic | ✅ Got it | ⚠️ Shaky | ❌ Missed |
|---|---|---|---|---|
| Q1 | Series vs DataFrame `[]` vs `[[]]` | | | |
| Q2 | Compound boolean indexing parentheses | | | |
| Q3 | `sort_values` inplace vs reassign | | | |
| Q4 | NaN propagation in arithmetic | | | |
| Q5 | Missing value audit one-liner | | | |
| Q6 | Index preservation after filter | | | |
| Q7 | `fillna` vs `replace` | | | |
| Q8 | `pd.to_datetime(errors='coerce')` + NaT check | | | |
| Q9 | `.dt.strftime()` format codes | | | |
| Q10 | `str.extract(regex)` + mandatory cast | | | |
| Q11 | `.map()` and unmapped NaN handling | | | |
| Q12 | Why `ffill` on Netflix cast is wrong | | | |
| Q13 | Inspecting wide DataFrames | | | |
| Q14 | Multi-select indicators: `.str.contains` vs `get_dummies` | | | |
| Q15 | `pd.cut` + `include_lowest` + messy text bins | | | |
| Q16 | Split-Apply-Combine mental model | | | |
| Q17 | Survival rate = mean of 0/1 | | | |
| Q18 | Named agg syntax | | | |
| Q19 | `pivot_table` vs `crosstab` | | | |
| Q20 | `pd.cut` bin edge inclusion | | | |
| Q21 | `agg` vs `transform` vs `apply` | | | |
| Q22 | `resample` frequency aliases (ME/QE/YE) | | | |
| Q23 | `nlargest` after `reset_index` | | | |
| Q24 | YoY growth steps | | | |
| Q25 | `cumsum` + sort requirement | | | |
| Q26 | Join types + left join as default | | | |
| Q27 | Cartesian explosion + `validate` | | | |
| Q28 | Merge column conflicts + `suffixes` | | | |
| Q29 | Junction table concept | | | |
| Q30 | `concat` + `ignore_index` | | | |
| Q31 | Wide vs long format | | | |
| Q32 | `pd.melt()` argument signature | | | |
| Q33 | Negative `diff()` and cross-group boundary bug | | | |
| Q34 | `groupby().rolling()` for multi-entity time series | | | |
| Q35 | `stack()` vs `melt()` | | | |
| Q36 | Lag features + `groupby().shift()` | | | |
| Q37 | `interpolate()` — what it doesn't fill | | | |
| Q38 | `explode()` row count increase | | | |
| Q39 | `.str` accessor methods | | | |
| Q40 | `get_dummies` on multi-value column — correct pattern | | | |
| Q41 | `str.contains(na=False, regex=False)` | | | |
| Q42 | `itertools.combinations` for co-occurrence | | | |
| Q43 | Performance hierarchy | | | |
| Q44 | `apply` scalar vs Series input | | | |
| Q45 | `np.where` vs `np.select` | | | |
| Q46 | `.pipe()` and constraint | | | |
| Q47 | `include_groups=False` | | | |
| Q48 | Benchmarking with `timeit` | | | |
| Q49 | `diff()` NaN for single-row groups | | | |
| Q50 | `pct_change()` and `inf` | | | |
| Q51 | `merge(validate=)` | | | |
| Q52 | `groupby(dropna=False)` | | | |

---

> **Review cadence:**
> First pass → mark ✅/⚠️/❌ on each question.
> Immediately re-do all ❌ questions.
> Return to all ⚠️ questions in 48 hours.
> Return to all questions in 1 week for retention check.
