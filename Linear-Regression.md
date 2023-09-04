import numpy as np

import pandas as pd

import matplotlib.pyplot as plt

x=np.array([1,5,13,25,33,46]).reshape((-1,1))

y=np.array([3,6,15,12,21,18])

plt.scatter(x,y)

plt.show()

from sklearn.linear_model import LinearRegression

SLR=LinearRegression()

SLR.fit(x,y)

pred=SLR.predict(x)

from sklearn.metrics import mean_squared_error

mse=mean_squared_error(y,pred)

plt.plot(x,pred,c='r',marker='*')

print("MSE:",mse)

print("intercept:",SLR.intercept_)

print("slope:",SLR.coef_)

## OUTPUT

![image](https://github.com/01fe21bec104-N/Python-for-ML/assets/131392455/2f65c08d-5507-4cdd-99d8-109e27c6e77a)


MSE: 11.247422680412372

intercept: 5.525773195876288

slope: [0.34020619]

![image](https://github.com/01fe21bec104-N/Python-for-ML/assets/131392455/01269995-4a57-459a-a0e4-7f35ba2841cf)


