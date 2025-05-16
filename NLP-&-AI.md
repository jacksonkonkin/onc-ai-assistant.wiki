# Sprint 1 Tasks

**Setup**
* Set up local LLaMA 3 model for inference
* Install MongoDB for vector search functionality
* Create basic project structure and environment

**NLP Pipeline**

* Implement basic query understanding for temperature data questions
* Extract "temperature" as data type from user queries
* Extract "Cambridge Bay" as location from user queries
* Convert natural language queries to structured format

**RAG Implementation**

* Collect documentation about Cambridge Bay temperature sensors
* Create text chunks from documentation
* Generate embeddings for text chunks
* Store embeddings in MongoDB vector database
* Implement vector similarity search

**Response Generation**

* Create prompt templates for "data available" responses
* Create prompt templates for "no data available" responses
* Build response generation pipeline using LLaMA 3
* Format responses to include basic metadata

**Integration**

* Connect AI pipeline to backend API
* Test end-to-end functionality
* Document the AI system implementation
* Contribute to project SRS documentation