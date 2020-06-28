# Install dependency

* PyTorch > 1.5.0 

  See https://pytorch.org/get-started/locally/

* Cantera > 2.5.0
  
  For anaconda
  ```shell
  conda install -c cantera/label/dev cantera
  ``` 

* ruamel.yaml
  
  For anaconda
  ```shell
  conda install -c conda-forge ruamel.yaml
  ```

# Install ReacTorch

  ```shell
  git clone git@github.com:DENG-MIT/reactorch.git
  cd reactorch
  python setup.py install
  ```

  For temporary development, you can point the package to the development folder after uninstall the packge
  ```
  pip uninstall reactorch
  export PYTHONPATH=<full-path-to-cloned-folder>:$PYTHONPATH
  ```

# Test Installation

  Run the auto-ignition case in "example".