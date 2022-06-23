
# Deep Griffin-Lim iteration:
Here we describe the steps to train the DGL model. Minor changes were made, w.r.t. the original Repo https://github.com/Sytronik/deep-griffinlim-iteration, to accomodate the use of multiple dataset and update legacy libraries.

## [Folder](https://github.com/michele-perrone/SpectrogramPlayer/tree/main/Source/deep-griffinlim-iteration) structure
- [model](https://github.com/michele-perrone/SpectrogramPlayer/tree/main/Source/deep-griffinlim-iteration/model): contains the DGL model
- [create.py](https://github.com/michele-perrone/SpectrogramPlayer/blob/main/Source/deep-griffinlim-iteration/create.py): where to preprocess the dataset to be ready for the training. To process the files enter: python create.py TRAIN/TEST --num_snr YOUR_CHOICE. We tested our model with num_snr=3.
- [create_result_file.py](https://github.com/michele-perrone/SpectrogramPlayer/blob/main/Source/deep-griffinlim-iteration/create_result_file.py): here the individual wav results are loaded and saved in a single numpy array. This way, we can utilize them directly in our main Jupiter Notebook.
- [dataset.py](https://github.com/michele-perrone/SpectrogramPlayer/blob/main/Source/deep-griffinlim-iteration/dataset.py): used by other modules, subclass of the Pytorch Dataset class.
- [hparams.py](https://github.com/michele-perrone/SpectrogramPlayer/blob/main/Source/deep-griffinlim-iteration/hparams.py): where paths are set as well as training/testing conditions and other general parameters.
- [main.py](https://github.com/michele-perrone/SpectrogramPlayer/blob/main/Source/deep-griffinlim-iteration/main.py): here the training/testing conditions are set. To train or test use: python main.py --train/test
- [tbwriter.py](https://github.com/michele-perrone/SpectrogramPlayer/blob/main/Source/deep-griffinlim-iteration/tbwriter.py): this module writes the logs of the training, as well as the result wav files.
- [train.py](https://github.com/michele-perrone/SpectrogramPlayer/blob/main/Source/deep-griffinlim-iteration/train.py): contains the code for training and testing.
- [utils.py](https://github.com/michele-perrone/SpectrogramPlayer/blob/main/Source/deep-griffinlim-iteration/utils.py): various methods used by the modules.
