# Aprendizado Profundo — CM-204

Laboratórios da disciplina **CM-204 — Aprendizado Profundo** do Instituto
Tecnológico de Aeronáutica (ITA), ministrada pelo Prof. Marcos Ricardo Omena de
Albuquerque Maximo.

Oito laboratórios em PyTorch, partindo da descida de gradiente implementada à mão
até aprendizado por reforço com PPO.

## Laboratórios

| | Tema | Técnicas |
|---|---|---|
| **1** | Descida de Gradiente e introdução ao PyTorch | Otimização por gradiente, autograd |
| **2** | Imitation Learning | Aprendizado supervisionado a partir de demonstrações |
| **3** | Redes Neurais Convolucionais | CNN, classificação de imagens (MNIST) |
| **4** | Segmentação Semântica | Arquitetura **U-Net**, segmentação pixel a pixel |
| **5** | Generative Adversarial Network | **GAN** para geração de imagens |
| **6** | Processamento de Linguagem | **RNN** aplicada a texto |
| **7** | Mecanismos de Atenção | Convolutional Attention, **Transformers** |
| **8** | Proximal Policy Optimization | **PPO**, aprendizado por reforço |

Cada pasta contém o notebook e, quando houve, o relatório em PDF.

## Executando

Os notebooks foram desenvolvidos no Google Colab e rodam lá sem configuração.
Localmente:

```bash
pip install torch torchvision numpy matplotlib
jupyter notebook
```

## Sobre os dados e os pesos

Datasets e pesos treinados **não estão versionados**, de propósito: somavam mais de
250 MB e são reproduzíveis executando os notebooks.

- **Lab 3** — MNIST é baixado automaticamente pelo `torchvision.datasets.MNIST`.
- **Lab 4** — `unet_best.pth` é gerado pelo treinamento do próprio notebook.
- **Lab 5** — o dataset de imagens é baixado no notebook; `lab5/generated/` traz
  quatro amostras da progressão do treino, e `lab5/relatorio_imagens/` as figuras
  por época usadas no relatório.
