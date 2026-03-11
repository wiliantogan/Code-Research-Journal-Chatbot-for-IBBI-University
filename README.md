diff --git a/README.md b/README.md
index 216dfa662981e564b46c9ceb9d03023fa9a917fb..7f2a550ad9c60558f61ea2adcdaef0fb73933c29 100644
--- a/README.md
+++ b/README.md
@@ -1,2 +1,42 @@
-# a428-cicd-labs
-Repository untuk Kelas Belajar Implementasi CI/CD
+# Intelligent Smart Campus Chatbot (NLP + RAG)

- +Repository ini berisi prototipe aplikasi chatbot untuk layanan informasi akademik terpadu, sesuai tema penelitian:
- +> **"PENGEMBANGAN INTELLIGENT SMART CAMPUS CHATBOT BERBASIS NATURAL LANGUAGE PROCESSING DAN RETRIEVAL-AUGMENTED GENERATION UNTUK LAYANAN INFORMASI AKADEMIK TERPADU"**
- +## Fitur utama
- +- **Intent Classification (NLP):** menggunakan `TF-IDF + LinearSVC` untuk mendeteksi maksud pertanyaan pengguna.
  +- **Retrieval-Augmented Generation (RAG sederhana):** melakukan pencarian dokumen akademik relevan dari knowledge base menggunakan cosine similarity.
  +- **Web Chat UI:** antarmuka berbasis Flask + HTML/CSS/JS.
- +## Struktur data/dataset
- +- `data/intents_dataset.json`
- Dataset intent untuk pelatihan klasifikasi intent chatbot (tag, pola pertanyaan, dan respons).
  +- `data/knowledge_base.json`
- Dataset knowledge base akademik untuk proses retrieval (judul, konten, sumber).
- +Dataset ini bisa dipakai sebagai **baseline** untuk eksperimen penelitian dan dapat dikembangkan dengan:
- +- menambah variasi utterance per intent,
  +- menambah dokumen kebijakan akademik asli dari kampus,
  +- melakukan evaluasi akurasi intent dan relevansi retrieval.
- +## Cara menjalankan
- +`bash
+python -m venv .venv
+source .venv/bin/activate
+pip install -r requirements.txt
+python app.py
+`
- +Akses aplikasi di: `http://localhost:5000`
- +## Contoh pertanyaan uji
- +- "Kapan jadwal isi KRS online?"
  +- "Berapa minimal kehadiran supaya bisa ikut UAS?"
  +- "Bagaimana cara mengurus surat aktif kuliah?"
  +- "Saya lupa password wifi kampus"
