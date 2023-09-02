#creating a numpy

import numpy as np

n1=np.array([10,20,30,40])

print(n1)

type(n1)

2)import numpy as np

n2=np.array([[10,20,30,40],[50,60,70,80]])

n2

type(n2)

3)n3=np.zeros((4,4))

n3

4)import numpy as np

n4=np.full((2,2),10)

n4

5)n5=np.arange(50,101)

n5

6)n6=np.arange(50,501,10)

n6

7)import numpy as np

np.random.randint(1,100,10)

8)import numpy as np

n1=np.array([[1,2,3,4,5],[6,7,8,9,10]])

n1.shape

9)n1.shape=(5,2)

n1

10)n1.shape=(10,1)

n1

11)import numpy as np

n1=np.array([1,2,3,4,5])

n2=np.array([6,7,8,9,10])

np.hstack((n1,n2))

12)import numpy as np

n1=np.array([1,2,3,4,5])

n2=np.array([6,7,8,9,10])

np.vstack((n1,n2))

13)import numpy as np

n1=np.array([1,2,3,4,5])

n2=np.array([6,7,8,9,10])

np.column_stack((n1,n2))

#intersection and difference of Numpy# 

import numpy as np

n1=np.array([10,20,30,40,50,60])

n2=np.array([50,60,70,80,90])

print(n1)

print(n2)


2)np.intersect1d(n1,n2)

3)np.setdiff1d(n1,n2)

4)np.setdiff1d(n2,n1)


#Numpy  array  Mathematics
1) import numpy as np

   n1=np.array([10,20])

   n2=np.array([30,40])

   np.sum([n1,n2])

   np.sum([n1,n2],axis=0)

   np.sum([n1,n2],axis=1)


2)import numpy as np

n1=np.array([10,20,30])

n1=n1+10

n1

3)import numpy as np

n1=np.array([10,20,30])

n1=n1*10

n1

4)import numpy as np

n1=np.array([10,20,30])

n1=n1/5

n1

5)import numpy as np

n1=np.array([10,20,30])

n1=n1//5

n1

6)import numpy as np

n1=np.array([10,20,30])

n1=n1-10

n1

7)import numpy as np

n1=np.array([10,20,30])

n1=n1**2

n1

8)import numpy as np

n1=np.array([10,20,30])

n1=n1%3

n1


##Numpy Math Functions

1)import numpy as np

n1=np.array([10,20,30,40,50,60])

np.mean(n1)

2)import numpy as np

n1=np.array([11,44,5,96,67,85])

np.median(n1)

3)import numpy as np

n1=np.array([1,5,3,100,4,48])

np.std(n1)

##Numpy Save and Load##

import numpy as np

n1=np.array([10,20,30,40])

np.save("my_numpy",n1)

n2=np.load("my_numpy.npy")

n2