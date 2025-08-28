# mini-rag

This is a follow up for the course [mini-rag]('https://www.youtube.com/watch?v=Vv6e2Rb1Q6w&list=PLvLvlVqNQGHCUR2p0b8a0QpVjDUg50wQj') on youtube, It's a minimal implementation of the RAG model for question answering.

## Requirements
- pyhon 3.8

#### Install Python using MiniConda
1) Download and install MiniConda from [here](https://docs.anaconda.com/free/miniconda/#quick-command-line-install)
2) Create a new environment using the following command:
```bash
$ conda create -n mini-rag python=3.10
```
3) Acivate the environment:
```bash
$ conda activate mini-rag
```

## Installation

#### Install the required packages
```bash
$ pip install -r requirements.txt
```
#### Setup the environment variables
```bash
$ cp .env.example .env
```

## Run the fastAPI server
```bash
uvicorn main:app --reload --host 0.0.0.0 --port 5000
```

## Postamn Collection
Downlaod the postman collection from [assets/mini-rag-app.postman_collection.json](assets/mini-rag-app.postman_collection.json)