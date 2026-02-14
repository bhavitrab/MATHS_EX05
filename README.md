LU Decomposition
AIM:
To write a program to find the LU Decomposition of a matrix.

Equipments Required:
Hardware – PCs
Anaconda – Python 3.7 Installation / Moodle-Code Runner

Algorithm
1.Start the program



2.Import the necessary libraries(numpy,scipy.linalg)



3.Define the matrix using numpy



4.Use lu(),lu_solve(),lu_factor() to get the solutions




5.End the program


Program:
(i) To find the L and U matrix
```
'''Program to find L and U matrix using LU decomposition.
Developed by:BHAVITRA B
RegisterNumber:212225040047
'''

exp05(a)
import numpy as np
from scipy.linalg import lu
A=np.array(eval(input()))
P,L,U=lu(A)
print(L)
print(U)
```

(ii) To find the LU Decomposition of a matrix
```
part(b)
'''Program to solve a matrix using LU decomposition.
Developed by:BHAVITRA B
RegisterNumber: 212225040047
'''
import numpy as np
from scipy.linalg import lu_factor,lu_solve
A=np.array(eval(input()))
B=np.array(eval(input()))
lu,pivot=lu_factor(A)
X=lu_solve((lu,pivot),B)
print(X)
```

Output:
part(a)
<img width="1223" height="471" alt="Screenshot 2026-02-05 142451" src="https://github.com/user-attachments/assets/aa47ee00-81d8-4b17-af26-131d9771e23c" />
part(b)
<img width="1208" height="211" alt="Screenshot 2026-02-05 142509" src="https://github.com/user-attachments/assets/4710e677-0158-4ac9-94f5-7eb71413fe36" />


Result:
Thus the program to find the LU Decomposition of a matrix is written and verified using python programming.
