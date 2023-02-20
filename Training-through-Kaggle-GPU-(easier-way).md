For those who don't have CUDA capable GPU, or having problems setting up python environment, Kaggle might be a good alternative choice. As CUDA, Pytorch and the essential environment are built-in by default, one can easily follow the instructions to train NNUE.

Notebook: https://www.kaggle.com/fabianfichter/variant-nnue-demo

# What is Kaggle ?
Kaggle is a crowd-sourced platform for data scientists to solve their problems. Provided by Google, they offer free GUP quota to anyone (30 hr/weak), which is quite enough for NNUE training. Before you proceed, you must register a Kaggle account first.

See [Kaggle Docs](https://www.kaggle.com/docs) for further information.

# Preparation
1. follow [training data generation](https://github.com/fairy-stockfish/variant-nnue-pytorch/wiki/Training-data-generation) to generate enough data.
2. fork this repository
3. [change the code](https://github.com/fairy-stockfish/variant-nnue-pytorch/wiki/NNUE-training#code-changes) by the output of the data generator.

# Training
1. upload the training data (Homepage -> Datasets -> new dataset)
<img decoding = "async" src="https://user-images.githubusercontent.com/99171663/220134499-c0b6dcd3-ffa8-41f2-95d0-8796805758bd.png" width = "60%" > 
 
2. open the [notebook](https://www.kaggle.com/fabianfichter/variant-nnue-demo) and click **Edit**
3. make sure to enable "Internet" in the settings after verifying your phone.

