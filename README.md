# Data Science Toolkit

Jupyter notebooks and resources for Python data science courses, from loading data to machine learning.

## Repository structure

| Directory | Notebooks |
| --- | --- |
| [`numpy/`](numpy/) | [NumPy basics](numpy/01-numpy-basics.ipynb) |
| [`pandas/`](pandas/) | [Getting started with DataFrames](pandas/01-dataframes.ipynb) using a [sample sales CSV](data/sales.csv) |
| [`matplotlib/`](matplotlib/) | [Matplotlib basics](matplotlib/01-matplotlib-basics.ipynb) |
| [`seaborn/`](seaborn/) | [Seaborn basics](seaborn/01-seaborn-basics.ipynb) |
| [`data-preprocessing/`](data-preprocessing/) | [Clean tabular data with pandas](data-preprocessing/01-data-cleaning.ipynb) |
| [`scikit-learn/`](scikit-learn/) | [Preprocessing](scikit-learn/01-preprocessing.ipynb) · [Regression](scikit-learn/02-regression.ipynb) · [Classification](scikit-learn/03-classification.ipynb) · [Grid search](scikit-learn/04-grid-search.ipynb) · [Neural networks](scikit-learn/05-neural-networks.ipynb) · [Model evaluation](scikit-learn/06-evaluation.ipynb) |
| [`deep-learning/`](deep-learning/) | [Train an MLP with PyTorch](deep-learning/01-pytorch-mlp.ipynb) · [Classify images with a CNN](deep-learning/02-pytorch-cnn.ipynb) |
| [`datasets/`](datasets/) | [Load a dataset from Hugging Face](datasets/01-hugging-face.ipynb) and convert it to a DataFrame |


## Run the notebooks at INSA Lyon

Students in the GI department at INSA Lyon can use these services to work with the notebooks.

- Use the department's hosted Jupyter environment. [GI Jupyter server](https://jupyter-gi.insa-lyon.fr/)
- Use the INSA Lyon virtual desktop. Choose a Linux session if available. [INSA Lyon virtual desktop](https://bv.insa-lyon.fr/)

If you are comfortable installing and configuring Python on your own computer, follow the local setup instructions below.


## Set up the Python environment

Python **3.11** is the reference version for the notebooks. The setup creates a local virtual environment named `.venv` for the course libraries and JupyterLab.

### 1. Install Python (if needed)

#### Windows

Use **PowerShell**. If Python 3.11 is missing, install the **Python install manager** and open a new PowerShell window. Install Git for Windows if you plan to clone the repository. [Python for Windows](https://www.python.org/downloads/windows/) · [Git for Windows](https://git-scm.com/install/windows)

```powershell
pymanager install 3.11
py -3.11 --version
```

If you already have Python 3.11, start with the version check. If `py` is unavailable but `python --version` reports Python 3.11, use `python` in place of `py -3.11`.

#### macOS

Open **Terminal**. If Python 3.11 or Git is missing, install it with Homebrew. [Homebrew installation](https://brew.sh/)

```bash
brew install python@3.11 git
python3.11 --version
```

#### Linux

Use your distribution's package manager to install Python 3, virtual environment support, and Git. On Windows Subsystem for Linux (WSL), run the Linux commands inside your distribution's terminal.

**Debian or Ubuntu**

```bash
sudo apt update
sudo apt install python3 python3-venv git
```


Run `python3 --version`. If it reports **3.11 or newer**, you can use it in step 3. If it reports an older version, use the Linux fallback in step 3. [Ubuntu Python setup](https://ubuntu.com/developers/docs/howto/python-setup/) · [Python on Fedora](https://developer.fedoraproject.org/tech/languages/python/python-installation.html)

### 2. Get the repository

In your terminal, go to the folder where you want to keep the project. Check that Git is available, then clone the repository and enter it.


```bash
git clone https://github.com/ludovicmoncla/data-science-toolkit.git
cd data-science-toolkit
```

You can also download the ZIP archive from GitHub and extract it (https://github.com/ludovicmoncla/data-science-toolkit/archive/main.zip).


You can also use **Code → Download ZIP** on GitHub (or directly from https://github.com/ludovicmoncla/data-science-toolkit/archive/main.zip). Extract the archive and open a terminal in the extracted folder. Run the remaining commands from the directory that contains [`requirements.txt`](requirements.txt).

### 3. Create and activate the virtual environment

**Windows (PowerShell)**

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks `Activate.ps1`, use the environment's interpreter directly. Replace `python` with `.\.venv\Scripts\python.exe` in the remaining terminal commands. [Python virtual environment documentation](https://docs.python.org/3.11/library/venv.html#how-venvs-work)

**Linux / macOS (Zsh or Bash)**

```bash
python3.11 -m venv .venv
source .venv/bin/activate
```


### 4. Install the libraries and register the Jupyter kernel

Check that Python points to `.venv`, then install the dependencies. 

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

The deep learning notebooks also require PyTorch. [PyTorch setup for this repository](deep-learning/README.md#install-pytorch)

### 5. Start JupyterLab and run a notebook

From the repository root, start JupyterLab or execute the notebooks with an IDE (e.g., VS Code, PyCharm) that supports Jupyter notebooks. The command below opens a browser window with the JupyterLab interface.

```bash
python -m jupyterlab
```

