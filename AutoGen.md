# Create a Python virtual environment

Use the `lab-requirements.txt`.

1. Create Virtual Environment:
`python -m venv .venv`

2. Activate Virtual Environment:
`.\myenv\Scripts\activate`

3. Install Packages from requirements.txt:
`pip install -r requirements.txt`


# Follow the instructions from AutoGen documentation for Local LLMs

Link: https://microsoft.github.io/autogen/blog/2023/07/14/Local-LLMs/

From the documentation follow the instructions to clone FastChat and Initiate Server.

**Note:** 

1. Deprecation Bug in FastChat Source Code 

There is a deprecation bug in the source code of FastChat. So after cloning FastChat from GitHub, you have to make the following change in the source code:

In openai_api_server.py change the import statement to `from pydantic_settings import BaseSettings`. If pydantic_settings is not installed yet, use pip install to install it.

2. Launch model worker(s)

If there is a model downloaded locally use the model path `../path/to/model` i.e., `python -m fastchat.serve.model_worker --model-path ../path/to/model`.

It is also possible to get a model directly from HuggingFace with `python -m fastchat.serve.model_worker --model-path huggingface-model-id`.

