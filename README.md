
1- Set UV virtual environment python version
```python
uv venv --python 3.12.13
```

2- Install Jupyter:
```python
uv pip install --python .venv/bin/python jupyter
```

3- Install requirements:
```python
uv pip install --python .venv/bin/python torch torchinfo tqdm numpy scikit-learn matplotlib pandas toml
uv pip install --python .venv/bin/python statsmodels
````

4- Install ipykernel:
```python
uv pip install --python .venv/bin/python ipykernel
```

3- Install EasyTSAD:
```python
uv pip install --python .venv/bin/python \
  "git+https://github.com/CSTCloudOps/EasyTSAD.git"
```

## Repository setup

The notebook expects `KAN-AD/` and `datasets/` as Git submodules at the project root. To add them once from this repository, run:

```bash
git submodule add -f https://github.com/CSTCloudOps/KAN-AD.git KAN-AD
git submodule add https://github.com/CSTCloudOps/datasets.git datasets
git add .gitmodules KAN-AD datasets README.md
git commit -m "Add KAN-AD and datasets submodules"
```

The `-f` on the first command is needed because `KAN-AD` is currently listed in `.gitignore`. The notebook uses the local submodule checkouts and does not clone or move either repository at runtime.

For a fresh clone, fetch both submodules with:

```bash
git clone --recurse-submodules <your-repository-url>
```

If the project has already been cloned without submodules, run this from its root:

```bash
git submodule update --init --recursive
```

For the SWaT run, the expected files are under `datasets/MTS/SWaT/AllInOne/`.
