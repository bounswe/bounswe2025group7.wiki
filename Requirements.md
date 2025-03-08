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

## 1.2 Nutritionist Specific Requirements

<details>
  <summary>1.2.1 Professional Authentication & Verification</summary>
  <blockquote>
    <details>
      <summary>1.2.1.1</summary>
      - 1.2.1.1 The system must support a secure authentication process for nutritionists, including a credential verification process (e.g., uploading certifications, credentials) to activate a professional profile.
    </details>
  </blockquote>
</details>

<details>
  <summary>1.2.2 Recipe Verification Module</summary>
  <blockquote>
    <details>
      <summary>1.2.2.1</summary>
      - 1.2.2.1 Provide nutritionists with a dedicated interface to review user-submitted recipes.
    </details>
    <details>
      <summary>1.2.2.2</summary>
      - 1.2.2.2 Include tools for detailed nutritional analysis (e.g., macronutrient and micronutrient breakdown) and cost-per-serving assessments.
    </details>
  </blockquote>
</details>

<details>
  <summary>1.2.3 Advanced Nutritional Analysis Tools</summary>
  <blockquote>
    <details>
      <summary>1.2.3.1</summary>
      - 1.2.3.1 Integrate interactive nutrient breakdown charts and comparison tools to align recipes with dietary guidelines.
    </details>
  </blockquote>
</details>

<details>
  <summary>1.2.4 Expert-Verified Badge System</summary>
  <blockquote>
    <details>
      <summary>1.2.4.1</summary>
      - 1.2.4.1 Automatically assign an “Expert Verified” badge to recipes that have been reviewed and approved by a certified nutritionist.
    </details>
  </blockquote>
</details>

## 1.3 Basic User Specific Requirements

<details>
  <summary>1.3.1 Meal Plan Creation & Management</summary>
  <blockquote>
    <details>
      <summary>1.3.1.1</summary>
      - Provide the ability to create and manage meal plans.
    </details>
    <details>
      <summary>1.3.1.2</summary>
      - The planner should allow users to create meal plans within a specified budget.
    </details>
    <details>
      <summary>1.3.1.3</summary>
      - The system should take dietary restrictions into account.
    </details>
    <details>
      <summary>1.3.1.4</summary>
      - Allow meals to be edited and customized.
    </details>
  </blockquote>
</details>

<details>
  <summary>1.3.2 Shopping List & Ingredient Management</summary>
  <blockquote>
    <details>
      <summary>1.3.2.1</summary>
      - Include a feature that automatically displays ingredients and generates a relevant shopping list.
    </details>
    <details>
      <summary>1.3.2.2</summary>
      - Users should be able to add or remove items from the generated shopping list as needed.
    </details>
    <details>
      <summary>1.3.2.3</summary>
      - The quantity of each item on the shopping list must be adjustable.
    </details>
    <details>
      <summary>1.3.2.4</summary>
      - Updating an item's quantity should immediately update the total cost of the shopping list.
    </details>
    <details>
      <summary>1.3.2.5</summary>
      - Display nutritional values in the shopping list.
    </details>
  </blockquote>
</details>


<details>
  <summary>1.3.3 Nutritional Analysis</summary>
  <blockquote>
    <details>
      <summary>1.3.3.1</summary>
      - The system could provide a general nutritional breakdown.
    </details>
  </blockquote>
</details>

<details>
   <summary>1.3.4 Forum and Blog </summary>
   <blockquote>
    <details>
      <summary>1.3.4.1</summary>
      - The user should create and publish posts.
    </details>
     <details>
      <summary>1.3.4.2</summary>
      - The user should write the content of the posts.
    </details>
    <details>
      <summary>1.3.4.3</summary>
      - The user should browse the feed and explore other posts.
    </details>
    <details>
      <summary>1.3.4.4</summary>
      - The user should add tags to the post.
    </details>
    <details>
      <summary>1.3.4.5</summary>
      - The user should search posts by tag.
    </details>
     <details>
      <summary>1.3.4.6</summary>
      - The user should like and comment the posts.
    </details>
    <details>
      <summary>1.3.4.1</summary>
      - The user should share the post.
    </details>
  </blockquote>
</details>


## 2. Non-Functional Requirements
<details>
  <summary><b>2.1 🔓 Availability and Accessibility</b></summary>
  <blockquote>

- 2.1.1. System should have a Website interface that provides an web specific user experience.
- 2.1.2. System should have a Android application interface that provides an mobile specific user experience.
- 2.1.3. System should support [UTF-8](https://developer.mozilla.org/en-US/docs/Glossary/UTF-8) character encoding.
- 2.1.4. System should support English language.
- 2.1.5. System should support language translation function. (Optional)
  </blockquote>
</details>

<details>
  <summary><b>2.2 🔏 Privacy</b></summary>
  <blockquote>
    
- 2.2.1. Ethical concerns must be considered, so system must follow the rules defined by [GDPR](https://tr.wikipedia.org/wiki/Genel_Veri_Koruma_Yönetmeliği)/[KVKK](https://tr.wikipedia.org/wiki/Kişisel_Verileri_Koruma_Kurumu).
  -  2.2.1.1 A well-defined explanation about how users data will be used must be given to users.
  - 2.2.1.2 Users must agree to the Privacy Policy and User Agreement.
  - 2.2.1.3 If any change happens in the policy, users must be notified about it.
  </blockquote>
</details>