#creating pandas

1)import pandas as pd

s1=pd.Series([1,2,3,4,5])

s1

#changing index

2)s1=pd.Series([1,2,3,4,5],index=['a','b','c','d','e'])

s1

3)s1=pd.Series({'a':10,'b':20,'c':30})

s1

4) s5=pd.Series({'a':10,'b':20,'c':30},index=['b','c','d','a'])

s5

5)l1=[1,2,3,4,5,6,7,8,9]

s1=pd.Series(l1)

s1

s1[3]

s1[3]

s1+10

s1-100

#Data Frame

pd.DataFrame({"Name":['netra','shree','sush'],"Marks":[99,98,88]})

