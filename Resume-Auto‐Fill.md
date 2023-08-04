
## Introduction

The goal of this project has been to develop code that serves as a comprehensive solution for processing and managing resume data. It is particularly useful for recruiters, HR departments, or job portals that need to sift through large numbers of resumes. The code takes uploaded files, including PDFs and Word documents, extracts text from them, and then further processes the text to obtain specific fields such as the candidate's name, phone number, email address, skills, education, work history, and other relevant details. By automating this extraction process, the code allows for streamlined handling of resumes, making it easier to organize and analyze the data within them.

In addition to text extraction and field parsing, the code also includes functionalities for generating CSV files from the extracted data and creating PDF documents based on specific input parameters. The extracted data is not only appended to a CSV file but also uploaded to an AWS S3 bucket, providing a cloud-based storage solution. Moreover, a separate service within the code allows the conversion of certain information into a PDF file, offering a versatile way to present or share the data. These functionalities collectively provide a robust toolset that enables users to effectively manage large volumes of resume data without manual intervention, saving time and reducing potential errors.

### Django LLM Strategy

In this code, the Django framework is being utilized alongside a large language model to perform complex text processing, specifically for resume extraction. Django, a popular web framework, facilitates the creation of API endpoints that handle file uploads and various other requests, while the large language model is employed to understand and extract specific information from the resumes. The combination of Django with a language model forms a powerful strategy, enabling the development of a sophisticated service that can interpret human language within documents. By implementing this strategy, the application can automate the extraction of intricate details such as names, contact information, skills, and other elements from resumes, which would otherwise require extensive manual effort. It's a clear illustration of how machine learning and web development can be integrated to create efficient and intelligent data processing solutions. 

The model used is the Llama-2-7b-chat-hf text generation model from Meta. The extraction process uses a series of prompts in the format of a conversation to generate the desired information as a response to inquiries into an imported resume as context. The current iteration can successfully derive all fields bar unconventionally large or cryptically formatted inputs. Run time averages about 45 seconds per resume page.  

####Important Classes:


views.py

Class 1: TextExtractionService
This class inherits from Django's `APIView` and is responsible for providing an API endpoint to extract text from uploaded files. It contains methods to handle POST requests for extracting text from PDF and DOCX files. When a file is uploaded, the `convert_file_to_text` method checks its type and extracts the text accordingly using the `docx2txt` and `fitz` libraries for DOCX and PDF files, respectively. The extracted text is then returned as a response.

Class 2: FieldsExtractionService
Also derived from Django's `APIView`, this class processes POST requests to extract specific fields from the provided resume text. It first uses the TextExtractionService view to obtain the extracted text. Then, it generates responses for a series of prompts using pre-trained models loaded from the "meta-llama/Llama-2-7b-chat-hf" path with the Transformers library. The prompts cover questions related to fields such as first name, last name, security clearance, certifications, skills, education, and work history. The extracted information is stored in a CSV file called 'resume_file.csv' and is also returned as a response.

Class 3: PDFGenerationService
This class derives from Django's `View` and handles GET requests to generate a PDF document containing personal information based on provided parameters. The parameters are passed as a JSON object through the request. The generated PDF is constructed using the FPDF library with specified font, size, and formatting for each field. The resulting PDF is returned as a JSON response, including the path to the generated PDF file. The class also includes a method to clean the text by filtering out special characters and reducing multiple spaces to single spaces.

apps.py 

Class 1: DatabaseAppConfig
Inherits from Django's `AppConfig` and is responsible for configuring a Django application named 'database_app'.
Specifies 'BigAutoField' as the default field for automatic primary key creation. 

Class 2: FileExtraction
Derives from `AppConfig` and is focused on loading pre-trained models for text processing. 
Within this class, a tokenizer and a causal language model are loaded from the "meta-llama/Llama-2-7b-chat-hf" path using the Transformers library by Hugging Face. 
The model loads in 8-bit to reduce memory consumption. 

### NER NLP Strategy

Named Entity Recognition (NER) tools, available in various open-source natural language processing (NLP) libraries, provide powerful means for extracting structured information from unstructured text, such as resumes. By training NER models on domain-specific data like resumes, these tools can recognize and categorize key entities like names, contact details, educational backgrounds, skills, work experiences, and job titles. Fine-tuning with additional examples can further tailor these models to the unique vocabulary and context found in resumes. The resulting structured data enables streamlined processing of resumes, extracting relevant details for efficient analysis and review.

In the recruitment domain, applying NER capabilities to resume parsing can greatly enhance the efficiency and objectivity of the hiring process. Automation of key information extraction allows recruiters to swiftly filter and match candidates based on specific attributes such as skills, experience, or education. This not only accelerates the shortlisting process but also ensures a consistent approach in evaluating candidates. When integrated into Applicant Tracking Systems (ATS), NER tools can create a cohesive and seamless workflow from application receipt to candidate selection, allowing human resources professionals to concentrate on the more nuanced and human-centric aspects of recruiting.

For this project, open libraries like SpaCy, platforms like NTLK, and deep-learning models like BERT were used to attempt to label resumes and then extract the desired labels. Due to the complicated nature and organization of resumes, the codes yield mixed results, but proper training and fine-tuning could refine this into an effective process for resume parsing. Training and fine-tuning take significant time and processing power, so it is assumed that greater access to resources will make a meaningful impact on the quality of the results.
