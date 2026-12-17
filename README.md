# UAS Machine Learning - K-Means, PCA, dan Q-Learning

- **Nama** : Indra Gunawan
- **NIM** : 241011400601
- **Kelas** : Reg B
- **random_state** : 1 (dua digit terakhir NIM = 01)

## Isi Repositori
| File | Keterangan |
|---|---|
| `tugas_UAS.ipynb` | Notebook lengkap (kode, output, grafik, dan analisis), sudah dijalankan |
| `Kopi_Data.csv`, `Smartphone_Data.csv`, `Maze_Map.csv` | Dataset |

Semua model (`StandardScaler`, `KMeans`, `PCA`, `silhouette_score`, `GridWorld`, `QLearning`, `draw_grid`) diimplementasikan sendiri dengan NumPy. scikit-learn hanya dipakai pada soal bonus.

## Ringkasan Hasil

### Bagian A - K-Means (Kopi)
- Inisialisasi acak sensitif: dari 10 `random_state`, 9 menghasilkan inertia 23,69 dan 1 menghasilkan 105,25 (local minimum). `kmeans_best` (n_init=10) mengatasinya.
- **K terpilih = 4** (elbow dan silhouette sepakat). **Silhouette = 0,6325**, inertia = 23,69.
- Cluster: pelanggan kasual (30), royal/big spender (24), reguler menengah (31), harian hemat (35).
- Pelanggan baru: P1 harian hemat, P2 kasual, P3 royal, P4 reguler menengah, P5 royal (paling meragukan, berbatasan dengan reguler menengah).

### Bagian B - PCA + K-Means (Smartphone)
- Explained variance: PC1 44,52%, PC2 34,43%; **2 komponen = 78,95%**, **3 komponen = 85,81%** (minimal 80%).
- PC1 = kelas spek dan harga; PC2 = ukuran fisik dan baterai.
- **K terpilih = 4**, silhouette (ruang PCA) = **0,7091**. Hanya 3 dari 120 smartphone berbeda dibanding K-Means pada 7 fitur.
- Segmen: Entry-level (30), Mid-range (33), Flagship (27), Performa dan baterai besar/gaming (30).
- HP baru: H1 Entry-level, H2 Flagship, H3 Gaming phone, H4 Mid-range.

### Bagian C - Q-Learning (Labirin dengan lumpur)
- Jalur manual: lewat lumpur 8 langkah (reward +4), memutar 10 langkah (reward +11).
- Random agent: 5,1% goal, 91,3% lubang, 3,6% time out.
- Reward rata-rata 50 episode pertama -43,54, 50 episode terakhir +8,18. Agent hampir selalu mencapai G mulai sekitar episode 151-200.
- **Jalur yang dipelajari (mud = -10):** (0,0)→(1,0)→(2,0)→(2,1)→(2,2)→(3,2)→(4,2)→(4,1)→(4,0)→(5,0)→(6,0), **10 langkah, total reward +11**, tidak melewati lumpur.
- Reward lumpur -1 dan -2 melewati lumpur; -5 dan -10 memutar. Titik impas -3 (hasil bergantung seed).
- `alpha=0,01` gagal (time out); `epsilon_decay=0,999` membuat reward training rendah walau jalur akhirnya benar.

### Bagian D dan Bonus
- Jawaban konsep ada di notebook.
- Bonus: hasil scikit-learn sama dengan implementasi sendiri, kecuali tanda loading PCA terbalik dan selisih kecil pada K-Means data PCA (k-means++).
