# MercadoLibre — Purchase Funnel & User Retention Analysis (SQL)

Project from the **TripleTen Data Analyst** program. Using SQL, I analyzed MercadoLibre's purchase funnel (Jan 1 – Aug 31, 2025) and user retention by monthly cohort, broken down by **10 Latin American countries**, and turned the results into an executive report with recommendations.

## Business questions
1. What is the conversion rate between each key funnel stage, and where is the biggest drop-off?
2. How does that drop-off vary by country?
3. How well are users retained over time (D7, D14, D21, D28)?
4. How does retention vary by country?

## Tools
- SQL (event funnels, conversion rates, cohort retention)
- Google Sheets (result tables and executive report)

## 1. Purchase funnel
Six stages: `select_item → add_to_cart → begin_checkout → add_shipping_info → add_payment_info → purchase`

| Stage | % of users |
|---|---|
| select_item | 76.90% |
| add_to_cart | 11.01% |
| begin_checkout | 4.00% |
| add_shipping_info | 2.42% |
| add_payment_info | 2.09% |
| purchase | 1.25% |

- **The biggest drop is select_item → add_to_cart:** only 14.3% move forward (85.7% are lost).
- Next is add_to_cart → begin_checkout, where 63.6% are lost.
- In the end, only **1.25%** of users purchase.

### By country
| Country | Add to cart | Purchase |
|---|---|---|
| Uruguay | 22.73% | 4.55% |
| Bolivia | 9.68% | 3.23% |
| Mexico | 13.22% | 2.48% |
| Peru | 10.00% | 1.82% |
| Argentina | 8.75% | 1.25% |
| Chile | 17.53% | 1.03% |
| Brazil | 8.90% | 0.68% |
| Ecuador | 10.17% | 0.00% |
| Colombia | 9.70% | 0.00% |
| Paraguay | 9.52% | 0.00% |

- Most countries also lose the most users between product view and cart.
- In Ecuador and Colombia nobody purchased after adding payment info; in Paraguay nobody moved from cart to checkout.
- Mexico (2.48%) is the most reliable benchmark: Uruguay, Bolivia and Paraguay have very few users (~21–31), so their rates swing a lot.

## 2. Retention by cohort
Users grouped by sign-up month; % still active after 7, 14, 21 and 28 days.

| Cohort | D7 | D14 | D21 | D28 |
|---|---|---|---|---|
| 2025-01 | 86.2% | 56.2% | 24.1% | 3.0% |
| 2025-02 | 86.8% | 56.0% | 24.6% | 2.7% |
| 2025-03 | 87.7% | 56.8% | 26.6% | 3.0% |
| 2025-04 | 87.2% | 53.9% | 23.0% | 2.0% |
| 2025-05 | 86.0% | 54.5% | 26.2% | 3.0% |
| 2025-06 | 85.9% | 55.1% | 25.2% | 2.1% |

- Retention falls quickly: on average **D7 ≈ 86.6% → D14 ≈ 55.4% → D21 ≈ 25.0% → D28 ≈ 2.6%**.
- The steepest loss happens between **D21 and D28**.
- Best cohort: March; weakest: April.

### By country
- **Mexico** retains best overall (D14 55.8%, D21 25.5%, D28 3.1%); Brazil has the best D7 (87.2%) and Peru the best D28 (3.2%).
- **Bolivia and Ecuador** retain worst (Ecuador has the lowest D7, 79.1%).
- Colombia, Chile and Argentina have the lowest D28 (1.6%–1.8%).

## Recommendations
- **Fix the product page → cart step first**, since that's where 85.7% of users are lost: show the final price with shipping upfront, visible reviews, a clearer add-to-cart button and reminders for viewed products. Then tackle cart abandonment with notifications or coupons.
- Review payment and shipping methods in Ecuador, Colombia and Brazil, where users reach payment but don't buy.
- Strengthen engagement in weeks 3–4: personalized notifications between days 14 and 21, rewards for repeat purchases, and onboarding that drives a first purchase quickly.
- Collect more data before making big decisions in countries with few users.

## What I learned
Many users browse products, but few decide to buy: intent is lost before the cart. Most users stop coming back after the third week, so attracting users isn't enough; they need reasons to return. And comparing countries with very few users can be misleading.

---
**Author:** Manuel Ernesto Acosta Tirado — Mechatronics Engineer & Data Analyst
