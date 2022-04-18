If you are new to NNUE, you might want to start reading about NNUE itself in the [Fairy-Stockfish wiki](https://github.com/ianfab/Fairy-Stockfish/wiki/NNUE).

Since the variant NNUE training code is based on https://github.com/glinscott/nnue-pytorch, you can also have a look at its documentation, e.g., [its wiki](https://github.com/glinscott/nnue-pytorch/wiki), for additional information. However, keep in mind that official Stockfish already switched to different architectures, so architecture related information might not apply here, since Fairy-Stockfish still uses a HalfKAv2 based NNUE architecture. Furthermore Fairy-Stockfish uses a generalized `bin` training data format (with 512 instead of 256 bit) incompatible with the official Stockfish trainer.

For deeper technical insight into the differences between the training data and NNUE networks in Fairy-Stockfish compared to official Stockfish, see https://github.com/ianfab/variant-nnue-pytorch/wiki/Technical-details.

### Training data generation
There is training data generation code based on different engines
* Fairy-Stockfish (all variants): https://github.com/ianfab/Fairy-Stockfish/tree/tools
* YaneuraOu (for Shogi): https://github.com/ianfab/YaneuraOu/tree/fairy_bin (includes changes to adapt for Fairy-Stockfish training data format)
* NewGG (for Xiangqi): https://github.com/ianfab/NewGG/tree/gensfen (work in progress)

See https://github.com/ianfab/variant-nnue-pytorch/wiki/Training-data-generation for more details.

### NNUE training
In order to run NNUE training for specific variants, the code requires minor adjustments to specify board size, piece types, etc. The reason for that is that the training code is variant-agnostic and other than those minor adaptations has no knowledge of the rules of the variants. See the [branches for specific variants](https://github.com/ianfab/variant-nnue-pytorch/branches) in order to identify the typical required changes. The [changes for minishogi](https://github.com/ianfab/variant-nnue-pytorch/commit/fbcf10e4695c22adcf1cf98de00ce2bafa37dc93) are a good example. The training data generator also prints the recommended training code changes when setting a variant using the `UCI_Variant`.
* [lib/nnue_training_data_formats.h](https://github.com/ianfab/variant-nnue-pytorch/blob/master/lib/nnue_training_data_formats.h#L57-L62): Change the below defines as needed. The `PIECE_COUNT` is the maximum number of pieces on the board. The `KING_SQUARES` needs to be changed to 9 for Xiangqi/Janggi and to 1 for variants without kings. Remember to always recompile the training data loader after updating this file (https://github.com/ianfab/variant-nnue-pytorch#build-the-fast-dataloader).
```
#define FILES 8
#define RANKS 8
#define PIECE_TYPES 6
#define PIECE_COUNT 32
#define POCKETS false
#define KING_SQUARES FILES * RANKS
```
* [variant.py](https://github.com/ianfab/variant-nnue-pytorch/blob/master/variant.py): Similar updates are required here, and in addition to that the initial guesses for piece values need to be defined. To get these simply set the variant in the training data generator, then it will print piece values that can be copy&pasted.

See https://github.com/ianfab/variant-nnue-pytorch/wiki/NNUE-training for more details.

### Testing
In order to test a trained NNUE network, there are several options depending on the variant.
* [cutechess](https://github.com/cutechess/cutechess) is both available as a GUI and a command line client and can run engine matches for a large number of variants.
* [variantfishtest](https://github.com/ianfab/variantfishtest) is a simple variant-agnostic testing script that can be used for testing of arbitrary variants in Fairy-Stockfish.
* [fairyfishtest](https://github.com/ianfab/fairyfishtest) is another python script similar to variantfishtest and also can be used for all variants supported by Fairy-Stockfish. It is mainly used for testing four-player variants like bughouse.

### Upload
When a trained NNUE network performns well in testing, you can upload it via [this form](https://forms.gle/8Am9LTqXQJo43ps79) to make it available [here](https://drive.google.com/drive/folders/1m5PpiI3Kjzk_ow7F5RkwKnbO0Td-qb9J?usp=sharing). After that, please also update the [list of current strongest NNUE networks](https://github.com/ianfab/Fairy-Stockfish/wiki/List-of-networks), so that others can easily find it.

### Limitations
* Both the training data generation tool as well as this repository only support the `bin` format and no `binpack` or `plain` formats.
* Many of the helper scripts/functionality in the training data generation and this repository are not maintained and likely broken. The essential functionality of generating `bin` training data and using it for NNUE training of HalfKAv2 networks is working though.

See the [FAQ](https://github.com/ianfab/variant-nnue-pytorch/wiki/FAQ) for more info on supported variants and common pitfalls.