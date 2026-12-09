# Interview Preparation

## Part 1: Technical questions

### 1. Explain a LEFT JOIN.
A LEFT JOIN returns every row from the left table, plus the matching rows from the right table. Where there is no match, the right-side columns are NULL.

```sql
SELECT c.customer_id, c.name, o.order_id
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id;
```
This lists all customers, including those who never ordered. I use it to find gaps, e.g. `WHERE o.order_id IS NULL` gives customers with no orders. An INNER JOIN would drop them.

### 2. How do you handle missing data?
I first find out how much is missing and why: `df.isna().mean()` shows the share per column, and I ask whether it is random or systematic. Then I choose based on the case:
- **Drop** rows or columns when very little is missing, or the column is mostly empty and not useful.
- **Impute** with the median for skewed numeric data, the mean for roughly symmetric data, or the mode for categories.
- **Flag it**: add an `is_missing` column when the absence itself carries meaning.
- **Ask the data owner** when the cause is a collection problem.

I always document what I did, because imputation can bias results.

### 3. Mean versus median: when do you use each?
The mean is the arithmetic average and is sensitive to outliers. The median is the middle value and is robust to them. For roughly symmetric data they are similar. For skewed data such as income, house prices or transaction amounts, the median better describes a typical value. Example: if nine customers spend 10 and one spends 1,000, the mean is 109 but the median is 10.

### 4. What does a p-value mean?
A p-value is the probability of seeing a result at least as extreme as the one observed, **assuming the null hypothesis is true**. A small p-value (commonly below 0.05) means the data is unlikely under the null, so we reject it. It is **not** the probability that the null is true, and it does not measure the size or importance of an effect. I report it alongside the effect size and a confidence interval.

### 5. How would you investigate a sudden drop in sales?
1. **Confirm it is real**: check for data pipeline or tracking errors, and compare against a known source.
2. **Define it**: when did it start, how large is it, and is it versus last week or last year (seasonality)?
3. **Segment it**: break down by product, region, channel, customer type and device to see whether the drop is concentrated or broad.
4. **Break down the metric**: sales = traffic × conversion × average order value. Which component moved?
5. **Check causes**: price changes, stock-outs, promotions ending, site or app releases, competitor moves, holidays, payment failures.
6. **Report**: state the finding, the evidence, the likely cause, a recommended action, and what I would monitor next.

---

## Part 2: Behavioural questions (STAR)

> Edit these with your real details. Keep them true; interviewers ask follow-ups.

### Story 1: Tell me about a time you solved a difficult problem with data.
- **Situation:** During my capstone, I worked with [dataset, e.g. a transactions dataset of N rows] that had [problem, e.g. duplicates, inconsistent date formats and X% missing values].
- **Task:** I needed a clean, reliable dataset to answer [business question] before the project deadline.
- **Action:** I profiled the data in pandas, removed [N] duplicate records, standardised dates and categories, imputed [column] using the median, and wrote the checks into a reusable cleaning script. I validated the totals against [source/summary].
- **Result:** The cleaned data let me show [finding, e.g. that X segment drove Y% of revenue]. The script cut my re-run time from [A] to [B], and the repository README documents each step.

### Story 2: Tell me about a time you worked in a team or handled a challenge or feedback.
- **Situation:** In [a study group / project / peer review], [specific challenge, e.g. my first chart confused a reviewer].
- **Task:** I had to [improve the clarity of my analysis / align with teammates on the approach].
- **Action:** I [asked for specific feedback, simplified the chart to one message, added a clear title and annotation, and re-tested it with a peer].
- **Result:** [Outcome, e.g. the revised version was understood in under a minute, and the feedback improved my visuals in later assignments].
