![AWS](https://img.shields.io/badge/AWS-Bedrock-orange?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Amazon S3](https://img.shields.io/badge/Amazon%20S3-569A31?style=for-the-badge&logo=amazons3&logoColor=white)
![Amazon OpenSearch](https://img.shields.io/badge/Amazon%20OpenSearch-005EB8?style=for-the-badge&logo=opensearch&logoColor=white)
![AWS CLI](https://img.shields.io/badge/AWS%20CLI-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)
![AWS CloudShell](https://img.shields.io/badge/AWS%20CloudShell-232F3E?style=for-the-badge&logo=gnu-bash&logoColor=white)
![Titan Embeddings](https://img.shields.io/badge/Titan%20Text%20Embeddings-v2-blueviolet?style=for-the-badge)
![Llama 3](https://img.shields.io/badge/Llama%203.3%20Instruct-ff69b4?style=for-the-badge&logo=meta&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-Retrieval%20Augmented%20Generation-2ea44f?style=for-the-badge&logo=openai&logoColor=white)
![AI Chatbot](https://img.shields.io/badge/AI-Chatbot-lightgrey?style=for-the-badge&logo=openai&logoColor=black)

<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Chat With Your Bot in the Terminal

**Project Link:** [View Project](http://learn.nextwork.org/projects/ai-rag-cloudshell)

**Author:** Bradley Davel  
**Email:** bradley.davel@outlook.com

---

## Interacting With My RAG Chatbot in the Terminal

![Image](http://learn.nextwork.org/sparkling_indigo_heroic_bat/uploads/ai-rag-cloudshell_1i2j3k4l)

---

## Introducing Today's Project!

In this project, I will build a Retrieval-Augmented Generation (RAG) chatbot in Amazon Bedrock to strengthen my AWS and AI skills. I’m doing this project to learn how to connect services like Amazon S3, Bedrock Knowledge Bases, and AI models into a single workflow that makes my chatbot an expert on my data. First, I’ll store documents in S3, then set up a Knowledge Base to process them, and finally select AI models to generate natural responses. Once that’s complete, I’ll test the chatbot in AWS CloudShell by running commands in the terminal and verifying that it can answer questions based on my uploaded data.

### Tools and concepts

The services I used were Amazon S3, Amazon Bedrock, and Amazon OpenSearch. S3 acted as the storage layer for my documents, Bedrock provided the Knowledge Base and AI models, and OpenSearch served as the vector database powering semantic search.

The key concepts I learnt included Retrieval-Augmented Generation (RAG), embeddings, vector stores, and the difference between on-demand vs pre-provisioned inference. I also gained hands-on experience with the AWS CLI and CloudShell, syncing and updating a Knowledge Base, adjusting source chunks, and designing a custom generation prompt to improve chatbot responses.

### Project reflection

This project took me approximately 15–20 minutes. The most challenging part was figuring out the correct Knowledge Base ID and Model ARN for the Bedrock CLI command. It was most rewarding to see the chatbot successfully retrieve answers from my uploaded S3 documents, proving that the Knowledge Base and AI model were working together end-to-end.

I did this project today to get hands-on practice with Amazon Bedrock and RAG in a real workflow. It gave me the chance to connect S3, Knowledge Bases, and AI models while also testing commands through the AWS CLI and CloudShell. By completing it, I reinforced my understanding of how embeddings, vector stores, and inference work together to power an AI chatbot.

---

## Setting Up The Knowledge Base

To set up my Knowledge Base, I used Amazon S3 as the storage location for my documents so Bedrock could access and process them into embeddings. The documents I uploaded contain information about my AWS and AI projects—including tutorials, Kubernetes deployments, GuardDuty threat detection, and AI workflows. These files act as the foundation of my Knowledge Base, allowing my chatbot to answer questions directly from the skills and services I’ve worked with.

I also created a Knowledge Base in Bedrock to give my chatbot the ability to understand and process my documents instead of just storing them in S3. The Knowledge Base breaks my files into chunks, generates embeddings, and stores them in a vector database, which allows for semantic search rather than simple keyword matching. This means when I ask my chatbot questions, it can retrieve the most relevant information from my AWS and AI projects and provide accurate, context-aware answers that reinforce the skills I’ve learned.

My chatbot also needs access to two AI models, which were Titan Text Embeddings v2 (to generate embeddings from my documents) and Llama 3.3 70B Instruct (to generate natural responses). I then synchronized my Knowledge Base so that all the documents I had uploaded into S3 were actually ingested, converted into embeddings, and stored in the vector database. Without this sync step, my chatbot would know where the files were located but wouldn’t be able to process or retrieve the information inside them, meaning it couldn’t answer questions based on my data.

![Image](http://learn.nextwork.org/sparkling_indigo_heroic_bat/uploads/ai-rag-cloudshell_1u2v3w4x)

---

## Running CLI Commands in CloudShell

AWS CLI is the Amazon Web Services Command Line Interface, a tool that lets me interact with AWS services by running commands in the terminal instead of clicking through the AWS Console. It’s powerful for automation, scripting, and managing resources quickly. To start testing CLI commands, I first opened AWS CloudShell, which is a browser-based terminal built right into the AWS Management Console. CloudShell comes preconfigured with the AWS CLI, so I didn’t need to install or set up anything locally—I could start running commands against my chatbot immediately.

When I first ran a Bedrock command, I ran into an error because I needed to provide values for my actual Knowledge Base ID and Model ARN instead of leaving the placeholders (your_knowledge_base_id and your_model_arn).

The Knowledge Base ID uniquely identifies the Knowledge Base I created in Bedrock, and the Model ARN (Amazon Resource Name) specifies which AI model (like Llama 3.3 70B) my chatbot should use to generate responses. Without replacing these placeholders with real values, Bedrock couldn’t validate the command, which is why the error occurred.

While finding the parameters takes extra time, the advantage of using the CLI is that it gives me full control and flexibility over my chatbot. I can test Bedrock commands directly, automate repetitive tasks with scripts, and interact with AWS services in a faster, more efficient way than clicking through the console. The CLI also makes my work repeatable and shareable—once I have the commands, I can document or reuse them across environments without having to manually reconfigure everything in the AWS UI.

![Image](http://learn.nextwork.org/sparkling_indigo_heroic_bat/uploads/ai-rag-cloudshell_sdrgsert)

---

## Running Bedrock Commands

To find the required values, I had to look up my Knowledge Base ID and the Model ARN for Llama 3.3 70B Instruct and replace the placeholders in my command. The Bedrock command ran successfully and showed me a chatbot response:

-It retrieved the correct context from my uploaded documents in S3.

-It generated an answer explaining that NextWork is an organization that provides projects and resources for learning and development, with the goal of helping everyone find a job they love.

-The output also included citations and metadata pointing back to the exact PDF file and text chunk in my Knowledge Base where the answer came from.

This confirmed that my chatbot was working end-to-end: retrieving knowledge from S3, processing it through the Knowledge Base, and generating a grounded response with Bedrock.

The retrieve-and-generate command typically also outputs citations, metadata, and document references along with the chatbot’s answer. To tidy up the terminal response, I added the --query 'output.text' --output text parameters. This filtered the result so that only the chatbot’s direct answer was displayed in plain text, making the output much easier to read during testing.

![Image](http://learn.nextwork.org/sparkling_indigo_heroic_bat/uploads/ai-rag-cloudshell_1i2j3k4l)

---

## Extending Your Knowledge Base

In a project extension, I asked my Knowledge Base about NextWork to see if it could retrieve the right context from my uploaded documents. I noticed that the chatbot not only generated a clear response but also pulled the answer directly from the PDFs I had stored in S3, proving that the Knowledge Base was working correctly. It cited the relevant document and provided an explanation in natural language, which showed me that the RAG setup was successfully grounding the chatbot’s answers in my data.

To add new information to my Knowledge Base, I ran commands to upload a new text file to my S3 bucket and then start a new ingestion job in Bedrock. This ingestion job re-scanned the bucket, processed the new file, and updated my Knowledge Base with the latest content. Compared to using the console, this process was faster and more repeatable, since I could update my Knowledge Base directly from the terminal with just a couple of commands instead of navigating through multiple screens.

To validate the update worked, I ran a retrieve-and-generate command asking my chatbot the new question: “Why did the coffee go to the police?” The Knowledge Base successfully pulled the updated document I had ingested and responded with the correct answer: “The coffee went to the police because it got mugged.” This confirmed that my ingestion job worked as expected and that the Knowledge Base can now provide answers from the new content I added.

![Image](http://learn.nextwork.org/sparkling_indigo_heroic_bat/uploads/ai-rag-cloudshell_sm789ghi)

---

