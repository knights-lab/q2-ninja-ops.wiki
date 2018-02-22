# Installation
Create a conda environment for QIIME2. We are currently using the October 2017 distribution

```
conda create -n ninja_ops --file https://data.qiime2.org/distro/core/qiime2-2017.10-conda-linux-64.txt
source activate ninja_ops
```

Clone the repository for NINJA-OPs
```
git clone https://github.com/knights-lab/q2-ninja-ops
```

Switch to the development branch.
```
cd q2-ninja-ops
git checkout develop
```

Verify that QIIME2 works
```
qiime --help
```

Register the plugin with QIIME2.
```
pip install -e ./
qiime dev refresh-cache
```

Now the plugin should appear!
Now we must install NINJA-OPS.
```
conda install -q pytest-cov
pip install -q flake8 coveralls
conda install ninja_ops -c knights-lab 
```

Run the NINJA-OPS test commands
```
py.test
```