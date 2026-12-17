# DeepFakeCNN

## Introduction

Ce projet utilise un réseau de neurones convolutif (CNN) avec PyTorch pour reconnaître si une image est **réelle** (`real`) ou **fausse** (`fake`). Le modèle atteint **96,69 % de précision** sur les images de test.

**Toute l’explication du projet se trouve dans le fichier Jupyter `deepfake_classifier.ipynb`.**

## Auteurs

- Rachid Iouaj ([@raciod](https://github.com/raciod))
- Zakaria Arifi ([@ziko530](https://github.com/ziko530))

## Les fichiers

| Fichier | Rôle |
|---|---|
| `deepfake_classifier.ipynb` | le code et les explications |
| `data/` | les images (`fake/`, `real/`) et `metadata.csv` |
| `best_deepfake_cnn.pth` | le meilleur modèle, selon la validation |
| `last_deepfake_cnn.pth` | le modèle de la dernière epoch |
| `requirements.txt` | les bibliothèques à installer |
| `README.md` | ce fichier |

**Source des données :** [Sowaiba01/Deepfake](https://huggingface.co/datasets/Sowaiba01/Deepfake)

## Comment exécuter le projet

Il faut Python 3.10 ou plus et [uv](https://docs.astral.sh/uv/).

### 1. Installation

```bash
git clone https://github.com/raciod/DeepFakeCNN.git
cd DeepFakeCNN
uv venv .venv
source .venv/bin/activate        # Windows : .venv\Scripts\activate
uv pip install -r requirements.txt
```

Placez ensuite les données dans le dossier `data/`.

### 2. Lancement

```bash
python -m ipykernel install --user --name deepfakecnn --display-name "Python (DeepFakeCNN)"
jupyter lab
```

Ouvrez `deepfake_classifier.ipynb`, choisissez le kernel **Python (DeepFakeCNN)**, puis exécutez toutes les cellules.

**Attention :** exécuter toutes les cellules relance l’entraînement (environ 43 minutes sur CPU) et remplace les fichiers `.pth`.

### 3. Tester sans réentraîner

Exécutez les cellules des imports, des transformations, de la division des données et de la classe `NeuralNet`, puis la dernière cellule. Le modèle sera testé sur une image au hasard.