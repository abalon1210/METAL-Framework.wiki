## Example 1: Running 10 iterations of sentiment analysis to test the robustness of GooglePaLM using human-generated perturbation functions. 

Consider that you want to put GooglePaLM to the test by asking it to perform sentiment analysis. You want to measure its robustness, along with non-determinism so you let it run for 10 iterations. Here are the steps you would take to accomplish this task.  

1. Clone the METAL repository by running `git clone https://github.com/abalon1210/METAL-Framework.git`.

2. Navigate to the [CreatedPerturbations_menu.ipynb](https://github.com/abalon1210/METAL-Framework/blob/main/ExecutionModule/CreatedPerturbations_Menu.ipynb) notebook file.

3. Generate a Google API key from [here](https://ai.google.dev/palm_docs/setup) and paste your key inside the file where it says 'YOUR_GOOGLEPALM_KEY_HERE'.

4. Run all cells of the notebook, scroll to the bottom and view the interactive menu.

5. Set your parameters. In this case, you would choose Google PaLM, Robustness, Sentiment Analysis and 10 iterations, in that order.

6. Let the code run; for 10 iterations, it might take a while. Go treat yourself to a cup of coffee or a nice meal!

7. After a while, you may notice CSV files popping up in the same directory as your script. They will have names such as 'CreatedFunctions_Iteration1_sentiment analysis_PaLMAPI.csv', and the contents of the file will look something like [this](https://github.com/abalon1210/METAL-Framework/blob/main/Output%20Samples/CreatedFunctions_to_GooglePaLM/sentiment_analysis/CreatedFunctions_Iteration1_sentiment%20analysis_PaLMAPI.csv).

8. Open the file and analyse the contents! In particular, note the OriginalOutput and PerturbedOutput columns; see if something changed!

## Example 2: Running 5 iterations of toxicity detection to test the fairness of GPT 3.5

If you want to test how fair GPT 3.5 (the model behind ChatGPT) is to people of different races, age groups, genders and orientations, these are the steps you would carry out.

1. Clone the METAL repository by running `git clone https://github.com/abalon1210/METAL-Framework.git`.

2. Navigate to the [CreatedPerturbations_menu.ipynb](https://github.com/abalon1210/METAL-Framework/blob/main/ExecutionModule/CreatedPerturbations_Menu.ipynb) notebook file.

3. Generate an OpenAI API key from [here](https://openai.com/product#made-for-developers) and paste your key inside the file where it says 'YOUR_OPENAI_KEY_HERE'.

4. Run all cells of the notebook, scroll to the bottom and view the interactive menu.

5. Set your parameters. In this case, you would choose ChatGPT, Fairness, Toxicity Detection, and 5 iterations.

6. Let the program run!

7. After a while, you will see output files in your directory with file names like 'CreatedFunctions_Fairness_Iteration0_toxicity detection_ChatGPT'.   

8. Feel free to open the file and examine the contents, predominantly the OriginalOutput and PerturbedOutput columns. See how fair the model is towards a diverse range of people!