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

#### MENCARI INFORMASI MENDASAR TENTANG DATA SET
##### 2. basic information about the dataset

``` 
data.head #akan menunjukkan empat sampai lima baris pertama dari dataset. 
```

```
print(data.describe()) #memahami karakteristik dasar dari data yang Anda miliki
```

```
for col in data.columns: #ni adalah loop yang akan iterasi (mengulang) setiap nama kolom satu per satu. # Ini mengakses atribut columns dari DataFrame data, yang berisi daftar nama kolom dalam bentuk objek Index
    print(col)
```

#### MENCARI NILAI DUPLIKAT & NILAI UNIK TENTANG DATA SET
##### 3. cek nilai duplikat, nilai unik

```
data.dropna(inplace=True) #Metode ini digunakan untuk menghapus baris yang memiliki nilai NaN (Not a Number) atau nilai kosong.
data
```

```
data.drop_duplicates(inplace=True) #Metode ini digunakan untuk menghapus baris yang memiliki nilai yang sama di semua kolom (duplikat)
```

```
duplicates = data[data.duplicated()] #sama seperti diatas untuk mengecek data duplicates.
print(duplicates) #mengeluarlankan apakah ada yang duplikan
```

#### MENCARI DAN MENGECHECK DATA UNIK 
##### 4. mengecek data unik

```
unique_rows = data.drop_duplicates() #mengecek apakah ada data unik dan apakah di data uniq tersebut ada duplikatnya.
print(unique_rows) #mengeluarkan output
```

```
unique_values = data.nunique()
unique_values
```