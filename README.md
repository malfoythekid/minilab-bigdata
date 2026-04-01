# Minilab Big Data – Data Ingestion (Tahap 1)

## Deskripsi
Project ini merupakan implementasi minilab Big Data tahap 1 yang berfokus pada proses ingestion data dari berbagai sumber ke dalam object storage (MinIO).

Sumber data yang digunakan:
* RDBMS (PostgreSQL)
* File CSV
* File XLSX


## Struktur Project
```
minilab-bigdata/
├── ingestion/        # Script ingestion
├── config/           # File konfigurasi
├── data/             # Dataset (CSV & XLSX)
├── tests/            # Unit testing
├── compose.yaml      # Konfigurasi Docker
├── requirements.txt  # Dependency Python
├── .env              # Environment variables
└── README.md
```


## Cara Menjalankan Project
### 1. Jalankan Docker
```
docker compose up -d
```
### 2. Aktifkan Virtual Environment (Windows)
```
.venv\Scripts\activate
```
### 3. Install Dependency
```
pip install -r requirements.txt
```
Jika terjadi error pada pandas:
```
pip install pandas --only-binary :all:
```
### 4. Jalankan Script Ingestion
```
python -m ingestion.main_ingest
```


## Verifikasi Hasil
Akses MinIO melalui browser:
```
http://localhost:9001
```
Login:
* Username: minioadmin
* Password: minioadmin123

Kemudian buka bucket:
```
datalake → raw/
```


## Dataset
Dataset yang digunakan terdiri dari:
* Tabel customers (PostgreSQL)
* Tabel orders (PostgreSQL)
* File customers.csv
* File products.xlsx


## Testing
Untuk menjalankan pengujian:
```
python -m pytest tests/ -v
```
