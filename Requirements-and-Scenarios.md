
# Draft Requirements
### Key Requirements #1
* Provide the ability to create and manage meal plans.
    * The planner should allow users to create meal plans within a specified budget.
    * The system should take dietary restrictions into account.
* Include a feature that automatically displays ingredients and generates a relevant shopping list.
* Enable comparison of multiple prices.
    * If multiple store price data are available, the system should allow users to compare prices across different local stores.
    * Users should be able to select a preferred store, and the cost calculation should be updated accordingly.
* Allow meals to be edited and customized.
    * Users should be able to add or remove items from the generated shopping list as needed.
    * The quantity of each item on the shopping list must be adjustable.
    * Updating an item's quantity should immediately update the total cost of the shopping list.
* Enable users to export their shopping lists for printing.
* Display nutritional values in the shopping list.
    * The system could provide a nutritional breakdown (e.g., calories and macronutrients) for individual meals and the overall plan.


### Key Requirements #2

* Allow users to submit recipes with a title, description, images, ingredients, preparation steps, and estimated cooking time.
* Automatically calculate and display the cost per ingredient and total cost of the recipe based on available price data.
* Enable integration with local grocery price data to ensure accurate cost estimations.
* Provide an option for users to manually enter ingredient prices if local price data is unavailable.
* Allow users to categorize recipes by meal type, dietary preference, and budget level.
* Include a search and filter system to find recipes based on cost, ingredients, dietary preferences, and user ratings.
* Enable community engagement through recipe ratings, reviews, and comments.
* Provide nutritional breakdowns for each recipe, including calories and macronutrients.
* Allow users to save, share, and modify recipes.
* Integrate recipe-sharing with the budget meal planner, so users can seamlessly add recipes to their meal plans.
* Implement content moderation to prevent misinformation or inappropriate content in shared recipes.


### Key Requirements #3
* Provide the ability to share and receive nutrition tips from dietitians and experienced home cooks.
    * Enable verified dietitians and experienced home cooks to contribute nutrition tips.
    * The system should have a review and approval process for submitted tips to ensure accuracy and prevent misinformation.
* Users should be able to access practical and budget-conscious nutrition advice tailored to meal planning.
    * Include categorization and tagging of tips by meal type and dietary needs
    * Allow users to search and filter nutrition tips based on their dietary preferences.
* Enable user engagement through likes, comments, and the ability to save tips for later reference.
    * Display user ratings for the helpfulness of nutrition tips.
* Provide an option for users to ask questions and receive responses from contributors.
* Integrate nutrition tips with the budget meal planner by displaying relevant tips alongside selected meals.



# Draft Scenarios
### 1) Scenario: Ahmet Yılmaz Seeking Budget-Friendly
* User Profile: Ahmet Yılmaz, a 32-year-old software engineer living in Istanbul, is focused on maintaining a healthy lifestyle while keeping his monthly food expenses under control.
* What He Wants to Do: Ahmet is looking for nutritious Turkish recipes that cost no more than 150TL per meal. He values meals with high protein content. His goal is to find recipes that are budget friendly and easy to prepare, so he can balance work, fitness, and personal time.
* How the System Facilitates Him:
    1. Personalized Recipe Search: Ahmet logs into a meal planning app where he inputs his dietary preferences, budget limitç
    2. Tailored Recommendations: The system generates a list of specific recipes such as Akçaabat Köftesi(140TL), Etli Nohut Yemeği(60.5TL), and Tavuklu Pilav(60TL) with detailed cost breakdowns and nutritional information.
    3. Integrated Shopping List: It automatically compiles a shopping list with local market prices from Istanbul, helping him buy ingredients within his budget.
    4. Meal Planning & Tips: The platform offers weekly meal plans and tips on food storage and reducing waste, ensuring he maintains both his health and budget goals.

| **Item**        | **Quantity** | **Migros (TL)** | **Bim (TL)** | **Local Market (TL)** |
|-----------------|-------------:|----------------:|-------------:|----------------------:|
| Chickpeas       | 250g        | 20              | 16           | 25                    |
| Beef            | 300g        | 200             | 180          | 220                   |
| Onion           | 100g        | 3               | 3            | 3                     |
| Tomato Paste    | 40g         | 2               | 2            | 3                     |
| Cooking Oil     | 30g         | 2               | 2            | 3                     |
| Butter          | 50g         | 15              | 13           | 20                    |
| **Totals** | **4 servings**   | **60.5**       | **54.5**      | **68.5**             |
(Total prices are calculated according to one serving.)

### 2) Scenario: Zeynep Demir’s Smart Grocery Shopping for Affordable & Healthy Eating

* User Profile:
Zeynep Demir, a 28-year-old university student in Ankara, is trying to eat healthy on a limited student budget. She follows a vegetarian diet and prefers meals with high fiber and protein content.

* What She Wants to Do:
Zeynep wants to plan a week's worth of healthy vegetarian meals, ensuring that her grocery shopping stays under 500TL. She is also looking for the cheapest store to buy her ingredients while maintaining good nutritional value.

* How the System Facilitates Her:

- **Personalized Meal Planning:** Zeynep logs into the app, sets her budget to 500TL, and selects "vegetarian" as her dietary preference.
- **Smart Recipe Suggestions:** The system recommends cost-efficient and nutritious meals like Mercimek Çorbası (35TL per serving), Zeytinyağlı Barbunya (50TL per serving), and Nohutlu Bulgur Pilavı (40TL per serving).
- **Grocery Price Comparison:** A detailed shopping list is generated with real-time price comparisons from Migros, Şok, and a local market in Ankara.
- **Customizable Shopping List:** She can remove items she already has and adjust portions to better fit her budget.
- **Nutritional Breakdown:** The system provides a summary of her weekly meal plan, showing protein, fiber, and calorie intake.
- **Smart Tips & Community Engagement:** She finds a dietitian's tip on maximizing protein intake with affordable legumes and saves it for later reference.

## Grocery Price Comparison Table:

| **Item**       | **Quantity** | **Migros (TL)** | **Şok (TL)** | **Local Market (TL)** |
|---------------|------------|---------------|-------------|----------------|
| Lentils      | 500g       | 35            | 30          | 40             |
| Olive Oil    | 250ml      | 60            | 55          | 65             |
| Chickpeas    | 500g       | 45            | 40          | 50             |
| Bulgur       | 500g       | 25            | 22          | 30             |
| Onion        | 1kg        | 12            | 10          | 15             |
| Tomato Paste | 500g       | 20            | 18          | 25             |
| **Total (for 5 servings)** | | **197TL** | **175TL** | **225TL** |

## Outcome:
With the system’s help, Zeynep selects Şok as her preferred store, keeping her grocery cost at 175TL. She exports her shopping list for easy reference, making sure she stays within budget while eating healthy.



# Draft Elicitation Questions

1) Who is the primary target demographic (e.g., low-income families, college students, seniors)?
2) Which geographical regions should the platform initially cover, and are local integrations required in all areas?
3) What sources  should be used to obtain real-time pricing and discount information?
4) How frequently should the grocery data be updated?
5) What level of detail is required in the cost breakdown for each recipe (e.g., per serving, per ingredient)?
6) How will user-generated content be verified or endorsed by nutrition experts?
7) What types of content (articles, videos, interactive guides) are most valuable to the target audience?
8)  How should the platform verify and update the details of these local resources?


