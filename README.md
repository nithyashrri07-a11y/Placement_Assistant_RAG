# \# Placement Assistant RAG

# 

# \## 1. Project Overview

# 

# \*\*Placement Assistant RAG\*\* is a Retrieval-Augmented Generation (RAG) chatbot designed to help students prepare for technical placement interviews.

# 

# The project uses n8n to automate document ingestion and chatbot orchestration. Placement preparation documents are converted into vector embeddings and stored in Qdrant. When a student asks a question, the chatbot retrieves relevant information and uses Google Gemini to generate an answer.

# 

# \## 2. Technologies Used

# 

# | Technology | Purpose |

# |---|---|

# | n8n | Workflow automation and chatbot orchestration |

# | Google Gemini | AI-powered response generation |

# | Google Gemini Embeddings | Converts documents and queries into vectors |

# | Qdrant | Vector database for storing and retrieving information |

# | Docker | Runs the Qdrant database |

# | RAG | Retrieves relevant knowledge before generating answers |

# | Simple Memory | Maintains conversation context within a session |

# 

# \*\*Chat model:\*\* `models/gemini-3.5-flash-lite` (as specified in the exported workflow).

# 

# \*\*Embedding model:\*\* `models/gemini-embedding-001` (configured model; verify against the live n8n node).

# 

# \## 3. Project Folder Structure

# 

# ```text

# Placement\_Assistant\_RAG/

# │

# ├── knowledge\_base/

# │   ├── Collections.txt

# │   ├── Exception\_Handling.txt

# │   ├── Multithreading.txt

# │   ├── OOP.txt

# │   └── SQL.txt

# │

# ├── screenshots/

# │   ├── Chatbot\_Results.png

# │   ├── complete\_workflow.png

# │   ├── Quarant\_collections.png

# │   └── SQL retrieval proof.png

# │

# ├── workflow/

# │   └── Placement Assistant RAG.json

# │

# ├── .gitignore

# └── README.md

# ```

# 

# \## 4. Knowledge Base Documents

# 

# The knowledge base contains five plain-text documents:

# 

# \- \*\*OOP.txt:\*\* Object-oriented programming, four principles, classes, objects and interview questions.

# \- \*\*Collections.txt:\*\* Java Collections Framework, List, Set, Queue and Map.

# \- \*\*Exception\_Handling.txt:\*\* Exception handling, try, catch, finally, throw, throws and checked/unchecked exceptions.

# \- \*\*Multithreading.txt:\*\* Threads, advantages, thread creation and lifecycle.

# \- \*\*SQL.txt:\*\* SQL fundamentals and interview topics, including DELETE, TRUNCATE and DROP.

# 

# \## 5. Workflow Architecture

# 

# The n8n workflow contains two independent processes that share the same Qdrant collection.

# 

# \### A. Document Ingestion Workflow

# 

# \*\*Flow:\*\*

# 

# Manual Trigger → Read/Write Files from Disk → Extract from File → Qdrant Vector Store

# 

# Additional connections:

# \- Google Gemini Embeddings

# \- Default Data Loader

# 

# \*\*Process:\*\*

# 

# 1\. Manual Trigger starts the ingestion process.

# 2\. Read/Write Files from Disk reads the knowledge-base text files.

# 3\. Extract from File extracts the document content.

# 4\. Default Data Loader prepares the documents.

# 5\. Google Gemini Embeddings converts the content into vectors.

# 6\. Qdrant Vector Store inserts the documents and vectors into the `placement\_knowledge` collection.

# 

# \### B. Chat and Retrieval Workflow

# 

# \*\*Flow:\*\*

# 

# When Chat Message Received → AI Agent

# 

# The AI Agent connects to:

# \- Google Gemini Chat Model

# \- Simple Memory

# \- Qdrant Vector Store1 (retrieval tool)

# 

# Qdrant Vector Store1 also connects to Google Gemini Embeddings for query embedding.

# 

# \*\*Process:\*\*

# 

# 1\. Chat Trigger receives the student's question.

# 2\. AI Agent determines when to use the Qdrant retrieval tool.

# 3\. Qdrant searches the `placement\_knowledge` collection.

# 4\. Relevant retrieved content is provided to the AI Agent.

# 5\. Google Gemini generates a response using the retrieved information.

# 6\. Simple Memory maintains conversation context within the chat session.

# 

# \*\*Important:\*\* The insertion and retrieval nodes are not directly connected. Both access the same Qdrant collection. One inserts information, while the other retrieves it.

# 

# \## 6. Qdrant Configuration

# 

# | Setting | Value |

# |---|---|

# | Collection name | `placement\_knowledge` |

# | Vector size | 3072 |

# | Distance metric | Cosine |

# | Embedding model | `models/gemini-embedding-001` |

# | Dashboard | `http://localhost:6333/dashboard` |

# | Points observed after re-ingestion | 15 |

# 

# The point count may change when documents are inserted again.

# 

# \*\*Important:\*\* Re-running the ingestion workflow may create duplicate points. Run ingestion again only when documents have changed or when intentionally rebuilding the collection.

# 

# \## 7. AI Agent Instructions

# 

# The AI Agent is configured to:

# 

# \- Search the Qdrant knowledge base for placement-related questions.

# \- Base technical answers on retrieved information.

# \- Avoid unsupported answers when relevant information is unavailable.

# \- Return a configured fallback response when relevant content is not found.

# \- Provide clear and beginner-friendly explanations.

# \- Use conversation memory for user-shared context, not as a technical knowledge source.

# 

# \*\*Fallback response:\*\*

# 

# > I couldn't find this information in the current placement knowledge base.

# 

# \## 8. Testing and Results

# 

# The chatbot was tested using questions from the five knowledge-base topics.

# 

# | Test case | Result |

# |---|---|

# | OOP concepts and principles | Successful |

# | Java Collections: List, Set, Queue and Map | Successful |

# | Exception-handling keywords | Successful |

# | Multithreading and advantages | Successful |

# | SQL: DELETE, TRUNCATE and DROP | Successful |

# | SQL retrieval visible in execution log | Successful |

# | Out-of-scope Machine Learning question | Fallback response returned |

# | Same-session conversational memory | Successful |

# 

# \*\*Testing limitations:\*\*

# 

# \- One checked/unchecked-exceptions question returned the fallback response, although a question about the five exception-handling keywords succeeded.

# \- Cross-session memory has not been verified.

# \- Successful testing of selected questions does not guarantee that every possible placement question will be answered correctly.

# 

# \## 9. How to Run the Project

# 

# \### Requirements

# 

# \- Windows

# \- Docker Desktop

# \- Node.js and npm

# \- n8n

# \- Google Gemini API credential

# \- Qdrant API credential configured in n8n

# 

# \### Step 1: Start Qdrant

# 

# If the Qdrant container does not already exist:

# 

# ```powershell

# docker run -d --name placement-qdrant -p 6333:6333 -p 6334:6334 -v placement\_qdrant\_data:/qdrant/storage qdrant/qdrant

# ```

# 

# If the container already exists:

# 

# ```powershell

# docker start placement-qdrant

# ```

# 

# Open the dashboard:

# 

# `http://localhost:6333/dashboard`

# 

# \### Step 2: Start n8n

# 

# Set the file-access directory:

# 

# ```powershell

# $env:N8N\_RESTRICT\_FILE\_ACCESS\_TO = "YOUR\_PROJECT\_PATH\\knowledge\_base"

# ```

# 

# Start n8n:

# 

# ```powershell

# n8n start

# ```

# 

# Open:

# 

# `http://localhost:5678`

# 

# \### Step 3: Import and Configure the Workflow

# 

# 1\. Import `workflow/Placement Assistant RAG.json` into n8n.

# 2\. Configure your own Google Gemini and Qdrant credentials.

# 3\. Update the Read/Write Files from Disk node with your local knowledge-base directory.

# 4\. Verify that both Qdrant nodes use the `placement\_knowledge` collection.

# 5\. Ensure insertion and retrieval use compatible embedding configurations.

# 6\. Open the chat trigger and test the chatbot.

# 

# \*\*Credential warning:\*\* Workflow exports may contain credential names and local file paths. Never publish API keys, passwords or private credentials. Anyone importing the workflow must configure their own credentials and local file paths.

# 

# \## 10. Screenshots

# 

# The repository currently includes:

# 

# | Screenshot | Description |

# |---|---|

# | `complete\_workflow.png` | Complete n8n workflow |

# | `Chatbot\_Results.png` | Chatbot test results |

# | `Quarant\_collections.png` | Qdrant collection |

# | `SQL retrieval proof.png` | SQL retrieval execution evidence |

# 

# Additional recommended evidence:

# \- Successful document ingestion execution.

# \- Out-of-scope fallback response.

# 

# \## 11. Project Summary

# 

# Placement Assistant RAG demonstrates a document-ingestion pipeline and retrieval-based AI chatbot using n8n, Google Gemini and Qdrant.

# 

# Five placement preparation documents are processed, converted into vector embeddings and stored in a Qdrant collection. When a student submits a question, the AI Agent retrieves relevant information and generates a response using Google Gemini.

# 

# The project also demonstrates same-session conversational memory, knowledge-grounded responses and fallback handling for questions outside the available knowledge base.

# 

# \*\*Key concepts demonstrated:\*\* RAG, vector databases, embeddings, workflow automation, AI agents, document retrieval and conversational memory.



