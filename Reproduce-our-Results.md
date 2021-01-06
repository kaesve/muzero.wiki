This page describes how to reproduce the MountainCar visualization figures along with the numerical results shown for both MountainCar and CartPole.

### Generating the data
**CartPole**: Generating the data for our results should be quite straightforward, we provided all neccesary JSON configuration files within [publish/configs](https://github.com/kaesve/muzero/tree/master/publish/configs). For the CartPole ablation analysis, you can run: <br>
```python Main.py experiment -c CartpoleAblations.json --gpu -1``` <br>
Before you do this, however, you may want to alter the ```n_jobs``` flag in this file for hyperthreading. 

**AlphaZero**: To get the results for AlphaZero, we manually ran experiments n times using: <br>
```python Main.py train -c AlphazeroCartpole.json --game gym_CartPole-v1 --gpu -1 --debug``` <br>
or <br>
```python Main.py train -c AlphazeroCartpole.json --game gym_MountainCar-v0 --gpu -1 --debug``` <br>

**MountainCar** We also did this ad-hoc for the MountainCar agents, which can be run with: <br>
```python Main.py train -c MuzeroMC.json --game gym_MountainCar-v0 --gpu -1 --debug``` <br>
using either ```MuzeroMC.json```, ```MuzeroMC_d.json```, or ```MuzeroMC_kl.json``` for altering between the transition function regularization terms. We ran these three configurations each two times, where we specified ```latent_depth: 4``` in the first run and ```latent_depth: 8``` in the second run (found in ```net_args```). 

All runs provide tons of data in the form of tensorboard event files, keras model checkpoint files, and the most recent replay-buffer.

### Handling the data
For the results shown on our main README page, we parsed all tensorboard event files to extract the average trial rewards --- this should be straight-forward but can take some time as some tensorboard files can be quite large (it may help to remove the ```--debug``` flag for this). The visualizations for the numerical results were then made in the [Ablation Analysis Notebook](https://github.com/kaesve/muzero/blob/master/publish/Ablation%20Analysis.ipynb). 