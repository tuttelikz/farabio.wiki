## Abstract
Deep learning has transformed many aspects of industrial pipelines recently. Scientists involved in biomedical imaging research are also benefiting from the power of AI to tackle complex challenges ([Kim, 2019](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6945006/)). Although academic community has widely accepted image processing tools, such as [scikit-image](https://scikit-image.org/), [ImageJ](https://imagej.nih.gov/ij/), there is still a need for a tool which integrates deep learning into biomedical image analysis. We propose a minimal, but convenient Python package based on [PyTorch](https://pytorch.org/) with common deep learning models, extended by flexible trainers and medical datasets.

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