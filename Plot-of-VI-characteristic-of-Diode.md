import pandas as pd

import numpy as np

import matplotlib.pyplot as plt

x=pd.read_csv('/content/drive/MyDrive/Diode Characteristics1.csv')

y=pd.read_csv('/content/drive/MyDrive/Diode Characteristics1.csv')

print(x)

plt.plot(x.loc[0:11,"Voltage(V)"],y.loc[0:11,"Current(mA)"],marker='*',c='g')

plt.show()




## OUTPUT

SI.NO            Voltage(V)       Current(mA)

0         0        0.00              0.00

1         1        0.09              0.00

2         2        0.19              0.00

3         3        0.27              0.00

4         4        0.39              0.01

5         5        0.43              0.03

6         6        0.50              0.17

7         7        0.55              0.42

8         8        0.62              1.99

9         9        0.65              3.91

10     10        0.67                5.55

![image](https://github.com/01fe21bec104-N/Python-for-ML/assets/131392455/64804d7f-a2b4-4733-ab6f-4b5815d4d225)
