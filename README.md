# RAG Literasi Keuangan

<!-- Tambahkan screenshot/GIF demo di sini setelah tersedia. -->

## Alur sistem

```text
Dokumen
   ↓
Ekstraksi teks → Pembersihan → Chunking → Embedding
                                           ↓
Pertanyaan → Embedding pertanyaan → FAISS / BM25
                                           ↓
                                  Hybrid retrieval
                                           ↓
                                      Re-ranking
                                           ↓
                             Konteks + sumber dokumen
                                           ↓
                               Gemini menghasilkan jawaban
```

## Teknologi

| Area | Teknologi |
| --- | --- |
| Bahasa dan eksplorasi | Python, Jupyter Notebook |
| Vector search | FAISS (`faiss-cpu`) |
| Embedding | Sentence Transformers atau Google Gemini Embeddings, tergantung notebook |
| Keyword/hybrid retrieval | BM25, LangChain Community |
| Re-ranking | Sentence Transformers CrossEncoder |
| Generasi jawaban | Google Gemini API |
| Ekstraksi dokumen | PyMuPDF, python-docx, pandas, openpyxl |

## Struktur repository

```text
.
├── knowledge_base/          # Dokumen sumber; pastikan hak distribusinya
├── knowledge_base_md/       # Teks Markdown hasil ekstraksi
├── notebook/
│   ├── 1_rag_ingestion.ipynb
│   ├── 2_rag_retrieval.ipynb
│   ├── 3_rag_main.ipynb
│   └── 3_rag_main 2.ipynb
├── vector_store_index/      # Artefak lokal; dibuat saat ingestion
├── requirements.txt
└── .env.example
```

### Notebook

| Notebook | Tujuan |
| --- | --- |
| `1_rag_ingestion.ipynb` | Membaca dan membersihkan dokumen, membuat chunk, embedding, serta index FAISS dan metadata chunk. |
| `2_rag_retrieval.ipynb` | Memuat index hasil ingestion dan menguji semantic search, BM25, hybrid search, serta re-ranking. |
| `3_rag_main.ipynb` | Contoh alur RAG yang memakai index dari ingestion untuk retrieval lalu menjawab dengan Gemini. |
| `3_rag_main 2.ipynb` | Eksperimen end-to-end terpisah yang membangun embedding Gemini, index dan chunk sendiri dari dokumen knowledge base. |

> Notebook merupakan eksperimen yang berkembang dan tidak semuanya menggunakan konfigurasi dokumen/model yang sama. Ikuti alur notebook yang sesuai dan periksa nama folder sumber yang digunakan sebelum menjalankan.

## Menjalankan project

### 1. Persiapan environment

Disarankan menggunakan Python 3.10 atau lebih baru. Clone repository, masuk ke foldernya, lalu buat virtual environment:

```bash
git clone https://github.com/alfendakbar/RAG_literakeu.git
cd RAG_literakeu
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Ganti URL contoh dengan URL repository Anda. Di Windows PowerShell, pembuatan dan aktivasi environment dapat dilakukan dengan:

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

Pilih `.venv` sebagai Python interpreter dan kernel Jupyter di VS Code.

### 2. Konfigurasi Gemini

Notebook yang memanggil Gemini memerlukan API key.

1. Salin `.env.example` sebagai `.env` di direktori utama.
2. Isi key milik Anda:

   ```dotenv
   GEMINI_API_KEY=isi_api_key_anda
   ```

3. Jangan pernah commit atau membagikan `.env`. File tersebut dikecualikan oleh `.gitignore`.

### 3. Jalankan pipeline ingestion dan retrieval

1. Buka `notebook/1_rag_ingestion.ipynb` dan jalankan sel secara berurutan. Notebook membaca dokumen dari `knowledge_base/` dan membuat artefak di `vector_store_index/`.
2. Buka `notebook/2_rag_retrieval.ipynb` untuk memuat artefak tersebut dan menjalankan eksperimen pencarian.
3. Untuk pipeline jawaban end-to-end yang memakai index tersebut, siapkan API key lalu jalankan `notebook/3_rag_main.ipynb`.

`notebook/3_rag_main 2.ipynb` adalah eksperimen mandiri terpisah. Jalankan sel dari atas secara berurutan; notebook ini melakukan embedding menggunakan Gemini dan membangun index serta `chunk.json` di `vector_store_index/`. Sel pemanggilan fungsi jawaban juga memerlukan variabel model generasi `MODEL_JAWAB` yang sesuai.