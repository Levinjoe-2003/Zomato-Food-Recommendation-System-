# 🍽 Hybrid ML + LLM Food Recommendation System

## 🚀 Overview
This project implements a **Hybrid Recommendation System** that combines 
**Machine Learning (FP-Growth + Association Rules)** with a 
**Large Language Model (LLM)** to generate intelligent and engaging 
food add-on recommendations.

The ML layer ensures statistical relevance, while the LLM layer enhances 
user interaction with fun and creative messaging.

---

## 🧠 Architecture

User Cart  
↓  
FP-Growth Candidate Generator  
↓  
Association Rule Mining (Support, Confidence, Lift)  
↓  
Category-Aware Meal Flow Filtering  
↓  
Top-N Recommendations per Missing Category  
↓  
LLM Fun & Creative Message Generation  
↓  
Final User Output  

---

## 📊 Dataset Design

- Synthetic transaction-level dataset  
- Structured using Order ID format  
- Each cart stored as multiple rows under same order ID  
- Four categories: Primary, Side, Dessert, Beverage  
- Logical constraints enforced (Veg/Non-Veg consistency, meal pairing rules)

---

## 🔍 Machine Learning Component

### Algorithm Used
- FP-Growth for frequent itemset mining  
- Association rule mining using Support, Confidence, Lift  

### Why FP-Growth?
- Efficient for transactional datasets  
- Avoids excessive candidate generation  
- Scalable for real-time systems  

---

## 🧩 Category-Aware Recommendation Logic

Meal flow enforcement:

Primary → Side → Dessert → Beverage

- Detects missing categories  
- Recommends top 3 items per missing category  
- Applies popularity fallback if no rule exists  
- Ensures structured and logical recommendations  

---

## 🤖 LLM Integration

The LLM layer:

- Receives structured recommendations  
- Generates fun and persuasive upsell messages  
- Improves user engagement  
- Enhances conversion probability  

Example Output:

> That Chicken Biryani deserves a power-up! Add some Chicken Tikka, finish sweet with Gulab Jamun, and cool it down with a Cold Coffee!



## 🏆 Key Features

- Hybrid ML + LLM architecture  
- Structured category-wise recommendations  
- Business logic enforced meal flow  
- Robust fallback mechanism  
- Scalable and production-ready design  

---

## 🚀 Future Improvements

- User-level personalization  
- Time-aware recommendations  
- Reinforcement learning optimization  
- A/B testing of LLM tones  
- Streamlit UI deployment  

---

Developed as part of a hackathon project demonstrating hybrid AI system design combining statistical learning and generative AI.
