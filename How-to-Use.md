This page will take you through how you can try out the METAL framework for yourself!  

**NOTE: The GooglePaLM API was deprecated in February 2024. It will still be available for use until August 15 2024, but if you are trying out the framework beyond that, you may have to use the Gemini 1.0 Pro model instead of GooglePaLM, which can be used with the same API key. The migration guide is available [here](https://ai.google.dev/docs/migration_guide), and the developers are working on an official release including the Gemini 1.0 Pro model.** 

## Step 1: Clone the repository
Run the command `git clone https://github.com/abalon1210/METAL-Framework.git` to clone a local copy of the repo. Also run `pip install -r requirements.txt` to install the required Python packages.

## Step 2: Familiarise yourself with the project
The framework has two main components; the Evaluation Module and the Execution Module. To start with, you may be looking at the Execution Module.

The Execution Module allows you to test LLMs using text perturbation functions defined in the framework. At the moment, it allows you to test GooglePaLM and ChatGPT with their API keys, and LLaMa2 using [llama.cpp](https://github.com/ggerganov/llama.cpp).

Once you have the outputs from the Execution Module, you can evaluate them using the Evaluation Module.

## Step 3: Running the Execution Module
We provide several API-based and downloaded model-based LLM execution functions. The execution module has two .ipynb files that you can view and run with any IDE that supports the format, but Jupyter Notebook and VSCode are the most popular ones.

The file named [CreatedPerturbations_Menu.ipynb](https://github.com/abalon1210/METAL-Framework/blob/main/ExecutionModule/CreatedPerturbations_Menu.ipynb "CreatedPerturbations_Menu.ipynb") allows you to test the LLMs using perturbation functions created by software engineers, while the file named [LLMPerturbations_Menu.ipynb](https://github.com/abalon1210/METAL-Framework/blob/main/ExecutionModule/LLMPerturbations_Menu.ipynb "LLMPerturbations_Menu.ipynb") allows you to test LLMs using text perturbations by other LLMs. Other than this, both files follow the same format to run.

To test GooglePaLM and ChatGPT, you need their API keys. You can get a GooglePaLM API key [here](https://ai.google.dev/tutorials/setup) and a ChatGPT API key [here](https://platform.openai.com/api-keys). To test LLaMa2, you need to set up [llama.cpp](https://github.com/ggerganov/llama.cpp) using the instructions in their GitHub page. You do not have to set up all models to use the framework; if you just want a free and easy way to start using the framework, you can work with just GooglePaLM.

Once you have your API keys for GooglePaLM and/or ChatGPT, open the .ipynb file you want to run, and paste the keys in the placeholders provided ('YOUR_XXXX_KEY_HERE'). For llama.cpp, replace the path to the .gguf model file provided in the code (../../llama.cpp/models/llama2-7b-chat/llama-2-7b-chat.Q4_0.gguf) with the path to your .gguf file.

After setting up the model(s), go ahead and run all cells in the .ipynb file. At the very end of the file, you will be presented with an interactive menu to use the framework. You can choose which model you want to use (make sure to choose only the models you have set up), which quality attribute you want to test (robustness or fairness), which task you want to run and how many iterations you want to run it for.

At the end of the execution, you will have a .csv file in your code directory, with the inputs and perturbation functions used, the perturbed text passed to the model, the original and perturbed outputs (see if something changed!) and the time taken to run the test case. This file provides insights into how robust/fair the model is, and this is what you will be using with the Evaluation Module.

## Step 4: Running the Evaluation Module
The Evaluation module aims to analyze the results of the Execution modules and returns the quantified analysis of corresponding quality attributes. 

To run this module, you should first set the target tasks, llms, and perturbTypes in the beginning part. There exist six main MR_TASK functions corresponding to each task. Additionally, you can find two additional non-determinism analysis MR functions and one function that calculates the perturbation qualities, i.e., a contextual alignment of the perturbed texts and original input texts.

The structure of the main function to run the Evaluation module is intuitive. You can set the concrete scope of evaluation, such as Fairness and Robustness. The Non-determinism and Efficiency are analyzed for each Fairness and Robustness evaluation run. 

The outcome file will be released as an Excel file, indicating the "PerturbMethod_to_TargetLLM.xlxs" format. The file contains the matrix of Attack-Successness (1 => Attack-Fail,0 => Attack-Success, -1 => Original & Perturbed outcomes are both None, -2 => Only Original outcome is None, 0.1/0.5 => Only Perturbed outcome is None) for Classification tasks and the PertQuality*OutcomeSementicDifference values for Generative tasks. Each row indicates the input text for each outcome table, while the columns mean the perturbation functions, such as IntroduceTypo, etc.



