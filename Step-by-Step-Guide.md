**Note: This page is under construction**

## 1. Check that your GPU supports CUDA
https://developer.nvidia.com/cuda-gpus
## 2. Install CUDA
https://developer.nvidia.com/cuda-downloads
## 3. Download training data generator
https://github.com/ianfab/variant-nnue-tools/releases
* `.exe` for Windows, others for Linux
* `-largeboard` are for variants with boards >8x8
* Depending on your CPU use `x86-64-bmi2`, `x86-64-modern`, or `x86-64. In doubt use the latter.

If you aren't sure, use `fairy-stockfish-tools-largeboard_x86-64.exe`.
## 4. Generate training data
https://github.com/ianfab/variant-nnue-pytorch/wiki/Training-data-generation#training-data-generation-using-fairy-stockfish
## 5. Install git (optional)
## 6. Clone training data generator
If you installed git, download the training code with
```
git clone https://github.com/ianfab/variant-nnue-pytorch.git
```
Otherwise you can [download the code as a ZIP](https://github.com/ianfab/variant-nnue-pytorch/archive/refs/heads/master.zip) and extract it.
## 7. Install dependencies
https://github.com/ianfab/variant-nnue-pytorch#setup
## 8. Apply code changes
https://github.com/ianfab/variant-nnue-pytorch/wiki/NNUE-training#code-changes
## 9. Compile training data loader
```bash
compile_data_loader.bat
```
## 10. Convert existing network (optional)
https://github.com/ianfab/variant-nnue-pytorch/wiki/NNUE-training#resume-from-existing-nnue-net
## 11. Run `train.py`
https://github.com/ianfab/variant-nnue-pytorch/wiki/NNUE-training#training-example
## 12. Convert checkpoint to NNUE network
https://github.com/ianfab/variant-nnue-pytorch/wiki/NNUE-training#converting-a-training-checkpoint-to-nnue-file
