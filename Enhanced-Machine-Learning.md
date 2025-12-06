# Task
Task 2: The previous deliverable asked you for a “self” assessment on how well your ML component performs. Instead, create a quantifiable assessment that is completely automated.The assessment must work on the deployed software product and use data from the “production” environment.

# Enhanced Learning Component

## Intervention:
- When a user submits a comment, the backend pauses to run the text through the model. If the toxicity score exceeds a confidence threshold, The content is rejected immediately, and the user receives specific feedback. 

## Automated Assessment:
- it aggregates performance data on every single request. It tracks the "Block Rate" (percentage of toxic vs. safe traffic) and the "Health Score" (rolling average of toxicity). We created a specialized API endpoint that generates a quantifiable health report of the ML model's performance in the production environment without requiring manual database queries.

## User Experience Enhancement:

- Logging and collecting these data and putting into metrics improve on minimizing frustration, and improving safety. By reducing false positives, tweaking the strictness of the intervention, and detecting model drift.


# Differences from Previous Deliverable
The previous iteration of our ML component was a stateless predictor. It could take text and return a score, but it had no "memory" of how it was performing over time.

## The enhancements in this version include:

- Stateful Analytics: full-scale auditing, we now use a Rolling Average algorithm to track global toxicity levels.

- Automated Reporting: autonomously calculates Key Performance Indicators like the Block Rate %.

## Data Tiering: We architected a split-schema database solution:

- Metrics: Lightweight, permanent storage for numbers.

- FlaggedLogs: Heavyweight storage for toxic text.

- PassedLogs: Temporary storage for safe text.

# Integration & Challenges
## Integration Strategy: 
- We utilized a Service-Oriented Architecture (SOA) pattern. The ML logic was encapsulated in mlServices.js, keeping our controllers clean. We injected the updateMetrics hook into the addComment and addReply methods in the postController. This ensures that every piece of user-generated content is measured and logged automatically.

## Challenge Encountered:

- Initially, we stored every toxicity score in a single array. We realized it can possibly hit the MongoDB 16MB document limit. We solved this by implementing a mathematical rolling average, allowing us to discard individual scores while keeping the average mathematically accurate.