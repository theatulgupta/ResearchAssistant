ai-research-copilot
│
├── ingestion
│   ├── pdf_loader.py
│   └── chunker.py
│
├── embeddings
│   └── embedder.py
│
├── vectordb
│   └── store.py
│
├── retrieval
│   └── retriever.py
│
├── llm
│   └── qa_chain.py
│
├── frontend
│   └── app.py
│
└── main.py

Flow - >
user gets an option to choose research help or to upload pdf ->

on choosing research agent -> ask user to select a topic to finalise -> once that finalises 

pdf uploader - > upload any pdf and llm with give response based on that


Upload pdf functionality -> need to call ingestion module and from there vector db
take input from user and then call these


*Future Improvements:
Instead of allowing dangerous deserialization i.e pickle file, try managing metadata separately.# ResearchAssistant
