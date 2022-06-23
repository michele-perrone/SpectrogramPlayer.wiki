This is the official documentation for [Spectrogram Player](https://github.com/michele-perrone/SpectrogramPlayer).


### Review of the methods:
| Methods     | Input      | Output | Link |
| ----------- | ----------- |------- | ---- |
| Griffin-Lim | Linear spectrogram | waveform | [Librosa's page](https://librosa.org/doc/main/generated/librosa.griffinlim.html) |
| MelGAN   | Mel-Spectrogram   | Waveform | [Nvidia catalog - MelGAN](https://catalog.ngc.nvidia.com/orgs/nvidia/teams/nemo/models/tts_melgan) | 
| HiFi-Gan  | Mel-spectrogram | Waveform | [Nvidia catalog - HiFi-GAN](https://catalog.ngc.nvidia.com/orgs/nvidia/teams/nemo/models/tts_hifigan) | 
| SqueezeWave | Mel-spectrogram | Waveform | [Nvidia catalog - SqueezeWave](https://catalog.ngc.nvidia.com/orgs/nvidia/teams/nemo/models/tts_squeezewave)|
| UniGlow | Mel-spectrogram | Waveform | [Nvidia catalog - UniGlow](https://catalog.ngc.nvidia.com/orgs/nvidia/teams/nemo/models/tts_uniglow) |
| UnivNet | Mel-spectrogram | Waveform| [Nvidia catalog - UnivNet](https://catalog.ngc.nvidia.com/orgs/nvidia/teams/nemo/models/tts_en_lj_univnet)| 
| Deep Griffin-Lim | Mel-spectrogram* | Waveform | [Reference Repo](https://github.com/Sytronik/deep-griffinlim-iteration) | 

\* Deep Griffin-Lim also adds a uniform noise to the original signal.