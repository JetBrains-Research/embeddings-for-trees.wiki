# TreeLSTM

PyTorch reimplementation of ChildSum version of TreeLSTM presented by Tai et al. in ["Improved Semantic Representations From Tree-Structured Long Short-Term Memory Networks"](https://arxiv.org/abs/1503.00075).

## Training

A full list of train parameters is declared by the `.yaml` config. Examples of configs are store in the `config` folder.

To train the model with your config use
```(python)
python train_treelstm.py -cn <config name>
```

