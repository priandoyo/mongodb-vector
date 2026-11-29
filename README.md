# POJK PTI – MongoDB Vector Search

A hands-on experiment demonstrating how to turn a regulatory PDF into vectorized documents and retrieve relevant passages using **MongoDB Atlas Vector Search**.

The exercise uses POJK No. 11/POJK.03/2022 on the Implementation of Information Technology by Commercial Banks (POJK PTI). It is designed to run in **Google Colab** with Python and MongoDB Atlas.

## What You Will Build

Starting with a 76-page POJK PTI PDF, the notebook demonstrates:

1. Upload the POJK PTI PDF (76 pages).
2. Extract and split text into smaller passages (the example run produced 142 chunks).
3. Generate embeddings (384 dimensions per chunk).
4. Store the text, page metadata, and embeddings in MongoDB Atlas.
5. Create a MongoDB Atlas Vector Search index.
6. Convert a natural-language question into an embedding.
7. Retrieve relevant regulatory passages using vector similarity.

**End result:** A working semantic retrieval prototype. You can ask a question such as *"What are the requirements for IT architecture in banks?"* and retrieve the most similar passages from the regulation, including their source page numbers.

> The reported 142 chunks are from one execution of the example PDF and chunking settings. Your count may differ depending on the PDF version, text extraction, and chunking.

## Technologies

| Component | Technology | Purpose |
|---|---|---|
| Notebook environment | Google Colab | Run the experiment |
| PDF extraction | PyMuPDF | Extract text and page numbers |
| Text embeddings | Sentence Transformers – `all-MiniLM-L6-v2` | Convert passages and questions into 384-dimensional vectors |
| Database driver | PyMongo | Connect Python to MongoDB Atlas |
| Vector database | MongoDB Atlas Vector Search | Index and retrieve embeddings |
| Result display | Pandas | Inspect retrieved passages |

## Requirements

- A Google account to use Google Colab.
- A MongoDB Atlas account and an accessible cluster.
- The MongoDB Atlas connection string.
- A copy of the POJK PTI PDF.
- Network access from Colab to your MongoDB Atlas cluster.

The notebook installs its Python dependencies. No Gemini API key, OpenAI API key, or LLM service is required.

## Run the Notebook

Open [`mongodb_vector.ipynb`](mongodb_vector.ipynb) in GitHub and select **Open in Colab**, or open Google Colab and upload the notebook.

Run the cells in order.

### 1. Install Libraries

The notebook installs `pymongo`, `dnspython`, `certifi`, `pymupdf`, and `sentence-transformers`.

### 2. Upload the PDF

Use the Colab upload dialog to select the POJK PTI PDF from your computer.

### 3. Extract and Chunk Text

PyMuPDF extracts text page by page. The notebook normalizes whitespace and splits each page into chunks of 1,000 characters, with 200 characters of overlap. Each chunk retains its source page number.

### 4. Generate Embeddings

The notebook loads `sentence-transformers/all-MiniLM-L6-v2` and generates one 384-dimensional embedding for each text chunk. The same model is later used to encode the search question.

### 5. Connect and Store Data in MongoDB Atlas

The notebook connects to Atlas using PyMongo and stores the following fields in database `regulatory_database`, collection `pojk_pti`:

| Field | Description |
|---|---|
| `document` | Source document name |
| `page` | Original PDF page number |
| `chunk_id` | Chunk identifier |
| `text` | Extracted passage |
| `embedding` | 384-dimensional vector |

The notebook clears the collection before inserting the new run's data. **Use a dedicated experiment collection:** running this cell deletes existing documents in `regulatory_database.pojk_pti` before inserting the new data.

### 6. Create the Vector Search Index in Atlas

In MongoDB Atlas, open the cluster and navigate to the Vector Search index management for the `regulatory_database.pojk_pti` collection. Create a **Vector Search** index with this definition:

```json
{
  "fields": [
    {
      "type": "vector",
      "path": "embedding",
      "numDimensions": 384,
      "similarity": "cosine"
    },
    {
      "type": "filter",
      "path": "document"
    }
  ]
}
```

The notebook's search pipeline expects the index name **`autoembed_index`**. If you use a different name, update the `index` value in the notebook's `$vectorSearch` stage to match it.

Wait until Atlas reports that the index is **ACTIVE** and queryable before running vector search.

### 7. Run a Semantic Search

The notebook encodes a natural-language question using the same embedding model and sends the resulting vector to MongoDB Atlas Vector Search. The example retrieves the five closest passages and displays their source page, chunk ID, text, and vector similarity score.

Try changing the question, for example:

- What are the requirements for IT architecture in banks?
- What are the responsibilities of the board regarding IT governance?
- How should banks manage information technology risks?
- What are the requirements for IT security?

## Understanding the Result

Vector search ranks passages by similarity between the question embedding and stored passage embeddings. A higher score means the vectors are more similar; it does **not** prove that a passage is legally correct or fully answers the question. Review the retrieved text in the original regulation before relying on it.

The experiment also includes a simple MongoDB regular-expression search for the keyword `arsitektur`. This is a separate keyword-search example, not vector search.

## Scope: Vector Search, Not RAG

This repository stops at **retrieval**. It demonstrates document preparation, embedding generation, vector storage, and semantic retrieval.

It does not include an LLM to compose natural-language answers. Adding an LLM (for example, through a Gemini or OpenAI API) would be a separate extension and would turn the retrieval workflow into a conventional Generative AI RAG application.

## Security and Responsible Use

- Keep your MongoDB connection string private. Do not hard-code credentials in the notebook or commit them to GitHub.
- Use a restricted Atlas IP access list where practical. Avoid leaving broad network access such as `0.0.0.0/0` enabled after the experiment.
- Use a dedicated database/collection for experiments; the notebook deletes existing documents in its target collection before re-inserting.
- Treat retrieved passages as research aids. Confirm legal interpretations and exact article references against the official regulation.

## Repository Contents

```text
mongodb-vector/
├── README.md
└── mongodb_vector.ipynb
```

## License and Source Document

This repository contains the experiment code and notebook. The POJK PTI PDF is supplied by the user at runtime and is not included in the repository. Ensure you have the right to use and distribute any regulatory document you upload or share.
