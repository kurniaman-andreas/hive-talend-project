# Apache Hive Local Development Stack

Docker Compose stack untuk belajar Apache Hive dengan HDFS dan PostgreSQL sebagai Hive Metastore database. Stack ini dioptimalkan untuk laptop development, bukan production cluster.

## Struktur Folder

```text
.
  .gitignore
  .env.example
  docker-compose.yml
  .env
  README.md
  config/
    hadoop/
      core-site.xml
      hdfs-site.xml
      mapred-site.xml
    hive/
      hive-site.xml
```

## Isi Stack

| Container | Fungsi |
| --- | --- |
| `postgres` | Database PostgreSQL untuk menyimpan metadata Hive Metastore. |
| `namenode` | Master HDFS yang menyimpan namespace dan metadata file system. UI tersedia di `http://localhost:9870`. |
| `datanode` | Worker HDFS yang menyimpan block data. |
| `hdfs-init` | One-shot container untuk membuat direktori Hive di HDFS. |
| `hive-metastore` | Service Hive Metastore yang menyimpan metadata table/database ke PostgreSQL. |
| `hiveserver2` | Endpoint SQL/JDBC untuk Beeline, Talend, dan client Hive lain. |

## Versi Image

Default versi disimpan di `.env`:

- Hive: `apache/hive:4.1.0`
- Hadoop: `apache/hadoop:3.4.1`
- PostgreSQL: `postgres:16-alpine`

Hive 4.1.x memakai JDK 17 pada image resmi modern. Ini dipilih karena lebih dekat dengan requirement Java 11 dibanding Hive 4.2.x yang mensyaratkan JDK 21.

## Port

| Service | Host Port | Container Port |
| --- | ---: | ---: |
| Hadoop NameNode UI | `9870` | `9870` |
| HiveServer2 JDBC | `10000` | `10000` |
| PostgreSQL | `5432` | `5432` |

## Minimum RAM

- Minimum: laptop RAM 8 GB dengan Docker Desktop dialokasikan 4-6 GB.
- Rekomendasi: laptop RAM 16 GB dengan Docker Desktop dialokasikan 6-8 GB.

## Menjalankan Project

Masuk ke folder project:

```powershell
cd D:\Job\hive
```

Siapkan file environment lokal (agar secret tidak ikut ke Git):

```powershell
Copy-Item .env.example .env
```

`.env` sudah di-ignore oleh `.gitignore`, jadi aman saat push ke GitHub.

Jika `.env` pernah terlanjur ke-track di Git, lepaskan dari index:

```powershell
git rm --cached .env
```

Start semua service:

```powershell
docker compose up -d
```

Cek status:

```powershell
docker compose ps
```

Lihat semua logs:

```powershell
docker compose logs -f
```

Lihat logs Hive saja:

```powershell
docker compose logs -f hiveserver2 hive-metastore
```

Stop service tanpa menghapus data:

```powershell
docker compose down
```

Reset total semua data dan metadata:

```powershell
docker compose down -v
```

## Masuk ke Hive CLI

Gunakan Beeline dari container `hiveserver2`:

```powershell
docker compose exec hiveserver2 beeline -u "jdbc:hive2://localhost:10000/default" -n hive
```

Jika diminta password, kosongkan saja. Untuk tool yang wajib mengisi password, gunakan `hive`.

## Testing Hive

Setelah masuk ke Beeline, jalankan:

```sql
CREATE DATABASE IF NOT EXISTS learning;
USE learning;

CREATE TABLE IF NOT EXISTS people (
  id INT,
  name STRING
)
STORED AS ORC;

INSERT INTO people VALUES
  (1, 'Andi'),
  (2, 'Budi'),
  (3, 'Citra');

SELECT * FROM people ORDER BY id;
```

Validasi warehouse di HDFS:

```powershell
docker compose exec namenode hdfs dfs -ls /user/hive/warehouse
```

NameNode UI:

```text
http://localhost:9870
```

## Koneksi Talend ke Hive

Gunakan konfigurasi JDBC berikut:

| Field | Nilai |
| --- | --- |
| Host | `localhost` |
| Port | `10000` |
| Database | `default` atau `learning` |
| Username | `hive` |
| Password | kosong, atau `hive` jika Talend wajib isi password |
| JDBC URL | `jdbc:hive2://localhost:10000/default` |
| Driver class | `org.apache.hive.jdbc.HiveDriver` |

Untuk database `learning`, gunakan:

```text
jdbc:hive2://localhost:10000/learning
```

## Environment Variables

Gunakan `.env.example` sebagai template lalu edit `.env` sesuai kebutuhan:

```dotenv
HIVE_VERSION=4.1.0
HADOOP_VERSION=3.4.1
POSTGRES_VERSION=16-alpine

NAMENODE_UI_PORT=9870
HIVE_SERVER2_PORT=10000
POSTGRES_PORT=5432

HIVE_METASTORE_DB=metastore_db
HIVE_METASTORE_USER=hive
HIVE_METASTORE_PASSWORD=hive

HIVE_USER=hive
HIVE_PASSWORD=hive
```

`.env` tidak akan ikut ter-push karena sudah masuk `.gitignore`.

## Troubleshooting Umum

### Port sudah dipakai

Ubah host port di `.env`. Contoh jika PostgreSQL lokal sudah memakai `5432`:

```dotenv
POSTGRES_PORT=15432
```

Lalu restart:

```powershell
docker compose down
docker compose up -d
```

### HiveServer2 belum bisa diakses

HiveServer2 bisa butuh 60-120 detik saat pertama start karena metastore schema dan koneksi HDFS perlu siap.

```powershell
docker compose logs -f hiveserver2 hive-metastore
```

### Metastore schema error setelah eksperimen

Untuk lingkungan belajar, cara paling bersih adalah reset volume:

```powershell
docker compose down -v
docker compose up -d
```

### HDFS menunjukkan 0 DataNode

Cek logs:

```powershell
docker compose logs namenode datanode
```

Restart service HDFS:

```powershell
docker compose restart namenode datanode
docker compose up hdfs-init
```

### Query insert gagal karena warehouse/scratch directory

Jalankan ulang init HDFS:

```powershell
docker compose up hdfs-init
```

Lalu cek direktori:

```powershell
docker compose exec namenode hdfs dfs -ls /tmp
docker compose exec namenode hdfs dfs -ls /user/hive
```

### Catatan Windows + Docker Desktop + WSL2

- Named volumes dipakai untuk mengurangi masalah permission pada bind mount.
- Simpan project di drive lokal atau filesystem WSL yang stabil.
- Jika nanti menambahkan shell script, gunakan line ending LF agar aman di container Linux.

## Referensi

- Apache Hive Docker image: https://hub.docker.com/r/apache/hive
- Apache Hive Docker quickstart: https://hive.apache.org/development/quickstart/
- Apache Hive downloads: https://hive.apache.org/general/downloads
- Apache Hadoop Docker image: https://hub.docker.com/r/apache/hadoop
