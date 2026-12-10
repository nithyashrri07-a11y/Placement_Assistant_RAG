# Placement Assistant RAG

## 1. Project Overview

**Project name:** Placement Assistant RAG\
**Project type:** Retrieval-Augmented Generation (RAG) chatbot\
**Purpose:** Help students prepare for placement-related technical
questions by retrieving information from a prepared knowledge base.

The project uses an n8n workflow to ingest text documents into a Qdrant
vector database. A second workflow receives chat questions, retrieves
relevant document content from Qdrant, and uses Google Gemini through an
AI Agent to generate answers.

## 2. Technologies Used

  -----------------------------------------------------------------------
  Technology                          Purpose
  ----------------------------------- -----------------------------------
  n8n                                 Workflow automation and chatbot
                                      orchestration

  Google Gemini Chat Model            Generates chatbot responses

  Google Gemini Embeddings            Converts document text and
  (`models/gemini-embedding-001`)     questions into vectors

  Qdrant                              Stores and retrieves document
                                      vectors

  Docker                              Runs the Qdrant database

  RAG                                 Retrieves relevant knowledge before
                                      generating an answer

  Simple Memory                       Maintains conversation context
                                      within a chat session
  -----------------------------------------------------------------------

**Chat model:** The exported workflow currently lists
`models/gemini-3.5-flash-lite`. Confirm the model name in the working
n8n node before presenting this documentation if the model has since
been changed.

## 3. Project Folder Structure

``` text
Placement_Assistant_RAG/
|
|-- knowledge_base/
|   |-- OOP.txt
|   |-- Collections.txt
|   |-- Exception_Handling.txt
|   |-- Multithreading.txt
|   `-- SQL.txt
|
|-- screenshots/
|   |-- 01_Complete_Workflow.png
|   |-- 02_Chatbot_Test_Results.png
|   `-- [Add the remaining screenshots here]
|
|-- workflow/
|   `-- Placement_Assistant_RAG.json
|
`-- README.md
```

The screenshot names above are suggested names. Keep the actual
filenames if screenshots have already been saved under different names.

## 4. Knowledge Base Documents

The `knowledge_base` folder contains five plain-text documents:

1.  **OOP.txt** --- Object-Oriented Programming, its four principles,
    classes, objects and interview questions.
2.  **Collections.txt** --- Java Collections Framework, including List,
    Set, Queue and Map, with examples and interview questions.
3.  **Exception_Handling.txt** --- Java exception handling, including
    `try`, `catch`, `finally`, `throw`, `throws`, and checked/unchecked
    exceptions.
4.  **Multithreading.txt** --- Java multithreading, threads, advantages,
    thread creation, lifecycle and related interview questions.
5.  **SQL.txt** --- SQL fundamentals and interview topics, including
    DELETE, TRUNCATE and DROP.

## 5. Workflow Design

The n8n workflow contains two separate sections. They use the same
Qdrant collection but perform different tasks.

### A. Document Ingestion

**Flow:**

`Manual Trigger → Read/Write Files from Disk → Extract from File → Qdrant Vector Store`

The Qdrant insertion node also receives: - **Embeddings:** Google Gemini
Embeddings - **Documents:** Default Data Loader

**Process:** 1. The Manual Trigger starts the ingestion workflow. 2.
Read/Write Files from Disk reads the `.txt` files from the
`knowledge_base` folder. 3. Extract from File extracts the text. 4.
Default Data Loader prepares the document data. 5. Google Gemini
Embeddings converts the document content into vectors. 6. Qdrant Vector
Store inserts the documents and vectors into the `placement_knowledge`
collection.

### B. Chat and Retrieval

**Flow:**

`When chat message received → AI Agent`

The AI Agent is connected to: - Google Gemini Chat Model --- language
model - Simple Memory --- conversation context - Qdrant Vector Store1
--- retrieval tool

Qdrant Vector Store1 is connected to Google Gemini Embeddings for query
embedding.

**Process:** 1. The Chat Trigger receives the user's question. 2. The AI
Agent decides when to use the Qdrant retrieval tool. 3. Qdrant searches
the `placement_knowledge` collection for relevant content. 4. The
retrieved content is provided to the AI Agent. 5. Google Gemini
generates the response using the retrieved information. 6. Simple Memory
maintains context within the chat session.

**Important:** The insertion Qdrant node and retrieval Qdrant node are
not directly connected. Both access the same Qdrant collection: one
inserts information and the other retrieves it.

## 6. Qdrant Configuration

  Setting            Value
  ------------------ -----------------------------------
  Collection name    `placement_knowledge`
  Vector size        3072
  Distance metric    Cosine
  Embedding model    `models/gemini-embedding-001`
  Qdrant dashboard   `http://localhost:6333/dashboard`

The collection showed 15 points after the knowledge-base correction and
re-ingestion. The point count can change if documents are inserted
again.

**Note:** Re-running the insertion workflow may add duplicate points. Do
not run ingestion again unless documents have changed or the collection
is intentionally being rebuilt.

## 7. AI Agent Instructions

The AI Agent is instructed to: - Search the Qdrant knowledge base for
placement-related questions. - Base technical answers on retrieved
information. - Avoid filling gaps with unsupported general knowledge. -
Return the configured fallback response when relevant information is not
found. - Keep answers clear and beginner-friendly. - Use conversation
memory for user-shared details, not as a technical knowledge source.

Configured fallback response:

> I couldn't find this information in the current placement knowledge
> base.

## 8. Testing Performed

The chatbot was tested with questions from the five knowledge-base
topics.

  -----------------------------------------------------------------------
  Test                                Result
  ----------------------------------- -----------------------------------
  OOP concepts and principles         Successful

  Java Collections: List, Set, Queue  Successful
  and Map                             

  Exception-handling keywords         Successful

  Multithreading and its advantages   Successful

  SQL: DELETE, TRUNCATE and DROP      Successful; Qdrant retrieval was
                                      visible in the execution log

  Out-of-scope Machine Learning       Fallback response returned
  question                            

  Same-session memory                 Successful: the chatbot recalled a
                                      name shared earlier in the same
                                      chat session
  -----------------------------------------------------------------------

**Testing note:** One checked/unchecked-exceptions question returned the
fallback response, while a question about the five exception-handling
keywords succeeded. Do not claim every possible question has passed.

**Memory limitation:** Same-session memory was tested. Cross-session
memory has not been confirmed. Do not claim that information is
remembered across separate chat sessions unless that test is completed
successfully.

## 9. How to Run the Project

### Requirements

-   Windows
-   Docker Desktop
-   Node.js and npm (for the local n8n installation used in this
    project)
-   n8n
-   A Google Gemini API credential
-   A Qdrant API credential configured in n8n

### Start Qdrant

If the Qdrant container has not already been created, the following
command creates and starts it:

``` powershell
docker run -d --name placement-qdrant -p 6333:6333 -p 6334:6334 -v placement_qdrant_data:/qdrant/storage qdrant/qdrant
```

If the container already exists, start it with:

``` powershell
docker start placement-qdrant
```

Open the dashboard at:

`http://localhost:6333/dashboard`

### Start n8n

In PowerShell, set the file-access directory and start n8n:

``` powershell
$env:N8N_RESTRICT_FILE_ACCESS_TO = "D:\skills\VISUAL STUDIO\Agentic Ai\Placement_Assistant_RAG\knowledge_base"
n8n start
```

Open n8n at:

`http://localhost:5678`

### Import and configure the workflow

1.  Import `workflow/Placement_Assistant_RAG.json` into n8n if needed.
2.  Configure your own Google Gemini and Qdrant credentials in n8n.
3.  Check that the Read/Write Files from Disk node points to the correct
    local `knowledge_base` folder.
4.  Check that both Qdrant nodes use the `placement_knowledge`
    collection.
5.  Check that the embedding model is the same for insertion and
    retrieval.
6.  Open the chat trigger and test the chatbot.

**Credential warning:** Workflow exports may contain credential names
and local paths. They should not contain API keys. Never publish API
keys, passwords or private credentials. A recipient importing the
workflow may need to configure their own credentials and local file
path.

## 10. Submission Checklist

Before sending the project to the trainer, include:

-   [ ] The five `.txt` knowledge-base documents.
-   [ ] The exported n8n workflow JSON.
-   [ ] A screenshot of the complete workflow.
-   [ ] A screenshot of the chatbot answering a supported question.
-   [ ] A screenshot of the Qdrant `placement_knowledge` collection.
-   [ ] A screenshot of a successful ingestion execution.
-   [ ] A screenshot showing SQL retrieval in the n8n execution log.
-   [ ] A screenshot of the out-of-scope fallback response.
-   [ ] This README file.

Compress the `Placement_Assistant_RAG` folder into a ZIP file for
submission.

## 11. Project Summary

The Placement Assistant RAG project demonstrates a document-ingestion
pipeline and a retrieval-based chatbot. Placement preparation text files
are processed, embedded using Google Gemini Embeddings and stored in
Qdrant. When a student asks a question, the AI Agent can retrieve
relevant content from the vector database and generate an answer using
Google Gemini. The project also includes same-session conversational
memory and a fallback response for questions not covered by the
knowledge base.
