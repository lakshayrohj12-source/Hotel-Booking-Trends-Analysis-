Hotel Booking Trends & Cancellation Analysis
📌 Project Overview
This project analyzes hotel booking data to uncover trends, cancellations, customer behavior, and revenue insights.
The interactive Power BI dashboard provides a comprehensive view of booking patterns across countries, hotel types, customer segments, and seasonal variations.

The goal is to help hospitality businesses reduce cancellations, optimize revenue strategies, and improve customer retention.

📊 Dashboard Structure
The project is organized into multiple sheets, each focusing on a different aspect of hotel performance:

Overview

Key KPIs: Total Bookings, Cancellations, Cancellation %, Avg Lead Time, Avg Daily Rate (ADR)
Global map of bookings by country and hotel type
Segmentation by customer type and hotel type
Cancellation Analysis

Cancellation trends by market segment, customer type, and month
Lead time vs cancellation patterns
Deposit type impact on cancellations
Revenue & ADR Insights

ADR by distribution channel, market segment, and hotel type
Monthly ADR trends
Revenue contribution by segment
Customer Behavior

Customer type distribution (Transient, Contract, Group)
Meal plan preferences (BB, HB, FB, SC)
Repeated vs new guests
Special requests vs cancellation rate
Seasonal Trends

Bookings by month and week number
Average lead time by month
Seasonal demand peaks and troughs
🛠 Tools & Technologies
Power BI → Dashboard design, interactive visuals, storytelling
DAX → Custom measures (Cancellation Rate, Top N analysis, ADR calculations)
SQL / Python (pandas) → ETL, EDA, Data Cleaning, and Data Visualization
Excel → Initial exploration and validation
📈 Key Insights
High cancellation risk: Online Travel Agent segment accounts for ~45% of cancellations, far higher than Direct or Corporate bookings.
Seasonal ADR peaks: Average Daily Rate rises sharply in summer (July–August), with August reaching 164, compared to ~74 in January.
Customer loyalty gap: Only ~1.4K repeated guests vs 39K new guests, showing <5% retention.
Meal plan dominance: Full Board is overwhelmingly preferred (30K+ bookings), indicating demand for all‑inclusive packages.
Lead time behavior: Guests book far in advance for summer (avg 150+ days) but make last‑minute bookings in winter (~53 days).
🚀 Business Impact
Cancellation management: Target OTA bookings with stricter deposit policies or flexible rebooking options to reduce risk.
Revenue optimization: Adjust pricing dynamically to capture peak ADR in summer while offering promotions in low‑season months.
Customer retention: Launch loyalty programs and personalized offers to convert transient guests into repeat customers.
Operational efficiency: Align staffing, room assignments, and meal planning with seasonal demand peaks to reduce mismatches.
Market strategy: Focus marketing campaigns on top 5 countries by bookings and tailor promotions to their preferences.
Product development: Expand Full Board offerings and upsell premium packages, since inclusive meal plans drive majority demand.
Forecasting & planning: Use lead time insights to anticipate demand earlier, ensuring inventory and pricing strategies are proactive.
📂 Dataset
Source: Hotel booking dataset (40K+ records)
Key columns: hotel, is_canceled, lead_time, arrival_date_month, market_segment, distribution_channel, is_repeated_guest, meal, country, adr, special_requests, etc.
📌 How to Use
Open the Power BI file (Hotel_Booking_Analysis.pbix).
Navigate through sheets (Overview → Cancellations → Revenue → Customer Behavior → Seasonality).
Use slicers (Month, Country, Hotel Type, Room Type) to filter and explore insights interactively.
🧑‍💻 Author
Lakshay B-Tech student | Data Analytics & BI Enthusiast
Focused on SQL, Python, Power BI, and business storytelling for portfolio projects.
