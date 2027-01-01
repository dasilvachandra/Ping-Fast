# Ping-Fast

Skrip Bash kecil untuk mencari host yang aktif dalam satu rentang IP. Hanya host yang membalas ping yang ditampilkan.

## Cara memakai

Butuh Linux dengan `bash` dan `ping`.

```bash
git clone https://github.com/dasilvachandra/Ping-Fast.git
cd Ping-Fast
bash Ping.sh <ip-awal> <oktet-terakhir>
```

Contoh, memeriksa `192.168.1.1` sampai `192.168.1.50`:

```bash
bash Ping.sh 192.168.1.1 50
```

Contoh hasil:

```
Ping 192.168.1.1 active
Ping 192.168.1.20 active
```

## Batasan

- Hanya oktet terakhir yang bertambah, jadi rentangnya maksimal satu subnet `/24`.
- IP diperiksa satu per satu dengan batas tunggu 1 detik. Satu `/24` yang kosong butuh sekitar 4 menit.
- Host yang memblokir ICMP tidak akan muncul walaupun aktif.

Pindai hanya jaringan milik Anda atau yang Anda punya izin untuk memindainya.
