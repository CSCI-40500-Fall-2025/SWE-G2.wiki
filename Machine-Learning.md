# Machine Learning Component: Toxicity Detection & Content Moderation

## 1. Description of the Learning Component
For the Capture application, we integrated a Machine Learning component focused on Automated Content Moderation. We utilized TensorFlow.js and the pre-trained Toxicity classifier model. 

[Program](https://github.com/CSCI-40500-Fall-2025/SWE-G2/blob/a4958fb93370ed3de3ff61627cf8c23b520da11f/Capture/src/backend/src/mlServices.js)

How it works: Instead of relying on simple blacklist keywords, our system uses a Deep Learning model that analyzes the sentiment and intent of text. When a user attempts to post a comment or reply, the text is passed through the model, which calculates the probability of the text falling into seven distinct categories:

- Identity Attack
- Insult
- Obscene
- Severe Toxicity
- Sexual Explicit
- Threat
- Toxicity

This component significantly enhances the user experience by:

- Creating a Safe Environment: It proactively prevents harassment and bullying before it appears on the platform.
- Immediate Feedback: Users receive instant feedback if their content violates community guidelines, educating them on acceptable behavior.
- Reducing Human Workload: It automates the bulk of moderation, meaning we do not need a human team to review every single comment manually.

## 2. Integration Strategy
We integrated the ML component directly into our Node.js/Express Backend rather than the client-side mobile app. This ensures security (users cannot bypass the check by modifying the app code) and consistency across platforms.

The Architecture:

- Model Initialization: We created a dedicated service. Upon server startup, the application asynchronously downloads the pre-trained model weights from Google's servers and loads them into memory. This ensures the model is ready before the first HTTP request arrives.
- Middleware/Controller Logic: In our postController, specifically the addComment and addReply functions, we injected an inference step.
- Gatekeeping: Before saving data to MongoDB, the text is sent to the model. We established a confidence threshold of 0.85 (85%). If the model predicts any toxicity label with >85% certainty, the API creates a 400 Bad Request response and blocks the database write.

## 3. Challenges Faced

- False Positives: It occasionally flags aggressive slang or reclaimed words as toxic, which is a known limitation of generalized models. Thus we had to do a lot of fine tuning.

## 4. Performance Self-Assessment

- Accuracy: The model is highly accurate at detecting overt profanity and direct threats.
- False Positives: Previously stated in the challenges, while we were able to fine tune the threshold, we weren't able to decrease the amount of false positives without increasing the risk of toxic bypasses through comments.
- Speed: Inference time is very minimal per comment, which is negligible for the user.

## 5. Plans for Enhancement

- Custom Training: Fine-tune the model on a dataset specific to our app's niche to understand community-specific slang.
- User Feedback: Allow users to appeal a blocked comment, feeding that data back into the system for future improvements.
- Client-Side Pre-check: Implement a lightweight version on the phone to warn users while they are typing, saving server resources.
