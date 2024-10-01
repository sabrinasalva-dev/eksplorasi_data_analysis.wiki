## IMPORT LIBRARY
 

```
import pandas as pd # perintah dalam bahasa pemrograman Python yang digunakan untuk mengimpor library Pandas
import numpy as np #NumPy adalah library fundamental untuk komputasi ilmiah di Python, yang menyediakan objek array multidimensi yang efisien.
import matplotlib.pyplot as plt #Matplotlib adalah library untuk membuat grafik 2D yang memungkinkan pengguna untuk memvisualisasikan data dengan berbagai jenis plot, seperti garis, batang, histogram, dan scatter.
import seaborn as sns #Seaborn adalah library yang dibangun di atas Matplotlib yang menawarkan visualisasi statistik yang lebih menarik dan informatif.
```

### IMPORT DATA
#### 1. Load Data

```
data = pd.read_csv("MentalHealthSurvey new.csv") #memasukkan datanya.
data
```

###MENCARI INFORMASI MENDASAR TENTANG DATA SET
#### 2. basic information about the dataset

``` 
data.head #akan menunjukkan empat sampai lima baris pertama dari dataset. 
```

```
print(data.describe()) #memahami karakteristik dasar dari data yang Anda miliki
```
###
