# Consumer Product Freight Insights for Walmart's Supply Chain

## Project Overview

This project analyzes the U.S. Department of Transportation's **Freight Analysis Framework (FAF)** to help logistics companies, supply chain operators and Walmart's supply chain team understand how consumer goods move across the country. Using Tableau, we built an interactive dashboard and a set of analyses on freight origins, interstate corridors, commodity value, shipping distance, transportation mode and long-term trade trends. The findings feed into recommendations on distribution network design, mode selection and capacity planning.

This was a Business Intelligence final project. The repository holds the presentation, slide images, dashboard files and data documentation.

![Title Slide](https://github.com/dheerajshetty07/walmart-supply-chain-freight-analytics/blob/main/images/slides/Slide1.PNG?raw=true)

---

## Business Problem

Walmart runs one of the largest retail logistics networks in the world. Small changes in where freight originates, how far it travels and which mode carries it can change transportation cost and delivery speed at scale. Public freight data could answer these questions, but it is large and hard to read in raw form.

This project asks five questions:
1. Where does U.S. freight originate, and which interstate corridors carry the most?
2. Which commodities matter most to a general-merchandise retailer?
3. How far does freight travel, and what does that imply for distribution center placement?
4. Which transportation modes carry the most volume and value?
5. How is trade evolving, and what does the forecast mean for future capacity?

![Agenda](https://github.com/dheerajshetty07/walmart-supply-chain-freight-analytics/blob/main/images/slides/Slide2.PNG?raw=true)

---

## Project Objectives

The dashboard has three aims:
- **Visibility:** show freight distribution patterns across the U.S. and key regions.
- **Decision support:** give stakeholders evidence for resource allocation and cost reduction.
- **Responsiveness:** help Walmart's supply chain team react to market and supply chain changes.

The key metrics behind these aims:

| Metric | Visual | Why it matters |
|---|---|---|
| Most valuable commodities | Tree map | Shows which product categories deserve the most logistics attention |
| Mode of transportation | Pie chart | Shows how freight is split across truck, rail, air, water and other modes |
| Yearly evolution of trade | Line chart (value and volume) | Reveals growth, disruption and recovery patterns |
| Trade type (domestic vs. import) | U.S. map and pie chart | Separates domestic distribution from international sourcing |
| Freight distribution | U.S. map | Highlights geographic logistics hotspots |

![Project Objectives](https://github.com/dheerajshetty07/walmart-supply-chain-freight-analytics/blob/main/images/slides/Slide3.PNG?raw=true)

---

## Data Overview

**Source:** [FHWA / BTS Freight Analysis Framework (FAF5)](https://www.bts.gov/faf)

FAF combines data sources such as the Commodity Flow Survey and international trade data into one estimate of freight movement. The dataset used here has about **496K observations and 53 variables**.

| Attribute | Description |
|---|---|
| Geography | Domestic origin and destination regions, plus foreign regions |
| Commodity | SCTG2 (Standard Classification of Transported Goods) |
| Mode | Truck, rail, water, air, pipeline, multiple modes and mail, other |
| Trade type | Domestic, import, export |
| Metrics | Tons, value (2017 constant dollars), ton-miles |
| Distance | Distance bands |
| Forecast | Projections through 2050 |

**Analytical notes:**
- Values are in **2017 constant dollars**, so year-over-year comparisons are not distorted by inflation.
- Tons and value measure different things. Tons shows physical load on the network. Value shows economic importance. Many findings below depend on comparing the two.
- FAF data is modeled and estimated, not a count of every shipment. Treat it as a reliable view of patterns rather than exact shipment-level truth.

![Data Overview](https://github.com/dheerajshetty07/walmart-supply-chain-freight-analytics/blob/main/images/slides/Slide4.PNG?raw=true)

---

## Key Insights

### 1. Where Freight Starts: Origin States

Origin volume shows where supply is concentrated. For a retailer, it points to the regions that can supply the network, and to the regions where a disruption such as a storm, port closure or labor action would be felt most.

**Insight:** Texas is the clear leader and moves more than twice the freight of the next state. California and Florida follow, each moving over 1 million tons. The densest freight activity sits in southern and midwestern states, which acts as a backbone for interstate trade. Texas's lead is large enough that it can be treated as a strategic region. Network resilience planning, such as backup suppliers and alternate routes, should weigh Texas heavily.

**Visualization:** U.S. map of freight volume by origin state (2023, tons).

![Freight Volume by Origin State](https://github.com/dheerajshetty07/walmart-supply-chain-freight-analytics/blob/main/images/slides/Slide5.PNG?raw=true)

### 2. How Freight Flows: Interstate Corridors

Origin totals don't show where freight goes. Origin-destination pairs identify the corridors where capacity, carrier relationships and routing matter most.

**Insight:** Texas to Louisiana is the busiest corridor in 2023, at over 188K tons and well ahead of every other pair. The top corridors are mostly in the South and Midwest. This shows freight concentrating in neighboring-state pairs, which is consistent with the short-haul pattern found later in the analysis. These corridors are candidates for negotiated carrier capacity or dedicated lanes.

**Visualization:** Bar chart of top interstate freight corridors by volume (2023).

![Interstate Corridors](https://github.com/dheerajshetty07/walmart-supply-chain-freight-analytics/blob/main/images/slides/Slide6.PNG?raw=true)

### 3. What Moves: Commodities Relevant to Walmart

The FAF covers everything from coal to pharmaceuticals, and most of it is not relevant to a retailer. We narrowed the commodity list to categories that match Walmart's offerings, then compared them by value and by volume.

**Insight (value):** Electronics, pharmaceuticals ($175B), textiles and leather ($148B) and furniture ($64B) lead the retail-relevant categories. These are the categories where delays or damage cost the most per shipment.

**Insight (volume):** Ranking the same categories by weight changes the picture. The commodities with high value and low weight give the best economics, because transport cost is driven largely by weight and distance while revenue is driven by value. These products can justify faster, more expensive modes and tighter inventory control.

**Visualization:** Leading commodities by trade value, then by trade volume (2023).

![Commodities by Value](https://github.com/dheerajshetty07/walmart-supply-chain-freight-analytics/blob/main/images/slides/Slide7.PNG?raw=true)
![Commodities by Volume](https://github.com/dheerajshetty07/walmart-supply-chain-freight-analytics/blob/main/images/slides/Slide8.PNG?raw=true)

### 4. How Far It Travels: Distance Analysis

Distance is one of the most useful variables for network design, because it links directly to where distribution centers should be.

**Insight (value):** Trips under 100 miles carried the highest freight value in 2023 (over $544B), followed by 100–249 and 250–499 miles. Value falls steeply beyond 500 miles. Most of the economic activity in freight is local and regional, not cross-country.

**Insight (volume):** Volume follows the same pattern as value. The two agree, so the short-haul conclusion does not depend on which measure you use. Long-haul freight exists but is a small share of the total. That supports regional distribution centers positioned within 100–250 miles of retail demand.

**Visualization:** Total freight value and volume by distance band (2023).

![Value by Distance](https://github.com/dheerajshetty07/walmart-supply-chain-freight-analytics/blob/main/images/slides/Slide9.PNG?raw=true)
![Volume by Distance](https://github.com/dheerajshetty07/walmart-supply-chain-freight-analytics/blob/main/images/slides/Slide10.PNG?raw=true)

### 5. How It Moves: Transportation Mode

Mode choice trades off cost, speed, capacity and reliability. We compared modes on two measures, because a mode that is small by weight can be large by value.

**Insight (volume):** Water accounts for the largest share of volume at 57.1%, which reflects bulk and import-heavy flows. Trucks account for 10.6% and are central to regional replenishment. Air and multimodal each carry under 1% and serve niche, time-sensitive needs.

**Insight (value):** Water leads again, with truck and air next. Air's share by value is much larger than its share by weight, which fits high-value cargo such as electronics and pharmaceuticals. Pipeline and rail serve specialized roles, and multimodal and mail carry a small share.

The practical reading is that no single mode wins. Water supports international sourcing, trucks handle domestic distribution, and air is a premium option for high-value or urgent goods.

**Visualization:** Pie charts of mode share by volume and by value.

![Mode by Volume](https://github.com/dheerajshetty07/walmart-supply-chain-freight-analytics/blob/main/images/slides/Slide11.PNG?raw=true)
![Mode by Value](https://github.com/dheerajshetty07/walmart-supply-chain-freight-analytics/blob/main/images/slides/Slide12.PNG?raw=true)

### 6. How Trade Is Changing: Yearly Evolution and Forecast

Network investments last for years, so past trends and forecasts matter as much as the current snapshot.

**Insight:** Trade value and volume dipped around 2019–2020, consistent with a global disruption, then grew steadily from 2021. Value rises faster than volume, which means the mix is shifting toward higher-value goods rather than just more tonnage. By 2050, trade value nearly doubles while volume grows more moderately. Capacity decisions should therefore track value-intensive segments, and tons alone would understate the change.

**Visualization:** Line chart of trade value and volume over time, including FAF forecasts to 2050.

![Yearly Evolution of Trade](https://github.com/dheerajshetty07/walmart-supply-chain-freight-analytics/blob/main/images/slides/Slide13.PNG?raw=true)

---

## Results and Insights

**Key findings:**
- **Short-haul dominates:** most freight moves under 250 miles, so regional distribution is central.
- **Texas is the epicenter:** it is the top origin state and anchors the top corridor with Louisiana.
- **Water and truck are critical:** they lead across volume and value, with different roles.
- **High-value goods drive trends:** electronics and pharmaceuticals carry disproportionate economic weight.
- **Recovery is strong:** value has grown steadily since the 2020 dip, and forecasts keep rising.

![Key Findings](https://github.com/dheerajshetty07/walmart-supply-chain-freight-analytics/blob/main/images/slides/Slide14.PNG?raw=true)

**Recommendations:**

| Recommendation | Rationale |
|---|---|
| Expand regional fulfillment centers within 100–250 miles of urban retail hubs | Most freight value and volume moves short distances, so closer nodes cut cost and delivery time |
| Prioritize high-value, low-weight goods for faster modes and tighter inventory control | Higher value per shipment makes premium transport and close tracking worthwhile |
| Use trucks and pipelines for domestic flows and sustain water partnerships for imports | Matches each mode to its strength |
| Monitor long-term trade value growth | Helps anticipate capacity limits and align capital investment with fast-growing segments |

![Recommendations](https://github.com/dheerajshetty07/walmart-supply-chain-freight-analytics/blob/main/images/slides/Slide15.PNG?raw=true)

---

## Challenges and Lessons Learned

- **Data cleaning:** the raw files had inconsistent formatting and missing values, so we needed extensive filtering and join operations before analysis.
- **Tableau integration:** state names and labels came from separate metadata and had to be joined manually. This needed calculated fields and data type conversions.
- **Data formatting:** distance was stored as numeric codes. We built calculated fields to turn them into readable labels such as "< 100 mi".

The main lesson is that metadata management is half the work in public-data BI projects. Lookup tables for geography, commodity and mode are as important as the facts table.

![Challenges Faced](https://github.com/dheerajshetty07/walmart-supply-chain-freight-analytics/blob/main/images/slides/Slide16.PNG?raw=true)

---

## Interactive Dashboard

The dashboard combines the tree map, pie charts, line chart and U.S. map in one view, with filters so stakeholders can explore by commodity, mode, trade type and year.

![Dashboard](https://github.com/dheerajshetty07/walmart-supply-chain-freight-analytics/blob/main/images/slides/Slide17.PNG?raw=true)

---

## Limitations and Next Steps

- FAF values are modeled estimates, and the distance and mode categories are broad.
- The commodity selection for "Walmart-relevant" goods is a judgment call based on SCTG2 categories, not Walmart's actual product mix.
- FAF contains no cost data, so recommendations rely on distance, weight and value as proxies for cost.
- **Next steps:** add transportation cost or fuel data, run a scenario analysis for distribution center placement, and add a ton-miles view.

![Thank You](https://github.com/dheerajshetty07/walmart-supply-chain-freight-analytics/blob/main/images/slides/Slide18.PNG?raw=true)

---

## Repository Structure
walmart-supply-chain-freight-analytics/
├── README.md
├── data/metadata/FAF5_metadata.xlsx
├── presentation/Business-Intelligence-Final-Project.pdf
└── images/slides
