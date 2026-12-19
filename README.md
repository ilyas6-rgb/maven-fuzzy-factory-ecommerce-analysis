# maven-fuzzy-factory-ecommerce-analysis
An e-commerce sales, traffic, and customer behaviour analysis of Maven Fuzzy Factory (472,871 sessions, 32,313 orders, $1.94M sales) using PowerShell, MySQL, and Power BI.

# Maven Fuzzy Factory: E-Commerce Sales, Traffic & Customer Behaviour Analysis

An end-to-end business intelligence and SQL analysis of **Maven Fuzzy Factory**, an online stuffed-animal retailer. Using **PowerShell, WPS Office, MySQL, and Power BI**, this project audits six connected e-commerce datasets (over 1.5 million total records) to uncover sales drivers, website conversion patterns, product refund outliers, and seasonal trends.

---

## Project Links & Full File Archive

All project files, including the raw CSVs, complete MySQL script, Power BI file (`.pbix`), and formal PDF Analytical Report—are hosted in Google Drive:

* **Full Project Files (SQL Script, '.pbix', and PDF Report):** [Open Google Drive Folder](https://drive.google.com/drive/folders/1fyRsyv-nH31dr614MJUz-YudXmiS2WH9?usp=drive_link)
* **Case Study Article — Part 1 (Untangling 15 Million Rows of Toy Store Data):** [Read on Substack](https://ilyasbalogun.substack.com/p/untangling-15-million-rows-of-toy?utm_source=share&utm_medium=android&r=6lp9v6)
* **Case Study Article — Part 2 (One Product Bear Carries 62% of this Store):** *[Read on Substack](https://ilyasbalogun.substack.com/p/one-product-bear-carries-62-of-this?r=6lp9v6&utm_campaign=post-expanded-share&utm_medium=web)*

---

## Interactive Power BI Dashboard

<img width="6150" height="3525" alt="maven fuzzy project_page-0001" src="https://github.com/user-attachments/assets/1a7d8d30-186e-4e90-a836-fe5c73f3b908" />


---

## Headline Store Scorecard (March 2012 – March 2015)

| KPI | Verified Result | What It Measures |
| :--- | :--- | :--- |
| **Total Orders** | **32,313** | Unique completed customer orders ('40,025' total bears sold; `1.24` items/order) |
| **Gross Revenue** | **$1,938,509.75** | Total sales collected before refunds |
| **Net Revised Revenue** | **$1,853,171.06** | True revenue retained after deducting all refunded items |
| **Average Order Value (AOV)** | **$59.99** | Average spend per completed order |
| **Website Sessions** | **472,871** | Total store visits across all devices and traffic sources |
| **Session Conversion Rate** | **6.83%** | Share of website visits that converted into a paid order |
| **Total Refunded Items** | **1,731** | Returned items (`4.32%` overall item refund rate) |
| **Total Refunded Amount** | **$85,338.69** | Total value refunded to customers (`4.40%` of gross sales) |

---

## Tools & Technical Workflow

* **Windows PowerShell & WPS Office:** Inspected file encoding (UTF-8 with BOM), delimiters, and exact line counts across large CSVs before loading into a database.
* **MySQL:** Built staging tables, imported all six CSVs via `LOAD DATA LOCAL INFILE`, cast text fields into proper `DATETIME`, 'DECIMAL(10,2)', and integer formats, and answered all 10 business questions.
* **Power BI & DAX:** Modeled a relational star schema (`website_sessions` → `orders` → `order_items` → `order_item_refunds`, filtered by `products`) and built an interactive executive report.

### Key Data Engineering & Modeling Highlights
1. **Pageview Row-Cap Discovery:** PowerShell line profiling revealed that `website_pageviews.csv` stopped at **1,048,575 data rows** (`1,048,576` lines including the header), the exact row ceiling of spreadsheet software. Catching this early ensured conversion rates were calculated directly from the complete `website_sessions` and `orders` tables.
3. **Automatic `NULL` Handling in MySQL:** Using `ESCAPED BY ''` during CSV import cleanly converted `83,328` literal `"NULL"` text values in direct/untagged marketing columns into true SQL `NULL`s.
4. **Downhill Filter Direction (`1 → *`) in Power BI:** Product-level revenue and order metrics were calculated directly from `order_items` (rather than `orders`) so product visuals slice accurately without double-counting multi-bear baskets, while keeping top-of-funnel **Website Sessions (`473K`)** static across product selections.

---

## Key Business Findings

* **One Flagship Bear Carries 62.47% of Sales:** *The Original Mr. Fuzzy* generated **$1,211,057.74** across **24,226 orders**, outselling the other three bears combined (*The Forever Love Bear* at **$347,702.04**, *The Birthday Sugar Panda* at **$229,260.15**, and *The Hudson River Mini bear* at **$150,489.82**).
* **Volume vs. Revenue Trade-Off:** *The Hudson River Mini bear* ($29.99) outsold *The Birthday Sugar Panda* ($45.99) in unit volume (**5,018 vs. 4,985**), despite generating less total revenue due to its lower entry price.
* **Refund Outlier on Sugar Panda:** While overall store returns are low (`4.32%`), *The Birthday Sugar Panda* has a **6.04% refund rate** (`301` returns), nearly **5x higher** than *The Hudson River Mini bear* (`1.28%`).
* **Heavy Google Search & Desktop Reliance:** Among the `389,543` sessions with tracked UTM tags, `gsearch` drives **81.13%** (`316,035` visits) compared to `bsearch` (**16.13%**) and `socialbook` (**2.74%**). By device, **desktop** leads at **69.16%** (`327,027` visits), while **mobile** represents **30.84%** (`145,844` visits).
* **Seasonal Peaks vs. Spring Slowdown:** Revenue exceeds **$200K/month** from **November through February** (peaking in February at **~$228K**), but drops below **$130K/month** from **April through July** (troughing in May at **~$118K**).

---

## Six Recommendations for Management

1. **Diversify Beyond Mr. Fuzzy:** Highlight *The Forever Love Bear* ($59.99) and *The Hudson River Mini bear* ($29.99) on homepage banners and checkout prompts to lift non-*Mr. Fuzzy* revenue share from **37.5% to 45%+**.
2. **Audit Sugar Panda Returns:** Review return feedback, stitching quality, and listing photos for *The Birthday Sugar Panda* to cut its **6.04%** refund rate below **3.0%**.
3. **Optimize Mobile Checkout:** Streamline mobile product pages and add one-tap mobile wallets (Apple Pay / Google Pay) to capture the **30.84%** mobile traffic share *(a +1.0% lift in mobile conversion adds ~1,458 orders and ~$87K in sales)*.
4. **Fix Missing UTM Tags & Broaden Ad Spend:** Enforce UTM tracking across all email/social links to reduce the `83,328` untagged visits below **10%** while scaling Bing and social retargeting.
5. **Run Spring & Summer Gift Campaigns:** Launch Mother’s Day (May), graduation (May–June), and summer birthday promos to boost **April–July** revenue by **15%–20%**.
6. **Bundle the Mini Bear at Checkout:** Offer checkout add-on prompts (*"Add a Mini Bear for $20"*) or free shipping above $75 to lift Average Order Value from **$59.99 to $65.00+**.
