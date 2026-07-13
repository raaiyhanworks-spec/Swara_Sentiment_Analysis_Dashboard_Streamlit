## 📑 Data Dictionary

Dataset yang telah melalui proses refinement terdiri dari beberapa atribut utama yang digunakan sebagai dasar dalam proses analisis sentimen dan pengembangan dashboard analitik.

| No | Nama Kolom | Tipe Data | Deskripsi |
|:--:|------------|-----------|-----------|
| 1 | `feedback_id` | Integer | ID unik untuk setiap feedback peserta. |
| 2 | `participant_id` | Integer | ID unik peserta sebagai identitas anonim. |
| 3 | `internship_company` | String | Nama perusahaan atau instansi tempat peserta melaksanakan program magang. |
| 4 | `source` | String | Sumber atau media pengumpulan feedback, seperti Survey, LMS, WhatsApp, Mentor, dan Helpdesk. |
| 5 | `submission_date` | Date | Tanggal ketika feedback dikirimkan oleh peserta. |
| 6 | `week_number` | Integer | Minggu pelaksanaan program saat feedback diberikan. |
| 7 | `feedback_text` | Text | Isi feedback asli yang diberikan oleh peserta. |
| 8 | `feedback_category` | String | Kategori utama feedback berdasarkan topik pembahasan, seperti Technical Issues, Mentoring, Networking, Assignment, dan Career Development. |
| 9 | `rating` | Integer | Tingkat kepuasan peserta terhadap program dengan skala 1–5. |
| 10 | `attendance_rate` | Float | Persentase kehadiran peserta selama mengikuti program magang. |
| 11 | `program_batch` | String | Batch atau periode pelaksanaan program magang. |
| 12 | `response_time_hours` | Float | Lama waktu respons atau penyelesaian terhadap permasalahan peserta (dalam jam). |
| 13 | `issue_status` | String | Status penyelesaian permasalahan, seperti **Open**, **In Progress**, atau **Resolved**. |
