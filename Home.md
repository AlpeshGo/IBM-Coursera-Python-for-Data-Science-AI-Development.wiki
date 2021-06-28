## Welcome to the IBM-Coursera-Python-for-Data-Science-AI-Development wiki!
## Module 1 Graded Quiz
_**Question 1**_
_**What is the value of x after the following lines of code?**_
```
x=1
x=x+1
```
* 1
* **2**
* 4

***

_**Question 2**_
_**What is the result of the following operation**_
```
3+2*2 ?
```

* 3
* **7**
* 9

***

_**Question 3**_
_**What is the result of the following code segment:**_
```
type(int(12.3))
```
* str
* **int**
* float 

***

_**Question 4**_
_**What is the result of the following code segment:**_
```
int(True)
```
* **1**
* 0
* error

***

_**Question 5**_
_**In Python, what is the result of the following operation:**_ 
```
'1'+'2' ?
```
* 3
* '3'
* **'12'**

***

_**Question 6**_
_**What is the result of the following:**_ 
```
'hello'.upper() ?
```
* **'HELLO'** 
* 'Hello'
* 'hello'

***

_**Question 7**_
_**What is the result of the following :**_
```
str(1)+str(1) ?
```
* **'11'**
* 2

***

_**Question 8**_
_**What is the result of the following:**_ 
```
"123".replace("12", "ab") ?
```
* **'ab3'**
* '123ab'

***

_**Question 9**_
_**In Python 3, what is the type of the variable x after the following: **_
```
x=2/2 ?
```
* **float**
* int

***

## Module 2 Graded Quiz

_**Question 1**_
_**Consider the tuple `A=((1),[2,3],[4])`, that contains a tuple and list. What is the result of the following operation `A[2]` ?**_

* **[4]**
* [2,3]
* 1

***

_**Question 2**_
_**Consider the tuple `A=((11,12),[21,22])`, that contains a tuple and list. What is the result of the following operation `A[0][1]`?**_

* 21
* 11
* **12**

***
_**Question 3**_
_**The method append does the following:**_

* _**adds one element to a list**_
* merges two lists or insert multiple elements to a list 

***

_**Question 4**_
_**Consider the following list : `A=["hard rock",10,1.2]`**_
_**What will list A contain affter the following command is run: `del(A[1])` ?**_

* [10,1.2]
* **["hard rock",1.2]**
* ["hard rock",10]

***

_**Question 5**_
_**If A is a list what does the following syntax do: `B=A[:]` ?**_

* assigns list A to list B
* **variable B references a new copy or clone of the original list A**

***

_**Question 6**_
_**What is the result of the following: `len(("disco",10,1.2, "hard rock",10))` ?**_

* **5**
* 6
* 0

***

_**Question 7**_
_**Consider the following dictionary:**_
```
{ "The Bodyguard":"1992", "Saturday Night Fever":"1977"}
```
_**select  the keys**_ 

* "1992"
* "1977"
* **"Saturday Night Fever"**
* **"The Bodyguard"**

***

_**Question 8**_
_**The variable  release_year_dict is a Python Dictionary, what is the result of applying the following method: `release_year_dict.values()` ?**_

* retrieve the keys of the dictionary
* **retrieves, the values of the dictionary**

***

_**Question 9**_
_**Consider the Set: `V={'A','B'}`, what is the result of `V.add('C')`?**_
* error 
* {'A','B'}
* **{'A','B','C'}**

***

**Question 10**
**What is the result of the following: `'1' in {'1','2'}` ?**
* **True**
* False

***
## Module 3 Graded Quiz
_**Question 1**_
_**What is the output of the following code?**_
```
x="Go"
if(x=="Go"):
    print('Go ')
else:
    print('Stop')
print('Mike')

```
* **Go Mike**
* Mike
* Stop Mike

***

_**Question 2**_
_**What is the result of the following lines of code?**_
```
12
x=1
x>-5
```
* **True**
* False

***

_**Question 3**_
_**What is the output of the following few lines of code?**_
```
x=0
while(x<2):
    print(x)
    x=x+1   
```
* **0**
  **1**


* 0
  1
  2


* 0
  1
  3
  4

***
Question 4
What is the result of running the following lines of code ?
```
class Points(object):
  def __init__(self,x,y):

    self.x=x
    self.y=y

  def print_point(self):

    print('x=',self.x,' y=',self.y)
p1=Points(1,2)
p1.print_point()
```
* x=1; 
* **x=1 y=2**
* y=2

***
_**Question 5**_
_**What is the output of the following few lines of code?**_
```
for i,x in enumerate(['A','B','C']):
    print(i+1,x)
```
* **1 A**
  **2 B**
  **3 C**

* 0 A
  1 B
  2 C

* 0 AA
  1 BB
  2 CC

***

_**Question 6**_
_**What is the result of running the following lines of code ?**_
```
class Points(object):
  def __init__(self,x,y):
    self.x=x
    self.y=y

  def print_point(self):
    print('x=',self.x,' y=',self.y)
p2=Points(1,2)
p2.x=2
p2.print_point()
```
* **x=2 y=2**
* x=1 y=2
* x=1 y=1

***
_**Question 7**_
_**Consider the function delta, when will the function return a value of 1?**_
```
def delta(x):
  if x==0:
    y=1
  else:
    y=0
  return(y)
```
* When the input is anything but 0
* When the input is 1
* Never
* **When the input is 0**

***

_**Question 8**_
_**What is the output of the following lines of code?**_
```
a=1

def do(x):
    return(x+a)

print(do(1))
```
* **2**
* 1
* NameError: name 'a' is not defined

***
_**Question 9**_
_**Write a function name add that takes two parameter a and b, then return the output of  a + b (Do not use any other variable! You do not need to run it. Only write the code about how you define it.)**_
```
def add(a,b):
    return a+b
```

***
_**Question 10**_
_**Why is it best practice to have multiple except statements with each type of error labeled correctly?**_

* Ensure the error is caught so the program will terminate
* **In order to know what type of error was thrown and the location within the program**
* To skip over certain blocks of code during execution
* It is not necessary to label errors


***
## Module 4 Graded Quiz:
1.
Question 1
What is the result of the following lines of code?
```
a=np.array([0,1])
b=np.array([1,0])
np.dot(a,b) 
```
* **0**
* 1
* array([1,1])

***

_**Question 2**_
_**What is the value of Z after the following code is run?**_
```
X=np.array([[1,0],[0,1]])
Y=np.array([[0,1],[1,0]])
Z=X+Y
```
* **array([[1,1],[1,1]])**
* array([[1,0],[0,1]])
* array([[0,1],[1,1]])

***
_**Question 3**_
_**What values does the variable  out take if the following lines of code are run?**_
```
X=np.array([[1,0,1],[2,2,2]]) 
out=X[0:2,2]
out
```
* array([1,0])
* **array([1,2])**
* array([1,1])

***
_**Question 4**_
_**What is the value of  Z after the following code is run?**_
```
X=np.array([[1,0],[0,1]])
Y=np.array([[2,2],[2,2]])
Z=np.dot(X,Y)
```
* **array([[2,2],[2,2]])**
* array([[2,0],[0,2]])
* array([[3,2],[2,3]])

***
_**Question 5**_
_**Consider the following text file:  Example1.txt:**_
_**This is line 1**_
_**This is line 2**_
_**This is line 3**_
_**What is the output of the following lines of code?**_
```
with open("Example1.txt","r") as file1:
  
    FileContent=file1.read()
    
    print(FileContent)
```
* This is line 1
  This is line 2
  This is line 3
* This is line 1
* This

***
_**Question 6**_
_**Consider the following line of code:**_
```
with open(example1,"r") as file1:
```
What mode is the file object in?
* **read**
* write
* append

***

**Question 7**
**What do the following lines of code do?**
```
with open("Example.txt","w") as writefile:
  writefile.write("This is line A\n")
  writefile.write("This is line B\n")
```
* Read the file "Example.txt"
* **Write to the file “Example.txt”**
* Append the file "Example.txt"

***

_**Question 8**_
_**What task do the following lines of code perform?**_
```
with open('Example2.txt','r') as readfile:
    with open('Example3.txt','w') as writefile:
          for line in readfile:
                writefile.write(line)
```
* Print out the content of Example2.txt.
* Check the mode of the open function for each file object.
* **Copy the text from Example2.txt to Example3.txt.**

***
_**Question 9**_
_**Consider the dataframe df. How would you access the element in the 1st row 3rd column**_

* df.iloc[2,0]
* df.iloc[1,3]
* **df.iloc[0,2]**

***

_**Question 10**_
_**What function would you use to load a csv file in Pandas?**_

* **pd.read_csv**
* pd.read_excel

***
## Module 5 Graded Quiz:

_**Question 1**_
_**What are the 3 parts to a response message?**_
* Bookmarks, history, and security
* HTTP headers, blank line, and body
* **Start or status line, header, and body**
* Encoding, body, and cache

***

_**Question 2**_
_**What is the purpose of this line of code "table_row=table.find_all(name=’tr’)" used in webscraping?**_
* It will find all of the data within the table marked with a tag “h1”
* It will find all of the data within the table marked with a tag “a”
* **It will find all of the data within the table marked with a tag “tr”**
* It will find all of the data within the table marked with a tag “p”

***

_**Question 3**_
_**In what data structure do HTTP responses generally return?**_
* Nested Lists
* Tuples
* **Lists**
* JSON

***

_**Question 4**_
_**The Python library we used to plot the chart in the lab is**_
* Plotly
* **MatPlotLib**
* PyCoinGecko
* Pandas

***
# Final Exam:
1.
Question 1
In Python, if you executed name = 'Lizz', what would be the output of print(name[0:2])?

1 / 1 point

Lizz


Li


L

Correct
2.
Question 2
When slicing in Python what does the “2” in [::2] specify?

1 / 1 point

It specifies the position to start the slice


It specifies the position to end the slice


It specifies the step of the slicing

Correct
3.
Question 3
Consider the string Name="ABCDE", what is the result of the following operation Name.find("B") ?

1 / 1 point

0


2


1

Correct
4.
Question 4
In Python what represents real numbers and is written with a decimal point?

1 / 1 point

str


float


int

Correct
5.
Question 5
What will happen if you cast a float to an integer?

1 / 1 point

Nothing happens


An error will occur


It will add a decimal point

Correct
6.
Question 6
What following code segment would produce an output of “0”?

1 / 1 point

1/2


1//2

Correct
7.
Question 7
In Python 3 what does regular division always result in?

1 / 1 point

Float


Int

Correct
8.
Question 8
A dictionary must have what type of keys?

1 / 1 point

Duplicate


Unique


Not changeable

Correct
9.
Question 9
What is the syntax to obtain the first element of the tuple?

A=('a','b','c')

1 / 1 point

A[0]


A[1]


A[:]

Correct
10.
Question 10
What line of code would produce this output: ['1','2','3','4']?

1 / 1 point

'1,2,3,4'.split(':')


'1,2,3,4'.join(',')


'1,2,3,4'.split(',')


'1,2,3,4'.reverse(',')

Correct
11.
Question 11
Lists are:

1 / 1 point

Mutable


Not indexed


Unordered


Not mutable

Correct
12.
Question 12
How do you cast the list A to the set a?

1 / 1 point

a=set(A)


a=A.dict()


a.set()

Correct
13.
Question 13
What will be the output if x=”7”?

12345
if(x!=1): 
 print('Hi') 
else: 
 print('Hello') 
print('Mike') 
1 / 1 point

Hi

 Mike


Hello

 Mike


Mike

Correct
14.
Question 14
What statement will execute the remaining code no matter the end result?

1 / 1 point

If


Finally


While


For

Correct
15.
Question 15
What add function would return ‘4’ ?

1 / 1 point

def add(x): return(x+x+x) add('1') 


def add(x): return(x+x) add('4') 


def add(x): return(x+x) add(2) 

Correct
16.
Question 16
What method organizes the elements in a given list in a specific descending or ascending order?

1 / 1 point

join()


split()


replace()


sort()

Correct
17.
Question 17
What segment of code would output the following?

3

6

9

1 / 1 point

A=[1,2,3] for a in A: print(3*a) 


A=[1,2,3] for a in A: print(2*a) 


A=['1','2','3'] for a in A: print(2*a) 

Correct
18.
Question 18
What code segment would output the following?

2

1 / 1 point

for i in range(1,5): if (i!=1): print(i)


for i in range(1,5): if (i!=2): print(i)


for i in range(1,5): if (i==2): print(i)

Correct
19.
Question 19
What is the width of the rectangle in the class Rectangle?

class Rectangle(object): def __init__(self,width=2,height =3,color='r'): self.height=height self.width=width self.color=color def drawRectangle(self): import matplotlib.pyplot as plt plt.gca().add_patch(plt.Rectangle((0, 0),self.width, self.height ,fc=self.color)) plt.axis('scaled') plt.show() 

1 / 1 point

0


2


3

Correct
20.
Question 20
What line of code would produce the following: array([0, 0, 0, 0, 0]) ?

1 / 1 point

a=np.array([0,1,0,1,0]) b=np.array([1,0,1,0,1]) a-b


a=np.array([0,1,0,1,0]) b=np.array([1,0,1,0,1]) a*b


a=np.array([0,1,0,1,0]) b=np.array([1,0,1,0,1]) a+b

Correct
21.
Question 21
What is the result of the following lines of code?

 a=np.array([10,9,8,7,6]) a+1

1 / 1 point

array([9, 8, 7, 6, 5])


array([101,91,81,71,61])


array([11,10,9,8,7])

Correct
22.
Question 22
What is a two-dimensional data structure?

1 / 1 point

Pandas Dataframe


Pandas Series


Numpy

Correct
23.
Question 23
Consider the file object: File1.What would the following line of code output?

file1.readline(4) 

0 / 1 point

It would output the first 4 lines from the text file


It would output the entire text file


It would output the first 4 characters from the text file

Incorrect
24.
Question 24
Consider the following line of code:

 with open("Example.txt","a") as file1:

What mode is the file object in?

1 / 1 point

read


append


write

Correct
25.
Question 25
What are the 3 parts to a URL?

1 / 1 point

Get, post, and scheme


Put, route, and get


Scheme, internet address, and route



