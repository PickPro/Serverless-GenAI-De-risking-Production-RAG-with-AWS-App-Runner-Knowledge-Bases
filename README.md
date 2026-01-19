\# GenAI RAG Chatbot on AWS



This project demonstrates how to build and deploy a Generative AI chatbot powered by Retrieval Augmented Generation (RAG) on AWS. The application uses AWS Bedrock Knowledge Bases for document retrieval, OpenAI for text generation, and is containerized and deployed using AWS App Runner.



\## 📋 Table of Contents

\- \[Architecture](#architecture)

\- \[Features](#features)

\- \[Tech Stack](#tech-stack)

\- \[Prerequisites](#prerequisites)

\- \[Project Structure](#project-structure)

\- \[Local Installation \& Setup](#local-installation--setup)

\- \[AWS Deployment Guide](#aws-deployment-guide)



\## 🏗 Architecture

The application follows a serverless and containerized architecture:

1\.  \*\*User Interface:\*\* Built with \*\*Gradio\*\*, hosted on \*\*AWS App Runner\*\*.

2\.  \*\*RAG Pipeline:\*\*

&nbsp;   \* \*\*Document Storage:\*\* AWS S3 (stores PDFs/documents).

&nbsp;   \* \*\*Embeddings \& Retrieval:\*\* AWS Bedrock Knowledge Bases using \*\*Titan Embeddings v2\*\*.

&nbsp;   \* \*\*Vector Database:\*\* AWS OpenSearch Serverless (managed by Bedrock).

3\.  \*\*LLM Inference:\*\* OpenAI (GPT models) accessed via LlamaIndex.

4\.  \*\*Security:\*\* AWS Systems Manager Parameter Store (for API keys) and IAM Roles.



\## ✨ Features

\* \*\*Document Analysis:\*\* Upload PDF documents (e.g., financial reports, shareholder letters) to S3.

\* \*\*Context-Aware Chat:\*\* Maintains conversation history for follow-up questions.

\* \*\*RAG Integration:\*\* accurate answers based \*strictly\* on uploaded documents using Bedrock Knowledge Bases.

\* \*\*Scalable Deployment:\*\* Dockerized application deployed on AWS App Runner with auto-scaling.



\## 🛠 Tech Stack

\* \*\*Language:\*\* Python 3.11

\* \*\*Frameworks:\*\* \[LlamaIndex](https://www.llamaindex.ai/), \[Gradio](https://www.gradio.app/)

\* \*\*AWS Services:\*\* Bedrock, S3, OpenSearch Serverless, ECR, App Runner, Parameter Store.

\* \*\*LLM Provider:\*\* OpenAI



\## ✅ Prerequisites

\* AWS Account (The demo uses the `ap-south-1` Mumbai region).

\* OpenAI API Key.

\* AWS CLI configured locally.

\* Docker installed.

\* Python 3.11+.



\## 📂 Project Structure

```text

├── app.py                # Main application file (Gradio UI \& Server)

├── agent.py              # Logic for LlamaIndex agent and Bedrock retriever

├── Dockerfile            # Instructions to build the container image

├── requirements.txt      # Python dependencies

├── .env                  # Local environment variables (do not commit)

├── .dockerignore         # Files to exclude from Docker build

└── .gitignore



```



\## 🚀 Local Installation \& Setup



1\. \*\*Clone the Repository\*\*

```bash

git clone git@github.com:PickPro/Serverless-GenAI-De-risking-Production-RAG-with-AWS-App-Runner-Knowledge-Bases.git

cd Serverless-GenAI-De-risking-Production-RAG-with-AWS-App-Runner-Knowledge-Bases

```





2\. \*\*Set Up Virtual Environment\*\*

```bash

python -m venv venv

source venv/bin/activate  # On Windows: venv\\Scripts\\activate



```





3\. \*\*Install Dependencies\*\*

```bash

pip install -r requirements.txt



```





4\. \*\*Configure Environment Variables\*\*

Create a `.env` file in the root directory:

```ini

OPENAI\_API\_KEY=sk-proj-...

AWS\_ACCESS\_KEY\_ID=your\_access\_key

AWS\_SECRET\_ACCESS\_KEY=your\_secret\_key

AWS\_DEFAULT\_REGION=ap-south-1

BEDROCK\_KNOWLEDGE\_BASE\_ID=your\_kb\_id

OPENAI\_MODEL=gpt-4



```





5\. \*\*Run the Application\*\*

```bash

python app.py



```





Access the UI at `http://localhost:8080`.



---



\## ☁️ AWS Deployment Guide



\### Step 1: AWS Resource Setup



1\. \*\*S3 Bucket:\*\* Create a bucket and upload your PDF documents.

2\. \*\*Bedrock Knowledge Base:\*\*

\* Go to Amazon Bedrock > Knowledge bases.

\* Create a new Knowledge Base using the S3 bucket as the data source.

\* Select \*\*Titan Text Embeddings v2\*\*.

\* Allow AWS to create a new \*\*OpenSearch Serverless\*\* vector store.

\* \*\*Sync\*\* the data source once created.

\* \*Copy the Knowledge Base ID.\*







\### Step 2: Push to ECR (Elastic Container Registry)



1\. Create a repository in ECR (e.g., `genai-bot`).

2\. Login to ECR via CLI:

```bash

aws ecr get-login-password --region ap-south-1 | docker login --username AWS --password-stdin <your-account-id>.dkr.ecr.ap-south-1.amazonaws.com



```





3\. Build the image (Use `linux/amd64` for App Runner compatibility):

```bash

docker build --platform=linux/amd64 -t genai-bot .



```





4\. Tag and push the image:

```bash

docker tag genai-bot:latest <your-ecr-uri>:latest

docker push <your-ecr-uri>:latest



```







\### Step 3: Configure Secrets



1\. Go to \*\*AWS Systems Manager > Parameter Store\*\*.

2\. Create a parameter named `OPENAI\_API\_KEY` (Type: `SecureString`) and paste your actual API key.



\### Step 4: Deploy with App Runner



1\. Go to \*\*AWS App Runner\*\* and create a service.

2\. \*\*Source:\*\* Amazon ECR (select your image).

3\. \*\*Instance Role:\*\* Create a new IAM role with permissions for:

\* `AmazonBedrockFullAccess` (or specific Knowledge Base access)

\* `AmazonSSMReadOnlyAccess` (to read the API key from Parameter Store)





4\. \*\*Environment Variables:\*\* Add the following plain text variables in the App Runner configuration:

\* `AWS\_DEFAULT\_REGION` : `ap-south-1`

\* `BEDROCK\_KNOWLEDGE\_BASE\_ID` : `<your-kb-id>`

\* `OPENAI\_MODEL` : `gpt-4`

\* \*Note: Do not add AWS keys here; the IAM role handles permissions.\*

\* \*\*Secrets:\*\* Map the `OPENAI\_API\_KEY` environment variable to the Parameter Store parameter you created.





5\. \*\*Build \& Deploy:\*\* Click create. Once active, use the provided App Runner domain to access your chatbot.



\## 🧹 Cleanup



To avoid incurring charges, delete the following resources when done:



\* App Runner Service.

\* ECR Repository.

\* Bedrock Knowledge Base \& OpenSearch Collection.

\* S3 Bucket.

\* Parameter Store Entry.



