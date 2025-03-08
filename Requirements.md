# Draft Requirements

## Glossary 
<details>
    <summary><b>Glossary</b></summary>
**User:**
**Registered User:**
**Unregistered User:**
</details>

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
<summary><b>1.1.2. 👩🏼‍💻 User Interaction in Blogs</b></summary>

<blockquote>

- 1.1.2.1. User should be able to create and publish posts.
- 1.1.2.2. User should write the content of the posts.
- 1.1.2.3. User should be able to browse the feed and explore other posts.
- 1.1.2.4. User should add tags to the post.
- 1.1.2.5. User should be able to search posts by tag.
- 1.1.2.6. User should be able to like and comment the posts.
- 1.1.2.7. User should be able share one's the post.

</blockquote>

</details>

<details>
<summary><b>1.1.3. 😷 Nutritionist Interaction</b></summary>

<blockquote>

- 1.1.2.0. Nutritionists can do all actions mentioned for (1.1.2.)User Interaction.
- 1.1.2.1. The system must support a secure authentication process for nutritionists, including a credential verification process (e.g., uploading certifications, credentials) to activate a professional profile.
- 1.1.2.2 Provide nutritionists with a dedicated interface to review user-submitted recipes.
  - 1.1.2.2.1.1. Interactive nutrient breakdown charts and comparison tools to align recipes with dietary guidelines should be integrated.
- 1.1.2.3. Automatically assign an “Expert Verified” badge to recipes that have been reviewed and approved by a certified nutritionist.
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