# Explore & Register

### *Persona & Story:*  
- Mark is a 32-year-old marketing professional living in a metropolitan area. After reading several health blogs and watching cooking shows, he’s increasingly interested in adopting a healthier lifestyle. 
<!-- Data shows that about 55% of unregistered users like Mark initially browse recipes before committing to registration. Mark is curious about the healthy recipes and meal plans available on the app, and he wants to explore them in detail to see how they can help him plan his meals efficiently. -->
---
### *Goals:*  
- **Goal 1:**\
    Mark isn't registered to this app yet, initially he wants to create an account for himself.  
- **Goal 2:**\
    Mark wants to learn about healthy eating and diets that are appropriate for his health parameters, budget and location he leaves.
- **Goal 3:**\
    Mark wants to save useful information he finds, in order to use it daily or maybe later.
- **Goal 4:**\
    He also wants to share with app's community his own tips or ones that he found most benefitial on his way to healthy lifestyle.
--- 
### *Pre-conditions:*  
- None, as Mark is new to the app and is currently exploring without a registered account.
---
### *Scenario:*  
- **Step 1:**
>  - **Action:** Mark opens the app and lands on a clean, engaging homepage that prominently displays “Healthy Recipes & Meal Plans.”  

>  - *Details (Optional):*
    - Before seeing signup form, app will show short preview. 
    -  Internal analytics indicate that about 60% of users in his demographic are drawn to these visual cues and brief previews.
- **Step 2:**
>  - **Action:** Mark clicks "Sign Up" button in homepage to create a new account.

>  - *Details (Optional):*
    - Mark should have option to sign up by Facebook or Gmail
- **Step 3:** 
>  - **Action:** After Mark fills the required information, he makes his profile private and reads and accepts the privacy policy.
- **Step 4:** 
>  - **Action:** Marks types verification code system sent to his email.
- **Step 5:** 
>  - **Action:** If verification after entering code from email succeeds, he will be able to log in with his newly created account.
- **Step 6:**
>  - **Action:** At first login he will be given form to fill. The form will include:
            #### User Parameters for Healthy Food and Diet Application
>
                    1. Basic Information
                        1.1 Age, Gender, Height, Weight, Activity Level
                    2. Health & Fitness Goals
                    3. Current Health Conditions (if any)
                        3.1 Chronic Illnesses or Medications
                        3.2 Food Allergies/Intolerances
                        3.3 Medical Conditions
                    4. Body Composition
                        4.1 Body Fat Percentage
                    5. Dietary Preferences & Restrictions
                    6. Lifestyle Factors
                        6.1 Sleeping pattern
                        6.2 Stress levels
                    7. Hydration
                    8. Nutrient Tracking Preferences
                    9. Activity Data (Optional)
                    10. Tracking Preferences
                        10.1 Progress Tracking
                        10.2 Meal Tracking
                    11. Location
>>      NOTE: form fields provided are subject to change!

- **Step 7:**
  - **Action:** When everything is filled he has default profile settings and access
  to all options listed below:
      - Communication with other members. **(Key Req: 0.2 Community sharing)**
      - Meal Planner functional for users. **(Key Req: 0.1. Meal Planner)**

- **Step 8:**
  - **END:** Finally, has access to system, which satisfies all goals of him! :)
---
### Outcome
- This scenario reflects the typical journey of an unregistered user like Mark, emphasizing his exploration phase and the clear value proposition that motivates him to register for full access to healthy meal planning tools.
---
### Requirements Covered: 
- Key Requirements
<blockquote>

- 0.1 Meal Planner
- 0.2 Community meal-sharing
- 0.3 Communication with dietitians and experienced home cooks.

</blockquote>

- Signup
<blockquote>

- 1.1.1.1.1. Guests(glossary) shall agree to the privacy policy and terms&conditions.  
- 1.1.1.1.2. Guests shall create signup, if they already have an account.
- 1.1.1.1.3. To signup guests shall enter unique username, unregistered email and a password.
- 1.1.1.1.4. Signup should be possible through Facebook or Gmail.
</blockquote> 

- Email Verification
<blockquote>

- 1.1.1.1.5. Guest shall pass email verfication as last step of signup.
</blockquote>