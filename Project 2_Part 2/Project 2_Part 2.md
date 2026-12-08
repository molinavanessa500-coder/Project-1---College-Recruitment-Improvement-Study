### Vanessa Molina
### Date: 12/4/2026
### Project 2, Part 2
### Web Scraped Data Analysis and Visualizations
### For this project, I will be scraping data from 5 FoodNetwork webpages. I will entered the data into a pandas DataFrame format and then preform a data analysis that answers the questions below. 

#### Imports


```python
import requests
from bs4 import BeautifulSoup as bs
```


```python
import pandas as pd
```


```python
import numpy as np
```


```python
import seaborn as sns
```


```python
import matplotlib.pyplot as plt
```


```python
import time
```


```python
import json
```


```python
import re
```

#### Gather - gather all links for relevant pages
#### Defining the recipe URLs we will be using from FoodNetwork.com


```python
recipe_urls = {
    "Shrimp Fra Diavolo": "https://www.foodnetwork.com/recipes/giada-de-laurentiis/shrimp-fra-diavolo-recipe-1942481",
    "Salmon Baked in Foil": "https://www.foodnetwork.com/recipes/giada-de-laurentiis/salmon-baked-in-foil-recipe-1914818",
    "Sour Cream Noodle Bake": "https://www.foodnetwork.com/recipes/sour-cream-noodle-bake0-2145182",
    "Lemon Garlic Shrimp and Grits": "https://www.foodnetwork.com/recipes/food-network-kitchen/lemon-garlic-shrimp-and-grits-recipe-1973610",
    "Winter Minestrone": "https://www.foodnetwork.com/recipes/giada-de-laurentiis/winter-minestrone-recipe-1942096"}

#https://www.foodnetwork.com/recipes/giada-de-laurentiis/roman-style-chicken-recipe-1945439 was supposed to be used, 
#however FoodNetword deined access. As a result, it was replaced.
```

#### Scrape - Scrape same data from each page
#### The Scraping Function


```python
def scrape_recipe(recipe_name, url):

    headers = {'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/158.0.0.0 Safari/537.36',
        'Accept': 'text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8',
        'Accept-Language': 'en-US,en;q=0.9'}
    try:
        response = requests.get(url, headers=headers, timeout=20)
        response.raise_for_status()
        soup = bs(response.text, 'html.parser')
        scripts = soup.find_all('script',
            type='application/ld+json')

        recipe_info = None
        
        for script in scripts:
            if not script.string:
                continue
            data = json.loads(script.string)
            
            if isinstance(data, list):
                items = data

            elif isinstance(data, dict):
                items = [data]

            else:
                continue

            for item in items:
                if isinstance(item, dict) and item.get('@type') == 'Recipe':
                    recipe_info = item
                    break
            if recipe_info:
                break
        if recipe_info is None:
            raise ValueError("Recipe information not found.")

        return {
            'recipe_name': recipe_info.get('name', recipe_name),
            'url': url,
            'ingredients': recipe_info.get('recipeIngredient', []),
            'instructions': recipe_info.get('recipeInstructions', []),
            'servings': recipe_info.get('recipeYield'),
            'http_status': response.status_code,
            'scrape_error': None}

    except Exception as e:
        return {
            'recipe_name': recipe_name,
            'url': url,
            'ingredients': [],
            'instructions': [],
            'servings': None,
            'http_status': response.status_code if 'response' in locals() else None,
            'scrape_error': str(e)}
```

#### Scraping all the recipes


```python
records = []

for recipe, url in recipe_urls.items():

    result = scrape_recipe(recipe, url)

    records.append(result)

    print(
        f"{recipe}: HTTP {result['http_status']} | "
        f"Ingredients found: {len(result['ingredients'])} | "
        f"Error: {result['scrape_error'] or 'None'}"
    )

    time.sleep(2)

print("\nScraping attempt completed.")
```

    Shrimp Fra Diavolo: HTTP 200 | Ingredients found: 11 | Error: None
    Salmon Baked in Foil: HTTP 200 | Ingredients found: 8 | Error: None
    Sour Cream Noodle Bake: HTTP 200 | Ingredients found: 11 | Error: None
    Lemon Garlic Shrimp and Grits: HTTP 200 | Ingredients found: 9 | Error: None
    Winter Minestrone: HTTP 200 | Ingredients found: 15 | Error: None
    
    Scraping attempt completed.
    

#### Creating the DataFrame from the information scraped


```python
recipes_df = pd.DataFrame(records)

recipes_df.head()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>recipe_name</th>
      <th>url</th>
      <th>ingredients</th>
      <th>instructions</th>
      <th>servings</th>
      <th>http_status</th>
      <th>scrape_error</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>Shrimp Fra Diavolo</td>
      <td>https://www.foodnetwork.com/recipes/giada-de-l...</td>
      <td>[1 pound large shrimp, peeled, deveined, 1 tea...</td>
      <td>[{'@type': 'HowToStep', 'text': 'Toss the shri...</td>
      <td>4 servings</td>
      <td>200</td>
      <td>None</td>
    </tr>
    <tr>
      <th>1</th>
      <td>Salmon Baked in Foil</td>
      <td>https://www.foodnetwork.com/recipes/giada-de-l...</td>
      <td>[4 (5 ounces each) salmon fillets, 2 teaspoons...</td>
      <td>[{'@type': 'HowToStep', 'text': 'Preheat the o...</td>
      <td>4 servings</td>
      <td>200</td>
      <td>None</td>
    </tr>
    <tr>
      <th>2</th>
      <td>Sour Cream Noodle Bake</td>
      <td>https://www.foodnetwork.com/recipes/sour-cream...</td>
      <td>[1 1/4 pounds ground chuck, One 15-ounce can t...</td>
      <td>[{'@type': 'HowToStep', 'text': 'Preheat the o...</td>
      <td>8 servings</td>
      <td>200</td>
      <td>None</td>
    </tr>
    <tr>
      <th>3</th>
      <td>Lemon-Garlic Shrimp and Grits</td>
      <td>https://www.foodnetwork.com/recipes/food-netwo...</td>
      <td>[3/4 cup instant grits, Kosher salt and freshl...</td>
      <td>[{'@type': 'HowToStep', 'text': 'Bring 3 cups ...</td>
      <td>4 servings</td>
      <td>200</td>
      <td>None</td>
    </tr>
    <tr>
      <th>4</th>
      <td>Winter Minestrone</td>
      <td>https://www.foodnetwork.com/recipes/giada-de-l...</td>
      <td>[2 tablespoons olive oil, 1 onion, chopped, 2 ...</td>
      <td>[{'@type': 'HowToStep', 'text': 'Heat the oil ...</td>
      <td>4 to 6 servings</td>
      <td>200</td>
      <td>None</td>
    </tr>
  </tbody>
</table>
</div>



#### Clean - clean data as needed as to answer the 5 questions

#### To drop measurements that come before and after the ingredients.


```python
def clean_ingredient(ingredient):

    ingredient = str(ingredient).lower().strip()
    ingredient = re.sub(r"\s+", " ", ingredient)

    # Remove quantities and measurements in parentheses
    ingredient = re.sub(
        r"\([^)]*(?:ounce|oz|pound|lb|gram|g|inch)[^)]*\)",
        "",
        ingredient)

    # Remove quantities at the beginning
    ingredient = re.sub(
        r"^\s*\d+\s+\d+/\d+|\d+/\d+|\d+(?:\.\d+)?",
        "",
        ingredient)

    # Remove measurement words
    ingredient = re.sub(
        r"\b(pounds?|lbs?|ounces?|oz|cups?|tablespoons?|tbsp|teaspoons?|tsp)\b",
        "",
        ingredient)

    # Standardize spaces and punctuation
    ingredient = re.sub(r"\s+", " ", ingredient)
    ingredient = re.sub(r"\s*,\s*", ", ", ingredient)

    return ingredient.strip(" -,:;")
```

#### To standarize the ingredient names and spellings


```python
def standardize_ingredient(ingredient):

    ingredient = ingredient.lower().strip()

    # Remove leftover words that describe packaging
    ingredient = re.sub(r"\bcan\b", "", ingredient)

    # Standardize garlic
    if "garlic" in ingredient:
        return "garlic"

    # Standardize tomatoes
    if "tomato" in ingredient:
        return "tomatoes"

    # Standardize basil
    if "basil" in ingredient:
        return "basil"

    # Standardize parsley
    if "parsley" in ingredient:
        return "parsley"

    # Standardize shrimp
    if "shrimp" in ingredient:
        return "shrimp"

    # Standardize lemon juice
    if "lemon" in ingredient:
        return "lemon"

    return re.sub(r"\s+", " ", ingredient).strip()
```


```python
recipes_df["clean_ingredients"] = recipes_df["ingredients"].apply(
    lambda items: sorted(set(
        standardize_ingredient(clean_ingredient(item))
        for item in items
        if standardize_ingredient(clean_ingredient(item))
    ))
)
```

#### To find the minium and maximum serving sizes


```python
def parse_servings(value):

    if not value:
        return (np.nan, np.nan)

    numbers = re.findall(r"\d+(?:\.\d+)?", str(value))

    if not numbers:
        return (np.nan, np.nan)

    numbers = [float(number) for number in numbers]

    return (min(numbers), max(numbers))
```


```python
serving_values = recipes_df["servings"].apply(parse_servings)

recipes_df["servings_min"] = serving_values.apply(lambda x: x[0])
recipes_df["servings_max"] = serving_values.apply(lambda x: x[1])
```


```python
ingredients_df = recipes_df[
    ["recipe_name", "clean_ingredients"]
].explode("clean_ingredients")

ingredients_df = ingredients_df.rename(
    columns={"clean_ingredients": "ingredient"}
)

ingredients_df = ingredients_df.dropna(subset=["ingredient"])
```

## Compile - Compile data and store together

### Question 1: Which ingredients appear the most in the 5 recipes?


```python
ingredient_counts = (
    ingredients_df.groupby("ingredient")["recipe_name"]
    .nunique()
    .sort_values(ascending=False)
)

print(ingredient_counts.head(10))
```

    ingredient
    tomatoes                             4
    garlic                               3
    parsley                              3
    lemon                                2
    shrimp                               2
    chopped shallots                     1
    crusty french bread, for serving     1
    dried crushed red pepper flakes      1
    basil                                1
    cannellini beans, drained, rinsed    1
    Name: recipe_name, dtype: int64
    


```python
top_5 = ingredient_counts.head(5)

print(top_5)
```

    ingredient
    tomatoes    4
    garlic      3
    parsley     3
    lemon       2
    shrimp      2
    Name: recipe_name, dtype: int64
    


```python
plt.figure(figsize=(10, 6))

axes = sns.barplot(
    x=top_5.values,
    y=top_5.index,
    hue=top_5.index,
    palette='bright',
    legend=False
)

axes.set_title(
    'Top 5 Most Frequently Used Ingredients Across Five Recipes'
)

axes.set_xlabel('Number of Recipes')
axes.set_ylabel('Ingredients')

for container in axes.containers:
    axes.bar_label(container)

plt.tight_layout()
plt.show()
```


    
![png](output_32_0.png)
    


#### Question 1 Analysis: From the graph, we see that tomatoes were the most frequently used ingredient among the 5 recipes. This ingredient appeared 4 out of 5 times followed closly by garlic and parsely each appearing in 3 of the 5 recipes. With this knowledge, a person might want to keep tomatoes, garlic, and parsley in their kitchen as they seem to be popular ingredients.

### Question 2: What problems/issues do reviewers report the most?

#### List of possible problems/issues


```python
problem_keywords = ["dry","bland","salty","sweet","bitter","burnt","overcooked","undercooked","tough","soggy","watery",
                    "thick","spicy","sour","bad","disappointed","difficult","long","expensive","unflavored"]
```

#### due to issues, I used one URL to see if I can access the comment-body section in the website to get the reviews


```python
url = recipe_urls["Shrimp Fra Diavolo"]

response = requests.get(url, headers=headers, timeout=20)
soup = bs(response.text, "html.parser")

reviews = soup.find_all("div", class_="comment-body")

print("Number of reviews found:", len(reviews))

for review in reviews[:5]:
    print(review.get_text(" ", strip=True))
```

    Number of reviews found: 0
    


```python
html = response.text

print("Does comment-body exist?", "comment-body" in html)

print("Does the page contain review text?", "review" in html.lower())
```

    Does comment-body exist? False
    Does the page contain review text? False
    

#### Although the review section is on each website, requests is not getting it from the HTML of the website. Because I am unable to gather the information needed to complete this question through webscraping, I will change the question to...
### Question 2.5 Which recipe contains the most ingredients?


```python
recipes_df["ingredient_count"] = recipes_df["clean_ingredients"].apply(len)

ingredient_summary = recipes_df[
    ["recipe_name", "ingredient_count"]
].sort_values(
    by="ingredient_count",
    ascending=False
)

display(ingredient_summary)
```


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>recipe_name</th>
      <th>ingredient_count</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>4</th>
      <td>Winter Minestrone</td>
      <td>15</td>
    </tr>
    <tr>
      <th>0</th>
      <td>Shrimp Fra Diavolo</td>
      <td>11</td>
    </tr>
    <tr>
      <th>2</th>
      <td>Sour Cream Noodle Bake</td>
      <td>11</td>
    </tr>
    <tr>
      <th>3</th>
      <td>Lemon-Garlic Shrimp and Grits</td>
      <td>9</td>
    </tr>
    <tr>
      <th>1</th>
      <td>Salmon Baked in Foil</td>
      <td>8</td>
    </tr>
  </tbody>
</table>
</div>



```python
most_ingredients = ingredient_summary.iloc[0]

print("Recipe with the most ingredients:", most_ingredients["recipe_name"])
print("Number of ingredients:", most_ingredients["ingredient_count"])
```

    Recipe with the most ingredients: Winter Minestrone
    Number of ingredients: 15
    


```python
plt.figure(figsize=(10, 6))

ax = sns.barplot(
    data=ingredient_summary,
    x="recipe_name",
    y="ingredient_count"
)

# Add numbers above bars
for container in ax.containers:
    ax.bar_label(container, fmt='%d', padding=1)

plt.title("Number of Ingredients in Each Food Network Recipe")
plt.xlabel("Recipe")
plt.ylabel("Number of Ingredients")
plt.xticks(rotation=45, ha="right")

plt.tight_layout()
plt.show()
```


    
![png](output_43_0.png)
    


#### Question 2 Analysis: Through the graph, we found that Winter Minestrone contained the most ingredients, with 15 total ingredients. Shrimp Fra Diavolo and Sour Cream Noodle Bake followed, with 11 ingredients each. Lemon-Garlic Shrimp and Grits contained 9 ingredients, while Salmon Baked in Foil had the fewest, with 8 ingredients. Although Salmon Baked in Foil has the least amount of ingredients, we cannot assume from that alone that it is an 'easier' recipe just like how we cannot assume that Winter Minestrone is more difficult because it has more ingredients. This analysis only shows which of the 5 recipes selected has the most to least ingredients.

#### Question 3: What cooking methods are most often used? (e.g. baking, air frying, etc.)

#### List of common cooking methods


```python
cooking_methods = ["baking","bake","roasting","roast","air frying","air fry","frying","fry","boiling","boil","simmering","simmer",
                   "grilling","grill","broiling","broil","sauteing","saute","steaming","steam","microwaving","microwave"]
```

#### Looking for the cooking method in the recipe


```python
method_counts = {}

for method in cooking_methods:
    count = 0
    for instructions in recipes_df["instructions"]:
        if isinstance(instructions, list):
            text = " ".join(
                step["text"] if isinstance(step, dict) else str(step)
                for step in instructions
            ).lower()
        else:
            text = str(instructions).lower()
        count += len(
            re.findall(
                r"\b" + re.escape(method) + r"\b",
                text))
    method_counts[method] = count

method_counts = pd.Series(method_counts).sort_values(
    ascending=False)

print(method_counts[method_counts > 0])
```

    bake      5
    simmer    5
    saute     4
    baking    3
    boil      1
    dtype: int64
    

#### Combining similar cooking terms


```python
method_groups = {
    "Baking": ["bake", "baking"],
    "Simmering": ["simmer"],
    "Sauteing": ["saute"],
    "Boiling": ["boil"]}

combined_method_counts = {}

for method, keywords in method_groups.items():

    combined_method_counts[method] = sum(
        method_counts.get(keyword, 0)
        for keyword in keywords)

combined_method_counts = pd.Series(
    combined_method_counts).sort_values(ascending=False)

print(combined_method_counts)
```

    Baking       8
    Simmering    5
    Sauteing     4
    Boiling      1
    dtype: int64
    


```python
method_plot = combined_method_counts[
    combined_method_counts > 0
].reset_index()

method_plot.columns = ["Cooking Method", "Frequency"]

plt.figure(figsize=(10, 6))

ax = sns.barplot(
    data=method_plot,
    x="Cooking Method",
    y="Frequency",
    color="forestgreen"
)

# Add numbers above bars
for container in ax.containers:
    ax.bar_label(container, fmt='%d', padding=3)

plt.title("Most Frequently Used Cooking Methods in Food Network Recipes")
plt.xlabel("Cooking Method")
plt.ylabel("Number of Mentions")

plt.tight_layout()
plt.show()
```


    
![png](output_52_0.png)
    


#### Question 3 Analysis: We can see that baking, simmering, sautéing, and boiling were the cooking methods mentioned within all 5 reciepes' instructions. Baking was mentioned the most and found 8 times in the instructions, followed by simmering with 5, sautéing with 4 and boiling with 1 occurrence.
#### It is important to note that these numbers were from the keywords mentioned in the instructions and then standardized to not spearate words like bake and baking. That is why a method was counted more than once within one recipe. This was chosen because different cooking methods can apply for different ingredients and I wanted a way to showcase that in this questions. Overall, baking was the most frequently mentioned cooking methods within the 5 recipes.

#### Question 4: What is the minimum and maximum amount of servings for each meal?
##### use soup.find_all('tag') to get a list of ingredients used through the 5 recipes and add a counter at the end to count frequency.
##### Can create a stacked or group bar chart to show the minimum and maximum amounts. 


```python
def parse_servings(value):

    if not value:
        return (np.nan, np.nan)

    numbers = re.findall(r"\d+(?:\.\d+)?", str(value))

    if not numbers:
        return (np.nan, np.nan)

    numbers = [float(number) for number in numbers]

    return (min(numbers), max(numbers))


serving_values = recipes_df["servings"].apply(parse_servings)

recipes_df["servings_min"] = serving_values.apply(lambda x: x[0])
recipes_df["servings_max"] = serving_values.apply(lambda x: x[1])
```


```python
servings_summary = recipes_df[
    ["recipe_name", "servings_min", "servings_max"]]

display(servings_summary)
```


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>recipe_name</th>
      <th>servings_min</th>
      <th>servings_max</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>Shrimp Fra Diavolo</td>
      <td>4.0</td>
      <td>4.0</td>
    </tr>
    <tr>
      <th>1</th>
      <td>Salmon Baked in Foil</td>
      <td>4.0</td>
      <td>4.0</td>
    </tr>
    <tr>
      <th>2</th>
      <td>Sour Cream Noodle Bake</td>
      <td>8.0</td>
      <td>8.0</td>
    </tr>
    <tr>
      <th>3</th>
      <td>Lemon-Garlic Shrimp and Grits</td>
      <td>4.0</td>
      <td>4.0</td>
    </tr>
    <tr>
      <th>4</th>
      <td>Winter Minestrone</td>
      <td>4.0</td>
      <td>6.0</td>
    </tr>
  </tbody>
</table>
</div>



```python
servings_plot = recipes_df.melt(
    id_vars="recipe_name",
    value_vars=["servings_min", "servings_max"],
    var_name="serving_type",
    value_name="serving_count")
```


```python
servings_plot["serving_type"] = servings_plot["serving_type"].replace({
    "servings_min": "Minimum Servings",
    "servings_max": "Maximum Servings"})
```


```python
plt.figure(figsize=(11, 6))

ax = sns.barplot(
    data=servings_plot,
    x="recipe_name",
    y="serving_count",
    hue="serving_type",
    palette=["indianred", "steelblue"]
)

for container in ax.containers:
    ax.bar_label(container, fmt="%.0f", padding=3)

plt.title("Minimum and Maximum Serving Sizes by Recipe")
plt.xlabel("Recipe")
plt.ylabel("Number of Servings")
plt.xticks(rotation=45, ha="right")
plt.legend(title="Serving Size")

plt.tight_layout()
plt.show()
```


    
![png](output_59_0.png)
    


#### Question 4 Analysis: From this analysis, we saw that 4 of the 5 recipes had a fixed serving amount. Meaning there was only one serving mentioned in the recipe. However, Winter Minestrone had a serving range of 4 to 6 people. What we did see is that Shrimp Fra Diavolo, Salmon Baked in Foil, and Lemon-Garlic Shrimp and Grits each served 4 people, Winter Minestrone had a serving range of 4 to 6 people, and Sour Cream Noodle Bake served 8 people. Overall, the selected recipes served between 4 and 8 people. This information can help readers compare recipes based on how many people they need to feed based on the predicted serving size. However, the recipe's serving size can be increased or decreased by manipulating the receipe if the user wanted to.

### Question 5: What ingredients are commonly substituted (e.g. eggs)


```python
substitution_words = ["substitute","substitution","alternative","replacement","replace","swap","instead","in place of"]
```


```python
substitution_results = []

for index, row in recipes_df.iterrows():

    recipe_name = row["recipe_name"]

    # Gather ingredient text
    ingredients = " ".join(row["ingredients"]).lower()

    # Gather instruction text
    instructions = row["instructions"]

    if isinstance(instructions, list):
        instruction_text = " ".join(
            step["text"] if isinstance(step, dict) else str(step)
            for step in instructions
        ).lower()
    else:
        instruction_text = str(instructions).lower()

    # Combine both sources
    recipe_text = ingredients + " " + instruction_text

    # Look for substitution words
    found_words = [
        word for word in substitution_words
        if re.search(r"\b" + re.escape(word) + r"\b", recipe_text)
    ]

    if found_words:
        substitution_results.append({
            "Recipe": recipe_name,
            "Substitution Keywords": ", ".join(found_words)
        })
    else:
        substitution_results.append({
            "Recipe": recipe_name,
            "Substitution Keywords": "No substitutions mentioned"
        })

substitution_df = pd.DataFrame(substitution_results)

display(substitution_df)
```


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Recipe</th>
      <th>Substitution Keywords</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>Shrimp Fra Diavolo</td>
      <td>No substitutions mentioned</td>
    </tr>
    <tr>
      <th>1</th>
      <td>Salmon Baked in Foil</td>
      <td>No substitutions mentioned</td>
    </tr>
    <tr>
      <th>2</th>
      <td>Sour Cream Noodle Bake</td>
      <td>No substitutions mentioned</td>
    </tr>
    <tr>
      <th>3</th>
      <td>Lemon-Garlic Shrimp and Grits</td>
      <td>No substitutions mentioned</td>
    </tr>
    <tr>
      <th>4</th>
      <td>Winter Minestrone</td>
      <td>No substitutions mentioned</td>
    </tr>
  </tbody>
</table>
</div>


#### Question 5 Analysis: The code searched the ingredient lists and cooking instructions for any words that related to the word 'substitution'. However, the results showed that 'no substitutions mentioned' in any of the 5 selected recipes. While this does not mean that no substitutions are available if looked more throughly, it just means that the selected recipes themselves did not mention any substitutions during the web-scraping process.

### The Tester
#### To make sure that my code was working to scape all 5 websites, I used one website as a test subject to learn more about what was needed to scrape all 5 together. Below is the information gathered from the test website.


```python
url = 'https://www.foodnetwork.com/recipes/giada-de-laurentiis/shrimp-fra-diavolo-recipe-1942481'

headers = {
    'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/158.0.0.0 Safari/537.36',
    'Accept': 'text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8',
    'Accept-Language': 'en-US,en;q=0.9'
}

response = requests.get(url, headers=headers, timeout=20)

status = response.status_code

if status == 200:
    page = response.text
    soup = bs(page, 'html.parser')
    print("Success! The webpage was downloaded.")
    print(soup.title)
else:
    print(f"Oops! Received status code {status}")
```

    Success! The webpage was downloaded.
    <title>Giada's Shrimp Fra Diavolo Recipe | Giada De Laurentiis | Food Network</title>
    


```python
scripts = soup.find_all('script', type='application/ld+json')

print("Number of JSON-LD scripts:", len(scripts))
```

    Number of JSON-LD scripts: 1
    


```python
recipe_data = json.loads(scripts[0].string)

print(recipe_data)
```

    [{'@context': 'http://schema.org', '@type': 'Recipe', 'mainEntityOfPage': True, 'name': 'Shrimp Fra Diavolo', 'url': 'https://www.foodnetwork.com/recipes/giada-de-laurentiis/shrimp-fra-diavolo-recipe-1942481', 'headline': "Giada's Shrimp Fra Diavolo", 'description': 'Make this Shrimp Fra Diavolo recipe tonight for a light, elegant meal that comes together fast. Impressive and easy. Try the recipe now.', 'author': [{'@type': 'Person', 'name': 'Giada De Laurentiis', 'url': 'https://www.foodnetwork.com/profiles/talent/giada-de-laurentiis'}], 'image': [{'@type': 'ImageObject', 'url': 'https://food.fnr.sndimg.com/content/dam/images/food/fullset/2004/4/21/1/ei1c01_shrimp_fra_diavolo1.jpg.rend.hgtvcom.1280.1280.suffix/1485535855669.webp', 'height': '1280', 'width': '1280', 'description': 'Giada De Laurentiis Shrimp FraDiavolo'}, {'@type': 'ImageObject', 'url': 'https://food.fnr.sndimg.com/content/dam/images/food/fullset/2004/4/21/1/ei1c01_shrimp_fra_diavolo1.jpg.rend.hgtvcom.1280.960.suffix/1485535855669.webp', 'height': '960', 'width': '1280', 'description': 'Giada De Laurentiis Shrimp FraDiavolo'}, {'@type': 'ImageObject', 'url': 'https://food.fnr.sndimg.com/content/dam/images/food/fullset/2004/4/21/1/ei1c01_shrimp_fra_diavolo1.jpg.rend.hgtvcom.1280.720.suffix/1485535855669.webp', 'height': '720', 'width': '1280', 'description': 'Giada De Laurentiis Shrimp FraDiavolo'}], 'datePublished': '2015-07-22T10:13:53.309-04:00', 'dateModified': '2014-01-28T10:23:12.113-05:00', 'publisher': {'@type': 'Organization', 'name': 'Food Network', 'url': 'https://www.foodnetwork.com', 'logo': {'@type': 'ImageObject', 'url': 'https://food.fnr.sndimg.com/etc/clientlibs/assets/images/food/fn-logo-flat-60x60.png', 'height': '60', 'width': '60'}}, 'keywords': 'Shrimp,Gluten Free,Italian,Skillet Recipes,Sauteing Recipes,Main Dish,Tomato,Healthy', 'cookTime': 'P0Y0M0DT0H18M0.000S', 'prepTime': 'P0Y0M0DT0H15M0.000S', 'totalTime': 'P0Y0M0DT0H33M0.000S', 'recipeIngredient': ['1 pound large shrimp, peeled, deveined', '1 teaspoon salt, plus additional as needed', '1 teaspoon dried crushed red pepper flakes', '3 tablespoons olive oil, plus 1 to 2 tablespoons', '1 medium onion, sliced', '1 (14 1/2-ounce) can diced tomatoes', '1 cup dry white wine', '3 garlic cloves, chopped', '1/4 teaspoon dried oregano leaves', '3 tablespoon chopped fresh Italian parsley leaves', '3 tablespoon chopped fresh basil leaves'], 'nutrition': {'@type': 'NutritionInformation', 'calories': '310', 'fatContent': '18 grams', 'saturatedFatContent': '3 grams', 'cholesterolContent': '182 milligrams', 'sodiumContent': '787 milligrams', 'carbohydrateContent': '10 grams', 'fiberContent': '3 grams', 'sugarContent': '5 grams', 'proteinContent': '25 grams'}, 'recipeInstructions': [{'@type': 'HowToStep', 'text': 'Toss the shrimp in a medium bowl with 1 teaspoon of salt and red pepper flakes.'}, {'@type': 'HowToStep', 'text': 'Heat the 3 tablespoons oil in a heavy large skillet over medium-high heat. Add the shrimp and saute for about a minute, toss, and continue cooking until just cooked through, about 1 to 2 minutes. Transfer the shrimp to a large plate; set aside.'}, {'@type': 'HowToStep', 'text': 'Add the onion to the same skillet, adding 1 to 2 teaspoons of olive oil to the pan, if necessary, and saute until translucent, about 5 minutes. Add the tomatoes with their juices, wine, garlic, and oregano. Simmer until the sauce thickens slightly, about 10 minutes.'}, {'@type': 'HowToStep', 'text': 'Return the shrimp and any accumulated juices to the tomato mixture; toss to coat, and cook for about a minute so the flavors meld together.'}, {'@type': 'HowToStep', 'text': 'Stir in the parsley and basil. Season with more salt, to taste, and serve.'}], 'aggregateRating': {'@type': 'AggregateRating', 'ratingValue': 4.8, 'reviewCount': 644}, 'recipeYield': '4 servings', 'review': [{'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Kathi P.'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Wow!! Love this recipe. So easy and deliciously spicy. Way to go, Giada.'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'bbrummett1'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'This recipe is a homerun! '}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Sherry P.'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Wow, this was so fast and simple that the flavors honestly amazed me! An absolute favorite!'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Jani321'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': "Absolutely delicious! I served it with a mashed potato/cauliflower mixture (I'm diabetic, so I have to watch my potato starch intake), and creamed corn. It made for a delicious family meal. Thank you Giada!"}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Shanlee619'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'I’ve been making this recipe for a decade.  Giada nailed it.  So delicious and well balanced.  One of my family’s all time favorite pasta dishes, restaurant quality to be sure.  I like to add more shrimp (1.5-2lbs) and double the sauce.  That makes enough for us to squeeze 2 nights dinners out of the recipe especially if we have garlic bread and/or a salad to go with it.'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Darlene'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'this is soooooooooo good'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Ellbelle1'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Goes together so easily, a definite keeper! Served over linguine which I buttered, but really didnt need it. Two thumbs up from husband who raved the entire meal.'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Dave'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Absolutely amazing. WOW, it is so amazing. Great taste'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'SouthernGirl23'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Wow - just wow - so good!  I followed it to a T except I did use fresh oregano instead of dried, and I cut back a tiny bit on the red pepper - just nervous about it being too hot.  I served it over bow-tie pasta and a side Caesar salad - huge hit! This will go in our regular rotation for sure!'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'James W.'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Outstanding recipe!  The ten minute simmer to thicken the dish slightly is key—don’t cut that part short.  I serve it with farfalle (bow-tie pasta) and people think I’m a better cook than I actually am.  Highly recommended!  '}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Tom P.'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'This is a fantastic recipe, I think if you like shrimp there’s no better way to enjoy them '}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'David Asselin'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'AMAZING!!! The kicker was the end of fresh Basil and Oregano! Phenomenal before that but Next Level with it!!'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Food Network User'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Excellent as it is written.  I served it over spaghetti squash that was made in the air fryer for a healthier/low carb version '}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'theologyforma'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Great recipe! Easy to add over angel hair if you would want something to pair!'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'viki-r'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Absolutely delicious. Followed the recipe as written, served with parmesan asparagus and crusty sourdough bread. Will certainly serve to dinner guests in the future.'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Anonymous'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'My go to shrimp recipe! I have made this so many times my kids request it. I add mushrooms and it’s great!'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Food Network User'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'My guests gave me so many compliments it became embarrassing.<br /><br /><br /><br />'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Anonymous'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Fantastic recipe. It was quick prep and cook with good spicy flavors. I served mine with crusty bread. '}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Anon'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'This is excellent. Just excellent. Easy and no other words except excellent. '}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Susan Donovan'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Simple to make and a favorite at our house.  The taste is amazing and guests always say they love it.   It tastes fresh and the layers of flavor…divine!   I have made this dish for many years…it always a birthday request.  '}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Food Network User'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Great receipt, and easy to cook. Served it over Lo Mein noodles.'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Bruce B.'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'I made this for dinner tonight! Simply served it over\xa0spaghetti and it was a delicious meal. The fresh Parsley and Basil were great finishing touches!\xa0'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Kathryn F.'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Oh so good!  I doubled the recipe except did one cup plus 2 splashes of wine!  Perfect with parm cheese!'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'singlmalt'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Delicious and easy '}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Bernice B.'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'This was superb. Followed recipe as written. No changes needed. Appropriately spicy but not over the top with heat. I would not feed it to children. Husband who has never been a great fan of shrimp loved it. It was the husband who first declared this is a keeper. I served it over whole grain thin spaghetti.\xa0'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'wcoulthard2'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'I love this recipe! I’m making it for the third time tomorrow. I serve over angel hair pasta and I have also used chicken instead of shrimp once.'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Anonymous'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Very tasty.  I added a lot more red pepper and some jalapeño peppers to the onions to add a bit more kick.  Also served it over some pasta.   '}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'wjmiller'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': "My family loved this. Often if my son really likes something, my husband doesn't, and if my husband really likes something, my son doesn't. It was all thumbs up for this recipe. I hate when people review a recipe after making a bunch of changes, but I have to admit I made one change for this recipe. I adjusted the red pepper flake to what I felt suited by family. I used a good half teaspoon of red pepper flakes and it was delicious. We all thought it was just right - lips tingling, but not too hot to enjoy. I saw the comments about the sauce being too thin, but I had no problems. When the sauce had a good, active simmer, I set the timer and just went back a couple time to stir. When the timer went off, the sauce was thick. In fact, after I added 8 ounces of whole wheat angel hair pasta cooked to al dente to the skillet with the shrimp, I added a quarter cup of pasta water to loosen it up. It you are having difficulty with a thin sauce, I would say turn up the heat a little and give it a little longer to reduce. It will be well worth the effort. It is a great overall healthy weeknight meal!"}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Anonymous'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Incredibly flavorful.  I’m going to try with bite sized chicken thighs next time.  '}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Jack R.'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Fabulous recipe'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Anonymous'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 3, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'When making, my instincts told me a cup of wine was far too much but I followed instructions. It was definitely too much, probably twice what you need.  The sauce was very tart and too thin.  I used excellent ingredients, made full recipe of sauce with half the shrimp for two of us and served over pasta with fresh grated Parmesan.  Disappointing.  Three stars is a generous review of my experience.  Fortunately husband was ok with it. '}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Kim L.'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Love it!!  '}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Jentronzo'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'This is my VERY finicky daughter’s favorite meal I make. I add some additional red pepper flakes. She’s happiest when it’s so hot I can’t eat it! Sometimes I can get a pass. I also serve it over linguine. This is just so good and so easy. My whole family loves it and I must have made it dozens of times by now. Thanks, Giada!'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Jason McConnell'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'So easy, and absolutely delicious! The white wine makes all the difference. I like to serve it over angel hair pasta tossed with garlic parsley compound butter with Parmesan reggiano. I mix some Calabrian chili paste with it to up the heat a little. Fantastic!'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Elizabeth Schottle'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'very tasty!!'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Kat76'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'So good.'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Anonymous'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'This is really easy and delicious! We love it.'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Garrett G.'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 4, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': '<br />'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Food Network User'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Great recipe~'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Deanna29rn'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Made this for my family and we LOVED IT!!! Thank you!!!'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Anonymous'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'OMG!!!  This recipe is so easy and so delicious!  I used 1/2 of the red pepper flakes...it was spicy enough!  I added a sprinkle of salt while the onions (I used half onion and half shallot) sautéed.  Over linguine pasta...delicious!!  Another Giada winner!<br /><br />Gina'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'anniemariebernadette'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Simply delicious.\xa0 This sauce could make ANYTHING taste scrumptious!!!'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Lisa W.'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'simple and delicious'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Food Network User'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': "Love this recipe! It's quick and easy. I also use it to add protein to a basic pasta dish"}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'marie v.'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Excellent! Quick and tasty. '}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Anonymous'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Made this exactly as directed and put over Mexican rice, wow! Amazing!'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'tracelange'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': "I usually buy Fra Divaolo sauce.\xa0 Was all set to have for dinner one night, and no sauce.\xa0 Found this one by Giada and WOW!\xa0 So good.\xa0 Used all dry herbs since I wasn't planning to make it and didn't have fresh herbs.\xa0 \xa0So easy to make and superior to store bought jarred.\xa0 I can't wait to make it again."}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Sammackam'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'I made this per the recipe for my fiancé but added a bit of spinach for color, and it was fabulous. I also made this for a vegan friend and replaced the shrimp with portobello mushrooms and served it over rice. Very good both ways!'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'CATHERINE H.'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Fast dinner Easy and super flavorful every time '}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'akitakitty01'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 2, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'I made this exactly as written and I found it to just be ok. Actually, it’s rather boring. Not sure what all the 5 stars are about. I expected so much more. Oh well, you win some you lose some.\xa0'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Abby N.'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Excellent way to use fresh shrimp. I served it over linguini. It was delicious, simple and fast!'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Food Network User'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'We had this for a birthday and it was a wonderful celebratory meal! The broth is rich and complex’s flavored and the shrimp so satisfying. This will be a regular feast meal for us!'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Neeta P.'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Simply delicious!! Put it over spaghetti squash for an excellent low carb meal!'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'annapotje'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'It is delicious and very easy to make.  Have served to company and they ate all of it.  <br />A very good flavor'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Food Network User'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Super easy and delicious.  The only slight changes I made was doubling the amount of red pepper flakes (bunch of hot heads in our house lol) and cooking the onions longer so they were kinda caramelized- their texture was amazing. Served this over linguine  '}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'edwardsvicki'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'I’ve made this many times and it’s always a hit. Add a salad and French bread and it’s a perfect meal. '}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Diandra M.'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'This recipe was absolutely amazing!!!!  We didn’t have fresh basil and parsley, so we used 1 tbsp. of dried basil and parsley instead and it worked great!  Would definitely recommend!!'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'rjbodratti'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'very good.  i made it almost per the recipe (i added a little more garlic) with no changes to anything else. it may be a little spicy for some but if you’re not here for spicy don’t make a fra diavolo'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Lovetocook'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Made this several times now, and it is always a hit. I add a bit of hot sauce and serve it with angel hair pasta. '}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'te.maz'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': "Added zucchini just before the onions were done cooking to add some more veggies. Couldn't imagine it without, went well with a what is a great dish."}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Vicki B.'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Very good.\xa0 Loved the tomatoes and garlic with the shrimp.'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Food Network User'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Delicious!'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Dulcie Lassiter Holland'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Simple and delicious '}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Heather A.'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'I was a little worried when I read the (limited) ingredients and the length in time it took to cook as I usually LOVE to spend Sunday on a great culinary project. However, this one DELIVERED with healthy, freshness and full flavor!  I served it over brown rice spaghetti. The hubby said to put this one on the keeper list!  '}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'jenne'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 4, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Delicious!  Watery which was my only complaint. Would like the sauce to be thicker and not chunky with water.  Parmesan did help but will throw in tomato paste next time.'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Susan B.'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'I just made this for the first time. <br />Like others, I used chicken stock as I had no wine.<br />My husband loved it and told me to put it into our monthly dinner rotation.<br />So very easy and really tasty!<br />'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Lauren M.'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Outstanding recipe! Loved it'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Patmick'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': "Yum,yum eat 'em up!<br /><br /><br /><br /><br /><br /><br /><br /><br /> <br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br />"}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'beatondancer@gmail.com'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Love this shrimp recipe!'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Chris E.'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Delicious! Husband had seconds and afterwards said - this recipe is a keeper so please make again. :)<div><br /></div>'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Andrea M.'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Easy and delicious!  My husband loved it and wants me to make again. '}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Food Network User'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Delicious and simple!'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Amy D.'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Absolutely delicious! Top 3 dish for me!  No modifications needed. '}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Claudia c.'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Easy to make<br />'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'eileen_fortuna'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Excellent!! Subbed chicken broth for the white wine and dried oregano for fresh. 10/10 will definitely make again!!'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Food Network User'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Just delicious'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'john j.'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Family loves this. Thanks. '}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'moc9'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Only change was using 2 14.5oz cans of diced tomatoes and used dried basil rather than fresh.\xa0 Served over pasta, great meal.\xa0 Leftovers even better<br />'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Kdaly44'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'I made this one a while ago for just my husband and I it was so good going to make it again this week for family and it was super easy to make!'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Jeffry V.'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Very good will make again '}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Paula S.'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'I cook this but replace can crushed tomato with tomato puree, delicious too, served with oven roasted baby potato. Thanks for the recipe'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Food Network User'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Will definitely make again. I added a bit more garlic and a tablespoon of butter to the sauce at the end. Served over basmati brown rice and side of roasted broccoli. Easy,fast, and delicious. Keeper! '}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'twmca'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'This is probably the fifth time making this recipe and it never fails! Thanks Giada'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Food Network User'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'This was a good recipe! I made it just as it called for. I’ll tone down the red pepper next time because I have small kids but overall it has a great taste! '}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Renae O.'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'A really nice, light dinner. <br /><br />I ended up doubling the garlic (6 cloves), and served over farfalle pasta.  Really tasty!!!!'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'preed'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Delicious!'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Scott M.'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Noob cook here.. Wanting to learn how to cook better and more stuff. This dish was outstanding and very easy to cook. Made it to a keepers list. TY!!'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'lynneschoenbrod'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Amazing! Followed exactly, with the exception of a tiny bit of cream at the end... my husband LOVED. This!!'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Jenna C.'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'So delicious. I love it very tomato-saucey so I exchanged diced tomato for 28oz whole peeled tomatoes that I crushed in my hands. I also added 4 anchovies chopped that I included at the time of tomatoes. Can’t wait for all the leftovers.'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'Yummy Tummy in NC'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Perfecto.\xa0 Doubled the sauce as well and used 1.5 lbs of shrimp.\xa0 Served with Zoodles and Caesar Salad.\xa0 Was gobbled up!'}, {'@type': 'Review', 'author': {'@type': 'Person', 'name': 'michellecincinnati'}, 'reviewRating': {'@type': 'Rating', 'ratingValue': 5, 'worstRating': '1', 'bestRating': '5'}, 'reviewBody': 'Great recipe! Doubled the sauce and simmered it for about 45 minutes. Served with linguini, Parmesan &amp; garlic bread.  It would be also great with pan fried chicken &amp; Italian seasoning.  When I sautéed the onions I added salt and pepper.  Also,  added the basil while it was simmering. Easy Pantry staples for a great recipe!'}], 'video': {'@type': 'VideoObject', 'name': "Giada's Shrimp Fra Diavolo", 'description': "Shrimp Fra Diavolo gets its name, Brother Devil, from the dish's spiciness.", 'duration': 'PT0H3M32S', 'thumbnailUrl': 'https://food.fnr.sndimg.com/content/dam/images/food/video/1/13/132/1327/1327155.jpg.rend.hgtvcom.406.305.suffix/1780610331660.webp', 'contentUrl': 'https://www.foodnetwork.com/apps/api/playback?path=/etc/sni-asset/food/videos/0/01/017/0170/0170363', 'uploadDate': '2026-06-04T17:58:53.763-04:00'}, 'recipeCuisine': 'italian', 'recipeCategory': 'main-dish'}, {'@context': 'http://schema.org', '@type': 'BreadcrumbList', 'itemListElement': [{'@type': 'ListItem', 'position': 1, 'item': {'@id': 'https://www.foodnetwork.com', 'name': 'Home'}}, {'@type': 'ListItem', 'position': 2, 'item': {'@id': 'https://www.foodnetwork.com/recipes', 'name': 'Recipes'}}, {'@type': 'ListItem', 'position': 3, 'item': {'@id': 'https://www.foodnetwork.com/recipes/main-dish', 'name': 'Main Dishes'}}, {'@type': 'ListItem', 'position': 4, 'item': {'@id': 'https://www.foodnetwork.com/recipes/main-dish/healthy-main-dishes', 'name': 'Healthy Main Dishes'}}, {'@type': 'ListItem', 'position': 5, 'item': {'@id': 'https://www.foodnetwork.com/recipes/giada-de-laurentiis/shrimp-fra-diavolo-recipe-1942481', 'name': 'Shrimp Fra Diavolo'}}]}]
    


```python
print(type(recipe_data))
print(recipe_data.keys() if isinstance(recipe_data, dict) else len(recipe_data))
```

    <class 'list'>
    2
    


```python
for i, item in enumerate(recipe_data):
    print(f"\nItem {i}:")
    print(item.keys() if isinstance(item, dict) else type(item))
```

    
    Item 0:
    dict_keys(['@context', '@type', 'mainEntityOfPage', 'name', 'url', 'headline', 'description', 'author', 'image', 'datePublished', 'dateModified', 'publisher', 'keywords', 'cookTime', 'prepTime', 'totalTime', 'recipeIngredient', 'nutrition', 'recipeInstructions', 'aggregateRating', 'recipeYield', 'review', 'video', 'recipeCuisine', 'recipeCategory'])
    
    Item 1:
    dict_keys(['@context', '@type', 'itemListElement'])
    


```python
for item in recipe_data:
    if isinstance(item, dict):
        print(item.get('@type'))
```

    Recipe
    BreadcrumbList
    


```python
recipe_info = next(
    item for item in recipe_data
    if isinstance(item, dict) and 'Recipe' in item.get('@type', [])
)

ingredients = recipe_info['recipeIngredient']

for ingredient in ingredients:
    print(ingredient)
```

    1 pound large shrimp, peeled, deveined
    1 teaspoon salt, plus additional as needed
    1 teaspoon dried crushed red pepper flakes
    3 tablespoons olive oil, plus 1 to 2 tablespoons
    1 medium onion, sliced
    1 (14 1/2-ounce) can diced tomatoes
    1 cup dry white wine
    3 garlic cloves, chopped
    1/4 teaspoon dried oregano leaves
    3 tablespoon chopped fresh Italian parsley leaves
    3 tablespoon chopped fresh basil leaves
    


```python
recipe_info = next(
    item for item in recipe_data
    if isinstance(item, dict) and item.get('@type') == 'Recipe'
)

recipe_name = recipe_info.get('name')
ingredients = recipe_info.get('recipeIngredient')
instructions = recipe_info.get('recipeInstructions')
servings = recipe_info.get('recipeYield')

print("Recipe:", recipe_name)
print("\nIngredients:")

for ingredient in ingredients:
    print(ingredient)

print("\nServings:", servings)
```

    Recipe: Shrimp Fra Diavolo
    
    Ingredients:
    1 pound large shrimp, peeled, deveined
    1 teaspoon salt, plus additional as needed
    1 teaspoon dried crushed red pepper flakes
    3 tablespoons olive oil, plus 1 to 2 tablespoons
    1 medium onion, sliced
    1 (14 1/2-ounce) can diced tomatoes
    1 cup dry white wine
    3 garlic cloves, chopped
    1/4 teaspoon dried oregano leaves
    3 tablespoon chopped fresh Italian parsley leaves
    3 tablespoon chopped fresh basil leaves
    
    Servings: 4 servings
    


```python
recipe_record = {
    'Recipe': recipe_name,
    'Ingredients': ingredients,
    'Instructions': instructions,
    'Servings': servings
}

print(recipe_record)
```

    {'Recipe': 'Shrimp Fra Diavolo', 'Ingredients': ['1 pound large shrimp, peeled, deveined', '1 teaspoon salt, plus additional as needed', '1 teaspoon dried crushed red pepper flakes', '3 tablespoons olive oil, plus 1 to 2 tablespoons', '1 medium onion, sliced', '1 (14 1/2-ounce) can diced tomatoes', '1 cup dry white wine', '3 garlic cloves, chopped', '1/4 teaspoon dried oregano leaves', '3 tablespoon chopped fresh Italian parsley leaves', '3 tablespoon chopped fresh basil leaves'], 'Instructions': [{'@type': 'HowToStep', 'text': 'Toss the shrimp in a medium bowl with 1 teaspoon of salt and red pepper flakes.'}, {'@type': 'HowToStep', 'text': 'Heat the 3 tablespoons oil in a heavy large skillet over medium-high heat. Add the shrimp and saute for about a minute, toss, and continue cooking until just cooked through, about 1 to 2 minutes. Transfer the shrimp to a large plate; set aside.'}, {'@type': 'HowToStep', 'text': 'Add the onion to the same skillet, adding 1 to 2 teaspoons of olive oil to the pan, if necessary, and saute until translucent, about 5 minutes. Add the tomatoes with their juices, wine, garlic, and oregano. Simmer until the sauce thickens slightly, about 10 minutes.'}, {'@type': 'HowToStep', 'text': 'Return the shrimp and any accumulated juices to the tomato mixture; toss to coat, and cook for about a minute so the flavors meld together.'}, {'@type': 'HowToStep', 'text': 'Stir in the parsley and basil. Season with more salt, to taste, and serve.'}], 'Servings': '4 servings'}
    

## Citations:
#### Sahin, K. (2026, January 7). *Stop Getting Blocked: Master Web Scraping Headers in 2026*. https://www.scrapingbee.com/blog/web-scraping-headers/
#### OpenAI. (2026, December 4). *generating lists* [Generative AI chat]. ChatGPT. https://chatgpt.com


```python

```
