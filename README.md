# PUSL3123 AI and Machine Learning

Four PyTorch notebooks explore how architecture and regularisation affect image classification on CIFAR-10. Start with the MLP and CNN baselines, then compare dropout, data augmentation, and changes to CNN width and depth.

## Get the notebooks

**From GitHub:** clone the repository and enter its folder.

```bash
git clone https://github.com/SanukaWaravita/pusl3123-ai-ml.git
cd pusl3123-ai-ml
```

**From a ZIP:** extract the entire archive using **Extract All** on Windows or your archive utility on macOS or Linux. Open a terminal in the extracted folder containing the four `.ipynb` files and `requirements.txt`. Keep the [results](results/) and [figures](figures/) folders alongside the notebooks.

## Notebook order

| Notebook | Experiment | Input from an earlier exercise | Main outputs |
| --- | --- | --- | --- |
| [1 · MLP](Exercise_1_CIFAR10_MLP.ipynb) | Train a three-layer MLP on flattened images | None | [results_mlp.json](results/results_mlp.json) |
| [2 · CNN](Exercise_2_CIFAR10_CNN.ipynb) | Train a three-layer CNN and compare it with the MLP | [results_mlp.json](results/results_mlp.json) | [results_cnn.json](results/results_cnn.json), [mlp_vs_cnn.png](figures/mlp_vs_cnn.png) |
| [3 · Regularisation](Exercise_3_CIFAR10_Regularisation.ipynb) | Compare dropout, augmentation, and both against the baseline CNN | [results_cnn.json](results/results_cnn.json) | [results_ex3.json](results/results_ex3.json) |
| [4 · Width and depth](Exercise_4_CIFAR10_Width_Depth.ipynb) | Compare three widths and three depths | None | [results_width.json](results/results_width.json), [results_depth.json](results/results_depth.json), four [width and depth plots](figures/) |

Run **1 → 2 → 3** to compare results from your own runs. Exercise 4 runs independently. To run just Exercise 2 or 3, use the input JSON already included in `results/`. To inspect the published run without training, open the notebooks on GitHub to view their saved outputs.

## Run in Google Colab

1. Open [Google Colab](https://colab.research.google.com/). In the notebook picker, choose **Upload** and select an extracted or cloned `.ipynb` file. Use a fresh runtime for each notebook.
2. For Exercises 2 and 3, create a `results` folder in the runtime working directory (normally `/content`) using the **Files** pane. Upload `results_mlp.json` into that folder for Exercise 2, or `results_cnn.json` for Exercise 3. Use the supplied file or the one from your previous run.
3. Choose **Runtime → Run all**. The data-loading cell downloads CIFAR-10 into `./data`. A CPU works. For faster training, select a GPU runtime before starting.
4. In the **Files** pane, download the generated JSON files from `results/` and any PNGs you want from `figures/` before closing the runtime.

## Run locally with JupyterLab

Use Python 3.11 and an internet connection for the first dataset download. From the folder containing the notebooks, create and activate a virtual environment:

**macOS or Linux**
```bash
python3.11 -m venv .venv
source .venv/bin/activate
```

**Windows PowerShell**
```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Install the packages into that environment and start JupyterLab:

```bash
python -m pip install -r requirements.txt
python -m ipykernel install --user --name pusl3123 --display-name "Python (PUSL3123)"
python -m jupyterlab
```

1. Open a notebook and select the **Python (PUSL3123)** kernel.
2. Choose **Restart Kernel and Run All Cells**. The notebooks select CUDA when available and otherwise use the CPU. Subsequent runs reuse the CIFAR-10 files under `./data`.
3. Check `results/` for saved metrics and training histories, and `figures/` for exported plots. Rerunning an exercise writes to the same JSON and PNG filenames. To keep the supplied results alongside your run, work in a separate copy of the folder.

## Preparation note

OpenAI ChatGPT (Codex) assisted with the run instructions, notebook organisation, file-handling cleanup, and final repository checks.
