1)	Accessibility City Mapping and Recommendations for Disabled People. 
Coding Using Python to produce the City Mapping and Recommendations for Disabled People.
![image](https://github.com/user-attachments/assets/2f442016-69f6-4033-b894-fcbd07736303)
![image](https://github.com/user-attachments/assets/f41eb04a-41b5-45d9-b6f6-e1de65301216)
2)	Domestic Violence Early Warning System vis Social Media and Text Analysis

1. Overview of the System
The system consists of:
•	Data Collection: Monitor social media platforms for relevant posts.
•	Text Analysis: Use natural language processing (NLP) to analyze the content for indicators of domestic violence.
•	Alert Mechanism: Notify authorities or support services based on the analysis.
2. Components Needed
•	Social Media API Access: Access to data from platforms like Twitter or Facebook.
•	NLP Libraries: Such as NLTK, spaCy, or Hugging Face Transformers for text analysis.
•	Database: To store relevant posts and alerts (e.g., MongoDB, PostgreSQL).
•	Alert System: Email or messaging service for notifications (e.g., Twilio for SMS).
3. System Architecture
Here’s a basic architecture diagram to illustrate the components:
3. System Architecture
Here’s a basic architecture diagram to illustrate the components:
javascript
[Social Media Data] --> [Text Analysis] --> [Alert System]
          |                   |
          v                   v
         [Database] <--> [User Interface]
4. Implementation Steps
Step 1: Data Collection
You can use the Twitter API to collect tweets. Below is an example of how to set up a basic Twitter stream listener using Tweepy:
python
import tweepy
import json

