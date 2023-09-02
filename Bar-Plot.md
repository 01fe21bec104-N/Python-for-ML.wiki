1)import numpy as np

student={'netra':100,'shree':90,'sush':99,'siri':95,'vanashree':97,'vijeta':92}

names=list(student.keys())

names

values=list(student.values())

values

plt.bar(names,values)

plt.title("Distribution of student marks Bar plot")

plt.xlabel("Name of the students")

plt.ylabel("Obtained marks")

#plt.grid(True)

plt.show()

![image](https://github.com/01fe21bec104-N/Python-for-ML/assets/131392455/7a7628f6-d5dc-454b-89c9-e18181a2a087)



2)import numpy as np

student={'netra':100,'shree':90,'sush':99,'siri':95,'vanashree':97,'vijeta':92}

names=list(student.keys())

names

values=list(student.values())

values

plt.barh(names,values,color='g')

plt.title("Distribution of student marks Bar plot")

plt.xlabel("Name of the students")

plt.ylabel("Obtained marks")

#plt.grid(True)

plt.show()

![image](https://github.com/01fe21bec104-N/Python-for-ML/assets/131392455/2125d671-b6f3-4fe0-a288-2bc22b057159)

