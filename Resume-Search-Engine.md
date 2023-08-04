## Introduction

In this project, we looked at converting natural language questions into appropriate sql queries that can be used to query the database. These results are then displayed in a table format. To perform this conversion we are using the Llama2 model released by Meta Research. We are using a specific prompt to guide the model when it comes to generating the sql. Currently we are using the Llama2 7B-chat variant however other variants and models were also considered. The methodologies and techniques were based on the current research into the topic of text-2-sql which we will link below for reference. To evaluate our models we use the spider dataset released by Yale. In short, the spider dataset is a large scale complex and cross domain semantic parsing and text to sql dataset. For more information about this dataset please visit the official website [here](https://yale-lily.github.io/spider). The dataset consist 7000 samples of correct question and query pair along with the corresponding schema. The dataset also consists a dev set of 1300 samples which we used to evaluate the results. The link posted above, contains a leaderboard of various text-2-sql models at the time. 

### SQL Generation Strategy
To generate sql queries we used a prompting strategy that is similar to the one that is described in this [paper](https://arxiv.org/abs/2304.11015). The model used in the paper was GPT4 and CodeX Davinci. The authors of the used a series of prompts to guide the model to generate the sql queries. Since Llama2 is not as powerful as GPT4, we had to make few adjustments to the prompting strategies. We used the following prompt:

Convert the given question into a sql query using the given schema. Do not provide an explanation.

We then concatenate the corresponding table schema to the prompt. We used the following schema representation to guide the model: 

Table resume_data =[*, id, first_name, last_name, work_history, skills, certification, clearance, education]
look for the following values in the education column = [high_school, Bachelor of Science, M.S. PhD]
look for the following values in the skills column = [python, javascript, java, C/C++, SQL, Tableau, Excel]
look for the following values in the clearance column = [NACI, MBI, NACLC, ANACI, BI, SSI]
look for the following values in the certification column certification = [AWS, CISM, google_cloud, CISSP, PMP, Microsoft_Azure, no_certification, CISA, VCP-DCV, CCNP, PHR, SPHR, SHRM]
primary_key is the id column

We then take the natural language question and append it to the prompt and SCHEMA. So at this point our input text should have the following structure: prompt + schema + natural_language_question 

There is a specific way we have to format our input to prompt Llama2. We do this by formating our input and by adding special tokens. These tokens are [INST], [/INST], <<SYS>> and <</SYS>>. You can learn more about how to format Llama2 [here](https://huggingface.co/blog/llama2). At this point the input for the model should look something like this 

[INST]<<SYS>> prompt + SCHEMA <</SYS>> natural language question [/INST]

This text is then tokenized and sent to the model for inference. The text generation strategy used here is multinomial sampling with the following parameters: 

1) max_new_tokens: The maximumn numbers of tokens to generate, ignoring the number of tokens in the prompt
2) do_sample: whether or not to use sampling. If False use greedy decoding otherwise
3) use_cache: Whether or not the model should use the past last key/values attentions to speed up decoding
4) top_p: if set to float <1, onlyt the smallest set of most probable tokens with probabilities that add up to top_p or higher are kept for generation.
5) top_k: The number of highest probability vocabulary tokens to keep for top-k filtering
6) temperature: The value used to modulate the next token probabilites
7) repetition_penalty: the parameter for repetition penalty 1.0 means no penalty.
8) length_penalty: Exponentioal penalty to the length that is used with beam-based generation. It is applied as an exponent to the sequence length, which in turn is used to divide the score of the sequence.

To learn more about what these parameters do and the different generation strategies that can be employed please go [here](https://huggingface.co/docs/transformers/main_classes/text_generation)

Once the output text has been generated, we then apply some processing such as removing any unwanted text that the model has generated and resulting processed text is the predicted sql query. Using the sqlalchemy framework we excute the predicted query to generate the results which we then display in a table format. 

### Current Limitations
Since Llama2-chat variant is trained on the causal language modeling objective, it can only generate text based on what it has already seen. This makes the strategy of prompting a unsupervised machine learning problem. Different prompts can generate different results. Even slight spelling change can generate different output text. Therefore choosing a prompt to use a time consuming process as different prompts can provide different results. One strategy we used to evaluate the accuracy of a certain prompt was to generate the sql queries of the developement set of the spider dataset. Depending on the sql generation strategies, the time taken to perform this evaluation is approximately 2 to 3 hours. If we were to use multiple prompts to generate a single sql, a strategy described in this [paper](https://arxiv.org/abs/2304.11015), the evaluation process can take upwards of 8 hours. Therefore we could only check the accuracy of the model for only a few prompts.

Also, due to resource limitations we were only able to explore the 7 billion parameter version of the model. Prompting strategies work better for very large models such as GPT4, hence we would get better results if we had used the 70 billion parameter version. 





 
 



