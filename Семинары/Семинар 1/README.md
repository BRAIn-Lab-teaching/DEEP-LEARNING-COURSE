# Семинар 1. Инициализация и регуляризация нейросетей


Занятие провел: Голубев Роман (@Tetragrammaton_123)

Материалы составил: Алексеев Илья (@voorhs)

### Источники:

- **Dropout**: [Nitish Srivastava et al., 2014](https://jmlr.org/papers/v15/srivastava14a.html), примерно 61к цитирований
- **Batch Normalization**: [Sergey Ioffe, Christian Szegedy, 2015](https://arxiv.org/abs/1502.03167), примерно 65к цитирований
- **Xavier / Glorot initialization**: [Xavier Glorot, Yoshua Bengio, 2010](https://proceedings.mlr.press/v9/glorot10a.html), примерно 30к цитирований
- **ResNet (residual connections)**: [Kaiming He et al., 2015](https://arxiv.org/abs/1512.03385), примерно 300к цитирований
- Про симметрии и остаточные связи: https://habr.com/ru/articles/688350/
- Про сглаживание ландшафта функции потерь: [Hao Li et al., 2017](https://arxiv.org/abs/1712.09913), примерно 3к цитирований

## Аннотация
На этом занятии обсуждаем основные функции активации и их влияние на инициализацию нейронных сетей, а также способы увеличения стабильности обучения. Рассмотрим основные приёмы для регуляризации: dropout и влияние стохастической оптимизации.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BRAIn-Lab-teaching/DEEP-LEARNING-COURSE/blob/main/%D0%A1%D0%B5%D0%BC%D0%B8%D0%BD%D0%B0%D1%80%D1%8B/%D0%A1%D0%B5%D0%BC%D0%B8%D0%BD%D0%B0%D1%80%201/%D0%A1%D0%B5%D0%BC%D0%B8%D0%BD%D0%B0%D1%80%201.ipynb)
