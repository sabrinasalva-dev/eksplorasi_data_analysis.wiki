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
<img width="1604" alt="Screenshot 2024-10-02 at 4 09 57 AM" src="https://github.com/user-attachments/assets/3aee5ae6-3766-4a68-a9c5-ad4b0e627055">


#### MENCARI INFORMASI MENDASAR TENTANG DATA SET
##### 2. basic information about the dataset

``` 
data.head #akan menunjukkan empat sampai lima baris pertama dari dataset. 
```
<img width="555" alt="Screenshot 2024-10-02 at 4 12 08 AM" src="https://github.com/user-attachments/assets/96bf737c-28a7-4ad4-9005-73f9f04dbe25">


```
print(data.describe()) #memahami karakteristik dasar dari data yang Anda miliki
```
<img width="403" alt="Screenshot 2024-10-02 at 4 00 26 AM" src="https://github.com/user-attachments/assets/e8f09ac1-1904-4746-b638-cfd3089a4126">


```
for col in data.columns: #ni adalah loop yang akan iterasi (mengulang) setiap nama kolom satu per satu. # Ini mengakses atribut columns dari DataFrame data, yang berisi daftar nama kolom dalam bentuk objek Index
    print(col)
```
<img width="196" alt="Screenshot 2024-10-02 at 4 08 07 AM" src="https://github.com/user-attachments/assets/9d89157c-eba3-45cd-abf8-43a7fe29660b">


#### MENCARI NILAI DUPLIKAT & NILAI UNIK TENTANG DATA SET
##### 3. cek nilai duplikat, nilai unik

```
data.dropna(inplace=True) #Metode ini digunakan untuk menghapus baris yang memiliki nilai NaN (Not a Number) atau nilai kosong.
data
```
<img width="1032" alt="Screenshot 2024-10-02 at 4 02 54 AM" src="https://github.com/user-attachments/assets/d7304419-9143-4690-afa0-aee5ccd4fa28">


```
data.drop_duplicates(inplace=True) #Metode ini digunakan untuk menghapus baris yang memiliki nilai yang sama di semua kolom (duplikat)
```

```
duplicates = data[data.duplicated()] #sama seperti diatas untuk mengecek data duplicates.
print(duplicates) #mengeluarlankan apakah ada yang duplikan
```
<img width="1612" alt="Screenshot 2024-10-02 at 4 05 45 AM" src="https://github.com/user-attachments/assets/e983cbd3-cf0a-430b-8ee8-b780749cd382">

##### mengecek data unik

```
unique_rows = data.drop_duplicates() #mengecek apakah ada data unik dan apakah di data uniq tersebut ada duplikatnya.
print(unique_rows) #mengeluarkan output
```
<img width="486" alt="Screenshot 2024-10-02 at 4 06 57 AM" src="https://github.com/user-attachments/assets/8776b8fd-ce9a-4182-b9a2-fab001e29e83">

```
unique_values = data.nunique() #digunakan untuk menghitung jumlah nilai unik dalam setiap kolom dari DataFrame data.
unique_values
```
<img width="186" alt="Screenshot 2024-10-02 at 5 42 15 AM" src="https://github.com/user-attachments/assets/2e6134a2-8234-4c92-a9ad-b5fdee99e4fd">

#### VISUALISASI NILAI UNIK YANG DIHASILKAN 
##### 4. visualisasi jumlah unik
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
#ini adalah daftar nama-nama variabel yang akan dieksplorasi. Variabel ini mencakup baik yang bersifat kategorikal (seperti university dan degree_level) maupun yang bersifat kontinu (seperti cgpa, average_sleep, dan academic_pressure).
variables = ['university', 'degree_level', 'cgpa', 'sports_engagement', 'average_sleep', 'academic_pressure']

# Print nilai unik untuk setiap variabel
for var in variables: #Di sini, kita menggunakan loop for untuk iterasi melalui setiap variabel dalam daftar variables. Variabel saat ini dalam iterasi disimpan dalam var.
    unique_values = data[var].unique() #Metode .unique() dari Pandas digunakan untuk mengambil semua nilai unik yang ada dalam kolom var dari DataFrame data. 
    print(f'Nilai unik di {var}: {unique_values}') #Menggunakan f-string, kita mencetak nama variabel dan daftar nilai unik yang ditemukan. Ini memberi informasi langsung tentang variasi data untuk setiap kolom.

```
<img width="1042" alt="Screenshot 2024-10-02 at 5 44 45 AM" src="https://github.com/user-attachments/assets/c49387be-8245-45b7-94c4-94861937b875">

#### HISTOGRAM DUA DIMENSI
Mengapa saya mengambil gender dan anxiety, karena saya ingin mengetahui kecemasan antara gender cook dan cewek, mana yang mentalnya bengalami kecemasan berlebihan.
```

if 'gender' in data.columns and 'anxiety' in data.columns: #Baris ini memeriksa apakah kolom gender dan anxiety ada dalam DataFrame data. Jika keduanya ada, maka kode di dalam blok if akan dijalankan.
    # Mengonversi 'gender' menjadi numerik
    data['gender_numeric'] = data['gender'].astype('category').cat.codes #Kolom gender, yang biasanya berupa teks (misalnya "Male" dan "Female"), diubah menjadi format numerik menggunakan metode .astype('category')

    # Menghapus nilai NaN
    x = data['gender_numeric'].dropna() #Baris ini menghapus nilai kosong (NaN) dari kolom gender_numeric dan anxiety. 
    y = data['anxiety'].dropna()

    # Membuat histogram dua dimensi
    plt.figure(figsize=(10, 6)) #Mempersiapkan figure untuk plot dengan ukuran 10x6 inci. Ini menentukan ukuran visualisasi yang akan ditampilkan.
    plt.hist2d(x, y, bins=(2, 20), cmap='Blues')  # Jumlah bin untuk gender dan anxiety
    plt.colorbar(label='Frekuensi') #Fungsi ini menambahkan color bar di samping histogram, yang menunjukkan seberapa banyak frekuensi untuk setiap kombinasi bin.
    plt.title('Histogram Dua Dimensi: Gender vs. Anxiety', fontsize=16) #Menetapkan judul untuk histogram dengan ukuran font 16. Judul ini menjelaskan isi plot.
    plt.xlabel('Gender (0=Female, 1=Male)', fontsize=14)  # Menampilkan label yang lebih informatif
    plt.ylabel('Anxiety', fontsize=14) #Memberikan label untuk sumbu x dan y dengan ukuran font 14. Label pada sumbu x menjelaskan bahwa nilai 0 mewakili perempuan dan 1 mewakili laki-laki.
    plt.grid(False) #Menghilangkan garis grid di latar belakang untuk tampilan yang lebih bersih.

    plt.show() #Fungsi ini menampilkan histogram yang telah dibuat. Jika tidak ada perintah ini, plot tidak akan muncul.
else:
    print("Kolom tidak ditemukan.")
```

<img width="562" alt="Screenshot 2024-10-02 at 9 10 19 AM" src="https://github.com/user-attachments/assets/451da7fa-aed4-4e7e-b6d0-ff564f602644">

##### MENCARI DAN MEMPERBAIKI NULL VALUES
#### 5. Menemukan null values

```
null_counts = data.isnull().sum() #mengecek apakah ada data yang kosong atau null.
print("Jumlah nilai null per kolom:") #mengeluarkan output hasil null
print(null_counts) #mengeluarkan output dari hasil diatas

#karena didalam data ini null valuenya gaada atau kosong.
```

<img width="206" alt="Screenshot 2024-10-02 at 8 15 00 AM" src="https://github.com/user-attachments/assets/762742a6-c1c9-4732-be4a-75c40b263d06">

#### 6. replace semua null values

```
data_filled = data.fillna(0) #jika ada data kosong maka diganti dengan nol
print("DataFrame setelah mengganti nilai null:") #mengeluarkan atau mengeprint data frame yang ada nullnya diisi nilai 0
print(data_filled) #mengeluarkan output
```
<img width="429" alt="Screenshot 2024-10-02 at 8 16 14 AM" src="https://github.com/user-attachments/assets/8a1f0919-bbcf-4363-9c99-5727ea9e978a">

##### MENGETAHUI TIPE DATA APA YANG DIGUNAKAN PADA DATA SET
#### 7. Mengetahui tipe data dari dataset yang sedang diekplorasi untuk mempermudah proses

```
print(data.info()) #check tipe data
```
<img width="429" alt="Screenshot 2024-10-02 at 8 16 14 AM" src="https://github.com/user-attachments/assets/f8aa4e6e-fb86-492c-b3c0-372d68442599">

```
print(data.columns) #digunakan untuk menampilkan nama-nama kolom dari DataFrame data
```
<img width="451" alt="Screenshot 2024-10-02 at 8 17 24 AM" src="https://github.com/user-attachments/assets/10c58a1a-25fe-466b-b43c-043db110b732">

```
numeric_data = data.select_dtypes(include=['float64', 'int64']) #Metode ini digunakan untuk memilih kolom berdasarkan tipe data tertentu. #Parameter ini menunjukkan bahwa Anda ingin memilih kolom yang memiliki tipe data float64  dan int64 (bilangan bulat).
numeric_data
```
<img width="765" alt="Screenshot 2024-10-02 at 8 18 11 AM" src="https://github.com/user-attachments/assets/8bb73ab6-96e6-46f8-9954-f219069d586b">

##### FILTERING DATA (MENGISI BARIS-BARIS DATASET YANG NULL
#### 8. filter data

``` 
filtered_data = data.dropna() #Variabel ini akan menyimpan DataFrame baru yang hanya berisi baris-baris tanpa nilai null.
print(filtered_data)
```
<img width="433" alt="Screenshot 2024-10-02 at 8 19 30 AM" src="https://github.com/user-attachments/assets/79038bc6-351e-4609-93a4-429f48319ff9">

##### MEMBENTUK SEBUAH DATA BOXPLOT.
Variabel ini mencakup kategori dan metrik yang berbeda.

#### 9. create a box plot
```
#ini kita ambil yang relavan

plt.figure(figsize=(15, 10)) ## Menentukan ukuran figure

# Membuat boxplot untuk kolom 'age'
plt.subplot(2, 2, 1)  # Baris 2, Kolom 2, Plot ke-1
sns.boxplot(y=data['age']) #ini adalah fungsi dari Seaborn yang digunakan untuk membuat boxplot
plt.title('Boxplot of Age')#Ini menambahkan judul pada plot untuk memberikan konteks kepada pembaca mengenai apa yang ditampilkan. Judulnya menyatakan bahwa plot tersebut menunjukkan boxplot untuk variabel age.

# Membuat boxplot untuk kolom 'cgpa'
plt.subplot(2, 2, 2)  # Baris 2, Kolom 2, Plot ke-2
sns.boxplot(y=data['cgpa']) 
plt.title('Boxplot of CGPA')

# Membuat boxplot untuk kolom 'depression'
plt.subplot(2, 2, 3)  # Baris 2, Kolom 2, Plot ke-3
sns.boxplot(y=data['depression'])
plt.title('Boxplot of Depression')

# Membuat boxplot untuk kolom 'anxiety'
plt.subplot(2, 2, 4)  # Baris 2, Kolom 2, Plot ke-4
sns.boxplot(y=data['anxiety'])
plt.title('Boxplot of Anxiety')

# Menampilkan plot
plt.tight_layout() #gunakan untuk mengatur tata letak subplot dalam figure.
plt.show() #digunakan untuk menampilkan semua plot yang telah Anda buat.
```
<img width="1048" alt="Screenshot 2024-10-02 at 8 20 44 AM" src="https://github.com/user-attachments/assets/e16ff1c4-f0a7-458b-9879-bb025443f1e1">

```
data_cleaned = data[['anxiety', 'isolation', 'cgpa', 'academic_pressure', 'study_satisfaction', 'average_sleep']].dropna() # Baris ini memilih kolom yang relevan dari DataFrame data, yaitu anxiety, isolation, cgpa, academic_pressure, study_satisfaction, dan average_sleep.

# Menyiapkan figure untuk 4 scatter plot
plt.figure(figsize=(14, 10)) #Mempersiapkan figure dengan ukuran 14x10 inci, yang akan menjadi tempat untuk menampilkan scatter plot.


# Scatter plot 1: Anxiety vs. Isolation
plt.subplot(2, 2, 1) #mengatur layout untuk 4 plot dalam 2 baris dan 2 kolom, dan memilih subplot pertama.
plt.scatter(data_cleaned['anxiety'], data_cleaned['isolation'], alpha=0.7, color='blue', edgecolors='k') #membuat plot dengan anxiety pada sumbu x dan isolation pada sumbu y. 
plt.title('Scatter Plot: Anxiety vs. Isolation') #Menambahkan judul, label sumbu x dan y, serta mengaktifkan grid untuk memudahkan pembacaan.
plt.xlabel('Anxiety')
plt.ylabel('Isolation')
plt.grid(True)

# Scatter plot 2: CGPA vs. Academic Pressure
plt.subplot(2, 2, 2) #Mengatur subplot kedua untuk plot kedua.
plt.scatter(data_cleaned['cgpa'], data_cleaned['academic_pressure'], alpha=0.7, color='green', edgecolors='k') #Menampilkan hubungan antara cgpa dan academic_pressure.
plt.title('Scatter Plot: CGPA vs. Academic Pressure')
plt.xlabel('CGPA')
plt.ylabel('Academic Pressure')
plt.grid(True)

# Scatter plot 3: Study Satisfaction vs. Average Sleep
plt.subplot(2, 2, 3) #Mengatur subplot ketiga.
plt.scatter(data_cleaned['study_satisfaction'], data_cleaned['average_sleep'], alpha=0.7, color='orange', edgecolors='k')
plt.title('Scatter Plot: Study Satisfaction vs. Average Sleep')
plt.xlabel('Study Satisfaction')
plt.ylabel('Average Sleep')
plt.grid(True)

# Scatter plot 4: CGPA vs. Anxiety
plt.subplot(2, 2, 4)
plt.scatter(data_cleaned['cgpa'], data_cleaned['anxiety'], alpha=0.7, color='purple', edgecolors='k')
plt.title('Scatter Plot: CGPA vs. Anxiety')
plt.xlabel('CGPA')
plt.ylabel('Anxiety')
plt.grid(True)

# Menampilkan semua scatter plot
plt.tight_layout()
plt.show()
```

<img width="964" alt="Screenshot 2024-10-02 at 9 11 19 AM" src="https://github.com/user-attachments/assets/36d728c6-ee59-4865-bf0f-ce007aed4ec9">

##### MENGABUNGKAN DATA CORELATIONNYA
#### 10. correlation

```
# Mengambil hanya kolom numerik untuk perhitungan korelasi
numeric_data = data.select_dtypes(include=['float64', 'int64'])

# Menghitung matriks korelasi
correlation_matrix = numeric_data.corr()

# Mengatur gaya visualisasi
plt.figure(figsize=(14, 10))  # Ukuran gambar yang lebih besar untuk keterbacaan

# Membuat heatmap
sns.heatmap(
    correlation_matrix,
    annot=True,             # Menampilkan nilai korelasi
    fmt='.2f',              # Format dua angka desimal
    cmap='coolwarm',        # Palet warna
    center=0,               # Mengatur pusat warna pada 0
    square=True,            # Sel berbentuk persegi
    linewidths=0.5,        # Menambahkan garis batas antar sel
    linecolor='black',      # Warna garis batas
    cbar_kws={"shrink": .8}  # Mengatur ukuran color bar
)

# Set judul dan label
plt.title('Correlation Matrix', fontsize=20, fontweight='bold', pad=20)  # Judul yang lebih besar dan dengan padding
plt.xticks(rotation=45, ha='right', fontsize=12)  # Memutar label sumbu X
plt.yticks(rotation=0, fontsize=12)                # Memutar label sumbu Y
plt.tight_layout(pad=2)                             # Menyediakan padding untuk layout
plt.show()                                          # Menampilkan plot
```
<img width="843" alt="Screenshot 2024-10-02 at 8 23 05 AM" src="https://github.com/user-attachments/assets/8cc02130-4697-4b68-95b2-c98f38947592">
