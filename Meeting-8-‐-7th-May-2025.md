
Meeting #8

Details

📅 Date: 07/05/2025

📍 Location: Face to Face

🕐 Duration: 17.00 - 18.30

✍️ Note Taker: Duran Kaan Altın

👥 Participants:
- [x]	Duran Kaan Altın
- [x]	Kerem Bozkurt
- [x]	Kerem Haktan Kurt
- [x]	Hasan Arda Güneş
- [ ]	Burak Öğüt
- [x]	Burak Korkmaz
- [ ]	Amin Abu-Hilga
- [x]	Dağlar Eren Tekşen

Agenda
1.	Remaining features to implement
2.	Frontend-backend data structure consistency
3.	UI design choices (navbar, footer, colors, fonts)
4.	Dockerization
5.	Service types and structuring

Discussion

🔧 Features To-Do
-	Forgot Password Feature 
-	Home Page 
-	Feed Features 
-	Search in Feed
-	Profile Page
-	Profile Completion Form 
-	Explicit Data Types from Frontend to Backend – Need to specify if post is text, image, or recipe
-	Saved Recipes Page 
-	View Profile from Feed – Needs to be implemented
-	Dockerization – Project must be containerized

✅ Completed Features
-	Landing Page
-	Login Page
-	Register Page

🖼️ UI Elements
-	Navbar:
  -	On mobile: placed at the bottom
  -	On web: placed at the top
  -	Footer
  -	Needs design
-	Theme: 
  -	Choose 3 of the following colors:
  -	--federal-blue: #03045e
  -	--honolulu-blue: #0077b6
  -	--light-cyan: #caf0f8
  -	--olivine: #9ebd6e
  -	--shamrock-green: #169873
-	Font: To be selected

🧱 Service Design
-	Forgot Password: Will be handled via a mail service
-	Feed Service Types:
-	Type 1: Text
-	Type 2: Image + Text
-	Type 3: Recipe (linked using a foreign key to the recipe table)
