# Function Call and Control Flow Graphs Research

Can a classifier distinguish benign and malicious executables using only the structure of a program? This course project compares 13 classifiers using two views of each executable. In a function call graph (FCG), a directed edge connects a calling function to a called function. In a control flow graph (CFG), a directed edge represents a possible transfer of control between basic blocks. We evaluated each view separately.

**Start with [the model comparison](notebooks/full_dataset/05_model_comparison.ipynb).** It contains the saved score tables and heatmaps for all 13 models, with separate results for cross-validation and the held-out test. Open the notebook on GitHub to read the outputs. Rendering those outputs requires no GPU or training. Running the cells locally requires the original project modules and result files. The inventory notebook also reads the dataset archives.

## Data and evaluation

The experiments use CIC-SGG-2024, published by the Canadian Institute for Cybersecurity. The dataset authors used angr to recover graphs from executables. We used the directed graph structure, retaining all available nodes and edges. The tabular models use 14 structural measures per graph, the kernel compares graph neighborhoods, and the GNNs use a constant and the log-transformed incoming and outgoing degrees at each node. [Dataset description and access](https://www.unb.ca/cic/datasets/sgg-dataset-2024.html)

| Graph representation | Development | Held-out test | Total graphs |
| --- | ---: | ---: | ---: |
| Function call graph | 1,576 | 667 | 2,243 |
| Control flow graph | 1,589 | 688 | 2,277 |

The two views cover 2,309 distinct programs. Each program received one partition assignment shared across its available views. Five grouped, stratified folds within the 1,612 development programs were used for validation. The held-out test contained 697 programs. The 60 programs from the earlier pilot stayed in development. Candidate groups based on graph signatures reduced the risk of related samples crossing partitions. Distinct executable families may still share structure.

The main limitation is the relationship between class and collection. All benign programs in these experiments come from DikeDataset, while malicious programs come from BODMAS and the PE Malware Machine Learning Dataset. A classifier can therefore learn collection-specific patterns. Performance on programs from a new source remains an open question.

## Notebook guide

| Notebook | What to look for |
| --- | --- |
| [00 · Dataset inventory](notebooks/full_dataset/00_dataset_inventory.ipynb) | Coverage by representation, source and class |
| [01 · Protocol and folds](notebooks/full_dataset/01_protocol_and_folds.ipynb) | Shared program assignments, five validation folds and the held-out test |
| [02 · Tabular models](notebooks/full_dataset/02_tabular_models.ipynb) | Logistic regression, QDA, Gaussian naïve Bayes, k-nearest neighbors, ID3, C4.5 and CART. The ID3 and C4.5 implementations are educational variants. |
| [03 · Graph machine learning](notebooks/full_dataset/03_graph_machine_learning.ipynb) | Directed Weisfeiler–Lehman subtree kernel with an SVM |
| [04 · Graph neural networks](notebooks/full_dataset/04_gnn_models.ipynb) | GCN, GAT and GraphSAGE with graph-level pooling |
| [05 · Model comparison](notebooks/full_dataset/05_model_comparison.ipynb) | Training, validation and test tables and heatmaps for both views |
| [06 · Ensemble models](notebooks/full_dataset/06_ensemble_models.ipynb) | Random forest and gradient boosting, including fold performance and test confusion matrices |

The [historical notebooks](archive/notebooks/) preserve the five early pilot notebooks from the available backup and three full-data notebooks from before the ensemble extension. They document earlier stages of the work. The [ZIP inspection utility](unzip_codes/unzip_files.ipynb) also retains its original saved output, including a historical kernel setup error.

## Reading the results

As an example, random forest classified 629 of 667 FCG test graphs correctly and 644 of 688 CFG test graphs correctly. The table gives both accuracy and macro-F1, which gives equal weight to the benign and malicious classes. The ensemble experiments were added after the initial models had been evaluated and used the same partitions. The comparison notebook reports all models, including their fold variability.

| Random forest on held-out test | Accuracy | Macro-F1 | ROC AUC |
| --- | ---: | ---: | ---: |
| FCG | 0.9430 | 0.9167 | 0.9844 |
| CFG | 0.9360 | 0.9039 | 0.9830 |

## References

The bibliography connects the dataset, classification methods and evaluation measures to their original publications. It includes publisher or author links, with downloadable copies and license details where available. [Papers used in the project](REFERENCES.md)
