# BzMiner v101.00 Linux

Download: lihat bagian Releases di repo ini, file `bzminer_v101.00_linux.tar.gz` (148 MB).

SHA256: `e276443274c02b718d5b9a81ed1fd4b046f15c41c9b2a70cedc6052772ec472a`

## Cara pakai

```bash
tar -xzf bzminer_v101.00_linux.tar.gz
cd bzminer_v101.00_linux
./bzminer --help
./bzminer --list-algos
```

Contoh mining Verus (ganti wallet dengan wallet kamu sendiri):

```bash
./bzminer -a verus -p stratum+ssl://bzdev.vipor.net:5140 -w WALLET_VERUS_KAMU --pass x --worker akv8 --cpu --cpu_threads 4
```

BzMiner adalah GPU/CPU miner, dev fee umumnya 1% tergantung algoritma.
