# Project Overview
This project involves data analysis and machine learning techniques applied to an online bookstore dataset. The work includes data cleaning and exploratory analysis, building a decision-tree-based recommender system, and using dimensionality reduction and clustering methods such as PCA and K-means. Additionally, feature importance is analyzed through mutual information to better understand the data and improve recommendations.

## Setup
There are **TWO** Jupyter Notebooks that you can run, each responsible for different section of the report.

- The `EODP_A2_ML_Models.ipynb` file contains code responsible for feature selection, pre-processing, cleaning, decision trees, cross validation, evaluation metrics, KMeans clustering, and PCA.

- The `EoDP-A2-EDA_FINAL.ipynb` contains data cleaning and exploration code. 

### Option 1: pip install all necessary library
We expect you have Python version >=3.10 and <3.11.0a0 (this is because of dataprep) installed on your machine.

Please `pip install notebook pandas numpy matplotlib seaborn` if you haven't. 

Please also pip install the following:

```
pip install -U dataprep --user
pip install markupsafe==2.0.1 --user
```

We recommend you run `jupyter notebook` in Terminal or Command Prompt. Start a notebook server to run our Jupyter Notebook files.

Now open the Jupyter notebook files and run all cells from the very first cell. If you encounter any issue, we recommend running all cells again or restarting the Kernel.

### Option 2: Run via Python Virtual Environment (Mac)
We expect you have Python 3.3 and above installed on your Mac.

Please open a terminal inside a folder that contains our code and csv files. Run the following commands in order in your terminal.

Note that it might take time to complete all the pip install.


```
python3 -m venv g02g3env

source g02g3env/bin/activate

pip install notebook pandas numpy matplotlib seaborn
pip install -U scikit-learn
pip install ipykernel
pip install -U dataprep
pip install markupsafe==2.0.1

python3 -m ipykernel install --user --name=g02g3env

jupyter notebook
```

After running the above commands in order, it should open a jupyter notebook. Open our two Jupyter Notebook files and run them.
The kernel should already be g02g3env, or otherwise, you should be able to change the kernel to g02g3env from the tab.

To deactivate the virtual environment, run `deactivate` in the same terminal in the same directory as the g02g3env.

To remove the virtual environment, simply run `rm -r g02g3env`

Please refer to the Acknowledgement section below for references I used while creating this instruction.

### Option 3: Run via Conda
Please install Miniconda if you do not have conda set up on your system (https://docs.anaconda.com/free/miniconda/).

You might have to reopen a terminal or restart your computer to use conda.

Please navigate and open a terminal inside a folder that contains our code and csv files. Run the following commands in order in your terminal or CommandPrompt. Please follow the prompt. 

```
conda create -n g02g3env python=3.10
conda activate g02g3env
conda install -n g02g3env notebook pandas numpy matplotlib scikit-learn ipykernel
pip install seaborn==0.13.2
pip install -U dataprep
pip install markupsafe==2.0.1
python3 -m ipykernel install --user --name=g02g3env
jupyter notebook
```

Please select our .ipynb files and Run All. If there's some issue, please restart the Kernel and run again. Ensure the environment is correct.

Run `conda deactivate` and `conda remove -n g02g3env --all` to remove the environment.

Please refer to the Acknowledgement section below for references used while creating this instruction.

## Acknowledgement
The python venv set up instructions (Option 2 and 3) above were created while referencing the article [Using Virtual Environments in Jupyter Notebook and Python"](https://janakiev.com/blog/jupyter-virtual-envs/#create-virtual-environment-with-virtualenvvenv) written by Nikolai Janakiev on 02 Feb 2019.

The conda setup instruction was created while referencing the official documentations [Getting started with conda](https://conda.io/projects/conda/en/latest/user-guide/getting-started.html) and [Cheatsheet](https://conda.io/projects/conda/en/latest/user-guide/cheatsheet.html)

For external resources used for our code, please refer to individual jupyter notebook file.