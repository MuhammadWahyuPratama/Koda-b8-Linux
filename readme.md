# Autentikasi SSH Menggunakan Private Key

Repository ini berisi langkah-langkah melakukan autentikasi SSH menggunakan **private key** pada Ubuntu Server yang dijalankan menggunakan Docker.

## 1. Build Docker Image

Build image menggunakan Dockerfile.

```bash
sudo docker build -t ubuntu-ssh-pra .
```

## 2. Menjalankan Ubuntu Server

Jalankan container dan mapping port SSH dari container (22) ke host (2222).

```bash
sudo docker run -d --name ubuntu-ssh -p 2222:22 ubuntu-ssh-pra
```

Pastikan container berjalan.

```bash
sudo docker ps -a
```

Output yang diharapkan:

```text
CONTAINER ID   IMAGE            COMMAND               STATUS      PORTS
ab3fa5f94b5f   ubuntu-ssh-pra   "/usr/sbin/sshd -D"   Up ...      0.0.0.0:2222->22/tcp
```

---

## 3. Login ke Ubuntu Server

Login menggunakan user `root`.

```bash
ssh -p 2222 root@localhost
```

Masukkan password yang telah dikonfigurasi pada Dockerfile.

---

## 4. Membuat User Baru

Setelah berhasil login ke Ubuntu Server, buat user baru.

```bash
sudo useradd -m -s /bin/bash pra
```

Berikan password.

```bash
sudo passwd pra
```

Masukkan user ke group sudo.

```bash
sudo usermod -aG sudo pra
```

---

## 5. Install Nano

Install package yang dibutuhkan.

```bash
sudo apt update
sudo apt install nano sudo -y
```

---

## 6. Generate SSH Key di Client

Pada komputer client (Fedora), buat pasangan private key dan public key.

```bash
ssh-keygen -t ed25519
```

File yang dihasilkan:

```text
~/.ssh/id_ed25519
~/.ssh/id_ed25519.pub
```

* `id_ed25519` → Private Key
* `id_ed25519.pub` → Public Key

---

## 7. Mengirim Public Key ke Server

Kirim public key ke user `pra` pada Ubuntu Server.

```bash
cat ~/.ssh/id_ed25519.pub | ssh -p 2222 pra@localhost "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

Perintah tersebut akan:

* Membuat folder `.ssh`
* Mengatur permission folder menjadi `700`
* Menambahkan public key ke file `authorized_keys`
* Mengatur permission `authorized_keys` menjadi `600`

---

## 8. Konfigurasi SSH Server

Edit konfigurasi SSH.

```bash
sudo nano /etc/ssh/sshd_config
```

Ubah atau tambahkan konfigurasi berikut.

```text
PermitRootLogin no
PasswordAuthentication no
```

Konfigurasi tersebut bertujuan agar autentikasi hanya menggunakan SSH Key.

---

## 9. Restart SSH Service

Setelah konfigurasi selesai, restart service SSH.

```bash
sudo service ssh restart
```

---

## 10. Pengujian

Login menggunakan user `pra`.

```bash
ssh -p 2222 pra@localhost
```

Jika komputer client memiliki private key yang sudah terdaftar pada `authorized_keys`, maka login akan berhasil tanpa meminta password.

Apabila private key tidak tersedia atau tidak sesuai, maka proses login akan ditolak.
