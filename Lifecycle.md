### Trainers in a nutshell
Model trainers have *predefined* lifecycles. Each stage can be accessed from hooks, i.e., a specialized entry methods. In this way, users can override a custom behavior within loops, similar to [PyTorch Lightning](https://www.pytorchlightning.ai/), but simpler (see the [docs](https://farabio.readthedocs.io/en/latest/) for details).

### Training loop
<p align="center" width="100%">
    <img src="https://github.com/tuttelikz/farabio/blob/main/docs/source/imgs/lifecycle.png" width="480"/>
</p>

### Evaluation loop
<p align="center" width="100%">
    <img src="https://github.com/tuttelikz/farabio/blob/main/docs/source/imgs/eval-loop.png" width="240"/>
</p>


