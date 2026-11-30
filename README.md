<div align="center">

  <!-- Logo Plogee -->
  <img src="public/images/logo.png" alt="Plogee Logo" width="220"/>

  # 🌱 Plogee

  ### Small Actions, Big Impact.

  **Gamified Environmental Action Platform**

  Selesaikan misi, kumpulkan XP, raih penghargaan,
  dan bangun kebiasaan peduli lingkungan bersama Plogee.

  ![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
  ![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
  ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
  ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

  ![Deployment](https://img.shields.io/badge/Deployment-Vercel-000000?style=flat-square&logo=vercel)
  ![Status](https://img.shields.io/badge/Status-Deployed-27834C?style=flat-square)
  ![Project](https://img.shields.io/badge/Project-Academic-81C784?style=flat-square)

  <br/>

  [![Live Demo](https://img.shields.io/badge/EXPLORE_PLOGEE-27834C?style=for-the-badge&logo=googlechrome&logoColor=white)](https://project-akhir-pawl.vercel.app/)
  [![GitHub](https://img.shields.io/badge/SOURCE_CODE-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/rayhanarzet/Project-Akhir-PAWL)

  <br/>

  <a href="#about">About</a> •
  <a href="#features">Features</a> •
  <a href="#workflow">Workflow</a> •
  <a href="#tech-stack">Tech Stack</a> •
  <a href="#installation">Installation</a> •
  <a href="#team">Team</a>

  <br/><br/>

  <sub>
    Final Project — Pemrograman Aplikasi Web Lanjut
    <br/>
    Fakultas Ilmu Komputer · Universitas Brawijaya · 2026
  </sub>

</div>

---

<a id="about"></a>

## 🌍 About Plogee

**Plogee** merupakan platform berbasis web yang mengajak
masyarakat melakukan aktivitas peduli lingkungan melalui
berbagai misi dengan pendekatan gamifikasi.

Pengguna dapat memilih misi, melakukan aktivitas ramah
lingkungan, dan mengunggah foto sebagai bukti penyelesaian.
Setiap misi yang berhasil diverifikasi memberikan penghargaan
berupa XP dan mendukung perkembangan pencapaian pengguna.

Plogee dikembangkan untuk mendorong terbentuknya kebiasaan
peduli lingkungan melalui aktivitas sederhana yang menarik,
interaktif, dan mudah diakses.

> Small actions today, a greener tomorrow.

### 🌐 Live Application

Plogee telah di-deploy dan dapat diakses melalui:

**[https://project-akhir-pawl.vercel.app/](https://project-akhir-pawl.vercel.app/)**

---

<a id="features"></a>

## ✨ Key Features

<table>
  <tr>
    <td align="center" width="33%">
      <h2>🌱</h2>
      <strong>Eco Missions</strong>
      <br/><br/>
      Ikuti berbagai misi peduli lingkungan.
    </td>
    <td align="center" width="33%">
      <h2>📸</h2>
      <strong>Photo Evidence</strong>
      <br/><br/>
      Unggah bukti penyelesaian aktivitas.
    </td>
    <td align="center" width="33%">
      <h2>⚡</h2>
      <strong>Experience Points</strong>
      <br/><br/>
      Kumpulkan XP dari misi yang disetujui.
    </td>
  </tr>
  <tr>
    <td align="center">
      <h2>🏅</h2>
      <strong>Achievement Badges</strong>
      <br/><br/>
      Raih penghargaan atas pencapaian.
    </td>
    <td align="center">
      <h2>🏆</h2>
      <strong>Leaderboard</strong>
      <br/><br/>
      Lihat peringkat dan pencapaian pengguna.
    </td>
    <td align="center">
      <h2>🛡️</h2>
      <strong>Admin Verification</strong>
      <br/><br/>
      Verifikasi bukti aktivitas pengguna.
    </td>
  </tr>
</table>

### User Roles

| 🙋 Participant | 🛠️ Administrator |
| :--- | :--- |
| Registrasi dan login | Dashboard administrator |
| Dashboard pengguna | Manajemen misi |
| Melihat dan mengikuti misi | Manajemen pengguna |
| Mengunggah bukti aktivitas | Review bukti misi |
| Melihat XP dan level | Persetujuan atau penolakan bukti |
| Leaderboard dan badge | Riwayat pengajuan |

---

<a id="workflow"></a>

## 🔄 How Plogee Works

```mermaid
flowchart TD
    A["Registrasi / Login"] --> B["Pilih Misi"]
    B --> C["Lakukan Aktivitas Lingkungan"]
    C --> D["Unggah Foto Bukti"]
    D --> E{"Verifikasi Admin"}
    E -->|Disetujui| F["Dapatkan XP"]
    E -->|Ditolak| G["Pengajuan Ditolak"]
    F --> H["Level, Badge & Leaderboard"]

    classDef primary fill:#27834C,color:#FFFFFF,stroke:#27834C
    classDef secondary fill:#E8F5E9,color:#205C35,stroke:#81C784
    classDef decision fill:#FFF4D6,color:#805500,stroke:#F4B942
    classDef rejected fill:#FDECEC,color:#991B1B,stroke:#EF4444

    class A,F,H primary
    class B,C,D secondary
    class E decision
    class G rejected
```

### 🎮 Gamification System

| Elemen | Deskripsi |
| :--- | :--- |
| ⚡ **XP** | Poin yang diperoleh setelah misi disetujui. |
| 📈 **Level** | Perkembangan pengguna berdasarkan akumulasi XP. |
| 🏅 **Badge** | Penghargaan atas pencapaian tertentu. |
| 🏆 **Leaderboard** | Peringkat pengguna berdasarkan pencapaian. |

<div align="center">

  **TAKE ACTION → EARN XP → LEVEL UP → MAKE AN IMPACT**

</div>

---

<a id="tech-stack"></a>

## 🛠️ Technology Stack

<div align="center">

  <img src="https://skillicons.dev/icons?i=laravel,php,mysql,tailwind,js,vite,git,github,docker,vercel&perline=10" alt="Technology Stack"/>

</div>

<br/>

| Layer | Technology |
| :--- | :--- |
| Backend | Laravel, PHP |
| Frontend | Blade, Tailwind CSS, JavaScript |
| Database | MySQL |
| Build Tool | Vite |
| Database Hosting | Filess.io |
| Deployment | Docker, Vercel |
| Version Control | Git & GitHub |

---

## 📁 Project Structure

```text
Project-Akhir-PAWL/
├── app/          # Application logic
├── config/       # System configuration
├── database/     # Migration and seeder
├── public/       # Public assets
├── resources/    # Views, CSS and JavaScript
├── routes/       # Application routes
├── storage/      # File storage and logs
├── tests/        # Application testing
├── .env.example  # Environment template
├── composer.json # PHP dependencies
├── package.json  # Frontend dependencies
└── README.md     # Project documentation
```

---

<a id="installation"></a>

## 🚀 Getting Started

### Prerequisites

- PHP 8.2 atau versi yang sesuai dengan `composer.json`
- Composer
- Node.js & npm
- MySQL
- Git

### Installation

<details open>
<summary><strong>1. Clone Repository</strong></summary>

<br/>

```bash
git clone https://github.com/rayhanarzet/Project-Akhir-PAWL.git
cd Project-Akhir-PAWL
```

</details>

<details>
<summary><strong>2. Install Dependencies</strong></summary>

<br/>

```bash
composer install
npm install
```

</details>

<details>
<summary><strong>3. Environment Configuration</strong></summary>

<br/>

Windows Command Prompt:

```cmd
copy .env.example .env
```

Linux, macOS, atau Git Bash:

```bash
cp .env.example .env
```

Generate application key:

```bash
php artisan key:generate
```

Buat database MySQL bernama `plogee`, kemudian
sesuaikan konfigurasi database pada file `.env`.

```env
APP_NAME=Plogee
APP_ENV=local
APP_DEBUG=true

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=plogee
DB_USERNAME=root
DB_PASSWORD=
```

</details>

<details>
<summary><strong>4. Database Migration</strong></summary>

<br/>

```bash
php artisan migrate
php artisan db:seed
```

Jika menggunakan public disk untuk penyimpanan foto:

```bash
php artisan storage:link
```

</details>

<details open>
<summary><strong>5. Run Application</strong></summary>

<br/>

Jalankan backend:

```bash
php artisan serve
```

Jalankan frontend pada terminal terpisah:

```bash
npm run dev
```

Akses aplikasi melalui `http://localhost:8000`.

</details>

---

## ☁️ Deployment

Plogee telah di-deploy menggunakan Vercel dengan
basis data MySQL cloud melalui Filess.io.

```mermaid
flowchart LR
    A["GitHub"] --> B["Vercel"]
    B --> C["Laravel Application"]
    C <--> D[("MySQL - Filess.io")]
    E["User"] <--> C

    classDef primary fill:#27834C,color:#FFFFFF,stroke:#27834C
    classDef secondary fill:#E8F5E9,color:#205C35,stroke:#81C784

    class B,C primary
    class A,D,E secondary
```

<div align="center">

  [![Visit Plogee](https://img.shields.io/badge/VISIT_LIVE_APPLICATION-27834C?style=for-the-badge&logo=vercel&logoColor=white)](https://project-akhir-pawl.vercel.app/)

</div>

> [!IMPORTANT]
> Jangan memasukkan kredensial database, APP_KEY,
> maupun password administrator ke repository.
> Gunakan environment variables untuk konfigurasi production.

---

<a id="team"></a>

## 👥 Development Team

<div align="center">

  **Plogee Development Team**

  Pemrograman Aplikasi Web Lanjut

  Fakultas Ilmu Komputer — Universitas Brawijaya

  <a href="https://github.com/rayhanarzet/Project-Akhir-PAWL/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=rayhanarzet/Project-Akhir-PAWL" alt="Contributors"/>
  </a>

  <br/><br/>

  [View All Contributors](https://github.com/rayhanarzet/Project-Akhir-PAWL/graphs/contributors)

  ![Contributors](https://img.shields.io/github/contributors/rayhanarzet/Project-Akhir-PAWL?style=flat-square&color=27834C)
  ![Last Commit](https://img.shields.io/github/last-commit/rayhanarzet/Project-Akhir-PAWL?style=flat-square&color=27834C)
  ![Repo Size](https://img.shields.io/github/repo-size/rayhanarzet/Project-Akhir-PAWL?style=flat-square&color=27834C)

</div>

---

<div align="center">

  <img src="./docs/assets/plogee-logo.png" alt="Plogee" width="100"/>

  ### 🌱 Small Actions, Big Impact.

  **Play. Act. Impact.**

  Every mission is a step toward a greener future.

  [Website](https://project-akhir-pawl.vercel.app/) •
  [GitHub](https://github.com/rayhanarzet/Project-Akhir-PAWL)

  <sub>
    Made for a greener future 💚
    <br/>
    Universitas Brawijaya · 2026
  </sub>

</div>

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:27834C,100:81C784&height=100&section=footer)
