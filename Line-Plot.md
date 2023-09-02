1)import numpy as np

from matplotlib import pyplot as plt

x=np.arange(1,11)

x

y=3*x

y

plt.plot(x,y)

plt.show()

![image](https://github.com/01fe21bec104-N/Python-for-ML/assets/131392455/35a86014-f4e9-48f7-9b43-7eb8e9e16684)


2)import numpy as np

from matplotlib import pyplot as plt

x=np.arange(1,11)

x

y=3*x

y

plt.plot(x,y,color='r',linestyle=':',linewidth=5)

#plt.plot(x,y)

plt.title("line plot")

plt.xlabel("x-label")

plt.ylabel("y-label")

plt.show()

![image](https://github.com/01fe21bec104-N/Python-for-ML/assets/131392455/b5538ab2-e463-40c1-9cf0-2c86c94c0407)



3)import numpy as np

x=np.arange(1,11)

y1=2*x

y2=3*x

plt.plot(x,y1,color='r',linestyle=':',linewidth=2)

plt.plot(x,y2,color='y',linestyle='-.',linewidth=3)

plt.title("line plot")

plt.xlabel("x-label")

plt.ylabel("y-label")

plt.grid(True)

plt.show()

![image](https://github.com/01fe21bec104-N/Python-for-ML/assets/131392455/f90276db-9743-4b74-a8dc-f292bff50a1e)


4)import numpy as np

x=np.arange(1,11)

y1=2*x

y2=3*x

plt.subplot(2,1,1)

plt.plot(x,y1,color='r',linestyle=':',linewidth=2)

plt.subplot(2,1,2)

plt.plot(x,y2,color='y',linestyle='-.',linewidth=3)

plt.show()

![image](https://github.com/01fe21bec104-N/Python-for-ML/assets/131392455/3fe9d371-9f6d-462d-b776-e488ca1200b9)


5)import numpy as np

x=np.arange(1,11)

y1=2*x

y2=3*x

plt.subplot(1,2,1)

plt.plot(x,y1,color='r',linestyle=':',linewidth=2)

plt.subplot(1,2,2)

plt.plot(x,y2,color='y',linestyle='-.',linewidth=3)

plt.show()

![image](https://github.com/01fe21bec104-N/Python-for-ML/assets/131392455/27985680-d1eb-47ef-b93d-a1d4babdc4ec)


6)import numpy as np

x=np.arange(1,11)

y1=2*x

y2=3*x

y3=5*x

plt.subplot(3,1,1)

plt.plot(x,y1,color='r',linestyle=':',linewidth=2)

plt.subplot(3,1,2)

plt.plot(x,y2,color='y',linestyle='-.',linewidth=3)

plt.subplot(3,1,2)

plt.plot(x,y3,color='b',linestyle=':',linewidth=4)

plt.show()

![image](https://github.com/01fe21bec104-N/Python-for-ML/assets/131392455/d9c44ce1-770f-4790-906b-4e67a0282959)
