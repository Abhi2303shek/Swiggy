# 🍽️ Swiggy Restaurant Data Analysis – Bangalore Market Study
## 📌 Project Overview
This project analyzes Swiggy restaurant data to uncover insights about:
> Cuisine dominance
> Pricing patterns
> Rating distribution
> Delivery performance
> Area-level opportunities
> Premium vs non-premium quality comparison
The dataset includes restaurant-level information such as price, ratings, cuisine types, delivery time, and geographic location.

## 🧹 Data Cleaning & Transformation
1️⃣ Standardization
> Removed whitespace inconsistencies.
> Standardised city names.
> Cleaned cuisine labels.

## 2️⃣ Cuisine Normalisation
The original food_type column contained multiple cuisines per restaurant.

### Example:
#### Biryani,North Indian,Chinese

This was transformed into a long-form structure using explode():

restaurant_id | cuisine
101           | Biryani
101           | North Indian
101           | Chinese

This prevents multi-value cell bias and enables accurate aggregation.

## 3️⃣ Aggregation Safety

Since cuisines were exploded:
Restaurant-level metrics were re-aggregated before area-level analysis.
Avoided duplication bias in ratings and pricing.

## 📈 Key Visual Insights
1️⃣ Top 5 Cuisines Dominating Bangalore

Identified the most common cuisines based on unique restaurant count.

📌 Insight:
North Indian and Chinese dominate the market, followed by Biryani and South Indian cuisines.

2️⃣ Best Areas to Order From (Rating + Delivery)
A composite score was created using:
High average rating
Low average delivery time

📌 Insight:
Certain areas consistently outperform others in both satisfaction and delivery efficiency.

3️⃣ Does Premium Pricing Guarantee Quality?

Restaurants were segmented into:
Budget (<200)
Mid (200–400)
Premium (>400)

Comparison of rating distributions showed:

📌 Insight:
Premium restaurants are not always significantly better rated.
Price does not automatically guarantee higher customer satisfaction.

4️⃣ Expansion Strategy – Where Should a New Restaurant Open?

Created an Area × Cuisine Opportunity Heatmap using:
Opportunity Score =
Average Rating / Restaurant Count
High rating + Low supply = High opportunity.

📌 Insight:
Certain cuisine-area combinations show strong potential for new restaurant entry.

🧠 Business Recommendations
📍 Focus expansion on high-rating but low-supply cuisines.
💰 Premium pricing should align with service quality to justify positioning.
🚚 Delivery efficiency is a competitive differentiator.
🍽️ Areas with high cuisine diversity show mature competition.
📊 Underserved areas offer first-mover advantage opportunities.

## 🛠️ Tools Used
Python
Pandas
Matplotlib
Seaborn
Data Cleaning & Feature Engineering
Exploratory Data Analysis (EDA)

📂 Project Structure
├── visual.ipynb
├── swiggy.ipynb
├── swiggy.csv
├── swiggy_cleaned.csv
├── README.md

## 🚀 Key Takeaways

1. Cuisine normalisation is critical for multi-category datasets.
2. Exploded datasets require careful re-aggregation to avoid bias.
3. Area-level insights provide actionable business strategy.
4. Pricing does not directly equate to perceived quality.
5. Data-driven expansion decisions outperform intuition.
