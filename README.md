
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