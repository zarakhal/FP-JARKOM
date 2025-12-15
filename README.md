# Laporan Final Project: Komunikasi Data & Jaringan Komputer
**Topik:** Perancangan Jaringan Yayasan ARA (Gedung Utama, ARA Tech, & Cabang)  


---

## 1. Topologi Jaringan (Soal No. 1)
### Berikut adalah desain topologi jaringan yang menghubungkan Gedung Utama, Gedung ARA Tech, dan Kantor Cabang.
![Topologi](https://github.com/user-attachments/assets/f317dce0-6452-4967-9ae4-4dc8652e8776)
---

## 2. Perancangan IP Address (Soal No. 2 & 3)

### A. Gedung Utama: VLSM (Variable Length Subnet Mask)
Perhitungan subnetting untuk Gedung Utama menggunakan metode VLSM berdasarkan kebutuhan host padat karya.

| Unit Kerja | Network ID | Subnet Mask | Prefix | Range IP Usable | Broadcast |
| :--- | :--- | :--- | :---: | :--- | :--- |
| Unit Layanan Operasional | 10.0.4.0 | 255.255.254.0 | /23 | 10.0.4.1 - 10.0.5.254 | 10.0.5.255 |
| Unit Kurikulum & Mutu | 10.0.2.0 | 255.255.254.0 | /23 | 10.0.2.1 - 10.0.3.254 | 10.0.3.255 |
| Unit SDM Pendidikan | 10.0.0.128 | 255.255.255.128 | /25 | 10.0.0.129 - 10.0.0.254 | 10.0.0.255 |
| Unit Sarana Prasarana | 10.0.0.64 | 255.255.255.192 | /26 | 10.0.0.65 - 10.0.0.126 | 10.0.0.127 |
| Unit Pembinaan Sekolah | 10.0.0.32 | 255.255.255.224 | /27 | 10.0.0.33 - 10.0.0.62 | 10.0.0.63 |
| Unit IT Pendidikan (Server) | 10.0.0.0 | 255.255.255.240 | /28 | 10.0.0.1 - 10.0.0.14 | 10.0.0.15 |
| **Link Antar Router** | 10.0.6.0 | 255.255.255.252 | /30 | 10.0.6.1 - 10.0.6.2 | 10.0.6.3 |

### B. Gedung ARA Tech: CIDR (Classless Inter-Domain Routing)
Perhitungan subnetting untuk Gedung ARA Tech (5 Lantai) menggunakan metode CIDR dengan alokasi blok IP lanjutan **10.0.8.0/21**.

| Router / Lantai | Unit Kerja | Network ID | Prefix | Range IP Usable |
| :--- | :--- | :--- | :---: | :--- |
| **Router Lt. 1** | IT Support | 10.0.8.0 | /26 | 10.0.8.1 - 10.0.8.62 |
| | Cybersecurity | 10.0.8.64 | /27 | 10.0.8.65 - 10.0.8.94 |
| | Server Room | 10.0.8.96 | /27 | 10.0.8.97 - 10.0.8.126 |
| **Router Lt. 2** | Marketing | 10.0.8.128 | /26 | 10.0.8.129 - 10.0.8.190 |
| | Sales | 10.0.8.192 | /27 | 10.0.8.193 - 10.0.8.222 |
| **Router Lt. 3** | R&D | 10.0.9.0 | /25 | 10.0.9.1 - 10.0.9.126 |
| | People Dev | 10.0.9.128 | /27 | 10.0.9.129 - 10.0.9.158 |
| | HR (via R6) | 10.0.9.160 | /27 | 10.0.9.161 - 10.0.9.190 |
| **Router Lt. 4** | Cust. Service | 10.0.10.0 | /26 | 10.0.10.1 - 10.0.10.62 |
| | Keuangan | 10.0.10.64 | /26 | 10.0.10.65 - 10.0.10.126 |
| | Legal | 10.0.10.128 | /27 | 10.0.10.129 - 10.0.10.158 |
| **Router Lt. 5** | Auditorium | 10.0.11.0 | /27 | 10.0.11.1 - 10.0.11.30 |
| | Executive Off.| 10.0.11.32 | /27 | 10.0.11.33 - 10.0.11.62 |
| | Lounge | 10.0.11.64 | /28 | 10.0.11.65 - 10.0.11.78 |

### C. Network Aggregation (Supernetting) - Gedung ARA Tech
Peringkasan rute dilakukan per lantai untuk efisiensi tabel routing.

| Router | Network Aggregation | Prefix | Range IP |
| :--- | :--- | :---: | :--- |
| Router Lt. 1 | **10.0.8.0** | /25 | 10.0.8.0 - 10.0.8.127 |
| Router Lt. 2 | **10.0.8.128** | /25 | 10.0.8.128 - 10.0.8.255 |
| Router Lt. 3 | **10.0.9.0** | /24 | 10.0.9.0 - 10.0.9.255 |
| Router Lt. 4 | **10.0.10.0** | /24 | 10.0.10.0 - 10.0.10.255 |
| Router Lt. 5 | **10.0.11.0** | /25 | 10.0.11.0 - 10.0.11.127 |

---

## 3. Konfigurasi IP & DHCP (Soal No. 4)
Konfigurasi DHCP Server diterapkan pada Router di setiap lantai Gedung ARA Tech agar end-device mendapatkan IP otomatis.

**Contoh Script Konfigurasi DHCP (Router Lantai 1):**
```cisco
ip dhcp pool POOL_IT_SUPPORT
 network 10.0.8.0 255.255.255.192
 default-router 10.0.8.1
 dns-server 8.8.8.8
!
ip dhcp pool POOL_CYBERSECURITY
 network 10.0.8.64 255.255.255.224
 default-router 10.0.8.65
 dns-server 8.8.8.8

```
## 4. Konfigurasi Routing (Soal No. 5)
A. Static Routing (Internal Gedung ARA Tech)
Digunakan untuk komunikasi antar lantai di dalam gedung.
```
! Pada Router Lantai 1 (Contoh)
ip route 0.0.0.0 0.0.0.0 [IP_Next_Hop_Core_Router]
```
B. Dynamic Routing (OSPF / EIGRP)
Digunakan untuk menghubungkan Gedung Utama, Gedung ARA Tech, dan Kantor Cabang. Protokol: OSPF Process ID 1 Area 0

Konfigurasi di Router Utama (Gateway Gedung):
```
router ospf 1
 network 10.0.0.0 0.0.7.255 area 0  ! Network Gedung Utama
 network 10.0.8.0 0.0.7.255 area 0  ! Network Gedung ARA Tech
 network [IP_Link_Antar_Gedung] [Wildcard_Mask] area 0
 passive-interface GigabitEthernet0/0 ! Jangan kirim OSPF ke LAN lokal
```
## 5. Konfigurasi NAT Overload / PAT (Soal No. 6)
Konfigurasi ini memungkinkan seluruh perangkat private network mengakses internet menggunakan satu IP Public melalui Router Utama (ISP Gateway).
```
! 1. Tentukan Interface Inside (LAN) dan Outside (Internet)
interface GigabitEthernet0/0
 description Link to LAN
 ip nat inside
!
interface Serial0/0/0
 description Link to ISP/Internet
 ip nat outside

! 2. Buat Access List untuk mengizinkan IP Private
access-list 1 permit 10.0.0.0 0.0.255.255

! 3. Aktifkan NAT Overload
ip nat inside source list 1 interface Serial0/0/0 overload
```

## 6. Konfigurasi GRE Tunnel (Soal No. 7)
Membangun koneksi virtual aman antara Gedung Utama dan Kantor Cabang.

Script Konfigurasi (Router Gedung Utama):
```
interface Tunnel0
 ip address 192.168.100.1 255.255.255.252
 tunnel source [IP_Public_Router_Utama]
 tunnel destination [IP_Public_Router_Cabang]
 keepalive 10 3
!
! Routing trafik cabang via Tunnel
ip route [Network_Kantor_Cabang] [Subnet_Mask] Tunnel0
```
Script Konfigurasi (Router Kantor Cabang):
```
interface Tunnel0
 ip address 192.168.100.2 255.255.255.252
 tunnel source [IP_Public_Router_Cabang]
 tunnel destination [IP_Public_Router_Utama]
 keepalive 10 3
!
! Routing trafik pusat via Tunnel
ip route 10.0.0.0 255.0.0.0 Tunnel0
```
