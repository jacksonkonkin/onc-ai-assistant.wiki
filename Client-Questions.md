## Put questions for clients here

## 0.1 Simple and Intuitive Interface

1. _**Who are the specific target user groups, and what are their technical proficiency levels? (The documents mention researchers, students, educators, Indigenous communities, and policymakers.)**_************
2. Are there any specific accessibility standards beyond WCAG 2.1 AA that need to be considered?
3. _**What language complexity level should the interface target? (E.g., middle school reading level, high school, etc.)**_****************
4. Are there any specific ONC design guidelines or brand requirements we should follow?
5. Should the chatbot interface be available in languages other than English, particularly for Indigenous communities?

## 1.1-1.7 Natural Language Query and Response for Data Discovery

1. What are the most common types of questions users currently ask about the data?
2. _**What is the expected response time for a typical query?**_**************
3. How should the system handle queries about data that doesn't exist in the ONC archive?
4. What specific metadata fields are most important to include in responses?
5. How should the system prioritize different data sources when multiple sources are relevant?
6. What citation format should be used when the chatbot cites sources?
7. What are the specific requirements for inter-company API integration? Are there standard protocols or formats that should be followed?

## 2.1-2.4 Query Refinement, Assistance, and Feedback

1. What specific criteria determine when a query is "too ambiguous" and requires clarification?
2. _**How many clarifying questions should the system ask before providing a best-effort response?**_**************
3. What threshold determines "too many results" requiring search refinement suggestions?
4. What specific feedback metrics are most valuable to capture from users?
5. Should feedback be binary (helpful/not helpful) or more granular?
6. How should the system handle queries that cannot be answered even after refinement?
7. Are there specific refinement strategies that have worked well with ONC's existing search tools?

## 3.1-3.6 User Profile and Session Continuity

1. What user profile information will be available from Oceans 3.0? 
2. How long should the system maintain session history?
3. What specific personalization features are highest priority?
4. Are there any privacy regulations specific to the types of users (e.g., minors in educational settings) that need to be considered?
5. What authentication methods are currently used in Oceans 3.0 that we should integrate with?
   > make one token for the whole instance? (after setup from Oceans 3.0, and use this to carry out)
  (this is what's decided now, only 1 dev token)
6. Are there requirements for users to be able to delete their session history?
7. How should the system handle API token expiration or authentication failures?
   > 
8. What information from previous sessions should be prioritized for retrieval?
   > could classify as low priority and not cache later, specific caching?

## 4.1-4.2 Data Download and Transparency

1. _**What are the size limitations for data that can be downloaded through the API?**_******************
2. What programming languages should be prioritized for generating download queries (Python, MATLAB, R)?
3. What level of API query modification should be exposed to different user types?
4. Are there specific security considerations for the data download process?
5. _**How should the system handle very large datasets in terms of user experience?**_*****************
Tell them to come back when and check later when the processing is being done. ONC has a shopping cart data method and they tell users to come back. If way to large, ask the user to be more specific
1. _**Should users be warned about potential costs or processing time for large data requests?**_**********************

## 5.1-5.2 Admin & System Improvement

1. What specific query metrics and analytics are most valuable to track?
2. How should user feedback be aggregated and presented in the admin portal?
> thumbs up/down, then keep trying to offer more help (generate more specific queries)
3. What role-based access controls are needed for the admin portal?
4. Are there specific compliance requirements for logging and data retention?
5. Should the system provide recommendations for knowledge base improvements based on common unanswered queries?
6. What is the expected frequency of knowledge base updates?

## Other
1. How do we take "special care" of data relevant to indigenous communities? What data is relevant to indigenous communities? [Req 2.2.5] 
2. Is it a web-app?
3. If a user asks question in french, does the AI respond in english ? or just not answer the questions?
4. How to we test/validate AI responses