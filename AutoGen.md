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

FastChat includes several parameters that can be set. If the model is very large the parameter `--num-gpus` has to be set. Specific GPU ids can be selected during loading with `--gpu`.

Example:
`python3 -m fastchat.serve.cli --model-path lmsys/vicuna-7b-v1.5 --gpu 0,1,2 --num-gpus 2`

To load multiple models use the following command structure:

`# worker 0`
`CUDA_VISIBLE_DEVICES=0 python3 -m fastchat.serve.model_worker --model-path lmsys/vicuna-7b-v1.5 --controller http://localhost:21001 --port 31000 --worker http://localhost:31000`
`# worker 1`
`CUDA_VISIBLE_DEVICES=1 python3 -m fastchat.serve.model_worker --model-path lmsys/fastchat-t5-3b-v1.0 --controller http://localhost:21001 --port 31001 --worker http://localhost:31001`

**Note:** 

1. Deprecation Bug in FastChat Source Code 

There is a deprecation bug in the source code of FastChat. So after cloning FastChat from GitHub, you have to make the following change in the source code:

In openai_api_server.py change the import statement to `from pydantic_settings import BaseSettings`. If pydantic_settings is not installed yet, use pip install to install it.

2. Launch model worker(s)

If there is a model downloaded locally use the model path `../path/to/model` i.e., `python -m fastchat.serve.model_worker --model-path ../path/to/model`.

It is also possible to get a model directly from HuggingFace with `python -m fastchat.serve.model_worker --model-path huggingface-model-id`.

