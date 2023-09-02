import pandas as pd

import numpy as np

import matplotlib.pyplot as plt

x=pd.read_csv('/content/drive/MyDrive/Diode Characteristics1.csv')

y=pd.read_csv('/content/drive/MyDrive/Diode Characteristics1.csv')

print(x)

plt.plot(x.loc[0:11,"Voltage(V)"],y.loc[0:11,"Current(mA)"],marker='*',c='g')

plt.show()


![image](https://github.com/01fe21bec104-N/Python-for-ML/assets/131392455/e40132fb-2af3-46bb-89c5-86607a97c2be)
