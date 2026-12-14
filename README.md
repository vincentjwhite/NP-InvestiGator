# NP InvestiGator - XGBoost Model

## Overview

The NP InvestiGator is a XGBoost based classifier/scoring model used for the differentiation of NP/NP-like compounds versus chemically synthetic compounds. The present repository is meant to document the workflow for the development, training, and application of the NP InvestiGator model, however it can be adapted to other datasets for binary classification/scoring as needed! If you would like to use the NP InvestiGator, the frozen model is available in the `04_Frozen NP InvestiGator` folder. The `03_External Application` folder is comprised of 2 python notebooks that can be run sequentially for the external application of the NP InvestiGator model on other datasets. For further adaptation, you may simply clone this repository and modify the code as necessary. Folders and files are numbered in the order with which they should be executed. 

**Please Note:** The NP InvestiGator model anticipates a feature stack of ECFP4 binary and AP Count fingerprints along with various metadata descriptors. As such, it is advised that all external datasets are first processed with The CURgATOR data curation pipeline.

**If modifying for your own data/dataset, please be sure to review the code and update file paths/database connection parameters**

**If you have any questions, comments, or concerns, please open a new issue and I will respond as soon as possible!**

If you have used the NP InvestiGator model and found it useful, please cite the following article: **Add DOI/Preprint Info**

## Installation:

If you want to run the NP InvestiGator model on your local machine, you will have to install the repository. Please see below for instructions!

1. Clone the repository:

```bash
git clone [https://github.com/vincentjwhite/NP-InvestiGator.git](https://github.com/vincentjwhite/NP-InvestiGator.git)
```

2. Navigate to the project folder:

```bash
cd <enter base path of the cloned repository>\NP-InvestiGator
```

3. Clone the npcentric environment to confer required packages and dependencies:

```bash
conda env create -f npcentric.yml
```

4. Activate newly cloned npcentric environment:

```bash
conda activate npcentric
```
## Usage:

As mentioned previously, for proper usage, please process all data using The CURgATOR. After processing, you may adjust the necessary file paths in the `03_External Application` folder and execute the notebooks in sequential order.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

