1)import numpy as np

from matplotlib import pyplot as plt

x=np.arange(1,11)

x

y=3*x

y

plt.plot(x,y)

plt.show()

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

4)import numpy as np

x=np.arange(1,11)

y1=2*x

y2=3*x

plt.subplot(2,1,1)

plt.plot(x,y1,color='r',linestyle=':',linewidth=2)

plt.subplot(2,1,2)

plt.plot(x,y2,color='y',linestyle='-.',linewidth=3)

plt.show()

5)import numpy as np

x=np.arange(1,11)

y1=2*x

y2=3*x

plt.subplot(1,2,1)

plt.plot(x,y1,color='r',linestyle=':',linewidth=2)

plt.subplot(1,2,2)

plt.plot(x,y2,color='y',linestyle='-.',linewidth=3)

plt.show()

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
