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
 
2. open the [notebook](https://www.kaggle.com/fabianfichter/variant-nnue-demo) and click **Edit** on the top.
3. make sure to enable "Internet" in the settings after verifying your phone.
4. turn on the GPU 
<img decoding = "async" src="https://user-images.githubusercontent.com/99171663/220139038-97879730-a480-4987-860e-2f68430a337c.png" width = "40%" > 

5. add training data (sidebar -> add data -> your data) <br>
   you should see it under **Inputs**
<img decoding = "async" src="https://user-images.githubusercontent.com/99171663/220141208-27e8ae42-c1b2-475c-81e5-45921fd092e8.png" width = "60%" > 


6. change the repository in the secound command into your own fork
<img decoding = "async" src="https://user-images.githubusercontent.com/99171663/220140179-bcc4f81f-5a99-4368-80b8-4a4bd17e79cb.png" width = "60%" > 

6. change the fifth command into <br>
```bash
!cd variant-nnue-pytorch && python train.py --gpus 1 --max_epochs 10 location_of_your_data location_of_your_data 
``` 
in my case , it's <br>
```bash
!cd variant-nnue-pytorch && python train.py --gpus 1 --max_epochs 10 /kaggle/input/xiangqi-data/xiangqi_data.bin /kaggle/input/xiangqi-data/xiangqi_data.bin
```
you can copy the location by simply clicking on the copy botton next to your training data

7. run all the cells.

# Result
After it finishes, you may add this commamd to see whether it has successfully stored the checkpoint files.
```bash
!cd variant-nnue-pytorch/logs/default/version_0/checkpoints && ls
```


