
# RAG Internship Recommender

## Overview

RAG Internship Recommender is a Retrieval-Augmented Generation (RAG) based system designed to recommend relevant internship opportunities based on a candidate's resume information.

The system uses resume data, text embeddings, and vector similarity search to retrieve internships that best match the candidate's skills, education, experience, and other relevant information.

## Objective

The main objective of this project is to build a system that can:

- Process candidate resume information
- Generate embeddings from candidate data
- Store internship information in a vector database
- Perform semantic similarity search
- Retrieve the most relevant internship opportunities for a candidate

## System Workflow
```text
Resume
↓
Resume Parsing
↓
Candidate Information
↓
Text Processing
↓
Embedding Generation
↓
Vector Database
↓
Similarity Search
↓
Relevant Internship Recommendations

````

## Technologies Used

- Python
- Natural Language Processing (NLP)
- Retrieval-Augmented Generation (RAG)
- Text Embeddings
- Vector Database
- Google Gemini API
- Pandas
- NumPy

## How It Works

1. The candidate's resume is processed using a resume parsing system.
2. Relevant information such as skills, education, experience, and other details is extracted.
3. The extracted candidate information is converted into text suitable for embedding generation.
4. Embeddings are generated for the candidate profile.
5. Internship information is also converted into embeddings and stored in a vector database.
6. The candidate embedding is compared with internship embeddings using similarity search.
7. The most relevant internship opportunities are retrieved and recommended to the candidate.

## Project Structure

```text
rag-internship-recommender/
│
├── README.md
├── requirements.txt
│
├── data/
│   └── internship_data.csv
│
├── notebooks/
│   └── rag_pipeline.ipynb
│
└── src/
    ├── embedding.py
    ├── retrieval.py
    └── pipeline.py
````


## Installation

Clone the repository:

```bash
git clone https://github.com/Manishachoudhary24/rag-internship-recommender.git
```

Navigate to the project directory:

```bash
cd rag-internship-recommender
```

## Expected Output

The system retrieves internship opportunities that are semantically relevant to the candidate's profile.

The retrieved internships can be ranked based on their similarity to the candidate's skills, education, experience, and other profile information.

## Future Improvements

* Improve internship recommendation accuracy
* Add internship ranking based on multiple criteria
* Add eligibility and location-based filtering
* Include more candidate attributes
* Develop a web interface
* Integrate the system with a resume upload API
* Deploy the application for real-world use

