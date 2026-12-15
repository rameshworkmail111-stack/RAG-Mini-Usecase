# RAG-Mini-Usecase

## 1. Project Overview

Large Language Models (LLMs) have demonstrated impressive capabilities in understanding natural language and generating human-like responses. However, using large models for organization-specific applications can introduce challenges such as API costs, computational requirements, data privacy concerns, and dependency on external services.

Small Language Models (SLMs) offer an alternative because they require comparatively fewer computational resources. However, their limited model capacity and pretrained knowledge can restrict their ability to answer domain-specific questions accurately.

Retrieval-Augmented Generation (RAG) provides a way to address this limitation by connecting a language model with an external knowledge source. Instead of relying exclusively on pretrained knowledge, the model retrieves relevant information from documents and uses that information to generate responses.

This project experimentally evaluates whether an SLM supported by RAG can answer organization-specific questions more accurately than an LLM operating without access to the same organizational documents.

The experiment uses a fictional organization, Apex Technologies Pvt. Ltd., and its internal HR, IT, Finance, and organizational policy documents.

## 2. Business Problem

Organizations maintain large amounts of internal information in policy documents, employee handbooks, IT guidelines, financial procedures, and operational documents.

Employees frequently need answers to questions such as:

- How many casual leave days are available?
- What is the approval process for restricted information access?
- How quickly must a security incident be acknowledged?
- What is the permitted local business travel expense?
- Who must approve payments above a specified amount?

A general-purpose language model may not have access to these internal policies. Consequently, it may provide generic answers, incorrect information, or unsupported responses.

Using a large language model for every internal question may also increase infrastructure costs and resource requirements.

Therefore, the business problem is:

**Can a resource-efficient Small Language Model provide reliable, organization-specific answers when supported by relevant document retrieval, and how does its performance compare with a standalone Large Language Model?**

## 3. Problem Statement

To design and evaluate a document-based question-answering system using Retrieval-Augmented Generation and compare its performance against standalone Small and Large Language Models.

The system should:

1. Process organizational policy documents.
2. Divide documents into meaningful text chunks.
3. Generate numerical embeddings for document chunks.
4. Retrieve relevant document chunks based on user questions.
5. Provide retrieved context to the Small Language Model.
6. Generate answers using the retrieved information.
7. Handle questions whose answers are unavailable in the document collection.
8. Evaluate answer accuracy, retrieval performance, unsupported responses, and response latency.

## 4. Research Question

**Can a Small Language Model supported by Retrieval-Augmented Generation answer domain-specific questions more accurately than a Large Language Model operating without access to the same organizational documents?**

The experiment aims to measure the performance of three configurations rather than assume that one model category is universally superior.

## 5. Research Objectives

1. Build a synthetic organizational policy knowledge base.
2. Prepare a separate question-answer evaluation dataset.
3. Implement document preprocessing and text chunking.
4. Generate embeddings and build a semantic retrieval mechanism.
5. Evaluate a standalone Small Language Model.
6. Evaluate the same Small Language Model with RAG.
7. Evaluate a standalone Large Language Model.
8. Compare all three configurations using consistent evaluation criteria.
9. Analyze retrieval effectiveness and answer-generation failures.
10. Identify the limitations and future improvements of the proposed approach.

## 6. Experimental Configurations

The project evaluates three independent configurations.

### Configuration 1: Small Language Model Alone

The Small Language Model receives only the user's question without access to the organizational policy documents.

**Purpose:** Establish the baseline performance of a smaller language model using its pretrained knowledge.

### Configuration 2: Small Language Model + RAG

The same Small Language Model receives the user's question along with relevant policy information retrieved from the document knowledge base.

**Purpose:** Evaluate whether external document retrieval improves the accuracy of a smaller language model.

### Configuration 3: Large Language Model Alone

A hosted Large Language Model receives only the user's question without access to the organizational policy documents.

**Purpose:** Establish a comparison baseline using a larger language model with its pretrained knowledge.

## 7. Proposed System Architecture

The experiment follows two main workflows.

### A. Document Preparation and Retrieval Pipeline

1. Load organizational policy documents.
2. Extract and preprocess document text.
3. Divide documents into meaningful chunks.
4. Generate embeddings using a sentence-transformer model.
5. Store embeddings with document and section metadata.
6. Convert user questions into embeddings.
7. Calculate semantic similarity.
8. Retrieve the most relevant document chunks.

### B. Question Answering and Evaluation Pipeline

1. Receive a question from the evaluation dataset.
2. Execute the selected model configuration.
3. Generate a response.
4. Compare the generated response against the reference answer.
5. Assign an evaluation label.
6. Measure response latency.
7. Compare performance across configurations.

## 8. Dataset Description

### A. Organizational Knowledge Base

The knowledge base consists of 12 synthetic policy documents created for Apex Technologies Pvt. Ltd.

The documents cover the following areas:

- HR and leave policies.
- Code of conduct.
- Performance management.
- Employee attendance.
- Password and information security.
- Backup and recovery.
- Software installation.
- Cybersecurity incident response.
- Data protection.
- Employee expenses.
- Business travel.
- Budget and invoice management.

These documents form the external knowledge source for the RAG configuration.

### B. Evaluation Dataset

A separate evaluation dataset contains 56 questions divided into three categories:

| Question Category | Number of Questions |
|---|---:|
| Direct questions | 40 |
| Multi-part questions | 8 |
| Unanswerable questions | 8 |
| Total | 56 |

The dataset is divided into:

- Development dataset: 16 questions.
- Held-out test dataset: 40 questions.

The held-out test dataset contains 24 direct questions, 8 multi-part questions, and 8 unanswerable questions.

**Important:** Evaluation questions and reference answers are kept separate from the document knowledge base. They are not indexed during embedding generation or retrieval.

## 9. Evaluation Metrics

The three configurations are evaluated using the following metrics.

| Metric | Purpose |
|---|---|
| Raw Accuracy | Measures correct responses across all test questions. |
| Answerable Accuracy | Measures correct answers among questions whose answers are available. |
| Correct Abstention Rate | Measures appropriate abstention on unanswerable questions. |
| Unsupported Answer Rate | Measures unsupported responses to unanswerable questions. |
| Overall Task Success Rate | Measures correct answers and correct abstentions across the complete test dataset. |
| Hit Rate@5 | Measures whether at least one expected source document appears among the top five retrieved documents. |
| Recall@5 | Measures the proportion of expected source documents retrieved within the top five. |
| Response Latency | Measures the time taken to generate a response. |

## 10. Tools and Technologies

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Google Colab | Development and execution environment |
| Pandas | Dataset preparation and analysis |
| NumPy | Numerical operations |
| Sentence Transformers | Text embedding generation |
| Hugging Face Transformers | Small Language Model implementation |
| Qwen2.5-0.5B-Instruct | Small Language Model |
| Groq API | Hosted Large Language Model inference |
| OpenAI GPT-OSS-120B | Large Language Model configuration |
| Matplotlib | Data visualization |
| Scikit-learn | Supporting machine-learning utilities |

## 11. Experimental Methodology

The experiment follows these phases:

1. Environment setup and dependency installation.
2. Loading and understanding organizational policy documents.
3. Preparing development and test evaluation datasets.
4. Document preprocessing and chunking.
5. Embedding generation.
6. Semantic document retrieval.
7. SLM-only implementation and evaluation.
8. SLM + RAG implementation and evaluation.
9. LLM-only implementation and evaluation.
10. Comparative performance analysis.
11. Research findings, limitations, and conclusion.
12. Retrieval and answer-generation error analysis.

The same held-out evaluation questions are used across all three configurations to maintain a consistent comparison.

## 12. Expected Outcome

The experiment aims to determine:

- Whether document retrieval improves the performance of a Small Language Model.
- Whether an SLM supported by RAG can compete with a standalone LLM for organization-specific questions.
- How retrieval quality affects answer-generation accuracy.
- How reliably different configurations handle unavailable information.
- Whether a smaller model combined with document retrieval offers practical latency and resource advantages.

The final findings will be based on measured experimental results rather than assumptions about model size or architecture.