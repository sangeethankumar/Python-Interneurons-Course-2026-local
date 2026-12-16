# Python Interneurons Course 2026

**Credit: Dr. Natalia Favila**

[Link to Jupyterlite](https://github.com/sangeethankumar/Python-Interneurons-Workshop-2026)

This repository contains the Python course material for analysing interneuron calcium imaging data if you want to use on local machine.

Follow the instructions below to run the notebook locally on your computer. The course environment uses **Python 3.12** and supports Windows (64-bit), macOS (Intel and Apple Silicon) and Linux (x86-64).

## 1. Download the course material

Install [Git](https://git-scm.com/downloads), then open a terminal (PowerShell on Windows or Terminal on macOS/Linux) and run:

```bash
git clone https://github.com/sangeethankumar/Python-Interneurons-Course-2026-local.git
cd Python-Interneurons-Course-2026-local
```

Alternatively, open the [GitHub repository](https://github.com/sangeethankumar/Python-Interneurons-Course-2026-local), click **Code > Download ZIP**, extract the archive and open a terminal in the extracted folder.

## 2. Install the Python environment

Choose **either Pixi (recommended) or Conda**. 

### Option A: Pixi (recommended)

1. Install Pixi following the [official installation instructions](https://pixi.sh/latest/installation/).
2. Install the environment:

   ```bash
   pixi install
   ```

### Option B: Conda

If you already use Conda, you can create the course environment from `requirements.yml` instead.

1. Install [Miniforge](https://github.com/conda-forge/miniforge#download) if Conda is not already installed. 
2. Navigate to the course folder and run:

   ```bash
   conda env create -f requirements.yml
   conda activate CaAnalysis1p
   conda install -c conda-forge --name CaAnalysis1p ipykernel -y
   ```


## 3. Open the notebook in Visual Studio Code

1. Install [Visual Studio Code](https://code.visualstudio.com/).
2. Install the Microsoft [Python](https://marketplace.visualstudio.com/items?itemName=ms-python.python) and [Jupyter](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter) extensions.
3. In VS Code, select **File > Open Folder** and open the course repository folder.
4. Open `02_Interneurons.ipynb`.
5. Click **Select Kernel** in the upper-right corner of the notebook

## Repository structure

```text
Python-Interneurons-Course-2026-local/
|-- 02_Interneurons.ipynb   # Course notebook
|-- data/
|   `-- InterneuronData.nwb # Calcium imaging dataset (NWB format)
|-- pixi.toml              # Pixi environment configuration
|-- pixi.lock              # Locked Pixi dependencies
|-- requirements.yml      # Alternative Conda environment
`-- README.md
```

The dataset is included in the repository. No separate data download is required. Keep the `data` folder next to the notebook, since the notebook uses a relative file path.