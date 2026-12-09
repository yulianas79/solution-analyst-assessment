# Solution Design - Aplikasi Pinjaman Online PT XYZ

**Ruang lingkup** · Registrasi dengan KTP dan foto diri, login dengan password atau biometrik, pengajuan dan keputusan pinjaman, notifikasi persetujuan, serta ringkasan utang dan tagihan bulanan.


## 1. High-Level Architecture

```mermaid
flowchart TD
    U["Aplikasi mobile"] -->|"HTTPS / REST JSON"| A["Backend API"]
    O["Portal petugas kredit"] -->|"HTTPS / API internal"| A
    subgraph Backend["Modular monolith"]
        A --> I["Identitas, sesi, dan verifikasi dokumen"]
        A --> L["Pengajuan, keputusan, dan pinjaman"]
        A --> B["Tagihan dan pencatatan pembayaran"]
    end
    I --> S["Private object storage"]
    I --> D["Database relasional"]
    L --> D
    B --> D
    D -->|"Transactional outbox"| W["Worker notifikasi"]
    W --> E["Provider email"]
    W --> M["Provider SMS"]
```

| Komponen | Tanggung jawab |
| --- | --- |
| Mobile | Form, unggah dokumen, login, status pengajuan, dan tagihan. Biometrik memakai dialog OS dan kredensial perangkat dalam penyimpanan aman. |
| Backend | Validasi dan otorisasi, proses pengajuan, keputusan, pencatatan pencairan, jadwal angsuran, serta pencatatan pembayaran. |
| Database relasional | Menjaga integritas transaksi dan relasi data. Status, audit keputusan, dan event persetujuan tersimpan atomik. |
| Private object storage | Menyimpan foto KTP dan foto diri. Akses review dibatasi dan menggunakan tautan sementara. |
| Worker notifikasi | Mengirim email dan SMS secara independen. Retry dengan backoff dan rekam status tiap kanal untuk rekonsiliasi. |

Disini saya menggunakan modular monolith karena memungkinkan penguncian pengajuan, pembaruan status, dan pencatatan event dalam satu transaksi. Pengiriman notifikasi dijalankan asinkron agar gangguan provider tidak mengubah keputusan pinjaman.

### Business rules dan asumsi

| ID | Aturan |
| --- | --- |
| BR-01 | Nominal maksimal Rp12.000.000. Tenor maksimal 12 bulan. Server menerima nominal dalam rupiah bulat dan tenor bulat 1–12 bulan. |
| BR-02 | Satu nasabah hanya boleh memiliki satu pengajuan `UNDER_REVIEW`, satu persetujuan yang menunggu pencairan, atau satu pinjaman aktif. Ketiganya menutup akses pengajuan baru. |
| BR-03 | Pengajuan ditolak membuka kembali akses pengajuan. Setelah pinjaman aktif lunas berdasarkan pembayaran terkonfirmasi, pengajuan baru dapat dilakukan. |
| BR-04 | Persetujuan membuat pinjaman `PENDING_DISBURSEMENT` dan memicu email serta SMS ke kontak terdaftar. Tagihan muncul setelah pencairan terkonfirmasi dan jadwal terbentuk. |
| BR-05 | Dashboard menampilkan total sisa kewajiban nasabah dan tagihan per bulan. Sisa kewajiban dalam rancangan ini adalah jumlah sisa angsuran termasuk komponen bunga/biaya yang sudah masuk jadwal. |
| BR-06 | Business Rules: Registrasi meminta nama, NIK, tanggal lahir, alamat, email, nomor HP, password, foto diri dan KTP. Asumsi: Verifikasi kontak lewat OTP serta pengecekan kelengkapan KTP/foto oleh petugas. |
| BR-07 | Kebijakan penilaian kredit, suku bunga, biaya, tanggal jatuh tempo, dan aturan pelunasan perlu ditetapkan pemilik produk. Desain mengasumsikan keputusan petugas dan pencairan/pembayaran diterima dari proses internal. |

## 2. Screen Flow

```mermaid
flowchart TD
    S01["S01 Login"] -->|"Daftar"| S02["S02 Data diri dan akun"]
    S02 --> S03["S03 Unggah foto dan KTP"]
    S03 -->|"Registrasi baru"| S04["S04 Verifikasi kontak"]
    S04 -->|"Selesai"| S01
    S01 -->|"Login berhasil"| S05["S05 Beranda"]
    S01 -->|"Kontak belum terverifikasi"| S04
    S05 -->|"Perbaiki dokumen"| S03
    S03 -->|"Dokumen pengganti diterima"| S05
    S05 -->|"Aktifkan biometrik"| S06["S06 Pengaturan biometrik"]
    S06 --> S05
    S05 -->|"Ajukan pinjaman"| S07["S07 Form pinjaman"]
    S07 --> S08["S08 Review dan konfirmasi"]
    S08 -->|"Kirim berhasil"| S09["S09 Status pengajuan"]
    S05 -->|"Lihat status"| S09
    S05 -->|"Lihat tagihan"| S10
    S09 -->|"Pinjaman aktif"| S10["S10 Detail tagihan"]
```

Beranda memakai status server untuk menentukan aksi utama. Saat menunggu pemeriksaan atau pencairan, aksi utama menuju status pengajuan. Saat pinjaman aktif, aksi utama menuju tagihan. Pengajuan baru tersedia setelah nasabah memenuhi kelayakan.

## 3. Entity Relationship Diagram

```mermaid
erDiagram
    CUSTOMER ||--o{ IDENTITY_DOCUMENT : submits
    CUSTOMER ||--o{ CONTACT_CHALLENGE : verifies
    CUSTOMER ||--o{ DEVICE_CREDENTIAL : registers
    CUSTOMER ||--o{ APPLICATION : applies
    APPLICATION ||--o| APPLICATION_DECISION : receives
    APPLICATION ||--o| LOAN : creates
    APPLICATION ||--o{ NOTIFICATION_OUTBOX : triggers
    LOAN ||--o{ INSTALLMENT : schedules
    INSTALLMENT ||--o{ PAYMENT_ALLOCATION : receives
    CUSTOMER ||--o{ API_REQUEST : retries

    CUSTOMER {
        uuid id PK
        string full_name
        string nik_ciphertext
        string nik_fingerprint UK
        date birth_date
        string address
        string email UK
        string phone UK
        string password_hash
        datetime email_verified_at
        datetime phone_verified_at
        string identity_status
    }
    IDENTITY_DOCUMENT {
        uuid id PK
        uuid customer_id FK
        string document_type
        string object_key UK
        string status
    }
    CONTACT_CHALLENGE {
        uuid id PK
        uuid customer_id FK
        string channel
        string otp_digest
        datetime expires_at
        datetime consumed_at
        int attempts
    }
    DEVICE_CREDENTIAL {
        uuid id PK
        uuid customer_id FK
        string public_key
        datetime revoked_at
    }
    APPLICATION {
        uuid id PK
        uuid customer_id FK
        bigint amount_idr
        int tenor_months
        string status
        datetime submitted_at
    }
    APPLICATION_DECISION {
        uuid id PK
        uuid application_id FK, UK
        string decision
        string reason_code
        string reviewer_id
        datetime decided_at
    }
    LOAN {
        uuid id PK
        uuid application_id FK, UK
        string status
        datetime disbursed_at
        datetime settled_at
    }
    INSTALLMENT {
        uuid id PK
        uuid loan_id FK
        int sequence_no
        date due_date
        bigint total_due_idr
        bigint paid_idr
    }
    PAYMENT_ALLOCATION {
        uuid id PK
        uuid installment_id FK
        string external_allocation_ref UK
        bigint amount_idr
        datetime confirmed_at
    }
    NOTIFICATION_OUTBOX {
        uuid id PK
        uuid application_id FK
        string event_type
        string channel
        string recipient_ciphertext
        string status
        int attempts
        datetime next_attempt_at
        string provider_reference
    }
    API_REQUEST {
        uuid id PK
        uuid customer_id FK
        string operation
        string idempotency_key
        string request_hash
        int response_status
        uuid application_id FK
        datetime expires_at
    }
```

**Integritas data.** 
- Menggunakan constraint unik pada `(loan_id, sequence_no)`, `(application_id, event_type, channel)` dan `(customer_id, operation, idempotency_key)`. 
- Normalisasi email dan nomor HP sebelum cek duplikat. 
- Menyimpan uang sebagai integer IDR dan waktu kejadian dalam UTC. 
- Mencatat tanggal jatuh tempo menggunakan tanggal bisnis WIB. 
- Seluruh perubahan yang memengaruhi kelayakan mengunci baris customer yang sama.

| Objek | Status dan transisi |
| --- | --- |
| Identitas | `PENDING_REVIEW → VERIFIED / NEEDS_RESUBMISSION`. Dokumen yang perlu diperbaiki dapat diunggah ulang untuk direview. |
| Pengajuan | `UNDER_REVIEW → APPROVED / REJECTED`. Keputusan final tercatat satu kali. |
| Pinjaman | `PENDING_DISBURSEMENT → ACTIVE → PAID_OFF`. Pencairan yang gagal akan tetap pending untuk rekonsiliasi. Sedangkan pembatalan pencairan perlu aturan produk lebih detail. |
| Angsuran | `PAID` bila sisa nol. Jika masih ada sisa dan tanggal jatuh tempo telah lewat, `OVERDUE`. Selain itu `PARTIALLY_PAID` atau `UNPAID` sesuai nominal yang diterima. Status dihitung saat baca. |

## 4. Detail API Design (Tugas 3)

### 4.1 Pemetaan desain API

| Proses | Diagram | Fitur terkait |
| --- | --- | --- |
| Registrasi dan verifikasi kontak | Sequence 4.4 | Registrasi, OTP, login |
| Cek kelayakan dan pengajuan | Flowchart 4.5 dan sequence 4.6 | Dashboard dan submit pengajuan |
| Keputusan dan notifikasi | Sequence 4.6 | Keputusan petugas dan event pengiriman |
| Status, pencairan, dan tagihan | Sequence 4.7 | Detail pengajuan, dashboard, dan detail angsuran |

### 4.2 Endpoint dan aturan umum

Base path `/v1`. JSON kecuali unggah dokumen yang memakai multipart. Endpoint nasabah memakai bearer access token kecuali registrasi dan proses login. Nasabah hanya boleh mengakses datanya sendiri. Endpoint internal memakai identitas layanan atau petugas dengan role sesuai tindakan.

| Method dan path | Input utama | Output dan perilaku |
| --- | --- | --- |
| `POST /registrations` | Data diri, email, HP, password, file `selfie` dan `ktp` | `201` dengan `registrationId` dan token onboarding berumur pendek. Validasi ukuran, tipe file dan isi file. Simpan objek privat dan hapus objek yatim jika transaksi registrasi gagal. Mulai verifikasi email dan SMS. |
| `POST /registrations/{id}/otp/resend` | Token onboarding, `channel` | `202` saat permintaan kirim diterima. Batasi frekuensi dan batalkan kode lama pada kanal yang sama. |
| `POST /registrations/{id}/otp/verify` | Token onboarding, `channel`, `code` | `200` dengan status verifikasi tiap kontak. Kode sekali pakai dan percobaan dibatasi. Setelah kedua kontak terverifikasi, login tersedia dan review identitas dapat berjalan. |
| `POST /sessions/password` | `identifier` (email/HP), `password` | `200` dengan `accessToken`, `refreshToken`, dan masa berlaku. Gunakan respons kesalahan kredensial generik. Untuk kredensial valid dengan kontak belum lengkap, kembalikan instruksi melanjutkan onboarding beserta token baru. |
| `POST /sessions/refresh` | `refreshToken` | `200` dengan pasangan token baru. Rotasi refresh token. |
| `DELETE /sessions/current` | Token sesi | `204`. Cabut sesi dan hapus token lokal pada logout. |
| `POST /device-credentials` | `publicKey`, bukti kepemilikan kunci, sesi hasil autentikasi password yang masih baru | `201` dengan `credentialId`. Simpan public key. Private key berada di perangkat, dibatasi akses melalui biometrik OS. |
| `POST /sessions/biometric/challenges` | `credentialId` | `200` dengan `challengeId`, nonce sekali pakai, dan masa berlaku singkat. Endpoint dibatasi laju. |
| `POST /sessions/biometric` | `credentialId`, `challengeId`, `signature` | `200` dengan pasangan token setelah server memverifikasi signature dan mengonsumsi challenge secara atomik. |
| `DELETE /device-credentials/{id}` | ID perangkat terdaftar | `204`. Cabut credential untuk login berikutnya. |
| `PUT /me/identity-documents/{type}` | File pengganti (`KTP` atau `SELFIE`) | `200` dengan status dokumen. Diperbolehkan untuk dokumen yang perlu diganti. Setelah lengkap, identitas kembali ke antrean review. |
| `GET /me/dashboard` | Token sesi | `200` dengan `identityStatus`, `canApply`, `blockedReason`, status pengajuan terbaru, dan ringkasan pinjaman/tagihan. Gunakan `null` bila ringkasan belum tersedia. |
| `POST /applications` | `Idempotency-Key`, `amountIdr`, `tenorMonths` | `201` dengan ID pengajuan dan `UNDER_REVIEW`. Server menerapkan BR-01 dan BR-02. |
| `GET /applications/{id}` | ID pengajuan | `200` dengan nominal, tenor, status, waktu pengajuan, keputusan, serta status pencairan bila disetujui. Alasan internal tetap di kanal petugas. |
| `GET /loans/{id}/installments` | ID pinjaman | `200` dengan sisa kewajiban dan daftar angsuran terurut. Tiap item memuat periode, tanggal jatuh tempo, total, sudah dibayar, sisa, dan status. |
| `PATCH /internal/customers/{id}/identity-review` | Status review, dokumen yang perlu diperbaiki, alasan | `200`. Petugas berwenang merekam hasil review dan audit. |
| `POST /internal/applications/{id}/decision` | `decision`, `reasonCode` bila ditolak | `200`. Jika approved, buat loan pending dan dua event outbox secara atomik. Pengulangan keputusan identik mengembalikan hasil yang sudah tercatat. Keputusan berbeda menghasilkan `409`. |
| `POST /internal/loans/{id}/disbursement-confirmations` | Referensi pencairan, waktu pencairan, jadwal terotorisasi | `200`. Validasi jumlah angsuran sama dengan tenor, tanggal berurutan dan komponen jadwal sesuai syarat produk. Simpan referensi konfirmasi dalam audit. Aktivasi dan simpan jadwal dalam satu transaksi. Konfirmasi yang sama aman diulang. |
| `POST /internal/loans/{id}/payment-allocations` | Referensi alokasi unik, ID angsuran, nominal, waktu konfirmasi | `201`. Alokasi terkonfirmasi menambah total dibayar. Alokasi identik yang dikirim ulang mengembalikan hasil sebelumnya. Tolak alokasi yang melebihi sisa angsuran agar dapat direkonsiliasi. Saat semua sisa nol, tandai lunas dalam transaksi yang sama. |

### 4.3 Fitur pengajuan dan format error

```http
POST /v1/applications
Authorization: Bearer <access-token>
Idempotency-Key: 3711989f-356a-44f1-b089-c9cc153e250b
Content-Type: application/json

{"amountIdr":12000000,"tenorMonths":12}
```

```json
{
  "applicationId": "756de115-5056-4760-b3aa-feb03f5775d5",
  "amountIdr": 12000000,
  "tenorMonths": 12,
  "status": "UNDER_REVIEW",
  "submittedAt": "2026-12-02T03:00:00Z"
}
```

```json
{
  "code": "APPLICATION_IN_PROGRESS",
  "message": "Pengajuan Anda masih diproses.",
  "requestId": "req-001",
  "details": {}
}
```

| HTTP | Contoh kode dan penanganan |
| --- | --- |
| 400 / 422 | `BAD_REQUEST` untuk format request salah. `VALIDATION_ERROR` untuk nilai di luar batas. Detail field dikembalikan ke form. |
| 401 / 403 | `AUTH_REQUIRED` meminta login ulang jika refresh gagal. `FORBIDDEN` dipakai untuk role internal yang tidak berwenang. |
| 404 | `RESOURCE_NOT_FOUND` dipakai untuk ID tidak ditemukan atau record milik nasabah lain. |
| 409 | `IDENTITY_NOT_VERIFIED`, `APPLICATION_IN_PROGRESS`, `PENDING_DISBURSEMENT`, atau `ACTIVE_LOAN_EXISTS`. Tampilkan status terkini dan arahkan ke aksi yang tersedia. `IDEMPOTENCY_CONFLICT` jika key lama dikirim dengan payload berbeda. |
| 413 / 415 | `FILE_TOO_LARGE` atau `UNSUPPORTED_MEDIA_TYPE`. Minta pengguna memilih ulang file. |
| 429 / 503 | `RATE_LIMITED` atau `SERVICE_UNAVAILABLE`. Tampilkan opsi coba lagi sesuai `Retry-After` bila tersedia. |

### 4.4 UML Sequence Diagram — Registrasi dan verifikasi kontak

```mermaid
sequenceDiagram
    participant M as Mobile
    participant A as Backend API
    participant S as Penyimpanan privat
    participant D as Database

    M->>A: POST /registrations dengan profil, foto diri, dan KTP
    A->>A: Validasi field, file, dan kontak
    alt Input valid
        A->>S: Simpan kedua dokumen secara privat
        A->>D: Simpan akun, metadata dokumen, dan challenge OTP
        A-->>M: 201 registrationId dan token onboarding
        Note over A: Jadwalkan OTP email dan SMS
        loop Per kanal yang masih belum terverifikasi
            M->>A: POST /registrations/{id}/otp/verify
            A->>D: Validasi dan konsumsi OTP secara atomik
            A-->>M: 200 status kanal atau error OTP
        end
        Note over M: Setelah dua kanal terverifikasi, buka Login
    else Input tidak valid
        A-->>M: Error dengan detail field yang bisa diperbaiki
    end
```

### 4.5 Flowchart — Keputusan server saat menerima pengajuan

```mermaid
flowchart TD
    A["POST /applications"] --> B{"Token dan input valid?"}
    B -->|"Tidak"| C["401, 400, atau 422"]
    B -->|"Ya"| D["Mulai transaksi dan kunci customer"]
    D --> E{"Idempotency key pernah dipakai?"}
    E -->|"Ya, payload sama"| F["Kembalikan hasil sebelumnya"]
    E -->|"Ya, payload berbeda"| G["409 IDEMPOTENCY_CONFLICT"]
    E -->|"Belum"| H{"Identitas verified dan tidak ada pengajuan atau pinjaman yang memblokir?"}
    H -->|"Tidak"| I["409 dengan alasan blokir"]
    H -->|"Ya"| J["Simpan pengajuan UNDER_REVIEW dan hasil request"]
    J --> K["Commit dan kembalikan 201"]
```

### 4.6 UML Sequence Diagram — Pengajuan, keputusan, dan notifikasi

```mermaid
sequenceDiagram
    participant M as Mobile
    participant A as Backend API
    participant D as Database
    participant R as Petugas kredit
    participant W as Worker

    M->>A: POST /applications dan idempotency key
    A->>D: Kunci customer, cek key dan kelayakan
    alt Request baru dan eligible
        A->>D: Simpan pengajuan dan hasil request
        A-->>M: 201 UNDER_REVIEW
    else Key dan payload identik
        A-->>M: Kembalikan hasil sebelumnya
    else Tidak eligible atau key konflik
        A-->>M: 409 dan kode alasan
    end

    R->>A: Kirim keputusan atas pengajuan
    alt Disetujui
        A->>D: Simpan keputusan, loan pending, event email dan SMS
        A-->>R: 200 APPROVED
        W->>D: Ambil event per kanal
        Note over W: Kirim ke provider email atau SMS
        W->>D: Simpan hasil pengiriman atau jadwalkan retry
    else Ditolak
        A->>D: Simpan keputusan REJECTED
        A-->>R: 200 REJECTED
    end
```

Pada dua request bersamaan dengan key berbeda, hanya satu request dapat membuat pengajuan karena kedua transaksi mengunci customer yang sama dan mengecek status terbaru sebelum commit. Pada timeout pengiriman, mobile mempertahankan key dan payload sampai hasil diketahui. Worker mengklaim event dengan batas waktu, memakai ID event sebagai deduplication key bila provider mendukungnya, serta merekonsiliasi status yang belum pasti sebelum pengiriman ulang. Notifikasi cukup memberi tahu bahwa pengajuan disetujui dan mengarahkan pengguna membuka aplikasi.

### 4.7 UML Sequence Diagram — Status dan tagihan setelah pencairan

```mermaid
sequenceDiagram
    participant O as Operasional
    participant A as Backend API
    participant D as Database
    participant M as Mobile

    O->>A: POST /internal/loans/{id}/disbursement-confirmations
    A->>D: Catat pencairan, simpan jadwal, ubah pinjaman menjadi ACTIVE
    A-->>O: 200 konfirmasi pencairan
    M->>A: GET /me/dashboard
    A->>D: Baca pinjaman dan ringkasan angsuran milik nasabah
    A-->>M: 200 ringkasan sisa dan tagihan terdekat
    M->>A: GET /loans/{id}/installments
    A->>D: Baca jadwal dan pembayaran terkonfirmasi
    A-->>M: 200 daftar angsuran dan sisa kewajiban
```

- Dashboard mengembalikan `canApply` (boolean), `blockedReason` (kode atau null), dan `loanSummary` (objek atau null). `loanSummary` memuat `loanId`, `status`, `remainingIdr` dan `nextInstallment` (objek atau null). 
- Saat menunggu pencairan, nominal sisa dan tagihan terdekat belum tersedia. Detail angsuran mengembalikan `loanId`, `remainingIdr` dan `installments[]`. Setiap item memuat `sequenceNo`, `period` (YYYY-MM), `dueDate` (YYYY-MM-DD), `totalDueIdr`, `paidIdr`, `remainingIdr`, dan `status`.
- Nilai sisa per angsuran adalah total dikurangi pembayaran terkonfirmasi. Total sisa pinjaman adalah penjumlahan sisa seluruh angsuran.

```json
{
  "loanId": "7b9624d3-12d2-47f2-a298-878243b72d93",
  "remainingIdr": 950000,
  "installments": [
    {
      "sequenceNo": 1,
      "period": "2027-01",
      "dueDate": "2027-01-15",
      "totalDueIdr": 1200000,
      "paidIdr": 250000,
      "remainingIdr": 950000,
      "status": "PARTIALLY_PAID"
    }
  ]
}
```

Contoh di atas menggunakan satu angsuran dan nominal ilustratif. Jika jadwal belum terbentuk, layar memakai status pencairan dari dashboard atau detail pengajuan.

## 5. Detail Mobile Screen Behavior (Tugas 4)

### 5.1 Interaksi dan navigasi per layar

| Layar | Kondisi awal dan aksi | Respons aplikasi dan perpindahan layar | API terkait |
| --- | --- | --- | --- |
| **S01 Login** | Form kosong. **Masuk** aktif setelah identifier dan password diisi. **Daftar** membuka S02. Aksi biometrik tampil untuk credential lokal yang masih tersedia. | Sukses membuka S05. Jika kontak belum lengkap, buka S04. Saat request berjalan, nonaktifkan aksi login. Jika salah, tampilkan “Email, nomor HP, atau password tidak sesuai.” Biometrik gagal atau dibatalkan mengembalikan fokus ke login password. | Password session dan biometric challenge/session |
| **S02 Data diri dan akun** | Nama, NIK, tanggal lahir, alamat, email, HP, password dan konfirmasi wajib. Validasi NIK 16 digit, tanggal lahir valid, format kontak, dan konfirmasi cocok. | **Lanjut** membuka S03 setelah valid. Kesalahan muncul di bawah field. Tombol kembali dari S03 memulihkan input dalam sesi layar. Validasi server registrasi yang terkait profil mengarahkan pengguna kembali ke field S02. | Validasi lokal kemudian registrasi pada S03 |
| **S03 Unggah foto dan KTP** | Kartu KTP dan foto diri memiliki aksi **Ambil Foto**, **Pilih dari Galeri**, dan **Ganti**. Tampilkan preview dan batas JPG/PNG 5 MB. | Jika kamera ditolak, galeri tetap tersedia. Saat upload, tampilkan progres atau indikator loading. Registrasi sukses membuka S04. Penggantian dokumen dari S05 membuka kembali beranda dengan status dalam review. Pada gagal, pertahankan preview dan tampilkan aksi coba lagi. | Registrasi atau penggantian dokumen |
| **S04 Verifikasi kontak** | Tampilkan email/HP tersamarkan dan status per kanal. **Verifikasi** aktif setelah kode diisi. **Kirim ulang** tersedia setelah cooldown. | Kanal sukses ditandai terverifikasi. Kode salah memberi pesan pada field. Kode kedaluwarsa mengarahkan ke **Kirim ulang**. Setelah dua kanal lengkap, **Lanjut ke login** membuka S01. Jika token onboarding kedaluwarsa, masuk ulang untuk melanjutkan proses. | Verifikasi OTP dan resend |
| **S05 Beranda** | Tampilkan skeleton saat memuat. Setelah respons, render kartu identitas, ringkasan kewajiban, tagihan, dan aksi sesuai tabel 5.2. | Saat refresh gagal, tampilkan pesan dan **Coba lagi**. Jika status lama masih tampil, tandai data belum diperbarui dan muat kelayakan kembali sebelum masuk ke form pengajuan. | Dashboard |
| **S06 Pengaturan biometrik** | Tampilkan status perangkat dan toggle. Saat mengaktifkan, minta autentikasi ulang dengan password dan jalankan prompt OS. | Status aktif tampil setelah credential berhasil dibuat. Prompt batal atau gagal mempertahankan status sebelumnya. Saat mematikan, cabut credential di server, hapus kunci lokal setelah sukses, dan tampilkan status nonaktif. | Password session, registrasi dan pencabutan credential |
| **S07 Form pinjaman** | Input rupiah dan opsi tenor 1–12 bulan. Normalisasi angka rupiah sebelum validasi. **Lanjut** aktif untuk nominal bulat positif hingga Rp12.000.000 dan tenor valid. | Nilai valid membuka S08. Jika nominal melebihi batas, tampilkan “Maksimal pengajuan Rp12.000.000.” Saat kembali dari S08, pulihkan nominal dan tenor. Jika kelayakan berubah, kembali ke S05 dengan alasan blokir. | Dashboard untuk kelayakan, validasi lokal sebelum review |
| **S08 Review dan konfirmasi** | Tampilkan nominal dan tenor yang dibawa dari S07. **Ubah** kembali ke S07. **Kirim pengajuan** mengirim sekali per percobaan logis. | Saat loading, nonaktifkan kedua tombol. HTTP 201 membuka S09. HTTP 422 mengarahkan ke S07 dengan pesan field. Konflik kelayakan memuat kembali dashboard. Jika hasil belum diketahui karena timeout, tampilkan “Status pengiriman belum diketahui” dan coba lagi memakai key serta payload yang sama. | Submit pengajuan |
| **S09 Status pengajuan** | Tampilkan nomor pengajuan, tanggal, nominal, tenor, hasil review dan status pencairan. Muat ulang saat layar dibuka atau ditarik untuk refresh. | Dalam proses dan menunggu pencairan menampilkan status tanpa aksi ajukan. Ditolak membuka jalur ajukan lagi jika eligible. Disetujui dan aktif membuka S10. Gagal memuat menampilkan **Coba lagi**. | Detail pengajuan, dashboard bila perlu cek ulang kelayakan |
| **S10 Detail tagihan** | Tampilkan kartu sisa kewajiban dan angsuran berurutan dengan periode, jatuh tempo, jumlah, sudah dibayar dan sisa. | Jika sedang menunggu pencairan, tampilkan “Jadwal tagihan belum tersedia.” Setelah aktif, badge angsuran mengikuti status server. Setelah lunas, tampilkan sisa Rp0 dan riwayat angsuran. Sediakan kembali ke beranda. | Detail angsuran dan status pinjaman |

### 5.2 State beranda dan prioritas aksi

Evaluasi dari atas ke bawah. Status kelayakan mengikuti respons backend. Ringkasan atau riwayat tetap dapat dibuka bila datanya tersedia.

| Kondisi | Pesan atau data yang tampil | Aksi utama |
| --- | --- | --- |
| Identitas perlu perbaikan | “Dokumen identitas perlu diperbarui.” Tampilkan dokumen yang perlu diganti. | **Perbaiki dokumen** → S03 |
| Identitas dalam review | “Dokumen identitas sedang diperiksa.” | Refresh status |
| Pengajuan dalam review | “Pengajuan Anda sedang diproses.” | **Lihat status** → S09 |
| Disetujui, pencairan belum selesai | “Pengajuan disetujui. Pencairan sedang diproses.” | **Lihat status** → S09 |
| Pinjaman aktif | Sisa kewajiban, nominal tagihan terdekat, dan jatuh tempo. | **Lihat tagihan** → S10 |
| Pengajuan ditolak dan eligible | “Pengajuan sebelumnya ditolak.” | **Ajukan pinjaman** → S07 |
| Pinjaman lunas dan eligible | “Pinjaman sebelumnya sudah lunas.” | **Ajukan pinjaman** → S07, dengan riwayat menuju S10 |
| Belum pernah mengajukan dan eligible | “Anda belum memiliki pinjaman.” | **Ajukan pinjaman** → S07 |

**Behavior:**
- Setiap layar yang mengambil data memiliki state loading, gagal, dan coba lagi. 
- Gunakan pesan pada field untuk kesalahan input dan status pada layar untuk hasil transaksi. 
- Saat sesi habis dan refresh gagal, arahkan ke login tanpa meneruskan pengajuan secara diam-diam.

**Kontrol data:**
- Gunakan TLS, enkripsi penyimpanan, hash password dengan algoritme khusus password, token singkat, dan rate limiting pada login, OTP dan unggah. 
- Batasi akses KTP berdasarkan peran, audit akses dokumen dan keputusan, serta pisahkan log teknis dari PII. 
- Perlu membuat kebijakan retensi foto dan dokumen mengikuti kebutuhan produk dan kepatuhan produk.

### 5.3 Wireframe low-fidelity — Beranda, Form Pinjaman, dan Review

![Wireframe S05 Beranda, S07 Form Pinjaman, dan S08 Review Pengajuan](mobile-wireframes.png)

Wireframe menunjukkan jalur nasabah dengan identitas terverifikasi dan tanpa pinjaman aktif. Dari **S05**, nasabah membuka pengajuan, mengisi contoh nominal Rp6.000.000 dan tenor 6 bulan di **S07**, lalu memeriksa kembali keduanya di **S08**. Aksi **Ubah** mengembalikan nasabah ke form dengan input yang sama. Pengiriman berhasil membuka **S09 Status Pengajuan**. Kondisi lain mengikuti spesifikasi pada Bagian 5.1 dan 5.2.

## 6. Skenario Verifikasi Utama

| Skenario | Expected result |
| --- | --- |
| Ajukan Rp12.000.000 untuk 12 bulan sebagai nasabah eligible | Pengajuan dibuat dan berstatus `UNDER_REVIEW`. |
| Ajukan Rp12.000.001 atau tenor 13 bulan | UI memberi validasi. API menolak dengan `422`. |
| Dua request bersamaan dari nasabah sama dengan key berbeda | Satu pengajuan tercatat, request lain menerima `409`. |
| Retry request yang sama setelah putus jaringan | API mengembalikan pengajuan yang sama. |
| Petugas menyetujui pengajuan | Status menjadi `APPROVED`, pinjaman menunggu pencairan, email dan SMS masuk antrean. Submit baru diblokir. |
| Provider SMS gagal sementara, email berhasil | Email tetap tercatat berhasil. SMS dicoba ulang sesuai kebijakan. Keputusan tetap disetujui. |
| Petugas menolak pengajuan | Status menjadi `REJECTED` dan nasabah eligible dapat mengajukan kembali. |
| Pencairan terkonfirmasi dan sebagian angsuran dibayar | Tagihan muncul sesuai jadwal. Pembayaran terkonfirmasi mengurangi sisa angsuran dan total sisa kewajiban. |
| Seluruh angsuran lunas | Pinjaman menjadi `PAID_OFF`, sisa kewajiban nol, dan akses pengajuan baru terbuka. |
| Pengguna mencoba membuka ID pinjaman nasabah lain | API mengembalikan `404` tanpa mengungkap data nasabah lain. |
