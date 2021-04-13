## Structure
farabio package has 4 modules:
* `.core`: base trainer classes
* `.data`: preprocessing, datasets
* `.models`: architectures, trainers
* `.utils`: log, visualization, helpers

<p align="center" width="100%">
    <img src="https://github.com/tuttelikz/farabio/blob/main/docs/source/imgs/structure.png" width="600"/>
</p>

Every deep learning model trainer derives from the core module. Based on the type, it has either `ConvnetTrainer` or `GanTrainer` as its parent.  
<p align="center" width="100%">
    <img src="https://github.com/tuttelikz/farabio/blob/main/docs/source/imgs/trainers-tree.png" width="600"/>
</p>

[farabio](https://github.com/tuttelikz/farabio) incorporates and modifies common deep learning models from open-source code released on GitHub (see the [docs](https://farabio.readthedocs.io/en/latest/))