# \# E-commerce Sales Dashboard | Power BI

# 

# An interactive, dark-themed Power BI report analysing \*\*9,951 e-commerce purchases\*\* by card provider, job title, time of day, state, language and customer.

# 

# !\[E-commerce Sales Dashboard](Dashboard.png)

# 

# \## Headline metrics

# 

# | Total revenue | Transactions | Average purchase | PM share of revenue |

# |:---:|:---:|:---:|:---:|

# | $500,956 | 9,951 | $50.34 | 50.85% |

# 

# \## Business questions

# \- Which card providers bring in the most revenue?

# \- Do customers spend more in the AM or the PM?

# \- Which job titles, states and languages contribute most?

# \- Who are the top 10 customers by spend?

# 

# \## Key insights

# \- \*\*VISA 16 digit\*\* ($85.2K) and \*\*JCB 16 digit\*\* ($84.1K) together generate about \*\*34%\*\* of revenue.

# \- Spending is almost evenly split: \*\*PM $254.7K\*\* vs \*\*AM $246.2K\*\*.

# \- \*\*Dietitians\*\* and \*\*Lawyers\*\* top the job ranking (about $1.6K each). Revenue is spread across 623 job titles, so no single profession dominates.

# \- \*\*Indiana\*\* ($9.4K), \*\*Massachusetts\*\* ($9.4K) and \*\*Mississippi\*\* ($9.1K) lead among 59 US state and territory codes.

# \- The leading languages are close: Greek ($58.3K), German ($58.0K) and Russian ($57.3K).

# 

# \## Dashboard features

# \- KPI cards for revenue, transactions, unique customers and average purchase price

# \- Slicers for card provider, language, purchase tier and card expiry year

# \- Bar charts, donut chart, map, treemap and top 10 customer table

# 

# \## Tools and skills

# \- \*\*Power BI Desktop\*\* for data modelling and report design

# \- \*\*Power Query\*\* for data preparation

# \- \*\*DAX\*\* for measures and ranking

# 

# ```DAX

# total\_revenue = SUM('final language look'\[Purchase Price])

# 

# Customer Rank =

# RANKX(ALL('final language look'\[Email]), CALCULATE(\[total\_revenue]))

# 

# PM Revenue =

# CALCULATE(\[total\_revenue], 'final language look'\[AM or PM] = "PM")

# ```

# 

# \## Repository files

# | File | Description |

# |---|---|

# | `ecommerce-sales-dashboard.pbix` | Power BI report |

# | `Dashboard.png` | Dashboard screenshot |

# | `README.md` | Project documentation |

# 

# \## How to use

# 1\. Download `ecommerce-sales-dashboard.pbix` from this repository.

# 2\. Open it in Power BI Desktop.

# 3\. Go to \*\*Page 3\*\* and use the slicers to explore the data.

# 

# \## Notes and limitations

# \- This is a portfolio project built on a practice dataset.

# \- Customers are identified by email username only, so people with the same username on different domains are counted together.

# 

# \## Author

# \*\*Ankit Upadhyay\*\*

# Email: ankitupadh00@gmail.com

