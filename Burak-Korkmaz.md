<h1 style="margin-left: 15px;">Burak Korkmaz</h1>



<div display = "flex">
  <img src="https://github.com/user-attachments/assets/902c2541-15a3-4bf4-a00a-563729c13193" width="100px" align = "left" />
<p>
Hello everyone! It's Burak. I am a Computer Engineering student in Bogazici University. This is my personal Wiki page for our CMPE352 Project. I love 🍳 cooking, 🐈 cats, and 📸 photography. 
</p>

<p>
I am a FullStack Software Developer and I love ☕ Java!!

I study 🇯🇵Japanese by myself in my free time. 
こんにちは、ブラクです。はじめまして。CMPEがすきです。
</p>
</div>

<hr/>

# Skills

<ul>
<li>
Java
</li>
<li>
Java Spring
</li>
<li>
JavaScript
</li>
<li>
React.js
</li>
<li>
Redis
</li>
<li>
MySQL
</li>
<li>
Python
</li>
<li>
C
</li>
<li>
C++
</li>

<li>
Assembly
</li>
<li>
Git :)
</li>
</ul>

# Contact Information
<ul>
<li>
<h2><a href= "mailto:kkorkmazburakk@gmail.com" > 📧Mail</a></h2> 
</li>
<li>
<h2><a href= "https://github.com/burakorkmaz" > 🖥️GitHub</a></h2> 
</li>
<li>
<h2><a href= "https://www.linkedin.com/in/korkmazburak1/" > 🏢Linkedin</a></h2> 
</li>
</ul>



### Contributions — Burak Korkmaz

| Area | Description | PR / Code Reference |
|------|-------------|---------------------|
| **Authentication and Security** | Designed and implemented a secure, stateless authentication system using **JWT tokens** for both access and refresh flows. The refresh token mechanism allows users to stay logged in without re-entering credentials, improving UX and security. Logic includes token generation, expiration control, and secure storage handling. | [PR #88](https://github.com/bounswe/bounswe2025group7/pull/88)<br>[Code](https://github.com/bounswe/bounswe2025group7/blob/0a41f0dcdd47070a2f8770ef0c9c76984f9ee3bb/heatHBack/src/main/java/heatH/heatHBack/service/implementation/UserService.java#L252-L258) |
| **Deployment and DevOps** | - Set up containerization for the entire project using **Docker**, including separate Dockerfiles for frontend and backend services.<br>- Added `docker-compose.yaml` to orchestrate services (backend, frontend, DB) during local and production deployment.<br>- Introduced `.env`-based configuration to avoid hardcoded credentials and secrets.<br>- Adjusted internal file paths for production deployment, resolving key deployment bugs on DigitalOcean droplet. | [PR #104](https://github.com/bounswe/bounswe2025group7/pull/104)<br>[PR #109](https://github.com/bounswe/bounswe2025group7/pull/109)<br>[PR #134](https://github.com/bounswe/bounswe2025group7/pull/134) |
| **Mailing Service (Email Verification)** | - Integrated **SendGrid API** for secure, fast OTP delivery during password reset and signup.<br>- Implemented logic to send unique OTPs via email and validate them within a secure timeframe.<br>- Resolved timing and cleanup bugs related to expired OTPs by enforcing UTC standards and regular cleanup jobs via scheduled tasks. | [PR #156](https://github.com/bounswe/bounswe2025group7/pull/156)<br>[PR #167](https://github.com/bounswe/bounswe2025group7/pull/167)<br>[Code](https://github.com/bounswe/bounswe2025group7/blob/main/heatHBack/src/main/java/heatH/heatHBack/service/implementation/UserService.java#L21-L27) |
| **Cloud Integration (Google Cloud Storage)** | - Integrated **Google Cloud Storage** (GCS) for handling and storing **user profile pictures** securely in the cloud instead of the database.<br>- Extended GCS integration for **recipe images**, uploading files and retrieving public URLs for frontend use.<br>- Enhanced performance by offloading image storage from the database to GCS. | [PR #197](https://github.com/bounswe/bounswe2025group7/pull/197)<br>[Code](https://github.com/bounswe/bounswe2025group7/blob/main/heatHBack/src/main/java/heatH/heatHBack/service/implementation/UserService.java#L25-L40)<br>[PR #141](https://github.com/bounswe/bounswe2025group7/pull/141)<br>[Code](https://github.com/bounswe/bounswe2025group7/blob/main/heatHBack/src/main/java/heatH/heatHBack/service/implementation/RecipeService.java#L49-L57) |
| **Recipe Service Features** | - Designed the backend architecture for the `Recipe` module, defining entities, DTOs, and repository/service/controller layers.<br>- Added fields such as **price** and **calory**, enabling nutritional and cost information to be displayed on the recipe cards.<br>- Connected the service to a managed **PostgreSQL** instance hosted on **GCP**, ensuring scalable, persistent storage. | [PR #91](https://github.com/bounswe/bounswe2025group7/pull/91)<br>[Code](https://github.com/bounswe/bounswe2025group7/blob/main/heatHBack/src/main/java/heatH/heatHBack/service/implementation/RecipeService.java#L246-L254)<br>[PR #160](https://github.com/bounswe/bounswe2025group7/pull/160)<br>[Code](https://github.com/bounswe/bounswe2025group7/blob/main/heatHBack/src/main/java/heatH/heatHBack/model/requests/RecipeRequest.java#L13-L25) |
| **Feed Features and Improvements** | - Implemented a robust **feed service**, enabling users to post recipes, attach images, like, and comment.<br>- Enabled **cascading deletions** to remove associated likes/comments with a feed item.<br>- Created `FeedProfileResponse` DTO to return detailed user profile data alongside their posts.<br>- Added support for **pagination**, improving frontend performance for infinite scrolling.<br>- Enhanced feed data by embedding **user info (name, surname, profile photo)** and **comment counts**.<br>- Refactored Feed model by removing **redundant `likes` array**, optimizing storage and reducing serialization overhead.<br>- Added `image` field to feed model, sourcing the image from **Google Cloud Storage**. | [PR #197](https://github.com/bounswe/bounswe2025group7/pull/197)<br>[Code](https://github.com/bounswe/bounswe2025group7/blob/main/heatHBack/src/main/java/heatH/heatHBack/controller/FeedController.java#L31-L39)<br>[PR #243](https://github.com/bounswe/bounswe2025group7/pull/243)<br>[Code](https://github.com/bounswe/bounswe2025group7/blob/main/heatHBack/src/main/java/heatH/heatHBack/service/implementation/FeedService.java#L55-L62)<br>[PR #227](https://github.com/bounswe/bounswe2025group7/pull/227)<br>[PR #222](https://github.com/bounswe/bounswe2025group7/pull/222)<br>[PR #236](https://github.com/bounswe/bounswe2025group7/pull/236)<br>[PR #228](https://github.com/bounswe/bounswe2025group7/pull/228)<br>[PR #215](https://github.com/bounswe/bounswe2025group7/pull/215)<br>[PR #200](https://github.com/bounswe/bounswe2025group7/pull/200) |
