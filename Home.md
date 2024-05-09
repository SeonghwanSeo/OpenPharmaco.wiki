<img src="images/logo.png" alt="OpenPharm Logo" height="200">

Welcome to the OpenPharm wiki!

OpenPharm powers PharmacoNet's graphical user interface (GUI) for fully automated protein-based pharmacophore modeling and ultra-fast virtual screening with deep learning.

Development and maintenance: Seonghwan Seo (Laboratory of Prof. Woo Yeon Kim, Department of Chemistry, KAIST)

If you use OpenPharm in your work, please cite: 

> Seo, S., & Kim, W. Y. (2023, December). PharmacoNet: Accelerating Large-Scale Virtual Screening by Deep Pharmacophore Modeling. In NeurIPS 2023 Workshop on New Frontiers of AI for Drug Discovery and Development.

Paper: https://arxiv.org/abs/2310.00681

Source Code: https://github.com/SeonghwanSeo/OpenPharm



## Manual

- [English](https://github.com/SeonghwanSeo/OpenPharm/wiki/OpenPharm-Manual-ENG)
- [Korean](https://github.com/SeonghwanSeo/OpenPharm/wiki/OpenPharm-Manual-ENG)




## Install

Download the source code from Github and install the required libraries through the Anaconda virtual environment.

```bash
# Install Project
git clone https://github.com/SeonghwanSeo/OpenPharm
cd OpenPharm

# Install conda environment
conda env create -f environment.yml
conda activate openpharm
python setup.py install
```

User can now run OpenPharm with the openpharm command as shown below.

```bash
conda activate openpharm  # (re-activate to load alias)
openpharm
```



## Reference

OpenPharm was developed utilizing PyTorch, NumPy, Numba, BioPython, OpenBabel, Open-Source PyMol, and PyQt5.



## Citation

Paper: https://arxiv.org/abs/2310.00681

If you use OpenPharm in your work, please cite: 

> Seo, S., & Kim, W. Y. (2023, December). PharmacoNet: Accelerating Large-Scale Virtual Screening by Deep Pharmacophore Modeling. In NeurIPS 2023 Workshop on New Frontiers of AI for Drug Discovery and Development.




## Copyright

```
MIT License

Copyright (c) 2023 Seonghwan Seo

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

