Loading pipeline, implemented in [notebook](../tree/data_loading/data_loading.ipynb):

1. Downloading BSDS500 dataset from [Drive](https://drive.google.com/drive/u/1/folders/1LYgWpfDm3-A4q_QVcPGupsaNjblfCfYZ)

2. Bringing data to some general view via custom ``BSDDataset`` class inherited from ``torch.utils.data.Dataset``

3. Preparing for future augmentation step