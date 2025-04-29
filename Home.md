# Project 2 Proposal: Mood-Based Music Recommendation Web App

Group Name: Group3
### Group Members:
Atharva Ambade
Manav Patel
Ashray Desai
Imran Aziz

Application Purpose:
Our web application, "MoodMelody," is designed to analyze the mood of an image using the Google Vision API and recommend music based on the detected emotions. This application will allow users to upload photos, receive an emotional analysis from Google Vision, and then use the Gemini API to generate personalized music recommendations that match the detected mood.

Unique Feature/Objective:
The core functionality of "MoodMelody" is the integration of AI-driven image analysis with intelligent music recommendations. The application will:

- Analyze image and emotional cues within an image using Google Vision API.
- Process the extracted mood data through Gemini API to generate music suggestions.
- Provide an interactive interface where users can explore recommended songs based on different emotions.

Enhanced User Experience with AI-Powered Personalization:
- Users can explore different moods and emotions detected in their images and discover new music tailored to their emotional state.
- The app will generate music playlists based on trends in a user’s uploaded images over time.

Interface Mockup:
![](https://github.com/Manavpatel1823/Project2/blob/main/output.png)

Login Page.
![](https://github.com/Manavpatel1823/Project2/blob/main/WhatsApp%20Image%202025-04-29%20at%2010.01.10.jpeg)

** Users can upload a photo from their device.
- **Analysis Dashboard and Music Recommendation:** 
![](https://github.com/Manavpatel1823/Project2/blob/main/WhatsApp%20Image%202025-04-29%20at%2010.04.00.jpeg)The detected mood (happy, sad, excited, calm, etc.) is displayed, along with a brief description of the mood analysis. Based on the detected mood, the application provides a curated list of song recommendations with direct links to music streaming platforms.

How Google Vision API and Gemini API Are Used:
- **Google Vision API Integration:**
  - Upon uploading an image, our app will send it to the Google Vision API, which will return emotion-based metadata (e.g., happiness, sadness, anger, surprise).
- **Gemini API for Music Suggestions:**
  - The extracted mood is then sent to the Gemini API, which analyzes the emotion and recommends relevant songs or playlists that align with the detected sentiment.

Storage and Cloud Infrastructure:
- **Google Cloud Firestore:**
  - Stores user-uploaded images and corresponding emotional analysis.
  - Saves historical mood trends for personalized recommendations over time.
- **Cloud Deployment:**
  - Hosted using Google Cloud Run for scalable and efficient deployment.
  - Ensures accessibility across devices through a responsive web interface.

Output:
- **Mood-Based Summary:** Users will receive a visual representation of their image's detected emotions.
- **Personalized Music Recommendations:** Curated playlists based on detected moods, with dynamically generated song suggestions.
- **User History and Trends:** A history of past uploaded images and corresponding recommended music.

Cloud Deployment:
The application will be deployed on Google Cloud Run, ensuring seamless scalability and high availability. The backend (Node.js + Express) will handle API calls and database interactions, while the frontend (ReactJS) will provide a user-friendly interface.

Conclusion:
"MoodMelody" offers a novel approach to music discovery by leveraging AI-driven image analysis and intelligent content recommendations. By bridging the gap between visual emotions and auditory experiences, our application provides a personalized, engaging, and enjoyable way for users to explore music based on their feelings.