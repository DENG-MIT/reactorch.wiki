# Install dependency

* PyTorch > 1.5.0 
<br>See https://pytorch.org/

* Cantera > 2.5.0
<br>For anaconda
```shell
conda install -c cantera/label/dev cantera
``` 

* ruamel.yaml
<br>For anaconda
```shell
conda install -c conda-forge ruamel.yaml
```

# Install ReacTorch
```shell
git clone git@github.com:DENG-MIT/reactorch.git
python setup.py install
```

# Test Installation
Run auto ignition case in "exmaple".