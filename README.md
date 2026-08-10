# BioMICA
This repository contains the code for the paper:  
**"	Completing Multimodal Biomedical Knowledge Graphs with Schema-Aware Modality Imputation and Alignment"**  
*Accepted at KDD 2026.*
[[ACM]](https://dl.acm.org/doi/10.1145/3770855.3818829)


## Requirements
**Note:** Please install the appropriate PyTorch and DGL version with CUDA support. 
```bash
# python 3.12
torch==2.3.1+cu118
dgl==2.4.0+cu118
ogb==1.3.6
networkx==3.4.2
```

## 💾 Datasets

For convenience, we provide the preprocessed datasets and multimodal embeddings used in our experiments: 📥 [Download](https://drive.google.com/file/d/1K27-r4sglW1V0ae0piQ7K-mC0dMRxOij/view?usp=drive_link) 

Please unzip the downloaded file and place the datasets under the `./datasets` directory. The directory structure should look like:


## 🚀 Quick Start
### ⚡ Fast Run on PrimeKG-MM
To train and evaluate BioMICA on PrimeKG-MM:

```bash
python train.py --cuda 0 --lr 0.0002 --mu 0.0001 --dim 512 --dataset primekg --epochs 5000 --eval_freq 100 --bio_dim 1068 --txt_dim 768 --nf_weight 0.001 --save 0
```


## Citation
If you use this code, please cite our paper:

```bibtex
@inproceedings{10.1145/3770855.3818829,
author = {Xiao, Yongkang and Zhou, Huixue and Yang, Han and Li, Mingchen and Zhan, Zaifu and Zhang, Rui},
title = {Completing Multimodal Biomedical Knowledge Graphs with Schema-Aware Modality Imputation and Alignment},
year = {2026},
isbn = {9798400722592},
publisher = {Association for Computing Machinery},
address = {New York, NY, USA},
url = {https://doi.org/10.1145/3770855.3818829},
doi = {10.1145/3770855.3818829},
abstract = {Biomedical knowledge graphs (BKGs) integrate heterogeneous biomedical entities and relations and have become a key abstraction for tasks such as drug repurposing. A central task for BKGs is knowledge graph completion (KGC), typically formulated as link prediction, which can mitigate graph incompleteness and generate novel scientific hypotheses. Biomedical entities usually carry rich multimodal signals, such as molecular graphs, protein sequences, and textual descriptions; however, most existing biomedical KGC methods are unimodal or fail to jointly exploit these modalities in a unified way. Moreover, recent multimodal KGC methods are not explicitly tailored to biomedical modalities, leaving multimodal BKGs largely under-explored. To bridge these gaps, we first augment two existing BKGs with textual and biomedical modalities to build two multimodal BKGs, and derive three benchmark datasets for multimodal biomedical KGC. Furthermore, we propose BioMICA, a multimodal biomedical KGC method with schema-aware generative modality imputation and cross-modal alignment. BioMICA comprises two key components: (i) it leverages graph structure and textual information to perform conditional generative imputation of missing biomedical modalities, and (ii) it aligns structural, textual, and biomedical representations to reduce heterogeneity across modalities and entity types. Experimental results show that BioMICA consistently outperforms strong unimodal and multimodal baselines on the proposed datasets. Finally, two drug repurposing case studies with detailed evaluation demonstrate the practical utility of our multimodal BKGs and BioMICA, and show that multimodal information improves the interpretability of model predictions.},
booktitle = {Proceedings of the 32nd ACM SIGKDD Conference on Knowledge Discovery and Data Mining V.2},
pages = {12480–12491},
numpages = {12},
keywords = {biomedical knowledge graph, multimodal knowledge graph completion, drug repurposing},
location = {Republic of Korea},
series = {KDD '26}
}
```
