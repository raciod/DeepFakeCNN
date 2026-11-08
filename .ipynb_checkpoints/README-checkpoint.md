# DeepFakeCNN

PyTorch CNN that classifies images as **real** or **fake**. The full pipeline is in `deepfake_classifier.ipynb`.

## Structure

```text
DeepFakeCNN/
├── data/
│   ├── fake/
│   ├── real/
│   └── metadata.csv
├── deepfake_classifier.ipynb
└── requirements.txt
```

## Setup

Requires Python 3.10+ and [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/<your-username>/DeepFakeCNN.git
cd DeepFakeCNN
uv venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
uv pip install -r requirements.txt
```

Put the dataset in `data/` (`fake/`, `real/`, `metadata.csv`).

## Run

```bash
python -m ipykernel install --user --name deepfakecnn --display-name "Python (DeepFakeCNN)"
jupyter lab
```

Open `deepfake_classifier.ipynb`, select the **Python (DeepFakeCNN)** kernel, and run all cells.
