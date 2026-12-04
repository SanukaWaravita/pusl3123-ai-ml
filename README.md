# PUSL3123 AI and Machine Learning

Four PyTorch notebooks explore how architecture and regularisation affect image classification on CIFAR-10. Start with the MLP and CNN baselines, then compare dropout, data augmentation, and changes to CNN width and depth.

## Get the notebooks

**From GitHub:** clone the repository and enter its folder.

```bash
git clone https://github.com/SanukaWaravita/pusl3123-ai-ml.git
cd pusl3123-ai-ml
```

**From a ZIP:** extract the entire archive using **Extract All** on Windows or your archive utility on macOS or Linux. Open the extracted folder that contains the four `.ipynb` files and the results JSON files. For the local instructions below, open a terminal in that folder. Keep the files together because the notebooks use relative paths.

## Notebook order

| Notebook | Experiment | Input from an earlier exercise | Main outputs |
| --- | --- | --- | --- |
| [1 · MLP](Exercise_1_CIFAR10_MLP.ipynb) | Train a three-layer MLP on flattened images | None | `results_mlp.json` |
| [2 · CNN](Exercise_2_CIFAR10_CNN.ipynb) | Train a three-layer CNN and compare it with the MLP | `results_mlp.json` | `results_cnn.json`, `mlp_vs_cnn.png` |
| [3 · Regularisation](Exercise_3_CIFAR10_Regularisation.ipynb) | Compare dropout, augmentation, and both against the baseline CNN | `results_cnn.json` | `results_ex3.json` |
| [4 · Width and depth](Exercise_4_CIFAR10_Width_Depth.ipynb) | Compare three widths and three depths | None | `results_width.json`, `results_depth.json`, four `ex4_*.png` figures |

Run **1 → 2 → 3** to compare results from your own runs. Exercise 4 runs independently. To run just Exercise 2 or 3, use the input JSON already included in the folder. To inspect the published run without training, open the notebooks on GitHub to view their saved outputs.

## Run in Google Colab

1. Open [Google Colab](https://colab.research.google.com/). In the notebook picker, choose **Upload** and select an extracted or cloned `.ipynb` file. Use a fresh runtime for each notebook.
2. Choose **Runtime → Run all**. The first data-loading cell downloads CIFAR-10 into `./data`. A CPU works. For faster training, select a GPU runtime before starting.
3. Exercise 2 prompts for `results_mlp.json` and Exercise 3 prompts for `results_cnn.json`. Select the file from your previous run or the included copy. Leave the upload and download cells enabled in Colab.
4. Save the downloaded JSON files. In Exercise 3, keep the **last** `results_ex3.json` export: the final cell adds the baseline training history. Download any generated PNGs you want from Colab’s **Files** pane before closing the runtime.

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
python -m pip install jupyterlab ipykernel torch torchvision numpy matplotlib pandas
python -m ipykernel install --user --name pusl3123 --display-name "Python (PUSL3123)"
python -m jupyterlab
```

1. Open a notebook and select the **Python (PUSL3123)** kernel.
2. In your working copy, skip the Colab file-transfer lines wherever they occur: `from google.colab import files`, `uploaded = files.upload()`, and each `files.download(...)` call. You can comment out those individual lines. **Run the rest of each cell**, including the training code and the `open(...)`, `json.load(...)`, and `json.dump(...)` statements. Local Jupyter reads and writes the files directly in the notebook folder.
3. Choose **Restart Kernel and Run All Cells**. The notebooks select CUDA when available and otherwise use the CPU. Subsequent runs reuse the CIFAR-10 files under `./data`.
4. Check the outputs listed above in the notebook folder. Rerunning an exercise writes to the same JSON and PNG filenames. To keep the supplied results alongside your run, work in a separate copy of the folder.
