# Draft Requirements

## 0. Key Requirements
<details>
    <summary><b>0.1. Meal Planner</b></summary>

 > - 0.1.1. Planner should be able to generate and compare budget-friendly meal options.
 > - 0.1.2. Planner should allow users to create and edit meal plans, with restrictions, based on their diet.
 > - 0.1.3. Enable users to export their shopping lists for printing.
 > - 0.1.4. Display nutritional values(glossary) in the shopping list.
</details>

<details>
    <summary><b>0.2. Community meal-sharing</b></summary>

> - 0.2.1. Users shall be able to save, share and modify recipes.
> - 0.2.2. Users shall be able to filter shared meals, based on: diet-preference, ingredients, cost and user-ratings.
> - 0.2.3. There shall be community engagement through: recipe-ratings, reviews and comments.
> - 0.2.4. There should be content moderation over users, preventing: misinformation(glossary) or inappropriate content in shared recipes(glossary).
</details>

<details>
    <summary><b>0.3 Communication with dietitians and experienced home cooks.</b></summary>

> - 0.3.1. Users should be able to sharee and receive nutrition tips from dietitians and experienced home cooks(?) to contribute nutrition tips.
> - 0.3.2. Users should be able to like, comment and save tips(glossary).
> - 0.3.3. Moderation should review and approve process for submitted tips(?).
> - 0.3.4. Tips should be categorised based on meal type and diet(glossary).
> - 0.3.5. Nutrition tips should be integrated with budget meal planner.
</details>


## 1. Functional Requirements
### 1.1 User Requirements
<details>
  <summary><b>1.1.1 🔑 Authentication</b></summary>

  <blockquote>
  <details>
  <summary>1.1.1.1. Signup</summary>

> - 1.1.1.1.1. Guests(glossary) shall agree to the privacy policy and terms&conditions.
> - 1.1.1.1.2. Guests shall create signup, if they already have an account.
> - 1.1.1.1.3. To signup guests shall enter unique username, unregistered email and a password.
> - 1.1.1.1.4. Signup should be possible through Facebook or Gmail.
> - 1.1.1.1.5. Guest shall pass email verfication as last step of signup.
  </details>

  <details>
  <summary>1.1.1.2. Login</summary>

  > - 1.1.1.2.1. Users shall provide their usernames and passwords to login.
  </details>

  <details>
  <summary>1.1.1.3. Logout</summary>
  
  > - 1.1.1.3.1 Users shall be able to log out.  
  </details>
  
  <details>
  <summary>1.1.1.3. Password Recovery / Change Password</summary>


> - 1.1.1.3.1. Users shall provide their email and confirm recovery by entering verfication code they received.
> - 1.1.1.3.2. New password should not contain previous password.
  </details>
  </blockquote>
</details>

<details>
  <summary>...</summary>
</details>

## Non-Functional Requirements
<details>
  <summary><b>...</b></summary>
</details>

# Draft Scenarios
### 1) Scenario: Ahmet Yılmaz Seeking Budget-Friendly
* User Profile:Ahmet Yılmaz, a 32-year-old software engineer living in Istanbul, is focused on maintaining a healthy lifestyle while keeping his monthly food expenses under control.
* What He Wants to Do:Ahmet is looking for nutritious Turkish recipes that cost no more than 150TL per meal. He values meals with high protein content. His goal is to find recipes that are budget friendly and easy to prepare, so he can balance work, fitness, and personal time.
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


