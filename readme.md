# CSAI 422 – Assignment 3  
Hana 202301071  
Weather Conversational Assistant  

---

## Overview  
In this assignment, I built a conversational assistant that can answer weather-related questions.  
The assistant can get real-time weather data, compare cities, and perform calculations when needed.  

---

## What the program can do  

### Basic Agent  
- Gets current weather for any city  
- Can also return weather forecasts  
- Uses API calls to fetch real data  

### Chain of Thought Agent  
- Breaks problems into steps  
- Uses a calculator when needed  
- Can answer questions like temperature differences  

### Advanced Agent  
- Can handle multiple cities at once  
- Runs tool calls in parallel to make it faster  
- Uses multiple steps until it reaches a final answer  
- Returns structured answers in JSON format for complex queries  

---

## How to run the project  

### 1. Install required libraries  
```bash
pip install openai requests python-dotenv
2. Create a .env file

Add your API keys like this:

API_KEY=your_api_key  
BASE_URL=your_base_url  
LLM_MODEL=gpt-4o-mini  
WEATHER_API_KEY=your_weather_api_key  
3. Run the file
python conversational_agent.py
Example questions

test by trying these :
What is the weather in Cairo?
Compare Cairo and London
Which city is warmer right now: Paris or Rome?
What is the average temperature in Cairo over the next 3 days?
What I learned

This assignment helped me understand how tool calling works with LLMs.
I also learned how to combine APIs with AI models to solve real problems.

Using Chain of Thought made the answers more accurate, and parallel execution made the program faster when comparing multiple cities.

Challenges

Some parts were tricky, especially handling tool calls safely and making sure the JSON output was correct.
Also, managing multiple steps in the advanced agent needed careful control to avoid infinite loops.


The advanced agent gave the best results because it combines reasoning, speed, and structure.
It was interesting to see how adding more logic improved both performance and accuracy.

When testing multi-city queries, I noticed parallel execution reduced response time compared to sequential execution.
I also tested different queries to check accuracy, and noticed the advanced agent performs better in comparisons.