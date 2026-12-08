#Project 2, Part 2

Author: Vanessa Molina

Updated: December 4, 2026 Project Overview: While using Python, perform a data analysis of five Food Network recipe webpages. The purpose of this project is to practice web scraping from a website of your choice. After the information is scraped, I practiced organizing the data into a pandas DataFrame, cleaning the data, answering questions, and creating visualizations. This analysis can provide insight into common recipe ingredients, preparation methods, and serving amounts.

Questions: The notebook investigates five questions:
  1. Most common ingredients: Which ingredients appear most frequently across the five recipes?
  2. Recipe ingredient counts: Which recipe contains the most ingredients?
  3. Cooking methods: What cooking methods are most often used in the recipes (e.g., baking, air frying, simmering)?
  4. Serving sizes: What is the minimum and maximum number of servings for each recipe?
  5. Ingredient substitutions: What ingredients are commonly substituted (e.g., eggs)?
Imports - Libraries Used:
  - Requests – to send a request to FoodNetwork to download their HTML content for each recipe.
  - BeautifulSoup – Reads the HTML file to gather the information
  - Pandas – To organize the information into DataFrames.
  - NumPy – To support missing/unavailable values
  - Seaborn and Matplotlib – for visualizations
  - JSON – used in the scraper to extract the information from the websites.
  - Regular Expressions (re) – used to standardize the ingredients.

Imports - Data Used: Five Food Network recipe webpages were scraped using Requests and BeautifulSoup. Recipe information was extracted from the webpages' JSON-LD structured data.
  - Shrimp Fra Diavolo: https://www.foodnetwork.com/recipes/giada-de-laurentiis/shrimp-fra-diavolo-recipe-1942481
  - Salmon Baked in Foil: https://www.foodnetwork.com/recipes/giada-de-laurentiis/salmon-baked-in-foil-recipe-1914818
  - Sour Cream Noodle Bake: https://www.foodnetwork.com/recipes/sour-cream-noodle-bake0-2145182
  - Lemon Garlic Shrimp and Grits: https://www.foodnetwork.com/recipes/food-network-kitchen/lemon-garlic-shrimp-and-grits-recipe-1973610
  - Winter Minestrone: https://www.foodnetwork.com/recipes/giada-de-laurentiis/winter-minestrone-recipe-1942096 The scraped information was organized into a pandas DataFrame containing recipe names, URLs, ingredients, instructions, and serving sizes. A cleaned version of the recipe data was created to standardize ingredient names, remove measurements, and prepare the information for analysis.

Visualizations:
  - A horizontal bar chart to display the top five most frequently used ingredients across the five recipes.
  - A bar chart to compare the number of ingredients included in each recipe.
  - A bar chart to showcase the frequency of cooking methods mentioned in the recipe instructions.
  - A grouped bar chart to compare the minimum and maximum serving sizes for each recipe.
  - A table to display whether substitution-related keywords were found in each recipe. There were no substitutions found, so a visualization was not necessary for this question.

Challenges: Throughout this project, I encountered several challenges while scraping and analyzing the Food Network webpages.
  - Website access restrictions: Initially, Food Network blocked my scraping requests and returned an HTTP 403 error. 
    - This was addressed by adding request headers to include a browser User-Agent and other header information.
    - Additional, one of the original recipes I wanted to scrape was the Roman Style Chicken recipe. However, Food Network denied me access so I replaced it with the Shrimp Fra Diavolo recipe.
  - Finding and extracting recipe information: The recipe information was stored in JSON-LD structured data within the webpages. 
    - I had to locate the correct script tags and extract the recipe information, including ingredients, instructions, and serving sizes.
    - The instructions were also stored as nested data, which required additional processing to access the actual cooking directions.
  - Cleaning and standardizing ingredients: Ingredient lists included measurements, quantities, different spellings, and descriptive wording. 
    - I created cleaning and standardization functions to remove measurements and group similar ingredient names together. This helped prevent the same ingredient from being counted as multiple different items.
  - Accessing recipe reviews: One of my original questions focused on identifying common problems or issues mentioned by reviewers. However, the review content was not available in the HTML returned by my scraping requests. 
    - Since I could not reliably collect the review information, I changed this question to identify which recipe contained the most ingredients.
Results and Conclusions: Below are some results I wish to highlight found from the recipe data:
  - We found that tomatoes were the most frequently used ingredient among the 5 recipes. This ingredient appeared 4 out of 5 times followed closely by garlic and parsley each appearing in 3 of the 5 recipes. With this knowledge, a person might want to keep tomatoes, garlic, and parsley in their kitchen as they seem to be popular ingredients.
  - We found that Winter Minestrone contained the most ingredients, with 15 total ingredients. Shrimp Fra Diavolo and Sour Cream Noodle Bake followed, with 11 ingredients each. Lemon-Garlic Shrimp and Grits contained 9 ingredients, while Salmon Baked in Foil had the fewest, with 8 ingredients. Although Salmon Baked in Foil has the least amount of ingredients, we cannot assume from that alone that it is an 'easier' recipe just like how we cannot assume that Winter Minestrone is more difficult because it has more ingredients. This analysis only shows which of the 5 recipes selected has the most to least ingredients.
  - From this analysis, we saw that 4 of the 5 recipes had a fixed serving amount. Meaning there was only one serving mentioned in the recipe. However, Winter Minestrone had a serving range of 4 to 6 people. What we did see is that Shrimp Fra Diavolo, Salmon Baked in Foil, and Lemon-Garlic Shrimp and Grits each served 4 people, Winter Minestrone had a serving range of 4 to 6 people, and Sour Cream Noodle Bake served 8 people. Overall, the selected recipes served between 4 and 8 people. This information can help readers compare recipes based on how many people they need to feed based on the predicted serving size. However, the recipe's serving size can be increased or decreased by manipulating the receipe if the user wanted to. The recipes served between 4 and 8 people. Sour Cream Noodle Bake had the highest serving amount, with 8 servings. Winter Minestrone served between 4 and 6 people, while Shrimp Fra Diavolo, Salmon Baked in Foil, and Lemon-Garlic Shrimp and Grits each served 4 people. This information can help readers compare recipes based on the number of people they need to feed.
  - The code searched the ingredient lists and cooking instructions for any words that related to the word 'substitution'. However, the results showed that 'no substitutions mentioned' in any of the 5 selected recipes. While this does not mean that no substitutions are available if looked more throughly, it just means that the selected recipes themselves did not mention any substitutions during the web-scraping process.
