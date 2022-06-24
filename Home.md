This is the official documentation for [Spectrogram Player](https://github.com/michele-perrone/SpectrogramPlayer). \
The project was entirely developed in Python and Jupyter Notebook. \
We have an official [DEMO here](http://micheleperrone.it/spectrogramplayer/).
You can also take a look to our [project report](https://github.com/michele-perrone/SpectrogramPlayer/blob/main/L13_Report.pdf).

### Project structure
- [Notebooks](https://github.com/michele-perrone/SpectrogramPlayer/wiki/Notebooks): contains all the Notebooks written for the comparison between the different algorithms.
- [Deep-GriffinLim-Iteration](https://github.com/michele-perrone/SpectrogramPlayer/wiki/Deep-GriffinLim-iteration): contains the source code for the training and testing of Deep GriffinLim Iteration.
- [WebPage](https://github.com/michele-perrone/SpectrogramPlayer/tree/main/WebPage) Contains the code of our demo web page.

### Datasets
- [LJSpeech](https://keithito.com/LJ-Speech-Dataset/) 
- [GTZAN](https://www.kaggle.com/datasets/andradaolteanu/gtzan-dataset-music-genre-classification) 
- [UrbanSound8k](https://urbansounddataset.weebly.com/urbansound8k.html) 

### Review of the methods
| Methods     | Input      | Output | Link |
| ----------- | ----------- |------- | ---- |
| Griffin-Lim | Linear spectrogram | Waveform | [Librosa's page](https://librosa.org/doc/main/generated/librosa.griffinlim.html) |
| MelGAN   | Mel-Spectrogram   | Waveform | [Nvidia catalog - MelGAN](https://catalog.ngc.nvidia.com/orgs/nvidia/teams/nemo/models/tts_melgan) | 
| HiFi-Gan  | Mel-spectrogram | Waveform | [Nvidia catalog - HiFi-GAN](https://catalog.ngc.nvidia.com/orgs/nvidia/teams/nemo/models/tts_hifigan) | 
| SqueezeWave | Mel-spectrogram | Waveform | [Nvidia catalog - SqueezeWave](https://catalog.ngc.nvidia.com/orgs/nvidia/teams/nemo/models/tts_squeezewave)|
| UniGlow | Mel-spectrogram | Waveform | [Nvidia catalog - UniGlow](https://catalog.ngc.nvidia.com/orgs/nvidia/teams/nemo/models/tts_uniglow) |
| UnivNet | Mel-spectrogram | Waveform| [Nvidia catalog - UnivNet](https://catalog.ngc.nvidia.com/orgs/nvidia/teams/nemo/models/tts_en_lj_univnet)| 
| Deep Griffin-Lim | Linear-spectrogram* | Waveform | [Reference Repo](https://github.com/Sytronik/deep-griffinlim-iteration) | 

\* Deep Griffin-Lim also adds a uniform noise to the original signal.