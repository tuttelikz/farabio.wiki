### Biomedical datasets

Several publicly available biomedical datasets which are retrieved from ISBI, MICCAI and Kaggle can be loaded from `farabio.data.biodatasets` module:

### Examples

* ##### [`ChestXrayDataset`](https://farabio.readthedocs.io/en/latest/reference/data.biodatasets.html#farabio.data.biodatasets.ChestXrayDataset)

[Kaggle Chest X-Ray Images competition](https://www.kaggle.com/paultimothymooney/chest-xray-pneumonia) dataset to detect pneumonia.

```python
from farabio.data.biodatasets import ChestXrayDataset
train_dataset = ChestXrayDataset(root=".", transform=None, download=True)
train_dataset.visualize_dataset()
```

<p align="center" width="100%">
    <img src="https://github.com/tuttelikz/farabio/blob/main/docs/source/imgs/ChestXrayDataset.png" width="300"/>
</p>

* ##### [`DSB18Dataset`](https://farabio.readthedocs.io/en/latest/reference/data.biodatasets.html#farabio.data.biodatasets.DSB18Dataset)

[Kaggle 2018 Data Science Bowl competition](https://www.kaggle.com/c/data-science-bowl-2018/overview) dataset for segmented nuclei images.

```python
from farabio.data.biodatasets import DSB18Dataset
train_dataset = DSB18Dataset(root=".", transform=None, download=False)
train_dataset.visualize_dataset(5)
```
<p align="center" width="100%">
    <img src="https://github.com/tuttelikz/farabio/blob/main/docs/source/imgs/DSB18Dataset.png" width="300"/>
</p>

* ##### [`RetinopathyDataset`](https://farabio.readthedocs.io/en/latest/reference/data.biodatasets.html#farabio.data.biodatasets.RetinopathyDataset)

Retina images taken using fundus photography from [Kaggle APTOS 2019 Blindness Detection](https://www.kaggle.com/c/aptos2019-blindness-detection/data)

```python
from farabio.data.biodatasets import RetinopathyDataset
train_dataset = RetinopathyDataset(root=".", transform=None, download=True)
train_dataset.visualize_dataset(9)
```
<p align="center" width="100%">
    <img src="https://github.com/tuttelikz/farabio/blob/main/docs/source/imgs/RetinopathyDataset.png" width="300"/>
</p>

* ##### [`HistocancerDataset`](https://farabio.readthedocs.io/en/latest/reference/data.biodatasets.html#farabio.data.biodatasets.HistocancerDataset)

Histopathologic Cancer Detection from [Kaggle Histopathologic Cancer Detection](https://www.kaggle.com/c/histopathologic-cancer-detection/data)

```python
from farabio.data.biodatasets import HistocancerDataset
train_dataset = HistocancerDataset(root=".", download=True, train=True)
train_dataset.visualize_dataset()
```
<p align="center" width="100%">
    <img src="https://github.com/tuttelikz/farabio/blob/main/docs/source/imgs/HistocancerDataset.png" width="600"/>
</p>
