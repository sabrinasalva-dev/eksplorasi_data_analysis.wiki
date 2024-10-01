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
unique_values = data.nunique() #digunakan untuk menghitung jumlah nilai unik dalam setiap kolom dari DataFrame data.
unique_values
```

#### VISUALISASI NILAI UNIK YANG DIHASILKAN 
##### 5. visualisasi jumlah unik
ini diambil dari beberapa data yang ada karena data tersebut variabel yang ingin kita visualisasikan. Variabel ini mencakup kategori dan metrik yang berbeda.

```
variables = ['university', 'degree_level', 'cgpa', 'sports_engagement', 'average_sleep', 'academic_pressure'] #Kita mendefinisikan daftar variabel yang ingin kita visualisasikan. Variabel ini mencakup kategori dan metrik yang berbeda.


plt.figure(figsize=(12, 12)) #ni mengatur ukuran figure (plot) menjadi 12x12 inci.


for i, var in enumerate(variables): #Loop ini akan iterasi melalui setiap variabel dalam daftar variables. i adalah indeks dan var adalah nama variabel yang sedang diproses.

    plt.subplot(3, 2, i + 1)  #ni membuat subplot dalam grid 3x2 (3 baris dan 2 kolom). i + 1 memastikan kita menggunakan indeks yang benar untuk subplot.
    if data[var].dtype == 'object': 
        sns.countplot(data=data, x='gender', hue=var, palette='pastel') #Jika variabel bersifat kontinu (misalnya, cgpa atau average_sleep), kita menggunakan boxplot untuk menunjukkan distribusi nilai.
        plt.title(f'uiversity {var} by all') #kasih judul
        plt.title(f'Degre_level of {var} by all') #kasih judul
        plt.ylabel('Count') #memberikan range 
        plt.legend(title=var)
    else:  # Continuous
        sns.boxplot(data=data, x='gender', y=var, palette='pastel') #Jika variabel bersifat kontinu (misalnya, cgpa atau average_sleep), kita menggunakan boxplot untuk menunjukkan distribusi nilai
        plt.title(f'{var} Distribution by all')
        plt.ylabel(var) 

plt.tight_layout()  #Ini memastikan bahwa subplot tidak saling tumpang tindih dan semuanya terlihat rapi.
plt.show()  # Show plots
```