# 🏠 Logical House Price Predictor

[![Streamlit App](https://shields.io)](https://streamlit.app)
[![Python](https://shields.io)](https://python.org)
[![Pandas](https://shields.io)](https://pydata.org)

An interactive web application built with **Streamlit** that estimates the market valuation of residential properties in **Pakistani Rupees (PKR)** based on land size (in Marlas), number of floors, and core structural features.

🚀 **Live App:** **[https://streamlit.app]([https://streamlit.app](https://logical-home-price-predictor.streamlit.app/))**

---

## ✨ Key Features

* **Instant Market Valuation:** Dynamically calculates **Land Value**, **Construction Value**, and **Total Estimated Price** in PKR as you adjust property dimensions.
* **Smart Structural Validation:** Automatically evaluates whether the entered bedroom count exceeds a realistic structural threshold (`Marlas × 2 × Floors`) and displays a warning if the room count may inflate the valuation.
* **Interactive Visualization Modes:** Switch seamlessly from the sidebar between four distinct data views:
  * **Vertical Bar Chart** (Default)
  * **Horizontal Bar Chart**
  * **Pie Chart Ratio** (Area distribution mapping Land vs. Structure)
  * **Detailed Cost Breakdown Table** (Itemized line-by-line PKR calculation)
* **Mobile-Friendly Metric Wrapping:** Custom CSS styling ensures large PKR figures wrap cleanly across desktop and mobile viewports without text truncation.

---

## 🧮 Valuation Rules & Pricing Matrix

The predictor applies a transparent, rule-based pricing model tailored to Pakistani residential measurements (Marlas):

| Property Component | Base Rate (PKR) | Allowed Input Range |
| :--- | :--- | :--- |
| **Land Size** | `1,500,000` per Marla | `1.0 – 200.0` Marlas |
| **Floors** | `2,000,000` per Floor | `1 – 5` Floors |
| **Bedrooms** | `800,000` per Bedroom | `1 – 30` Bedrooms |
| **Kitchens** | `600,000` per Kitchen | `1 – 10` Kitchens |
| **Garage Capacity** | `400,000` per Car Space | `0 – 10` Cars |

$$\text{Total Estimated Price} = \text{Land Value} + \text{Construction Value}$$

---

## 🛠️ Tech Stack

* **[Python](https://python.org):** Core valuation logic and structural validation rules
* **[Streamlit](https://streamlit.io):** Interactive frontend UI, sidebar controls, metric cards, and native charts
* **[Pandas](https://pydata.org):** Data structuring for charts and itemized cost tables

---

## 👨‍💻 Author

Built by **[Muhammad Mujtaba Kazmi](https://github.com/kazmimujtaba95-cloud)**  
Try the live calculator here: **[logical-home-price-predictor.streamlit.app]**
