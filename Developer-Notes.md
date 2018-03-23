# Installation
Create a conda environment for QIIME2. We are currently using the February 2018 distribution [here](https://docs.qiime2.org/2018.2/install/native/#install-qiime-2-within-a-conda-environment).

```
wget https://data.qiime2.org/distro/core/qiime2-2018.2-py35-linux-conda.yml
conda env create -n qiime2-2018.2 --file qiime2-2018.2-py35-linux-conda.yml
# OPTIONAL CLEANUP
rm qiime2-2018.2-py35-linux-conda.yml
source activate qiime2-2018.2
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
# Make sure you have bioconda dependencies install
conda install ninja_ops -c knights-lab 
```

Run the NINJA-OPS test commands
```
py.test
```