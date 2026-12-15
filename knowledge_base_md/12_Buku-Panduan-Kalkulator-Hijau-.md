2 Oktober 2024

Bank Indonesia
Kemenko Marves
Pengarah
Juda Agung
Solikin M. Juhro
Nani Hendiarti
Koordinator
Irman Robinson
Kus Prisetiahadi
Penyusun Buku
Satwika Lulu
Heru Rahadyan
Arnita Rishanty
Ratna Oktriyani
Rizki Fitrama
Vidi Adyatma Nugraha
A. M. Raihan Rasyidi
Friska Zehan Phalupy
Charvin Lim
Luthfiana Rahma
Ilham
Devita Safitri Nur Akbar
Rita Octafiani
Iswiati Utamiputeri
Wahid Setiadi
Pengembang
Aplikasi
Is Indratno
Oktavianus Sinaga
Muhammad Alfan Dharma
Nohan Bhadrika
Maritza Syavira
Ahmad S. Randiko
Hans Juno Panjaitan
Rr. Ajeng Sofiana
Adjie Dwi Nugroho
Ilham Hadi Bagio
Kami mengucapkan terima kasih atas dukungan dalam penyusunan Buku Panduan Aplikasi Kalkulator Hijau khususnya dalam perumusan metodologi dan penetapan faktor emisi kepada:
Kementerian Lingkungan Hidup dan Kehutanan, Kementerian Energi dan Sumber Daya Mineral, Tim Panel Metodologi Gas Rumah Kaca Nasional.
Kami turut mengucapkan terima kasih atas dukungan dalam rangkaian diskusi dan/atau piloting Aplikasi Kalkulator Hijau kepada:
Otoritas Jasa Keuangan, Kementerian Keuangan, Ikatan Akuntan Indonesia, Institut Akuntan Publik Indonesia, Inisiatif Keuangan Berkelanjutan Indonesia, Perbanas, Himbara, Asbanda, Asbisindo, Perbina, Kadin, HIPMI, Gaikindo, Aprisindo, GAPKI, PHRI, APEKSI, World Wildlife Fund, Indonesia Research Institute for Decarbonization, Pertamina, Bank Mandiri, BCA, Maybank, Garuda Indonesia, Pupuk Indonesia, United Tractors, dan pihak lainnya.
Masukan dapat disampaikan melalui surat elektronik (e-mail) kepada:
bicara@bi.go.id atau hubungi BICARA 131.
Publikasi ini tersedia di website BI (www.bi.go.id).
Jakarta, Oktober 2024
©Bank Indonesia 2024. Hak cipta dilindungi.

Penafian
Disclaimer
1.
Kalkulator Hijau merupakan living tools yang akan dilakukan pembaharuan secara berkala. Kalkulator Hijau dalam buku ini merupakan aplikasi yang dikembangkan untuk tahap awal (versi 1.0) yang hanya mencakup panduan penghitungan emisi karbon yang berasal dari pemakaian bahan bakar dan energi listrik. Ke depannya, ruang lingkup pengembangan Kalkulator Hijau akan terus diperluas secara bertahap agar sejalan dengan perkembangan global.
2.
Kalkulator Hijau dapat digunakan secara voluntary oleh perbankan dan pelaku usaha dengan aktivitas penghasil emisi karbon yang masuk dalam cakupan Kalkulator Hijau.
3.
Untuk perusahaan yang memiliki aktivitas penghasil emisi karbon di luar cakupan Kalkulator Hijau dan perusahaan yang terkena kewajiban penghitungan emisi karbon secara khusus (antara lain, terkait perdagangan karbon), maka perusahaan tersebut dapat menghitung emisi karbon dengan metode lain.

Tim Pengembang
.............................................................................. ii Penafian .............................................................................................. iii Daftar Isi ................................................................................................. iv Daftar Gambar........................................................................................ viii 1.2. Risiko Iklim dan Dampaknya terhadap Ekonomi

1.3 Mandat Bank Indonesia dalam Keuangan

2.2 Kebutuhan Pendanaan untuk Transisi Menuju

Daftar Isi

3.4 Peran Penting Penghitungan Data Emisi Melalui

4.1 Standar Kuantifikasi Emisi: GHG Protocol dan

Boks 3 Pembedaan Pendekatan Kuantifikasi Emisi GRK

4.2. Standar Kuantifikasi Emisi: Peraturan Menteri LHK

4.3.3 Pemilihan atau Pengembangan Model

4.3.5 Alternatif Penentuan Faktor Emisi Kendaraan

5.2.4 Modul Penghitungan Sumber Pengurang

Gambar 3 Perkiraan Kerugian Jangka Pendek

Gambar 4 Perkiraan Kerugian Jangka Panjang Akibat

Gambar 5 Risiko Perubahan Iklim: Risiko Fisik dan Risiko

Gambar 6 Transmisi Risiko Perubahan Iklim terhadap

Gambar 7
Gambar 9 Dukungan Penerapan Standar Pengungkapan

Gambar 11 Peran Kalkulator Hijau dalam Transisi Menuju

Daftar Gambar

Gambar 12 Cakupan Kuantifikasi Emisi GRK berdasarkan

Gambar 19 Fungsi Input Nama Perusahaan dan Periode

Gambar 20 Fungsi Penghitungan Sumber Penambah

Gambar 21 Fungsi Scope 1b Emisi Bahan Bakar

Gambar 22 Fungsi Scope 1b Emisi Bahan Bakar

Gambar 24 Fungsi Penghitungan Sumber Carbon Offset dari

Pasar Karbon, Obligasi Hijau, dan Aktivitas Lainnya... 72
Gambar 25 Fungsi Penghitungan Sumber Pengurang Emisi

Gambar 26 Fungsi Penghitungan Sumber Pengurang Emisi

Tabel 1 Prakiraan Kebutuhan Pembiayaan Guna Pencapaian

Tabel 7 Contoh Konversi Faktor Emisi RON90 (Pertalite)

Daftar Tabel

Tingginya emisi Gas Rumah Kaca (GRK) pasca revolusi industri telah mendorong kenaikan suhu permukaan bumi dan mengubah iklim global menjadi lebih ekstrem. Perubahan suhu dan iklim tersebut pada gilirannya berdampak pada berbagai aspek dalam kehidupan manusia, termasuk proses produksi, sehingga merubah tatanan perekonomian dan sistem keuangan secara global, termasuk Indonesia. Sebagai negara kepulauan terbesar di dunia, Indonesia merupakan negara dengan eksposur risiko yang tergolong tinggi terhadap perubahan iklim. Kerugian akibat cuaca ekstrem diprakirakan telah mencapai lebih dari Rp100 Triliun per tahun dan terus meningkat hingga mencapai 40% dari Produk Domestik Bruto (PDB) Indonesia pada 2050. Namun demikian, potensi kerugian Indonesia diprakirakan dapat ditekan dari 40% menjadi 4% terhadap PDB apabila target Paris Agreement dapat tercapai.
Untuk mencapai target Paris Agreement tersebut, Indonesia memerlukan investasi berkelanjutan sebesar US$281 miliar sampai dengan tahun 2030, dengan sumber pembiayaan dari sektor publik diprakirakan hanya dapat memenuhi sekitar 34% dari total kebutuhan.
Dalam hal ini, dukungan pembiayaan dari sektor non-publik, terutama Ringkasan Eksekutif sektor keuangan/perbankan, memiliki peran yang sangat signifikan dalam mendorong pembiayaan berkelanjutan.
Namun demikian, bank juga merupakan penyumbang emisi karbon terbesar. Hal ini karena sesuai standar global, bank perlu mengakui secara proporsional emisi dari debitur atau proyek yang dibiayai sebagai emisi bank. Penurunan emisi bank, khususnya emisi dari pembiayaan yang diberikan, merupakan kunci keberhasilan penurunan emisi nasional. Oleh karena itu, bank perlu terus meningkatkan porsi pembiayaan rendah emisi dari total portofolio pembiayaannya. Dalam rangka menurunkan emisinya, bank diprakirakan akan lebih selektif dalam memberikan kredit antara lain dengan melakukan asesmen keberlanjutan dari debitur atau proyek yang akan dibiayai.
Secara global, untuk membantu menyelaraskan pembiayaan dan investasi dengan kebijakan transisi perubahan iklim, Financial Stability Board (FSB) membentuk Task Force on Climate-Related Financial Disclosure (TCFD) guna menyusun rekomendasi kerangka kerja pengungkapan keberlanjutan, yang antara lain memuat pengungkapan target dan realisasi penurunan emisi perusahaan.
Lebih lanjut, International Sustainability Standards Board (ISSB) telah memublikasikan International Financial Reporting Standards (IFRS) S1 dan S2 yang berisi standar pengungkapan keberlanjutan yang bersifat global. Sejalan dengan itu, Ikatan Akuntan Indonesia (IAI) telah membentuk Dewan Standar Keberlanjutan (DSK) yang beranggotakan perwakilan industri dan regulator guna mempersiapkan adopsi standar tersebut di Indonesia.
Namun demikian, mayoritas perusahaan di Indonesia masih belum memiliki kapabilitas dalam menguantifikasi emisi dalam rangka memenuhi standar pengungkapan keberlanjutan. Oleh karena itu, Bank Indonesia berkolaborasi dengan Kementerian Koordinator Bidang Kemaritiman dan Investasi (Kemenko Marves) menyusun suatu alat penghitungan emisi karbon perusahaan yang dinamakan Kalkulator Hijau. Kalkulator Hijau merupakan alat penghitung emisi berbasis mobile yang dapat digunakan secara voluntary dan tanpa biaya, dilengkapi dengan buku panduan dan kertas kerja.
Kehadiran Kalkulator Hijau penting untuk mengukur tingkat kehijauan aktivitas usaha dan tingkat keberhasilan pelaku usaha dalam upaya transisi menuju ekonomi berkelanjutan. Kalkulator Hijau telah menggunakan standar faktor emisi nasional (tier 2), sehingga hasil penghitungan menjadi lebih akurat sesuai dengan karakteristik Indonesia. Dengan demikian, Kalkulator Hijau dapat menjadi referensi nasional yang kredibel bagi seluruh agen ekonomi dalam menghitung emisi gas rumah kaca. Pemanfaatan Kalkulator Hijau sejalan dengan upaya nasional dalam melakukan transisi menuju ekonomi hijau dan melengkapi berbagai infrastruktur yang ada saat ini seperti taksonomi keberlanjutan, dan ke depannya yaitu standard disclosure laporan keuangan dan transition plan. Dengan demikian, Kalkulator Hijau dapat mendukung akselerasi ekosistem keuangan hijau.
Kalkulator Hijau merupakan living tools yang pada tahap awal (versi 1.0) hanya mencakup panduan penghitungan emisi karbon yang berasal dari pemakaian bahan bakar dan energi listrik. Kedepannya, ruang lingkup akan terus diperluas mencakup seluruh aktivitas penghasil emisi, sejalan dengan perkembangan global.

1.1 Perubahan Iklim
Kenaikan emisi Gas Rumah Kaca (GRK) telah mendorong peningkatan suhu permukaan bumi. Pemakaian mesin berbahan bakar fosil sejak revolusi industri pada abad ke-19 mendorong kenaikan emisi GRK, di mana hal ini mendorong peningkatan suhu permukaan bumi secara gradual. Kondisi ini terus terjadi hingga saat ini, dan berdampak pada terjadinya perubahan iklim serta meningkatnya frekuensi dan intensitas cuaca ekstrem sehingga menyebabkan frekuensi terjadinya bencana banjir, longsor, disrupsi logistik, gagal panen dan lainnya. Berbagai bencana ini memiliki dampak yang signifikan bagi perekonomian (NGFS, 2020). Laporan Intergovernmental Panel on Climate Change (IPCC) juga menunjukkan bahwa kenaikan suhu permukaan bumi sebesar 2,0 OC dibandingkan kondisi sebelum revolusi industri dapat menimbulkan kerugian yang sangat besar. Lebih lanjut, keberhasilan dalam mengurangi kenaikan suhu permukaan bumi sebesar 0,5 OC, menjadi di bawah 1,5 OC, dapat mengurangi kerugian ekonomi secara signifikan (IPCC, 2018).
Mayoritas negara telah menyepakati Paris Agreement untuk menahan laju kenaikan suhu permukaan bumi di bawah 2,0 OC, Pendahuluan dengan upaya optimal untuk mencapai 1,5 OC. Indonesia telah meratifikasi Paris Agreement melalui UU No.16/2016 dengan komitmen untuk menurunkan emisi GRK sebesar 31,89% (tanpa syarat) atau 43,20% (dengan bantuan internasional), serta mencapai netral karbon pada 2060 (Indonesia Enhanced Nationally Determined Contribution/Indonesia ENDC) (UNFCCC, 2022). Indonesia juga menerbitkan Peraturan Presiden No. 98 Tahun 2021 mengenai Penyelenggaraan Nilai Ekonomi Karbon untuk Pencapaian Target Kontribusi yang Ditetapkan Secara Nasional dan Pengendalian Emisi Gas Rumah Kaca dalam Pembangunan Nasional yang menginisiasi penetapan pajak karbon di Indonesia dan menjadi landasan inisiatif lainnya dalam mendukung pencapaian Nationally Determined Contribution (NDC).
Gambar 1 Perkembangan Emisi
Karbon Global
Sumber: Global Carbon Project, ourworldindata.org/co2-emissions *CC-BY.
Gambar 2 Perkembangan Suhu
Permukaan Bumi
Sumber: NASA (2021).
1.2 Risiko Iklim dan Dampaknya terhadap Ekonomi
dan Keuangan
Indonesia rentan terekspos risiko perubahan iklim. Sebagai negara kepulauan dengan mayoritas penduduk memiliki mata pencaharian di bidang maritim dan agraris serta puluhan juta penduduk tinggal di pesisir pantai, Indonesia sangat rentan terekspos risiko perubahan iklim. Gelombang tinggi dan badai di laut berpotensi mengganggu hasil tangkap nelayan serta logistik antarpulau. Sementara itu, cuaca ekstrem berpotensi mengganggu hasil panen para petani, bencana banjir, longsor serta disrupsi logistik. Di sisi lain, kenaikan permukaan laut berpotensi menyebabkan jutaan penduduk pesisir kehilangan tempat tinggal.
Kerugian Indonesia akibat perubahan iklim diestimasi telah mencapai lebih dari Rp100 Triliun per tahun (Bappenas, 2021) dan diprakirakan akan terus meningkat hingga mencapai 40% dari PDB pada 2050, lebih tinggi dari rata-rata global yang berada pada kisaran 18% dari PDB. Namun demikian, apabila target Paris Agreement tercapai, kerugian akibat perubahan iklim diprakirakan dapat ditekan dari 40% menjadi 4% dari PDB Indonesia (Swiss Re Institute, 2021).

Gambar 3 Perkiraan Kerugian Jangka
Pendek pada Ekonomi Indonesia
Sumber: Kebijakan Pembangunan
Berketahanan Iklim, Bappenas (2021).
Gambar 4 Perkiraan Kerugian Jangka
Panjang Akibat Kenaikan Suhu pada
Ekonomi Indonesia
Sumber: The economics of climate change, Swiss Re Institute (2021).
Perubahan iklim dapat memengaruhi perekonomian melalui risiko fisik dan risiko transisi. Perubahan iklim dapat menimbulkan risiko fisik yang menyebabkan gangguan pada aktivitas produksi dan distribusi. Gangguan ini timbul akibat cuaca ekstrem seperti banjir, badai, gelombang tinggi, kekeringan, dan fenomena ekstrem lainnya.
Selain itu, perubahan iklim juga dapat menimbulkan kerugian materiil berupa kerusakan infrastruktur, bangunan, dan berbagai peralatan pendukung aktivitas ekonomi lainnya sehingga dapat mengganggu produktivitas pertanian, ketersediaan air, sumber daya listrik, transportasi, hingga kerusakan sumber daya pariwisata dan pesisir.
Selain itu, perubahan iklim juga dapat menimbulkan risiko transisi.
Seiring dengan pergeseran preferensi investor dan konsumen yang semakin menginginkan produk ramah lingkungan, serta semakin ketatnya kebijakan global terkait perubahan iklim, perbankan dan pelaku usaha berpotensi mengalami perubahan struktur permintaan pasar (termasuk sektor keuangan global dan pasar ekspor global) yang dapat berdampak pada nilai aset dan kualitas kredit (Dafermos, Nikolaidi, dan Galanis, 2017). Untuk itu, diperlukan upaya bersama-sama antara pelaku usaha, perbankan, konsumen serta pembuat kebijakan agar transisi menuju ekonomi hijau dapat terselenggara secara berkeadilan (orderly, just, dan affordable transition).

Gambar 5 Risiko Perubahan Iklim: Risiko Fisik dan Risiko Transisi

Risiko perubahan iklim dapat berdampak pada stabilitas sistem keuangan melalui transmisi risiko fisik maupun risiko transisi.
Pergeseran struktur ekonomi akibat perubahan iklim berdampak pada kinerja usaha dari korporasi dan rumah tangga, baik melalui penurunan produksi, proses distribusi, termasuk perusakan aset
Gambar 6 Transmisi Risiko Perubahan Iklim terhadap Stabilitas Moneter
dan Sistem Keuangan produktif sehingga menjadi aset yang terbengkalai (stranded asset). Berbagai hal tersebut dapat terjadi akibat risiko fisik maupun perubahan preferensi konsumen dan regulasi yang terkait dengan risiko transisi. Pada akhirnya, penurunan kinerja usaha tersebut akan mempengaruhi terhadap kemampuan membayar (repayment capacity) korporasi dan rumah tangga atas kredit/pinjaman yang diterima sehingga berdampak langsung terhadap kinerja dan kualitas kredit/pembiayaan sektor keuangan. Pada gilirannya, berbagai risiko fisik dan transisi akibat perubahan iklim ditransimisikan kepada peningkatan risiko stabilitas moneter dan stabilitas sistem keuangan
(NGFS, 2020).
1.3 Mandat Bank Indonesia dalam Keuangan
Berkelanjutan
Sehubungan dengan meningkatnya risiko iklim terhadap perekonomian dan sektor keuangan, Undang-Undang Pengembangan dan Penguatan Sektor Keuangan (UU PPSK) pasal 35B menegaskan kewenangan Bank Indonesia untuk mengatur dan mengembangkan Keuangan Berkelanjutan. Dalam rangka pengembangan Keuangan Berkelanjutan, UU PPSK memberikan mandat kepada Kementerian Keuangan (Kemenkeu), Otoritas Jasa Keuangan (OJK), dan Bank Indonesia untuk melakukan: (i) koordinasi dalam menyusun dan menetapkan strategi, kebijakan, dan program Keuangan Berkelanjutan; (ii) optimalisasi dukungan kebijakan fiskal, mikroprudensial, moneter, sistem pembayaran, dan makroprudensial; (iii) pengembangan basis data dan infrastruktur pendukung pelaksanaan Keuangan Berkelanjutan; dan (iv) koordinasi dalam menyusun taksonomi berkelanjutan. Selanjutnya, UU PPSK juga mengamanatkan Kemenkeu, OJK, dan BI membentuk Komite Keuangan Berkelanjutan. OJK dan BI diberikan mandat untuk berkoordinasi mengatur penyaluran kredit atau pembiayaan berkelanjutan. Adapun infrastruktur pendukung pelaksanaan Keuangan Berkelanjutan di antaranya meliputi verifikasi, sertifikasi, pengembangan kompetensi profesi terkait, pengembangan standar laporan keberlanjutan, dan lembaga pemeringkat surat berharga.

Gambar 7 Pengaturan Keuangan Berkelanjutan pada UU PPSK

Undang-Undang Pengembangan dan Penguatan Sektor Keuangan (UU PPSK) mendefinisikan Keuangan Berkelanjutan sebagai sebuah ekosistem dengan dukungan menyeluruh berupa kebijakan, regulasi, norma, standar, produk, transaksi, dan jasa keuangan yang menyelaraskan kepentingan ekonomi, lingkungan hidup, dan sosial dalam pembiayaan kegiatan berkelanjutan dan pembiayaan transisi menuju pertumbuhan ekonomi yang berkelanjutan. Sejalan dengan definisi tersebut, World Bank (2021) mendefinisikan Keuangan Berkelanjutan (Sustainable Finance) sebagai proses mempertimbangkan aspek lingkungan (Environment), sosial (Social) dan tata kelola (Governance) (ESG) dalam membuat keputusan investasi di sektor keuangan, sehingga mengarahkan pendanaan pada peningkatan investasi jangka panjang ke dalam kegiatan dan proyek ekonomi berkelanjutan.
Sementara itu, ekonomi hijau didefinisikan oleh United Nations Environment Programme/UNEP (2024) sebagai ekonomi rendah karbon, efisien sumber daya, dan inklusif secara sosial. Konsep ekonomi hijau tidak menggantikan konsep keberlanjutan (sustainability) dalam mencapai Sustainable Development Goals (SDGs), namun konsep ekonomi hijau memberikan fokus pada pembangunan ekonomi, investasi, infrastruktur, tenaga kerja, modal keuangan dan modal manusia untuk mencapai keberlanjutan. Dalam sistem perekonomian Keuangan Berkelanjutan hijau, pertumbuhan ekonomi diarahkan untuk mengurangi emisi, meningkatkan efisiensi energi dan sumber daya, serta mencegah hilangnya keanekaragaman hayati (biodiversity) dan jasa ekosistem (ecosystem services) untuk mencapai kesejahteraan sosial yang inklusif.
Ekonomi hijau memahami bahwa natural capital adalah aset ekonomi yang sangat penting dan merupakan sumber daya yang memberikan manfaat besar bagi publik, terutama bagi masyarakat miskin yang mata pencahariannya bergantung pada sumber daya alam (UNEP, 2024)1.
Oleh karena itu, ekonomi dan keuangan berkelanjutan menyediakan peluang sumber pertumbuhan ekonomi baru dan mendukung tercapainya pertumbuhan berkelanjutan yang inklusif bagi Indonesia.
2.1 Peluang Ekonomi dan Keuangan Berkelanjutan
Transisi menuju keberlanjutan dapat menjadi peluang bagi Indonesia.
Peluang tersebut diantaranya berasal dari peningkatan efisiensi sumber daya, investasi berkelanjutan serta tingginya nilai valuasi global terhadap sustainability (carbon offsets) yang dapat menciptakan sumber pertumbuhan baru bagi ekonomi Indonesia. Efisiensi sumber daya dapat dilakukan dengan meningkatkan efisiensi energi serta efisiensi sistem produksi dan konsumsi melalui penerapan konsep ekonomi sirkular.2 Bappenas (2021) menyebutkan manfaat penerapan 1Konsep ekonomi hijau menginduk pada konsep keberlanjutan dengan tujuan mencapai Sustainable Development Goals (SDGs), dengan fokus pada pembangunan ekonomi, investasi dan infrastruktur, serta modal manusia untuk menghasilkan outcome yang positif di sisi sosial dan lingkungan (UNEP, 2024).
2Ekonomi sirkular adalah sebuah sistem ekonomi yang bertujuan menghasilkan pertumbuhan ekonomi dengan mempertahankan nilai produk, bahan, dan sumber daya dalam perekonomian selama mungkin, sehingga meminimalkan kerusakan sosial dan lingkungan (KLHK, 2024). Ekonomi sirkular bukan hanya membahas pengelolaan limbah yang lebih baik dengan lebih banyak melakukan daur ulang, namun ekonomi sirkular juga mencakup serangkaian intervensi yang luas di semua sektor ekonomi, seperti efisiensi sumber daya dan pengurangan emisi.

ekonomi sirkular pada sektor makanan dan minuman, tekstil, konstruksi, perdagangan besar dan eceran, peralatan listrik dan elektronik dapat mencapai Rp593 – 638 triliun hingga tahun 2030; manfaat lingkungan berupa pengurangan limbah sebesar 18 – 52%, pengurangan emisi karbon sebesar 126 juta ton, dan penghematan air sekitar 6,3 miliar meter kubik. Dari sisi manfaat sosial, penerapan ekonomi sirkular pada kelima sektor tersebut berpotensi menciptakan lapangan kerja bersih sebanyak 4,4 juta jiwa dan tambahan penghematan rumah tangga sebesar 9% dari pengeluaran rumah tangga atau sekitar Rp4,9 juta per tahun. Model ekonomi sirkular menjadi peluang bagi Indonesia untuk membangun kekuatan ekonomi dan meminimalkan ekspor sumber daya alam yang bernilai tambah rendah.
Terkait investasi berkelanjutan (sustainable investment), Indonesia perlu memperkuat infrastruktur pendukung pelaksanaan Keuangan Berkelanjutan. Sesuai UU PPSK, infrastruktur pendukung pelaksanaan Keuangan Berkelanjutan diantaranya meliputi verifikasi, sertifikasi, pengembangan kompetensi profesi terkait, pengembangan standar laporan keberlanjutan, dan lembaga pemeringkat surat berharga. Dengan mengembangkan dan memperkuat ekosistem pendukung pelaksanaan Keuangan Berkelanjutan di Indonesia, trust dan persepsi positif investor global dapat terjaga sehingga kekayaan alam (natural capital) Indonesia yang terus lestari dapat dihargai melalui valuasi carbon credits dan akses terhadap pendanaan berkelanjutan yang melimpah dan terjangkau (affordable) untuk proyek-proyek berkelanjutan di Indonesia. Potensi tersebut secara khusus sangat besar pada sektor Infrastruktur serta Energi Baru dan Terbarukan (EBT), yang berpotensi mendorong pertumbuhan ekonomi.
Kajian Green Economy Index oleh Badan Perencanaan Pembangunan Nasional (Bappenas) memprakirakan ragam implikasi positif yang dapat diperoleh perekonomian dari transisi menuju ekonomi rendah karbon, antara lain pertumbuhan ekonomi yang kuat dengan rata-rata pertumbuhan PDB di kisaran 6,1% s.d. 6,5% selama tahun 2021 s.d.
2045, penambahan green jobs sejumlah 1,8 juta pekerjaan pada tahun 2030, hingga penambahan tutupan hutan sebesar 4,1 juta hektar pada tahun 2060. Sumber pertumbuhan baru bagi ekonomi Indonesia di antaranya berasal dari peningkatan efisiensi sumber daya, penguatan investasi berkelanjutan serta tingginya nilai valuasi global terhadap kekayaan alam (natural capital) Indonesia.
Upaya transisi menuju keberlanjutan perlu diakselerasi seiring dengan semakin termaterialisasinya risiko perubahan iklim. Upaya transisi dapat dilakukan melalui upaya mitigasi dan upaya adaptasi.
Upaya mitigasi dilakukan melalui upaya menurunkan jumlah emisi untuk menahan kenaikan suhu bumi sehingga perubahan iklim tidak semakin ekstrem. Sementara itu, upaya adaptasi dilakukan melalui penguatan manajemen risiko dan penyesuaian model bisnis perusahaan untuk mengantisipasi risiko dan memanfaatkan peluang akibat perubahan iklim.
Gambar 8 Peran Bank dalam Upaya Penurunan Emisi Karbon

2.2 Kebutuhan Pendanaan untuk Transisi Menuju
Keberlanjutan
Transisi menuju keberlanjutan membutuhkan peningkatan investasi hijau yang sebagian besar bersumber dari pembiayaan oleh sektor keuangan. Dalam rangka mencapai komitmen dan target Enhanced NDC Indonesia untuk menurunkan emisi gas rumah kaca sebesar 31,89% (tanpa syarat) atau 43,20% (dengan bantuan internasional), pembiayaan dari sektor publik diprakirakan hanya mampu mendukung sekitar 34% dari total kebutuhan investasi berkelanjutan atau sebesar US$281 miliar. Untuk menutup kekurangan pembiayaan tersebut, kebijakan keuangan berkelanjutan menjadi kunci untuk mendorong pembiayaan transisi.
Tabel 1 Prakiraan Kebutuhan Pembiayaan Guna Pencapaian Target NDC 2030
Sektor
Kebutuhan
Pembiayaan
(US$ Miliar)
Program dan Kebijakan Mitigasi
Kehutanan dan
Penggunaan Lahan
21.680
Program konservasi dan
perlindungan hutan serta
pencegahan kebakaran hutan
Energi dan Transportasi
245.996
Pembangunan pembangkit listrik
energi terbarukan serta investasi
teknologi bersih
Proses Produksi dan
Penggunaan Produk
0.063
Mayoritas untuk industri semen dan
besi
Limbah
13.002
Pengolahan limbah cair dan padat
pada level industri dan rumah
tangga
Pertanian
0.504
Varietas padi rendah emisi, efisiensi
irigasi, utilisasi biogas, peningkatan
serta kualitas suplemen ternak
Total
281.245
Sumber: Third Biennial Update Report, Kementerian Lingkungan Hidup dan Kehutanan (2021).

3.1 Peran Sistem Perbankan
Bank memiliki peran penting dalam transisi hijau. Mengingat kemampuan Anggaran Pendapatan dan Belanja Negara (APBN) yang terbatas, sebagian besar pembiayaan perubahan iklim diharapkan bersumber dari sektor keuangan. Oleh karena itu, bank memiliki peran penting dalam keberhasilan pembiayaan transisi: Pertama, bank memegang peran dominan dalam sektor keuangan Indonesia. Kedua, bank merupakan kontributor emisi GRK terbesar di Indonesia sehingga transisi perbankan menuju ekonomi rendah karbon akan berpengaruh signifikan pada penurunan emisi karbon. Sesuai dengan standar kuantifikasi emisi global, setiap perusahaan perlu menguantifikasi emisi GRK yang langsung maupun tidak langsung dihasilkan oleh perusahaan. Sesuai dengan standar tersebut, kreditur dan investor perlu menghitung dan mengakui secara proporsional emisi dari aktivitas atau proyek yang dibiayai. Mengingat aset bank sebagian besar berupa kredit dan untuk setiap kredit terdapat emisi yang harus diakui bank, maka secara industri, bank merupakan kontributor emisi terbesar di Indonesia. Dengan demikian, penurunan emisi bank, sebagai kontributor emisi terbesar, merupakan kunci keberhasilan penurunan emisi nasional.
Peran Perbankan
dalam Transisi Menuju
Keberlanjutan

Bank harus meningkatkan porsi pembiayaan rendah emisi untuk menurunkan emisi karbon. Mengingat sumber emisi bank berasal dari kredit yang diberikan, maka untuk menurunkan emisi karbon, bank perlu menurunkan porsi pembiayaan tinggi emisi dan meningkatkan porsi pembiayaan rendah emisi. Dalam rangka pengakuan emisi karbon debitur sebagai emisi karbon lembaga keuangan dan investor, laporan keberlanjutan yang berisi informasi emisi karbon debitur dapat menjadi pertimbangan pemberian pembiayaan di masa depan.
Upaya bank untuk menurunkan emisi karbon akan mendorong bank untuk semakin selektif dalam memberikan kredit. Dalam rangka menurunkan emisi, bank diprakirakan akan memberikan insentif bagi debitur rendah emisi dan disinsentif bagi debitur tinggi emisi.
Kondisi ini akan menstimulus debitur bank untuk bertransformasi guna menjadi lebih hijau agar mendapatkan akses pembiayaan yang lebih mudah dan terjangkau. Dengan demikian, aksi penurunan emisi karbon bank dapat menimbulkan dampak domino yang positif ke berbagai sektor lain untuk bersama-sama mencapai target penurunan emisi Indonesia. Untuk menurunkan emisi dari portofolio keuangan, pada tahap awal, bank dapat mengalihkan pembiayaan dari debitur beremisi tinggi ke debitur beremisi rendah di sektor yang sama.
Seiring dengan semakin ketatnya target penurunan emisi, kebutuhan akan kredit hijau dan carbon credit diperkirakan akan semakin tinggi.
3.2 Peran Bank Sentral dan Inovasi Kebijakan
Perubahan iklim menimbulkan tantangan baru bagi bank sentral dalam menjaga stabilitas sistem keuangan. Risiko akibat perubahan iklim memiliki potensi besar yang dapat berdampak sistemik (FSB,
2022) karena sifatnya yang tidak dapat dikembalikan (irreversible)
dan multidimensi sehingga menimbulkan dampak yang simultan dan tidak terduga untuk berbagai sektor bahkan negara. Pada gilirannya, fenomena tersebut menimbulkan kerugian keuangan dan menurunkan kemampuan bayar perusahaan yang dapat mengganggu kualitas aset pada sistem keuangan. Untuk itu, dibutuhkan upaya mitigasi dan adaptasi, termasuk transformasi menuju sistem keuangan yang memiliki resiliensi terhadap perubahan iklim. Lebih lanjut, langkah mitigasi dan adaptasi tersebut perlu didukung oleh bank sentral dengan mempertimbangkan risiko dan peluang dari perubahan iklim guna mencapai tujuan stabilitas moneter dan stabilitas sistem keuangan dalam jangka panjang.
Boks 1 Kebijakan Makroprudensial untuk Ekonomi
dan Keuangan Hijau
Bank Indonesia berkomitmen untuk mendukung pencapaian Nationally Determined Contribution (NDC) melalui pelaksanaan mandatnya sebagai otoritas moneter, makroprudensial dan sistem pembayaran. Komitmen ini berlandaskan pada kesadaran bahwa perubahan iklim dapat memengaruhi pencapaian tujuan stabilitas moneter dan mendukung stabilitas sistem keuangan pada jangka panjang. Risiko fisik dari perubahan iklim berpotensi menurunkan produktivitas pertanian yang pada akhirnya dapat memicu volatilitas harga. Di sisi lain, risiko transisi berupa transformasi struktur ekonomi dan perubahan preferensi konsumen merupakan tantangan bagi model bisnis saat ini, sehingga berpotensi menimbulkan stranded assets yang dapat menggerus kemampuan bayar dan valuasi aset debitur, serta berdampak pada terganggunya kondisi stabilitas sistem keuangan.
Dengan demikian, kebijakan makroprudensial untuk memitigasi risiko sistemik dari perubahan iklim dipandang sebagai suatu kebijakan yang relevan. Hingga saat ini, Bank Indonesia telah mengeluarkan tiga kebijakan makroprudensial untuk mendukung pertumbuhan pembiayaan berkelanjutan.

Pertama, Bank Indonesia memberlakukan kebijakan Loan to Value (LTV)/Financing To Value (FTV) untuk kredit/pembiayaan properti dan Uang Muka (UM) untuk kredit/pembiayaan kendaraan bermotor (KKB) berwawasan lingkungan sejak Desember 2019.
Melalui kebijakan ini, LTV/FTV untuk kredit/pembiayaan properti berwawasan lingkungan (green building) dapat diberikan hingga sebesar 100%, sedangkan UM untuk kendaraan bermotor listrik berbasis baterai dapat ditetapkan hingga 0%, sejalan dengan asesmen dan manajemen risiko yang diterapkan bank sebagai penyalur kredit/pembiayaan. LTV/FTV dan UM yang lebih longgar berpotensi meningkatkan permintaan dan akses pembiayaan, serta mendukung beralihnya preferensi masyarakat kepada properti dan kendaraan yang berwawasan lingkungan. Kebijakan ini diharapkan akan dapat mengakselerasi pertumbuhan keuangan hijau, sekaligus menstimulasi perekonomian tanpa mengabaikan risiko lingkungan.
Kedua, Bank Indonesia menetapkan kebijakan Rasio Pembiayaan Inklusif Makroprudensial (RPIM) melalui Peraturan Bank Indonesia Nomor 24/3/PBI/2022 guna meningkatkan pembiayaan inklusif dan mendukung stabilitas sistem keuangan. Berdasarkan ketentuan ini, bank diwajibkan untuk terus meningkatkan porsi pembiayaan kepada UMKM dan Perorangan Berpenghasilan Rendah, baik secara langsung maupun tidak langsung. Untuk mendukung pertumbuhan keuangan berkelanjutan, Bank Indonesia memberikan kelonggaran bagi bank untuk dapat memenuhi kewajiban melalui pembelian obligasi berkelanjutan dan pemberian kredit kepada SDG Indonesia One, blended finance platform untuk pembiayaan hijau yang dikelola oleh PT. SMI.
Ketiga, Bank Indonesia mengimplementasikan Kebijakan Insentif Likuiditas Makroprudensial (KLM) berupa pengurangan atas kewajiban pemenuhan Giro Wajib Minimum (GWM) kepada bank yang menyalurkan kredit kepada sektor dan segmen tertentu, termasuk ekonomi berwawasan lingkungan. Sesuai ketentuan Bank Indonesia (Peraturan Bank Indonesia Nomor 11 Tahun 2023), KLM berlaku bagi bank yang menyalurkan kredit/pembiayaan kepada sektor tertentu, inklusif termasuk usaha ultra mikro, berwawasan lingkungan, dan lainnya yang sesuai ketentuan. Melalui KLM, Bank Indonesia memberikan insentif kepada bank berupa pelonggaran pemenuhan GWM sebesar paling tinggi 0,5%, meningkat dari sebelumnya paling tinggi 0,3%, apabila bank menyalurkan kredit/pembiayaan hijau sesuai kriteria yang ditentukan. Penguatan kebijakan tersebut diharapkan dapat menjadi insentif bagi bank untuk mendukung transisi, mempertimbangkan praktik berkelanjutan termasuk dalam menilai kredit/pembiayaan, serta meningkatkan alokasi portofolionya terhadap pembiayaan aktivitas yang berwawasan lingkungan.
Dalam rangka mendukung pertumbuhan ekonomi dan keuangan berkelanjutan, kebijakan Bank Indonesia tidak berdiri sendiri, melainkan bersinergi dengan kebijakan otoritas terkait lainnya. Terkait hal ini, Bank Indonesia terus berkoordinasi dan bersinergi dengan Otoritas Jasa Keuangan (OJK) dan Kementerian Keuangan (Kemenkeu) dalam rangka mendukung pertumbuhan keuangan berkelanjutan. OJK pada bulan Februari 2024 telah menerbitkan guideline mengenai Taksonomi untuk Keuangan Berkelanjutan Indonesia (TKBI) yang dapat digunakan oleh perbankan dalam memetakan dan mendorong investasi terhadap sektor berwawasan lingkungan. Meskipun belum bersifat binding, pemetaan kegiatan usaha ini diharapkan menjadi dasar dalam pengembangan kebijakan berkelanjutan, antara lain pelaporan berkelanjutan, insentif dan disinsentif, serta pengembangan produk dan/atau jasa keuangan berkelanjutan. Dari sisi fiskal, Kemenkeu mengimplementasikan kebijakan mendorong sektor berwawasan lingkungan baik dari sisi pendapatan, belanja, maupun pendanaan, misalnya relaksasi pajak untuk menarik investasi dan mengakselerasi penggunaan Kendaraan Bermotor Listrik Berbasis Baterai (KBLBB), alokasi anggaran untuk mitigasi dan adaptasi perubahan iklim, serta penerbitan instrumen pendanaan hijau seperti Global Green Sukuk, SDG Bond, dan Samurai Blue Bond. Selain melalui sinergi dan koordinasi tersebut, Bank Indonesia terus melakukan kajian dan eksplorasi potensi dukungan pengembangan ekonomi dan keuangan berkelanjutan ke depan sehingga dapat menjadi katalis proses transisi untuk mencapai Enhanced NDC Indonesia.
3.3 Upaya Mobilisasi Pendanaan Hijau
Ketersediaan data dan informasi menjadi aspek penting bagi keberhasilan transisi perubahan iklim. Untuk membantu lembaga keuangan dan investor menyelaraskan portofolio keuangannya dengan agenda transisi, IFRS Foundation telah menerbitkan IFRS Sustainability Disclosure Standards yang antara lain mengatur standar pengungkapan emisi GRK yang dihasilkan perusahaan. Melalui data dan informasi yang disampaikan melalui laporan keberlanjutan, lembaga keuangan dan investor dapat lebih mudah menyelaraskan pembiayaan dan investasinya agar sejalan dengan agenda transisi untuk menurunkan emisi GRK.
Standar Pengungkapan Keberlanjutan akan diberlakukan guna mendorong pembiayaan hijau. Untuk memobilisasi investasi berkelanjutan global, regulator sektor keuangan menyepakati perlunya standar pengungkapan keberlanjutan untuk menyediakan data yang dapat dikomparasi (comparable) antarperusahaan, proyek, dan negara. Ketersediaan data ini diharapkan dapat memudahkan investor dan bank global dalam mengalokasikan investasi dan pembiayaan berkelanjutan. Untuk mewujudkan hal tersebut, Group of 20 (G20) mendukung IFRS Foundation untuk membentuk ISSB guna mengembangkan standar pengungkapan keberlanjutan berdasarkan rekomendasi yang telah disusun oleh TCFD.
Gambar 9 Dukungan Penerapan Standar Pengungkapan Keberlanjutan Global
ISSB pada 2023 telah memublikasikan IFRS Sustainability Disclosure Standards S1 dan S2 untuk mendukung upaya mobilisasi investasi dan pembiayaan hijau. Standar pengungkapan keberlanjutan disusun dengan melibatkan berbagai pemangku kepentingan agar standar yang disusun dapat memenuhi berbagai kebutuhan investasi, riset, dan asesmen kebijakan.
Boks 2 IFRS Sustainability-Related Disclosures
International Sustainability Standard Board (ISSB) telah menerbitkan standar baru tentang pengungkapan pada laporan keuangan terkait keberlanjutan (sustainability-related disclosures).
ISSB merupakan Lembaga yang dibentuk oleh International Financial Reporting Standards (IFRS) Foundation untuk menyusun IFRS Sustainability Disclosure Standards. Penyusunan standar tersebut didorong oleh kesadaran global tentang pentingnya mendorong dunia usaha menuju target karbon netral pada 2050, yang merupakan bagian dari komitmen pada United Nations Climate Change Conference ke-26 atau COP 26 pada 2021 di Glasgow UK, dan didukung oleh deklarasi pemimpin negara pada Forum G20 pada 2022 di Bali.
Standar baru tersebut terdiri dari IFRS S1 tentang General Requirements for Disclosure of Sustainability-related Financial Information dan IFRS S2 tentang Climate-related Disclosures. S1 dan S2 disusun berdasarkan kerangka dari Task Force on Climate-related Financial Disclosures (TFCD), yang berfokus pada isu keberlanjutan yang dapat memiliki dampak material terhadap keuangan entitas.
Secara umum, standar tersebut mengatur pengungkapan pada laporan keuangan tentang hal-hal terkait keberlanjutan, dengan prioritas awal pada pengungkapan terkait perubahan iklim, dan dampaknya terhadap keuangan entitas. Pengungkapan mencakup hal-hal yang dapat memengaruhi arus kas, akses pendanaan, dan cost of capital entitas pada jangka pendek, menengah dan panjang. Standar ini berlaku secara internasional mulai 1 Januari 2024, dan penerapan dini diperkenankan. Pengungkapan dipersyaratkan bersamaan dengan penerbitan laporan keuangan, dengan keringanan pada penerapan awal berupa jeda sampai dengan 9 bulan sejak laporan keuangan diterbitkan.
IFRS S1 mencakup pengungkapan tata kelola, strategi, manajemen risiko, serta metrik dan target. Pengungkapan tata kelola meliputi proses tata kelola serta kontrol dan prosedur yang digunakan entitas untuk memantau dan mengelola risiko dan peluang terkait keberlanjutan.
Dalam hal ini tercakup pengungkapan mengenai badan dalam entitas yang diberi kewenangan mengelola isu keberlanjutan dan bagaimana keikutsertaan pimpinan institusi dalam proses tata kelola tersebut. Pengungkapan strategi meliputi pendekatan yang digunakan entitas untuk mengelola risiko dan peluang terkait keberlanjutan.
Dalam hal ini mencakup antara lain identifikasi mengenai jenis risiko dan peluang terkait keberlanjutan, dampaknya terhadap pengambilan keputusan, strategi, prospek dan model bisnis entitas, serta terhadap posisi keuangan, kinerja keuangan dan arus kas. Selain itu, perlu diungkapkan ketahanan entitas terhadap dampak-dampak tersebut. Pengungkapan manajemen risiko meliputi proses yang digunakan entitas untuk mengidentifikasi, menilai, memrioritaskan dan memantau risiko dan peluang terkait keberlanjutan, termasuk bagaimana proses tersebut diintegrasikan ke dalam keseluruhan proses manajemen risiko entitas. Pengungkapan metrik dan target meliputi kinerja entitas dalam kaitan dengan risiko dan peluang terkait keberlanjutan, termasuk progres menuju setiap target yang ditetapkan atau disyaratkan untuk memenuhi ketentuan/perundang-undangan.
IFRS S2 secara lebih spesifik mengatur mengenai pengungkapan terkait iklim dalam laporan keuangan. Dari berbagai aspek yang secara global perlu dikelola dalam cakupan isu keberlanjutan, iklim ditetapkan sebagai prioritas awal dalam pengungkapan terkait keberlanjutan tersebut. IFRS S2 meminta pengungkapan mengenai risiko yang dihadapi entitas terkait iklim, baik risiko fisik maupun risiko transisi, serta peluang terkait iklim, yang memengaruhi keuangan perusahaan saat ini dan di masa yang akan datang. Sejalan dengan isi pokok pengungkapan yang diatur dalam IFRS S1, maka pengungkapan terkait iklim mencakup: (1) tata kelola, (2) strategi, (3) manajemen risiko, dan (4) metrik dan target.
Cakupan utama metrik dan target yang diungkapkan adalah emisi gas rumah kaca yang dihasilkan dalam periode pelaporan.
Pengungkapan emisi tersebut dikelompokkan dalam tiga scope atau kategori: (i) emisi Scope 1 / Kategori 1, yaitu emisi yang bersumber langsung dari entitas sendiri; (2) emisi Scope 2 / Kategori 2, yaitu emisi tidak langsung yang berasal dari penyediaan listrik untuk entitas; dan (3) emisi Scope 3 / Kategori 3, yaitu emisi tidak langsung yang terjadi pada rantai nilai entitas, baik hulu (pemasok) maupun hilir (penjualan/pelanggan), dengan mengacu pada Greenhouse Gas Protocol Corporate Value Chain Accounting and Reporting Standard (2011). IFRS S2 juga mengatur mengenai pengungkapan lain antara lain tentang aset atau aktivitas usaha yang rentan terhadap risiko fisik maupun risiko transisi iklim serta kesempatan terkait iklim dan penggunaan modal/pembiayaan untuk pengelolaan isu terkait iklim.
Indonesia saat ini tengah mempersiapkan penerapan IFRS S1 dan S2. Bank Indonesia terlibat aktif dalam Task Force Comprehensive Corporate Reporting yang dibentuk oleh Ikatan Akuntan Indonesia yang bertugas untuk mengawal formulasi dan implementasi IFRS S1 dan S2. Dalam hal ini disadari perlunya koordinasi yang intensif antar berbagai otoritas, lembaga dan pihak-pihak terkait untuk dapat menjembatani kepentingan nasional Indonesia dan memastikan implementasi standar tersebut sesuai dengan kondisi di Indonesia.
3.4 Peran Penting Penghitungan Data Emisi Melalui Salah satu elemen penting dalam pengungkapan keberlanjutan adalah data/informasi mengenai rencana dan realisasi aksi penurunan emisi karbon perusahaan dan perbankan. Ketersediaan data/informasi ini penting dalam membantu investor, akademisi, dan pembuat kebijakan untuk mengidentifikasi, menilai keselarasan aktivitas perusahaan dengan peta jalan penurunan emisi karbon nasional dan merumuskan kebijakan lebih lanjut. Namun demikian, data emisi karbon yang dihasilkan perusahaan dari aktivitasnya saat ini belum tersedia.
Di tengah terbatasnya ketersediaan data emisi, salah satu faktor krusial adalah penghitungan emisi oleh perbankan dan pelaku usaha yang akuntabel dan sesuai dengan standar/formula penghitungan global dan nasional. Saat ini, praktik penghitungan dan publikasi emisi GRK cenderung masih terbatas karena proses penghitungan emisi GRK yang rumit dan mahal. Merespon kondisi ini, untuk meningkatkan kapasitas perbankan dan pelaku usaha dalam melakukan penghitungan emisi, Bank Indonesia bersama Kementerian Koordinator Kemaritiman dan Investasi menginisiasi pengembangan aplikasi Kalkulator Hijau sebagai tools pendukung upaya penghitungan emisi karbon di Indonesia. Pengembangan Kalkulator Hijau diarahkan sebagai alat bantu penghitungan emisi yang bersifat voluntary/optional, user-friendly dan tanpa biaya.
Secara lebih luas, kehadiran tools ini diharapkan dapat meningkatkan transparansi dan akuntabilitas perbankan dan pelaku usaha dalam melakukan pelaporan emisi ke depan serta memberikan panduan dalam mengembangkan strategi pengurangan emisi menuju ekonomi hijau.
Kalkulator Hijau sebagai tools pendukung penghitungan emisi oleh perbankan dan pelaku usaha dapat menjadi langkah awal strategis nasional dalam memenuhi standar pengungkapan keberlanjutan. Penghitungan emisi sesuai dengan sumber dan faktor emisi yang tepat menjadi fondasi penting dalam pelaporan keberlanjutan oleh perbankan dan pelaku usaha kepada regulator.
Pada gilirannya, ketersediaan laporan keberlanjutan yang akuntabel tersebut dapat membantu perusahaan dalam mendapatkan akses pembiayaan dan investasi hijau dari sektor keuangan. Dari sisi perbankan, hal tersebut akan dapat mendukung arah kebijakan peningkatan porsi pembiayaan berbasis hijau.
Inovasi pengembangan Kalkulator Hijau merupakan living tools yang akan disempurnakan secara bertahap. Untuk tahap awal (Kalkulator Hijau v1.0), ruang lingkup pengembangan Kalkulator Hijau masih difokuskan pada penghitungan emisi dari penggunaan bahan bakar (Scope 1) dan listrik (Scope 2). Kedepannya, ruang lingkup pengembangan Kalkulator Hijau akan terus diperluas secara bertahap agar sejalan dengan perkembangan global (Scope 3).
Dengan pentahapan ini, sumber emisi, formula, dan faktor emisi pada Kalkulator Hijau akan terus diperbaharui agar semakin lengkap sejalan dengan perkembangan kapasitas dan kemampuan perusahaan serta perkembangan standar global. Dengan demikian, aplikasi Kalkulator Hijau diharapkan dapat turut berperan menumbuhkan kesadaran (awareness), pemahaman (understanding), dan budaya (culture) para agen ekonomi menuju ekonomi dan keuangan hijau.
Gambar 10 Ruang Lingkup Pengembangan Kalkulator Hijau

Dalam upaya mendukung pengungkapan keberlanjutan yang akuntabel, kedepannya Bank perlu melaporkan emisi dari kredit yang diberikan kepada regulator. Untuk itu, Bank diharapkan dapat memiliki komitmen dan menyusun strategi untuk menurunkan emisi dari portofolio pembiayaan non-hijau agar sejalan dengan peta jalan transisi nasional. Selanjutnya, Bank perlu menyampaikan laporan emisi yang dihasilkan dari aktivitas penyaluran kreditnya kepada regulator sejalan dengan standar pengungkapan keberlanjutan. Dalam konteks ini, Kalkulator Hijau sebagai tools pendukung memiliki peran yang penting dalam mendukung arah kerangka pelaporan atau publikasi pengungkapan keberlanjutan ke depan. Lebih spesifik, kehadiran Kalkulator Hijau diharapkan dapat memberikan ruang bagi perbankan dan pelaku usaha untuk menyesuaikan Standar Operasional Prosedur (SOP) internal dan meningkatkan kapasitas sumber daya manusia sebelum implementasi standar pengungkapan keberlanjutan Indonesia.
Gambar 11 Peran Kalkulator Hijau dalam Transisi Menuju Keuangan
Berkelanjutan

Dalam rangka mendukung program transisi nasional menuju ekonomi hijau, perbankan dan pelaku usaha didorong untuk menghitung emisi GRK secara lebih lengkap sesuai standar global dan nasional. Sebagai alat bantu yang bersifat voluntary, Kalkulator Hijau diharapkan dapat menjadi benchmark minimal dalam penghitungan emisi karbon. Dalam hal terdapat sumber emisi lain yang materiil, perusahaan didorong untuk menguantifikasi emisi karbon secara lebih lengkap, baik dengan menggunakan jasa konsultan ataupun secara mandiri agar lebih mencerminkan kondisi perusahaan. Dalam hal metode kuantifikasi tidak diatur secara khusus oleh regulator atau asosiasi, perusahaan dapat memilih berbagai metode kuantifikasi emisi yang dipandang sesuai dengan kebutuhan perusahaan sepanjang sejalan dengan standar penghitungan yang berlaku.
Perusahaan dapat menggunakan hasil penghitungan emisi untuk pelaporan ke regulator atau asosiasi sektoral ke dalam laporan keberlanjutan untuk menghindari duplikasi. Saat ini, sebagian perusahaan telah melaporkan emisi karbon secara parsial sesuai ketentuan sektoral, seperti pelaporan emisi karbon pesawat/ emisi karbon pemakaian energi pada pembangkit listrik. Kedepan, bank perlu meminta laporan emisi debitur sebagai bagian dari proses pengakuan emisi debitur sebagai emisi bank (Scope 3). Informasi ini menjadi salah satu bagian dari aktivitas bank yang termuat dalam laporan keberlanjutan.

4.1 Standar Kuantifikasi Emisi: GHG Protocol dan ISO 14064-1:2018 Upaya penurunan emisi GRK perlu melibatkan seluruh rantai nilai dalam proses bisnis. Oleh karenanya, standar global terkait kuantifikasi dan pelaporan emisi GRK Perusahaan sangat krusial. Dua standar pelaporan utama emisi karbon internasional adalah protokol GRK dan ISO 14064-1:2018. Kedua standar tersebut memberikan panduan tentang bagaimana bisnis dapat menghitung dan melaporkan emisi karbon yang dihasilkannya. Adapun cara keduanya dalam menghitung emisi memiliki dasar yang sama, hanya berbeda pada sisi pelaporan emisinya.
Standar global kuantifikasi dan pelaporan emisi yang pertama adalah protokol GRK atau “Greenhouse Gas Protocol: A Corporate Accounting and Reporting Standard (GHG Protocol)” yang dikembangkan oleh World Business Council for Sustainable Development (WBCSD) bersama World Resources Institute (WRI) pada 2001. Berdasarkan standar tersebut, setiap pihak perlu mengakui emisi GRK yang dihasilkan, baik secara langsung maupun tidak langsung. Dengan demikian, setiap pihak dalam rantai nilai, baik pemasok, produsen, Metodologi Penghitungan Emisi maupun konsumen berbagi tanggung jawab atas emisi yang dihasilkan. Dalam konteks sistem keuangan, maka kreditur dan investor turut mengakui emisi GRK dari proyek yang dibiayai secara proporsional. Protokol GRK membagi emisi menjadi 3 Cakupan, yaitu Scope 1 adalah Emisi Langsung, Scope 2 adalah Emisi Tidak Langsung yang berasal dari penggunaan listrik, panas, atau uap, dan Scope 3 adalah Emisi Tidak Langsung yang dihasilkan oleh pihak lain di sepanjang rantai nilai usaha. Lebih lanjut, Protokol GRK ini dikuatkan oleh International Organization for Standardization (ISO) dan International Sustainability Standards Board (ISSB) yang mengatur tentang standar pengungkapan/pelaporan terkait emisi GRK.
Gambar 12 Cakupan Kuantifikasi Emisi GRK berdasarkan Standar Greenhouse
Gas Protocol
Sumber: epa.gov, disesuaikan
Standar global kuantifikasi dan pelaporan emisi yang kedua adalah ISO 14064-1:2018 yang merupakan amandemen dari ISO 14064-1:2006. Standar ISO 14064-1 yang dikembangkan oleh ISO mengatur tentang standar minimal dalam kuantifikasi dan pelaporan emisi perusahaan. Pengembangan standar kuantifikasi dan pelaporan emisi GRK oleh ISO dimulai pada tahun 2002 dengan melibatkan lebih dari 175 ahli yang mewakili 45 negara. Setelah pengembangan selama 4 (empat) tahun, ISO 14064 akhirnya diterbitkan pada Maret 2006 dan diadopsi menjadi standar nasional Amerika oleh American National Standards Institute pada Agustus 2006. Standar ini telah diadopsi Indonesia menjadi Standar Nasional Indonesia (SNI) ISO 14064-1:2018 dan menjadi standar dalam menguantifikasi dan melaporkan emisi GRK sebuah organisasi. Berbeda dengan standar protokol GRK, ISO membagi cakupan emisi menjadi 6 kategori yaitu Kategori 1 adalah Emisi Langsung (sama dengan Scope 1 dalam Protokol GRK), Kategori 2 adalah Emisi Tidak Langsung yang berasal dari penggunaan listrik, panas, atau uap, (sama dengan Scope 2 dalam Protokol GRK), Kategori 3 adalah Emisi Tidak Langsung yang berasal dari kegiatan transportasi temasuk perjalanan dinas dan transportasi pegawai (kategori 3 termasuk dalam cakupan Scope 3 Protokol GRK), Kategori 4 adalah Emisi Tidak Langsung yang berasal dari penggunaan produk-produk lainnya secara tidak langsung yang digunakan oleh perusahaan termasuk limbah yang dihasilkan (kategori 4 termasuk dalam cakupan Scope 3 Protokol GRK), Kategori 5 adalah Emisi Tidak Langsung yang berasal dari kegiatan bisnis/investasi perusahaan (kategori 5 termasuk dalam cakupan Scope 3 Protokol GRK), Kategori 6 adalah Emisi Tidak Langsung lainnya (kategori 6 termasuk dalam cakupan Scope 3 Protokol GRK). ISO 14064-1:2018 memberikan panduan perusahaan untuk mendokumentasikan, menguantifikasi, dan melaporkan setiap jenis GRK dari masing-masing kategori secara terpisah.
Selain itu, ISO 14064-1:2018 memberikan panduan pelaporan emisi gas rumah kaca dalam 3 (tiga) bagian, yaitu:
(1) Bagian 1 membahas tentang standar kuantifikasi dan pelaporan emisi GRK yang dihasilkan dari sebuah perusahaan (seperti bank dan korporasi lainnya) dengan menggunakan pendekatan bottom up dalam pengumpulan, konsolidasi dan kuantifikasi data.
(2) Bagian 2 membahas tentang standar kuantifikasi dan pelaporan penurunan emisi GRK dari sebuah aktivitas/proyek.
(3) Bagian 3 membahas tentang standar dalam melakukan verifikasi dan validasi laporan emisi GRK.
Dalam menguantifikasi emisi GRK, perusahaan dapat memilih salah satu dari 2 (dua) pendekatan, yaitu pendekatan ekuitas atau pendekatan kontrol. Berdasarkan pendekatan ekuitas, dalam hal perusahaan memiliki porsi kepemilikan/kepentingan meskipun hanya sebagai minoritas, perusahaan perlu mengidentifikasi sumber-sumber emisi GRK pada aktivitas yang dilakukan. Pada pendekatan kontrol, perusahaan mengidentifikasi sumber-sumber emisi GRK pada aktivitas di mana perusahaan memiliki kewenangan/kontrol atas kebijakan keuangan atau operasional.
4.1.1 Emisi Langsung
Emisi langsung adalah emisi yang langsung dihasilkan oleh perbankan dan/atau pelaku usaha dalam rangka melaksanakan aktivitasnya. SNI ISO 14064-1:2018 membagi emisi langsung (Kategori 1) menjadi 5 (lima) kelompok, yaitu: (i) emisi mesin bakar tidak bergerak (misalnya genset dan boiler); (ii) mesin bakar bergerak (misalnya kendaraan dinas baik milik sendiri maupun leasing); (iii) penggunaan dan perubahan penggunaan lahan serta kehutanan; (iv) proses industri; dan (v) kebocoran GRK.
Dari berbagai jenis GRK, saat ini pengembangan Kalkulator Hijau tahap awal masih difokuskan pada penghitungan emisi karbon sebagai emisi yang paling besar porsinya dalam GRK. Selain itu, dari

5 (lima) kelompok aktivitas penambah emisi langsung pada Kategori 1, Kalkulator Hijau hanya akan menyediakan Faktor Emisi untuk mesin bakar tidak bergerak (seperti genset dan boiler), serta mesin bakar bergerak (seperti mobil dan motor) untuk menghindari kompleksitas pada tahap awal.
Gambar 13 Cakupan Emisi Langsung
4.1.2 Emisi Tidak Langsung
Emisi tidak langsung adalah emisi yang berasal dari penggunaan listrik yang tidak langsung dihasilkan oleh perbankan dan/ atau pelaku usaha. Kalkulator Hijau saat ini masih menyediakan faktor emisi untuk Kategori 2, yaitu emisi dari pemakaian listrik yang dibeli dari PLN. Faktor emisi dari Kategori 3 (transportasi), Kategori 4 (penggunaan produk oleh perusahaan, termasuk limbah yang dihasilkan), Kategori 5 (penggunaan produk yang dihasilkan perusahaan oleh pihak lain termasuk investasi dan pembiayaan), dan Kategori 6 (lainnya) akan disediakan secara bertahap.

Gambar 14 Cakupan Emisi Tidak Langsung
4.1.3 Sumber Pengurang Emisi
ISO 14064-1:2018 mengatur tentang kewajiban perusahaan untuk menguantifikasi dan melaporkan inisiatif atau proyek untuk mengurangi emisi GRK. Pada tahap ini Kalkulator Hijau menyediakan faktor pengurang emisi untuk aktivitas penggunaan EBT dan kendaraan listrik. Selain itu, Kalkulator Hijau juga mengakomodir carbon offset menggunakan Sertifikat Pengurangan Emisi (SPE), baik yang dibeli melalui bursa karbon, blended dengan instrumen keuangan seperti obligasi hijau, atau SPE dari aktivitas perusahaan.
Perusahaan dapat menguantifikasi dan melaporkan aktivitas pengurang emisi secara mandiri. Aktivitas pengurangan emisi dapat berbentuk efisiensi energi, perubahan pola kerja dan model bisnis, atau penggunaan teknologi. Kalkulator Hijau secara bertahap akan disempurnakan agar dapat mengakomodasi berbagai aktivitas pengurang emisi perusahaan.

Boks 3 Pembedaan Pendekatan Kuantifikasi Emisi GRK Nasional dan Perusahaan Isu mengenai emisi GRK dan pemanasan global telah dibicarakan sejak tahun 1992 pada UNFCCC di Rio de Janeiro, Brasil. Pihak yang ikut berpartisipasi dalam UNFCCC sepakat untuk menerapkan Protokol Kyoto yang berkomitmen untuk membatasi dan mengurangi emisi GRK, dengan mengadopsi kebijakan dan langkah-langkah mitigasi serta melakukan pelaporan secara berkala. Selain itu, diadakan pula Konferensi Para Pihak (COP) I di Berlin pada tahun 1995 dan sampai saat ini masih terselenggara setiap tahun.
Data Third Biennial Update Report pada tahun 2022 menunjukkan, bahwa sumber emisi tertinggi di Indonesia berasal dari sektor pertanian, termasuk deforestasi dan kebakaran hutan. Pada posisi kedua adalah energi, yang merupakan aktivitas pembakaran bahan bakar fosil. Kementerian Pertanian mengonfirmasi bahwa sumber emisi karbon terutama berasal dari sektor kehutanan dan penggunaan lahan lainnya (FOLU), antara lain (1) emisi CO2 dari perubahan penggunaan lahan (land use), termasuk emisi dari lahan gambut yang didrainase; (2) emisi CH4 dari lahan sawah; (3) emisi N2O dari penggunaan pupuk nitrogen; (4) emisi dari penggunaan pupuk urea; (5) emisi CH4 dari sendawa ternak (enteric fermentation); (6) emisi N2O dan CH4 dari kotoran ternak; dan (7) emisi CO2, N2O, CH4, dan CO dari pembakaran lahan.
Dalam rangka pencapaian target penurunan emisi GRK secara global, IPCC telah menetapkan standar pengukuran emisi yang berfungsi sebagai dasar perhitungan (baseline) dalam pengukuran emisi di negara masing-masing. Berdasarkan buku Intergovernmental Panel on Climate Change Guidelines for National Greenhouse Gas

(IPCC, 2006), sumber emisi sektor energi dikelompokkan ke dalam tiga kategori, yaitu (1) pembakaran bahan bakar; (2) emisi dari produksi bahan bakar; dan (3) kegiatan transportasi, injeksi, dan penyimpanan karbon dioksida (CO2). Untuk level perusahaan, standar pengukuran emisi dikembangkan oleh Organisasi Internasional untuk Standardisasi (ISO), untuk mengukur emisi GRK perusahaan, proyek, dan produk.
Hasil pengukuran emisi perusahaan bersifat independen dari hasil pengukuran emisi GRK nasional. Hasil pengukuran ini selanjutnya dipublikasikan kepada investor dan pengampu kepentingan lain.
Tabel 2 Standar Global Terkait Emisi GRK Perusahaan
Kuantifikasi & Pelaporan Gas
Rumah Kaca (Greenhouse
Gas/GHG, Quantification, and
Reporting)
Validasi dan Verifikasi
Gas Rumah Kaca (GHG
Validation and Verification)
Akreditasi
(Accreditaion)
ISO 14051-1, ISO 14064, dan
ISO 14067
ISO/IEC 17029, ISO 14065,
ISO 14064-3, dan ISO
14066
ISO/IEC 17011
Standar pengukuran dan pelaporan emisi GRK global, pada umumnya mengacu kepada dua standar yaitu GHG Protocol yang diterbitkan oleh WBCSD dan WRI, dan Standar ISO 14064 yang dikembangkan oleh ISO. GHG Protocol merupakan standar akuntansi dan pelaporan perusahaan yang dikembangkan dengan tujuan memberikan informasi tentang berbagai opsi pendekatan melakukan pengukuran dan pelaporan emisi GRK bagi perusahaan. Sementara itu, ISO 14064 menentukan standar minimum dalam mengukur dan melaporkan emisi GRK. Standardisasi pengukuran dan pelaporan emisi GRK perusahaan menurut ISO, diklasifikasi ke dalam tiga kategori, yang terdiri dari (1) kuantifikasi dan pelaporan gas rumah kaca (GHG quantification and reporting); (2) validasi dan verifikasi gas rumah kaca (GHG validation and verification); dan (3) akreditasi (accreditation).

Untuk pelaporan emisi GRK, ISO 14064 menegaskan perlunya penjelasan mengenai metodologi pengukuran emisi GRK, identifikasi ruang lingkup, dan dokumentasi data. Laporan juga dinilai perlu memberikan penjelasan yang memadai mengenai komponen setiap aktivitas, khususnya apabila ada pengecualian dari ruang lingkup aktivitas perusahaan dan penyesuaian dari metodologi yang digunakan. Laporan juga perlu menginformasikan mengenai standar yang digunakan dan kegiatan verifikasi yang dilakukan. Sejalan dengan hal itu, di Indonesia, Kementerian Lingkungan Hidup dan Kehutanan (KLHK), dengan mengacu pada standar IPCC, merumuskan dasar pengukuran emisi GRK nasional. Hasil pengukuran emisi nasional selanjutnya dilaporkan kepada PBB secara berkala dan menjadi dasar evaluasi pencapaian komitmen Perjanjian Paris.
4.2 Standar Kuantifikasi Emisi: Peraturan Menteri LHK dan IPCC-2006 4.2.1 Prinsip Dasar Sesuai dengan Peraturan Menteri Lingkungan Hidup dan Kehutanan No. P.73/MenLHK/Setjen/Kum.1/12/2017, dalam rangka menghasilkan kuantifikasi emisi GRK yang berkualitas dan siap untuk divalidasi, proses kuantifikasi harus memenuhi 5 (lima) prinsip dasar yang disingkat menjadi TACCC, yaitu:
Transparansi (transparency)

Perusahaan perlu mengungkapkan jenis-jenis emisi GRK yang dihitung oleh perusahaan, antara lain berupa gas karbon dioksida

(CO2), gas metana (CH4), dan gas dinitrogen oksida (N2O).
Berbagai sumber data, antara lain konsumsi, jenis, dan faktor emisi bahan bakar, yang digunakan untuk menghitung emisi GRK harus disimpan dan didokumentasikan dengan baik, sehingga orang lain yang tidak terlibat dalam perhitungannya dapat memahami bagaimana hasil kuantifikasi itu disusun.
Akurasi (accuracy)

Perhitungan emisi GRK perlu sedapat mungkin tidak menghasilkan emisi yang terlalu tinggi (overestimate) atau terlalu rendah (underestimate). Segala upaya untuk mengurangi bias perlu dilakukan agar hasilnya merefleksikan emisi GRK yang sebenarnya.
Sebagai contoh, perusahaan perlu mengungkapkan:
data konsumsi bahan bakar (bersumber dari dokumen pembelian atau dokumen pemakaian), data nilai karbon (bersumber dari pembelian bahan bakar atau hasil analisis pengujian sendiri), data densitas (bersumber dari dokumen pembelian atau hasil pengujian sendiri), dan data faktor emisi (bersumber dari faktor emisi default IPCC, faktor emisi nasional, atau hasil pengujian laboratorium).
Kelengkapan (completeness)

Perusahaan perlu mengungkapkan seluruh emisi GRK yang materiil. Dalam hal perusahaan mengecualikan pengungkapan emisi GRK yang materiil, maka hal ini perlu dijelaskan dengan lengkap. Selain itu, perusahaan harus melaporkan dengan jelas batas (boundary) yang digunakan dalam kuantifikasi emisi GRK guna menghindari adanya perhitungan ganda (double counting) atau adanya emisi yang tidak dilaporkan.

Komparabilitas (comparability)

Perhitungan emisi GRK perlu dilaporkan sedemikian rupa, sehingga dapat dibandingkan dengan perhitungan emisi GRK perusahaan dari daerah lain atau perusahaan negara lain.
Konsistensi (consistency)

Perhitungan emisi GRK perlu menggunakan faktor emisi CO2 dengan tingkat ketelitian yang sama dari waktu ke waktu, sehingga perbedaan emisi GRK antarwaktu bukan karena perubahan faktor emisi. Apabila pada periode tertentu terdapat perubahan faktor emisi yang digunakan, misalnya dari faktor emisi default IPCC- 2006 ke faktor emisi nasional, maka dibutuhkan perhitungan ulang (recalculation) untuk periode waktu sebelumnya.
4.2.2 Tingkat Ketelitian (Tier)
Sistem Tier menggambarkan tingkatan dan kompleksitas metode kuantifikasi emisi GRK dalam IPCC-2006. Dalam setiap tingkatan Tier terdapat perbedaan kualitas, keakuratan, dan ketidakpastian data. Perhitungan pada Tier yang lebih tinggi membutuhkan data yang lebih detail, sehingga menghasilkan kuantifikasi emisi GRK yang lebih akurat. Meskipun demikian, jumlah emisi GRK yang dihasilkan dari nilai Tier yang tinggi akan lebih rendah daripada hasil perhitungan menggunakan Tier yang lebih rendah. Hal ini disebabkan karena pada Tier yang tinggi, emisi CO2 yang diukur tidak termasuk karbon yang tidak habis terbakar, seperti fly ash dan bottom ash.
Pendekatan Tier-1 dan Tier-2 merupakan metodologi perhitungan emisi GRK yang paling sederhana, yaitu berdasarkan perkalian antara data aktivitas dan faktor emisi. Data aktivitas adalah data mengenai banyaknya aktivitas perusahaan yang menghasilkan emisi GRK, antara lain konsumsi bahan bakar. Faktor emisi pada Tier- 1 menggunakan faktor emisi global yang dipublikasikan oleh IPCC (default IPCC), sedangkan faktor emisi pada Tier-2 menggunakan faktor emisi yang telah disesuaikan dengan kondisi nasional, daerah, perusahaan, atau mesin.
Pengukuran emisi GRK dengan Tier tertinggi (Tier-3) biasanya dipersyaratkan dalam mekanisme jual beli karbon karena antara penjual dan pembeli memerlukan tingkat ketelitian data emisi GRK yang tinggi. Dalam hal perusahaan tidak terlibat pada mekanisme jual beli karbon namun memiliki alat ukur emisi atau Continuous Emission Monitoring Systems (CEMS) yang beroperasi selama minimal 97,5% dari kegiatan operasional, maka perusahaan dapat menggunakan pengukuran emisi CO2 dengan Tier tertinggi (Tier-3).
Gambar 15 Sistem Perhitungan Emisi GRK Berdasarkan Tier

Tabel 3 Faktor Emisi Default IPCC (Tier-1)
IPCC-2006 telah menggambarkan secara jelas data apa saja yang dibutuhkan untuk dapat menghitung emisi GRK menggunakan tingkatan Tier yang berbeda. Matriks di bawah ini menggambarkan tingkatan Tier dan kaitannya dengan metode penghitungan emisi GRK.

Tabel 4 Matriks Sistem Tier3
Tier
Data yang Diperlukan
Aktivitas
Faktor Emisi
Tier-1
Konsumsi bahan bakar
berdasarkan jenis bahan bakar
Standar Global dengan Faktor
Emisi berdasarkan database IPCC
Tier-2
Konsumsi bahan bakar
berdasarkan jenis bahan bakar
Standar Lokal dengan Faktor
Emisi berdasarkan database yang
relevan, dapat bersifat nasional, regional, unit aktivitas, dan lain-lain3 Tier-3 Konsumsi bahan bakar berdasarkan teknologi pembakaran Menggunakan sistem monitoring dan hasil pengukuran di lapangan/unit penambah emisi Sumber: IPCC (2019) 4.3 Metode Penghitungan Emisi Dalam melakukan kuantifikasi emisi, terdapat 6 (enam) langkah yang perlu dilakukan perusahaan, yaitu:
1.
Identifikasi proses penambah dan pengurang emisi. Mengidentifikasi aktivitas perusahaan yang menambah dan mengurangi emisi karbon yang akan dilaporkan, khususnya aktivitas yang relevan.
2.
Pemilihan dan pengumpulan data. Menentukan data apa saja yang dibutuhkan serta melakukan dokumentasi dan pengumpulan data.
3.
Pemilihan atau pengembangan metode kuantifikasi GRK.
Menentukan atau mengembangkan pendekatan untuk
kuantifikasi GRK.
3Kalkulator Hijau menggunakan FE Tier-2, dengan sumber informasi dari KESDM (lihat Tabel 3).

4.
Penghitungan Emisi GRK yang ditambahkan dan dikurangi.
Penghitungan emisi GRK berdasarkan model yang telah ditentukan.
5.
Asurans. Mendapatkan asurans pihak profesional terhadap kuantifikasi yang telah dilakukan.
6.
Publikasi. Publikasi hasil kuantifikasi emisi GRK yang telah mendapatkan asurans.
Perusahaan perlu mematuhi standar kuantifikasi emisi karbon yang berlaku sebagaimana langkah-langkah kuantifikasi emisi GRK di atas. Menimbang keterbatasan ruang lingkup Kalkulator Hijau, dalam hal terdapat sumber emisi lain yang materiil, perusahaan didorong untuk menghitung emisi GRK secara lebih luas dari yang disediakan Kalkulator Hijau.
Gambar 16 Langkah-Langkah Kuantifikasi Emisi
Penghitungan emisi GRK perlu didukung dengan pengendalian mutu/quality control (QC) dan penjaminan mutu/quality assurance (QA) sesuai amanat Peraturan Menteri Lingkungan Hidup dan

Kehutanan No. P.73/MenLHK/Setjen/Kum.1/12/2017, Peraturan Presiden Nomor 98 Tahun 2021, dan standar QC/QA lainnya yang berlaku.
Perusahaan perlu menunjuk personil yang bertanggung jawab untuk menilai dan memelihara kualitas data yang dikumpulkan dalam perhitungan emisi GRK. Sistem QC dirancang untuk:
a) Menyediakan mekanisme pengecekan rutin dan konsisten agar
data yang dikumpulkan memiliki integritas, benar, dan lengkap;
b) Mengidentifikasi dan mengatasi kesalahan dan kehilangan data;
c) Mendokumentasikan dan menyimpan semua data dan
informasi untuk kuantifikasi GRK dan mencatat semua aktivitas pengendalian mutu yang dilakukan.
Aktivitas QC meliputi pengecekan keakuratan data dan perhitungan, penggunaan prosedur standar yang sudah disetujui dalam menghitung emisi, pendugaan ketidakpastian (uncertainty), pendokumentasian data, serta pelaporan. Aktivitas QC juga meliputi reviu yang sifatnya teknis, antara lain terhadap data aktivitas, faktor emisi, dan hal lainnya yang digunakan dalam perhitungan emisi GRK.
Selain itu diperlukan juga QA untuk melakukan reviu/validasi atas laporan perhitungan emisi GRK perusahaan. QA dilaksanakan oleh pihak ketiga independen yang tidak melakukan perhitungan emisi GRK secara langsung, seperti akuntan publik. Proses reviu/validasi dilakukan setelah penghitungan emisi GRK selesai dilaksanakan dan sudah melewati proses QC. Kegiatan reviu ini bertujuan untuk memvalidasi bahwa perhitungan emisi GRK oleh perusahaan sudah mengikuti prosedur dan standar yang berlaku dan didukung oleh program QC yang efektif.

4.3.1 Identifikasi Proses Penambah dan Pengurang Emisi Langkah pertama dalam penghitungan emisi GRK adalah melakukan identifikasi aktivitas perusahaan yang menambah atau mengurangi emisi GRK.
Perusahaan perlu mengidentifikasi dan mendokumentasikan seluruh proses yang menambahkan dan mengurangi emisi GRK yang akan dilaporkan. Perusahaan perlu memasukkan seluruh jenis GRK yang relevan.
Proses yang menambah dan mengurangi GRK perlu diidentifikasi sesuai Kategori yang telah ditetapkan.
Dalam hal perusahaan melakukan kuantifikasi pengurangan GRK, maka perusahaan perlu mengidentifikasi dan mendokumentasikan seluruh proses pengurangan GRK yang berkontribusi signifikan.
Rincian mengenai proses yang diidentifikasi dan dikategorikan harus konsisten dengan metode kuantifikasi yang digunakan.
Perusahaan dapat mengecualikan proses yang kontribusinya tidak relevan. Dalam hal ini, perusahaan perlu mengidentifikasi dan menjelaskan kenapa proses tersebut dikecualikan dalam laporan.
Sejalan dengan itu, dalam hal perusahaan menggunakan Kalkulator Hijau, perusahaan perlu menginformasikan ruang lingkup proses penambah dan pengurang emisi yang akan dihitung dengan menggunakan Kalkulator Hijau sebagai berikut:
1.
Perusahaan perlu menguantifikasi setiap jenis GRK secara terpisah.
Untuk itu, perusahaan perlu mengungkapkan jenis-jenis GRK apa saja yang akan dikuantifikasi dan dilaporkan perusahaan.
Kalkulator Hijau saat ini hanya menyediakan alat bantu untuk menghitung jenis GRK berupa emisi karbon (CO2).

Dalam hal perusahaan melakukan kuantifikasi jenis GRK lainnya, perusahaan perlu mengungkapkannya secara jelas.
2.
Perusahaan perlu mengidentifikasi setiap aktivitas penambah dan pengurang emisi. Untuk itu, perusahaan perlu mengungkapkan aktivitas-aktivitas apa saja yang akan dikuantifikasi dan dilaporkan perusahaan.
Kalkulator Hijau saat ini hanya menyediakan alat bantu untuk menghitung aktivitas penambah dan pengurang emisi karbon sebagai berikut:
Sumber Penambah Emisi:
- Kategori 1.1: Emisi dari Mesin Bakar Tidak Bergerak
(Genset/Boiler).
- Kategori 1.2: Emisi dari Mesin Bakar Bergerak (Mobil/
Motor).
- Kategori 2: Emisi dari penggunaan Listrik yang dibeli dari
PLN.
Sumber Pengurang Emisi:
- Penggunaan Pembangkit Listrik tenaga Matahari (PLTS),
Air (PLTA) atau Angin (PLTB).
- Penggunaan Kendaraan Listrik.
- Carbon Offset dengan SPE yang diperoleh dari
Perdagangan Karbon, Instrumen Keuangan Hijau (antara lain obligasi hijau) yang memiliki SPE, atau aktivitas pengurangan karbon mandiri yang memperoleh SPE.
Dalam hal perusahaan menguantifikasi penambah dan pengurang emisi karbon dari sumber lain, perusahaan perlu mengungkapkannya secara jelas.

4.3.2 Pemilihan dan Pengumpulan Data
Langkah kedua dalam kuantifikasi emisi GRK adalah melakukan pemilihan dan pengumpulan data. Data yang dipilih dan dikumpulkan harus relevan dan sejalan dengan aktivitas penambah dan pengurang emisi yang telah diidentifikasi sebelumnya.
Perbankan dan pelaku usaha perlu memilih dan menggunakan metode kuantifikasi yang dapat meminimalkan ketidakpastian serta memiliki hasil yang akurat, konsisten, dan dapat direplikasi.
Metode kuantifikasi perlu mempertimbangkan kelayakan teknis dan biaya.

Catatan: Metode kuantifikasi adalah proses memperoleh data serta menentukan penambahan atau pengurangan emisi dari aktivitas perusahaan. Penambahan atau pengurangan GRK dapat diperoleh melalui pengukuran dengan menggunakan mesin ukur (atau melalui uji lab) atau melalui perhitungan (pemodelan).
Adapun, Kalkulator Hijau melakukan kuantifikasi emisi GRK melalui pendekatan perhitungan.
Perbankan dan pelaku usaha perlu menjelaskan dan mendokumentasikan data untuk setiap proses penambah atau pengurang emisi dan diklasifikasikan sebagai penambah atau pengurang emisi langsung atau tidak langsung. Perusahaan perlu menentukan dan mendokumentasikan karakteristik dari setiap data yang relevan.

Catatan: data yang digunakan untuk kuantifikasi meliputi data primer dan sekunder.
Sejalan dengan itu, dalam hal perusahaan menggunakan Kalkulator Hijau, perusahaan perlu menginformasikan data sumber penambah dan pengurang emisi yang sesuai dengan aktivitas penambah dan pengurang emisi yang telah diidentifikasikan sebelumnya.

1. Sumber Data Penambah Emisi:
a.
Kategori 1.1: Emisi dari Mesin Bakar Tidak Bergerak (Genset/ Boiler) Volume bahan bakar yang digunakan dalam satuan liter, kilogram atau Nm3.
b. Kategori 1.2: Emisi dari Mesin Bakar Bergerak (Mobil/Motor)
Volume bahan bakar yang digunakan dalam satuan liter.
c.
Kategori 2: Emisi dari penggunaan Listrik yang dibeli dari PLN Energi listrik yang digunakan dalam satuan kWh.

Dalam hal perusahaan belum mendokumentasikan pemakaian bahan bakar Mobil/Motor yang digunakan dalam satuan liter, IPCC memberikan alternatif perhitungan dengan menggunakan jarak tempuh berdasarkan jenis kendaraan.
2. Sumber Data Pengurang Emisi:
a.
Penggunaan Pembangkit Listrik tenaga Matahari, Air atau Angin Energi listrik yang digunakan dalam satuan kWh.
b. Penggunaan Kendaraan Listrik
Jarak tempuh kendaraan listrik berdasarkan jenis kendaraan.
c.
Carbon Offset dengan SPE
Nilai carbon offset yang diperoleh dari SPE yang dibeli di Bursa Karbon, Nilai carbon offset yang diperoleh dari Instrumen Keuangan Hijau (antara lain Obligasi Hijau) yang memiliki SPE,

Nilai carbon offset yang diperoleh dari aktivitas pengurangan karbon mandiri yang memperoleh SPE.
Dalam hal perusahaan memilih sumber data berbasis jarak tempuh untuk perhitungan emisi kendaraan yang dimiliki/dikontrol, maka perusahaan dapat mengelompokkan kendaraan yang dimiliki/ dikontrol ke dalam beberapa kelompok, misal:
Kelompok 1: Kendaraan city car dengan rata-rata jarak tempuh 20 km/liter.
Kelompok 2: Kendaraan Low MPV dengan rata-rata jarak tempuh 15 km/liter.
Kelompok 3: Kendaraan Sedan dengan rata-rata jarak tempuh 10 km/liter.
Kelompok 4: Kendaraan Truk dengan rata-rata jarak tempuh 5 km/liter.
Kelompok 5: Sepeda motor dengan rata-rata jarak tempuh 50 km/liter.
Catatan: Pengelompokan kendaraan bersifat fleksibel, perusahaan dapat menentukan kelompok yang berbeda (misal: Kelompok 1:
Kendaraan jenis MPV merek X dengan rata-rata jarak tempuh 18 km/ liter, Kelompok 2: Kendaraan jenis MPV merek Y dengan rata-rata jarak tempuh 15 km/liter). Penentuan kategori ditetapkan berdasarkan karakteristik kendaraan yang dimiliki perusahaan.

4.3.3 Pemilihan atau Pengembangan Model Perhitungan Emisi GRK Langkah ketiga dalam penghitungan emisi GRK adalah melakukan pemilihan atau pengembangan metode kuantifikasi GRK. Metode yang dipilih atau dikembangkan harus relevan dan sejalan dengan aktivitas penambah dan pengurang emisi serta sumber data yang telah diidentifikasi sebelumnya.
Dalam hal perusahaan tidak menggunakan metode pengukuran emisi GRK, perusahaan perlu memilih atau mengembangkan model untuk melakukan pendekatan perhitungan.
Model adalah representasi dari bagaimana data aktivitas dikuantifikasi menjadi penambah atau pengurang emisi GRK.
Model adalah simplikasi dari proses fisik dengan berbagai asumsi dan limitasi.
Perusahaan perlu menjelaskan dan mendokumentasikan justifikasi dalam pemilihan atau pengembangan model, dengan mempertimbangkan karakteristik model sebagai berikut:
i.
Bagaimana model secara akurat merepresentasikan
penambah dan pengurang emisi
ii.
Limitasi dari penggunaan
iii. Ketidakpastian dan ketelitian
iv. Replikasi dari hasil
v.
Akseptabilitas dari model
vi. Sumber dan tingkat pengakuan dari model
vii. Konsistensi dengan tujuan penggunaan

Catatan: Beberapa tipe model menghitung emisi dengan mengalikan data intensitas aktivitas dengan Faktor Emisi.

Perusahaan perlu menginformasikan model kuantifikasi emisi karbon yang dipilih atau dikembangkan. Model ini harus sesuai dengan aktivitas penambah dan pengurang emisi yang telah diidentifikasi sebelumnya.
Dalam hal perusahaan menggunakan Kalkulator Hijau, perusahaan perlu menginformasikan formula perhitungan emisi karbon sebagai berikut:
Model penghitungan emisi karbon dari mesin bakar Nilai Emisi Karbon = Konsumsi Bahan Bakar x Faktor Emisi atau Model penghitungan emisi karbon dari penggunaan listrik yang dibeli dari PLN Nilai Emisi Karbon = Konsumsi Listrik x Faktor Emisi atau Model penghitungan emisi karbon dari kendaraan berbasis jarak tempuh Nilai Emisi Karbon = Jarak Tempuh x Faktor Emisi 4.3.4 Tabel Faktor Emisi Terdapat dua faktor emisi yang disediakan dalam panduan ini, yaitu faktor emisi default IPCC-2006 (Tabel 3) dan faktor emisi CO2 nasional.
Adapun faktor emisi CO2 nasional mencakup FE bahan bakar fosil (Tabel
5) serta FE penggunaan listrik yang dibeli dari PLN (Tabel 6). Data FE
nasional tersebut bersumber dari KESDM. Dalam hal perusahaan ingin mendapatkan data Faktor Emisi ketenagalistrikan nasional yang lebih akurat berdasarkan wilayah, informasi tersebut dapat diperoleh dari laman KESDM4. FE nasional yang disediakan oleh Pemerintah Indonesia menjadi rujukan utama. Jika faktor emisi nasional tidak tersedia, perusahaan dapat menggunakan faktor emisi default IPCC-2006.
5Tabel 5 Faktor Emisi Bahan Bakar6
No
Bahan Bakar
Contoh Nama
Komersial
Satuan
FE Nasional (Tier 2)
Ton CO2/
TJ*
kg CO2 /
Satuan
Batubara
Batubara
kg
99,718
1,974
Briket Batubara
(Brown Coal
Briquettes)5
Briket Batubara
kg
97,50
2,018
Arang (Solid biofuels
charcoal)6
Arang
kg
112,00
3,304
Gas Alam
Gas Alam
Nm3
57,64
2,150
LPG
LPG
kg
65,37
3,015
LGV
LGV
kg
64,90
3,004
LNG
LNG
kg
57,27
2,699
Bensin RON 98
Pertamax Plus/
Turbo
Liter
68,91
2,310
Bensin RON 92
Pertamax
Liter
69,04
2,305
Bensin RON 90
Pertalite
Liter
69,29
2,309
Bensin RON 88
Premium
Liter
69,67
2,315
Avtur
Avtur
Liter
72,36
2,549
Minyak Tanah
Minyak Tanah
Liter
72,43
2,553
Minyak Solar CN 53
Pertadex
Liter
72,85
2,626
Minyak Solar CN 51
Dexlite
Liter
72,93
2,650
Minyak Solar CN 48
Bio Solar
Liter
73,28
2,673
Minyak Diesel
Minyak Diesel
(MDF)
Liter
74,52
2,779
Minyak Bakar
Minyak Bakar
(MFO)
Liter
77,90
3,100
4https://gatrik.esdm.go.id/frontend/download_index/?kode_category=emisi_pl 5Faktor emisi berdasarkan IPCC-2006.
6Faktor emisi berdasarkan IPCC-2006.

Tabel 6 Faktor Emisi Pembelian Listrik dari PLN
Keterangan
Satuan
Faktor Emisi per Satuan
(kg CO2/ kWh)
Faktor Emisi Ketenagalistrikan
Nasional
kWh
0,790
Perusahaan yang ingin melakukan kuantifikasi aktivitas penambah emisi dari mesin bakar tidak bergerak dengan bahan bakar lain (contoh: kayu bakar atau metana) atau ingin menggunakan Faktor Emisi yang berbeda (contoh: menggunakan Faktor Emisi Batubara yang berbeda karena perbedaan nilai kalori) perlu mengungkapkan hal ini dalam laporan yang dipublikasikan.
4.3.5 Alternatif Penentuan Faktor Emisi Kendaraan Bermotor Mengingat tidak semua perusahaan mendokumentasikan pemakaian volume bahan bakar pada kendaraan, maka untuk memudahkan perusahaan dalam mendokumentasikan sumber emisi, penghitungan emisi kendaraan bermotor dapat dilakukan berdasarkan jarak tempuh kendaraan.
Dalam hal perusahaan melakukan penghitungan emisi kendaraan bermotor berdasarkan jarak tempuh kendaraan, maka perusahaan perlu menentukan nilai efisiensi kendaraan bermotor. Nilai efisiensi kendaraan bermotor (km/liter) dapat diperoleh dari spesifikasi teknis yang dikeluarkan oleh produsen kendaraan bermotor atau pihak lainnya. Perusahaan juga dapat melakukan penghitungan secara mandiri dengan membagi jarak tempuh kendaraan dengan pemakaian bahan bakar selama periode tertentu. Perusahaan perlu mendokumentasikan dasar yang digunakan dalam penentuan nilai efisiensi kendaraan bermotor.

Selanjutnya, perusahaan perlu mengelompokkan kendaraan yang dimiliki atau dikontrol (leasing) berdasarkan jenis kendaraan. Perusahaan dapat mengkonversi Faktor Emisi Bahan Bakar menjadi Faktor Emisi berbasis jarak tempuh (kgCO2e/km) dengan formula sebagai berikut:
FE Jarak Tempuh (kgCO2e/km)
FE Bahan Bakar (kgCO2e/liter)
Nilai Efisiensi Kendaraan Bermotor (km/liter)
Contoh:
Perusahaan menentukan bahwa Kendaraan Kelompok city car merek X adalah Mobil dengan efisiensi rata-rata 20 km/liter.
Dengan demikian, maka penghitungan Faktor Emisi per kilometer perjalanan adalah sebagai berikut:
- Faktor Emisi dari Mobil Kelompok city car merek X dengan bahan
bakar bensin RON90 (Pertalite) adalah 2,309 kgCO2e / liter dibagi 20 km/liter = 0,115 kgCO2e/km (lihat Tabel 5).
Tabel 7 Contoh Konversi Faktor Emisi RON90 (Pertalite)
Berdasarkan Kelompok Kendaraan
Kelompok Kendaraan
Satuan
Faktor Emisi per Satuan
(kg CO2e/km)
Kelompok 1 City Car Merek X
(rata-rata 20 km/liter)
km
0,115
Kelompok 2 City Car Merek Y
(rata-rata 15 km/liter)
km
0,154
Kelompok 3 MPV
(rata-rata 10 km/liter)
km
0,231
Kelompok 4 Minibus
(rata-rata 5 km/liter)
km
0,462
Kelompok 5 Sepeda Motor
(rata-rata 50 km/liter)
km
0,046

4.3.6 Penghitungan Emisi GRK
Setelah sumber emisi teridentifikasi dan terdokumentasi, berdasarkan model yang telah dipilih, perusahaan dapat membuat kertas kerja untuk menghitung emisi GRK. Nilai emisi (kgCO2e) adalah hasil perkalian antara konsumsi bahan bakar, listrik, atau jarak tempuh kendaraan, dikalikan dengan Faktor Emisi untuk masing-masing sumber emisi.
1. Contoh penghitungan emisi dari mesin bakar statis

Perusahaan memiliki 3 (tiga) Genset dengan bahan bakar berupa Minyak Bakar (MFO) dan 1 (satu) Boiler dengan bahan bakar berupa Batubara.
Total pemakaian MFO untuk Genset adalah 1.000 liter.

(berdasarkan pada data total pembelian MFO dikurangi persediaan pada akhir bulan laporan) Total pemakaian Batubara untuk Boiler adalah 2.500 kg.

(berdasarkan pada data total pembelian batubara dikurangi persediaan pada akhir bulan laporan).

Dengan demikian, maka penghitungan Nilai Emisi Genset dan Boiler adalah sebagai berikut:
- Nilai Emisi dari pemakaian MFO = 1.000 liter x 3,100 kgCO2e/
liter = 3.100 kgCO2e.
- Nilai Emisi dari pemakaian Batubara = 2.500 kg x 1,974
kgCO2e/kg = 4.935 kgCO2e

2. Contoh penghitungan emisi dari mesin bakar bergerak
Contoh 1:
Perusahaan memiliki 30 unit mobil berbahan bakar Bensin (RON90 – Pertalite) dan 25 unit mobil berbahan bakar Solar (CN53 – Pertadex).
Total pemakaian Pertalite selama periode pelaporan adalah 3.700 liter dan total pemakaian Pertadex adalah 2.400 liter.

Dengan demikian, maka perhitungan Nilai Emisi kendaraan adalah sebagai berikut:
- Nilai emisi dari pemakaian mobil bensin (RON90 – Pertalite)
adalah 3.700 liter x 2,309 kgCO2e/liter = 8.543,3 kgCO2e.
- Nilai emisi dari pemakaian mobil solar (CN53 – Pertadex)
adalah 2.400 liter x 2,626 kgCO2e/liter = 6.302,4 kgCO2e Contoh 2:
Perusahaan memiliki:
- 20 unit mobil city car yang menggunakan Bensin (RON90
– Pertalite) dengan rata-rata efisiensi 20 km/liter.
- 10 unit MPV Merek X yang menggunakan Bensin (RON90
– Pertalite) dengan rata-rata efisiensi 15 km/liter.
- 25 unit MPV Merek Y yang menggunakan Solar (CN53
– Pertadex) dengan rata-rata efisiensi 15 km/liter.
Total jarak tempuh mobil:
- city car (Pertalite) adalah 6.700 km dan
- mobil MPV Merek X (Pertalite) adalah 3.400 km.
- mobil MPV Merek Y (Solar) adalah 7.600 km.

Dengan demikian, maka penghitungan Nilai Emisi kendaraan adalah sebagai berikut:
- Nilai emisi Mobil city car (Pertalite) = 6.700 km x 2,309 kgCO2/
liter ÷ 20 km/liter = 773,5 kgCO2e
- Nilai emisi Mobil MPV Merek X (Pertalite) = 3.400 km x 2,309
kgCO2e/liter ÷ 15 km/liter = 523,4 kgCO2e
- Nilai emisi Mobil MPV Merek Y (Pertadex) = 7.600 km x 2,626
kgCO2e/liter ÷ 15 km/liter = 1.330,5 kgCO2e
3. Contoh penghitungan emisi karbon dari penggunaan listrik
yang dibeli dari PLN
Perusahaan memiliki 5 (lima) kantor cabang dengan total penggunaan listrik yang dibeli dari PLN selama periode pelaporan sebesar 45.000 kWh.

Dengan demikian, maka penghitungan Nilai Emisi dari penggunaan listrik yang dibeli dari PLN adalah sebagai berikut:
- Nilai emisi penggunaan listrik yang dibeli dari PLN =
45.000 kWh x 0,790 kgCO2e/kWh= 35.550 kgCO2e.
Catatan:
Dalam hal perusahaan menggunakan listrik yang dibeli dari pihak lain, perusahaan perlu menentukan Faktor Emisi dari listrik yang dibeli.
Dalam hal perusahaan ingin menggunakan Faktor Emisi yang lebih akurat sesuai wilayah operasional perusahaan, data Faktor Emisi ketenagalistrikan per wilayah Indonesia dapat diunduh pada laman Kementerian ESDM.

4. Contoh penghitungan carbon offset

Faktor Emisi dari carbon offset bersumber dari SPE yang dimiliki perusahaan. Terdapat 3 (tiga) cara memperoleh SPE Membeli SPE di Bursa Karbon Membeli obligasi hijau yang memiliki SPE Melakukan sertifikasi untuk memperoleh SPE atas aktivitas pengurangan emisi perusahaan Contoh:

Perusahaan membeli SPE dari Bursa Karbon sebesar 1.000 ton CO2 dengan harga Rp30 juta per ton CO2 Nilai carbon offset = 1.000 ton CO2 Catatan:
Tidak semua instrumen keuangan hijau mendapatkan SPE, sehingga tidak semua instrumen keuangan hijau dapat diakui sebagai carbon offset.
Contoh sertifikasi atas aktivitas pengurang emisi adalah aktivitas penanaman pohon dalam rangka corporate social responsibility (CSR) yang kemudian disertifikasi sehingga memperoleh SPE.
5. Contoh penghitungan pengurang emisi dari Energi Baru &
Terbarukan

Nilai pengurang emisi dari aktivitas penggunaan listrik yang bersumber dari Pembangkit Listrik Tenaga Surya (PLTS), Pembangkit Listrik Tenaga Air (PLTA), dan Pembangkit Listrik Tenaga Angin (PLTB) diakui sebesar jumlah emisi yang seharusnya dihasilkan seandainya perusahaan menggunakan listrik yang dibeli dari PLN.

Contoh:
Perusahaan memasang PLTS di 10 kantor cabang dengan total listrik yang dihasilkan selama periode pelaporan sebesar 45.000 kWh.
Nilai pengurang emisi dari PLTS = 45.000 kWh x 0,790 kgCO2e/kWh = 35.550 kgCO2e Catatan:
Dalam hal perusahaan ingin menggunakan Faktor Emisi yang lebih akurat sesuai wilayah operasional perusahaan, data Faktor Emisi ketenagalistrikan per wilayah Indonesia dapat diunduh pada laman Kementerian ESDM.
6. Contoh penghitungan pengurang emisi dari Kendaraan Listrik

Nilai pengurang emisi dari aktivitas pemakaian Kendaraan Listrik diakui sebesar jumlah emisi yang seharusnya dihasilkan seandainya perusahaan menggunakan kendaraan berbahan bakar bensin sesuai kategori kendaraan listrik.
Contoh:
Perusahaan telah menetapkan mobil city car bensin RON90 (Pertalite) dengan jarak tempuh rata-rata 20 km/liter sebagai kelompok 1.
Perusahaan memiliki 5 (lima) unit mobil listrik yang kemampuan dan kapasitasnya setara dengan mobil city car di kelompok 1 dan ditetapkan sebagai mobil listrik setara kelompok 1.
Total jarak tempuh mobil listrik setara kelompok 1 selama periode pelaporan adalah 6.700 km.

Nilai pengurang emisi Mobil listrik setara Kelompok 1 = 6.700 km x 2,309 kgCO2e/liter ÷ 20 km/liter = 773,5 kgCO2e Catatan:

Meskipun mobil listrik menjadi pengurang emisi, namun di sisi lain perusahaan tetap mencatat pemakaian listrik untuk pengisian daya mobil listrik sebagai penambah emisi secara terpisah (Scope 2 / Kategori 2).
4.3.7 Penentuan Tahun Dasar
Sesuai dengan ISO 14064-1:2018, pengguna aplikasi perlu menetapkan dan menguantifikasi emisi tahun dasar.
Pengguna aplikasi perlu menetapkan tahun dasar historis untuk penambah dan pengurang GRK untuk tujuan perbandingan atau untuk evaluasi program penurunan GRK atau tujuan lainnya.
Tahun dasar dari penambah atau pengurang GRK dapat menggunakan hasil kuantifikasi untuk periode tertentu di masa lalu (Misal: periode 1 tahun atau periode sebagian tahun (dalam hal aktivitas perusahaan dipengaruhi oleh musim), atau rata-rata dari beberapa periode, misalnya rata-rata beberapa tahun).
Jika informasi penambah atau pengurang GRK di masa lampau tidak tersedia, maka perusahaan dapat menggunakan periode kuantifikasi GRK untuk pertama kali sebagai tahun dasar.
Pada umumnya, tahun dasar yang digunakan adalah tahun 2010 atau 2015. Mengingat banyak perusahaan tidak memiliki informasi tahun dasar berdasarkan data historis, tahun dasar dapat ditetapkan berdasarkan hasil perhitungan pertama kali (misalnya, tahun 2024).
Kalkulator Hijau memberikan alternatif metode evaluasi kinerja dengan membandingkan hasil aktivitas pengurangan emisi GRK dan carbon offset dengan emisi GRK business-as-usual (BAU) dengan formula sebagai berikut:
Penambahan Emisi Karbon + Pengurangan Emisi Karbon EBT & Kendaraan Listrik Rasio Pengurangan Emisi Karbon Pengurangan Emisi Karbon EBT & Kendaraan Listrik + Carbon Offset Contoh:
Perusahaan menambah emisi GRK sebesar 64.000 kgCO2e selama tahun 2024.
Kemudian perusahaan membeli Obligasi Hijau senilai Rp1 juta dengan nilai carbon offset sebesar 15.000 kgCO2e.
Selain itu, perusahaan juga memasang PLTS yang menghasilkan total 20.000 kWh sepanjang 2024.
Perhitungan:
- Pengurangan Emisi dari PLTS = 20.000 kWh x 0,790 kgCO2e / kWh
= 15.800 kgCO2e
- Rasio Pengurangan Emisi = (15.800 kgCO2e + 15.000 kgCO2e)
÷ (64.000 kgCO2e + 15.800 kgCO2e) = 38,60%
Dengan demikian, perusahaan berhasil mengurangi emisi GRK sebesar 38,60% dibandingkan dengan kondisi BAU.

5.1 Definisi
Undang-Undang No. 4 Tahun 2023 tentang Pengembangan dan Penguatan Sektor Keuangan (PPSK) pasal 35B memberikan kewenangan pengaturan dan pengembangan Keuangan Berkelanjutan kepada Bank Indonesia. Sejalan dengan mandat tersebut, guna mendukung pengembangan ekosistem ekonomi dan keuangan berkelanjutan, Bank Indonesia bersama Kementerian Koordinator Bidang Kemaritiman dan Investasi menghadirkan Aplikasi Kalkulator Hijau yang dilengkapi dengan Buku Panduan.
Kalkulator Hijau merupakan alat bantu penghitungan emisi yang dapat digunakan secara mudah, voluntarily dan gratis oleh perbankan dan pelaku usaha untuk menghitung emisi gas rumah kaca yang dihasilkannya.
Kalkulator Hijau diharapkan dapat meningkatkan transparansi dan akuntabilitas perbankan dan pelaku usaha dalam pelaporan emisi serta mendukung pengembangan strategi pengurangan emisi dalam rangka menuju ekonomi emisi.
Dengan menggunakan aplikasi Kalkulator Hijau, pengguna aplikasi dapat menghitung total sumber penambah emisi yang dihasilkan, Panduan Penggunaan Aplikasi Kalkulator Hijau dikurangi dengan total sumber pengurang dan penghindaran emisi, sehingga menghasilkan nilai rasio pengurangan emisi (dibandingkan aktivitas business as usual). Adapun ruang lingkup Kalkulator Hijau, mengacu pada SNI ISO 14064-1:2018, meliputi sumber penambah emisi, dan sumber pengurang dan penghindaran emisi adalah sebagai berikut.
(i) Sumber Penambah Emisi terdiri dari:
Scope 1.a : Emisi dari mesin bakar tidak bergerak seperti genset, pemanas air, kompor.
Scope 1.b : Emisi dari mesin bakar bergerak seperti mobil, motor, dan kendaraan lainnya.
Scope 2 : Emisi dari pemakaian listrik yang berasal dari Perusahaan Listrik Negara (PLN).
(ii) Sumber pengurang dan aktivitas penghindaran emisi terdiri dari:
Carbon Offset dengan Sertifikat Pengurangan Emisi (SPE) yang diperoleh dari Perdagangan Karbon, Instrumen Keuangan Hijau (antara lain obligasi hijau) yang memiliki SPE, atau aktivitas pengurangan karbon mandiri yang memperoleh SPE.
Penggunaan Pembangkit Listrik Tenaga Matahari (PLTS), Air (PLTA) atau Bayu/Angin (PLTB).
Penggunaan Kendaraan Listrik.

Gambar 17 Ruang Lingkup Pengembangan Kalkulator Hijau
Dari berbagai jenis emisi gas rumah kaca (GRK), untuk pengembangan tahap awal, Kalkulator Hijau masih difokuskan pada penghitungan emisi karbon sebagai emisi yang paling besar porsinya dalam emisi GRK. Pada tahap awal (Kalkulator Hijau v1.0), ruang lingkup Kalkulator Hijau masih terbatas pada penghitungan emisi dari penggunaan bahan bakar (Scope 1) dan listrik (Scope 2).
Kedepannya, ruang lingkup pengembangan Kalkulator Hijau akan terus diperluas secara bertahap agar sejalan dengan perkembangan global. Penghitungan sumber emisi dari kategori 1 yang belum masuk dalam penghitungan saat ini7 serta kategori 38 akan dilengkapi dalam tahap pengembangan selanjutnya. Secara lebih spesifik, sumber emisi, formula, dan faktor emisi pada Kalkulator Hijau akan terus diperbaharui agar semakin lengkap sejalan 7meliputi pertanian, kehutanan dan penggunaan lahan; proses industri; dan kebocoran emisi.
8meliputi pembiayaan/investasi; perjalanan dinas; kertas; logistik via pihak ketiga; sampah serta aktivitas lainnya. Emisi tidak langsung yang terjadi pada rantai nilai entitas, baik hulu (pemasok) maupun hilir (penjualan/pelanggan), dengan mengacu pada Greenhouse Gas Protocol Corporate Value Chain Accounting and Reporting Standard (2011).

dengan perkembangan kapasitas dan kemampuan perusahaan serta perkembangan standar global.
Penghitungan emisi GRK pada Kalkulator Hijau menggunakan faktor emisi nasional (faktor emisi berdasarkan sample nasional9), kecuali untuk emisi briket batubara dan arang yang menggunakan faktor emisi global (faktor emisi berdasarkan sample internasional/IPCC10).
11Tabel 8 Faktor Emisi Bahan Bakar12
No
Bahan Bakar
Contoh Nama
Komersial
Satuan
FE Nasional (Tier 2)
Ton
CO2/ TJ*
kg CO2 /
Satuan
Batubara
Batubara
kg
99,718
1,974
Briket Batubara (Brown
Coal Briquettes)11
Briket Batubara
kg
97,50
2,018
Arang (Solid biofuels
charcoal)12
Arang
kg
112,00
3,304
Gas Alam
Gas Alam
Nm3
57,64
2,150
LPG
LPG
kg
65,37
3,015
LGV
LGV
kg
64,90
3,004
LNG
LNG
kg
57,27
2,699
Bensin RON 98
Pertamax Plus/
Turbo
Liter
68,91
2,310
Bensin RON 92
Pertamax
Liter
69,04
2,305
Bensin RON 90
Pertalite
Liter
69,29
2,309
Bensin RON 88
Premium
Liter
69,67
2,315
Avtur
Avtur
Liter
72,36
2,549
Minyak Tanah
Minyak Tanah
Liter
72,43
2,553
Minyak Solar CN 53
Pertadex
Liter
72,85
2,626
Minyak Solar CN 51
Dexlite
Liter
72,93
2,650
Minyak Solar CN 48
Bio Solar
Liter
73,28
2,673
9Tier 2
10Tier 1
11Faktor emisi berdasarkan IPCC-2006.
12Faktor emisi berdasarkan IPCC-2006.

No
Bahan Bakar
Contoh Nama
Komersial
Satuan
FE Nasional (Tier 2)
Ton
CO2/ TJ*
kg CO2 /
Satuan
Minyak Diesel
Minyak Diesel
(MDF)
Liter
74,52
2,779
Minyak Bakar
Minyak Bakar
(MFO)
Liter
77,90
3,100
Tabel 9 Faktor Emisi Pembelian Listrik dari PLN
Keterangan
Satuan
Faktor Emisi per Satuan
(kg CO2/ kWh)
Faktor Emisi Ketenagalistrikan
Nasional
kWh
0,790
Sumber: Kementerian Energi dan Sumber Daya Mineral dan K/L terkait.
5.2 Panduan Penggunaan Aplikasi Kalkulator Hijau 5.2.1 Modul Selamat Datang 5.2.1.1 Fungsi Selamat Datang Langkah awal untuk mengakses Aplikasi Kalkulator Hijau dapat dilakukan dengan cara sebagai berikut:
1.
Unduh dan install Aplikasi
”Kalkulator Hijau” berbasis
smartphone (Android dan iOS).
Aplikasi dapat diunduh dari App
Store untuk iOS atau Play Store
untuk Android.
Gambar 18 Fungsi Selamat Datang

2.
Buka Aplikasi ”Kalkulator Hijau” yang telah diunduh dan di-install.
3.
Selanjutnya akan muncul halaman Selamat Datang. Untuk melanjutkan, dapat mengklik tombol 'Mulai' pada bagian bawah.
5.2.2 Modul Penghitungan
5.2.2.1 Fungsi Input Nama Perusahaan dan Periode Penghitungan Pengguna dapat melakukan penginputan ”Nama Perusahaan” dan ”Periode Penghitungan” pada Halaman Beranda. Nama Perusahaan adalah Perusahaan yang menjadi objek penghitungan emisi gas rumah kaca. Selanjutnya untuk melakukan penghitungan emisi, pengguna dapat menginput sumber penambah emisi dengan cara mengklik Scope 1a. Emisi Mesin Bakar Statis.
Gambar 19 Fungsi Input Nama
Perusahaan dan Periode
Perhitungan

5.2.3 Modul Penghitungan Sumber Penambah Emisi
5.2.3.1 Fungsi Penghitungan Sumber Penambah Emisi - Scope 1a Emisi Bahan Bakar Statis Pengguna dapat menginput sumber penambah emisi Scope 1a Emisi dari penggunaan mesin bakar statis (mesin tidak bergerak), dengan cara:
1.
Memilih jenis bahan bakar yang digunakan melalui dropdown opsi bahan bakar. Opsi bahan bakar yang dapat dipilih antara lain mencakup: Batubara, Briket Batubara, Arang, Gas Alam, LPG, LNG, LGV, Avtur, Minyak Tanah, Minyak Solar CN53, Minyak Solar CN51, Minyak Solar CN48, Minyak Diesel, Minyak Bakar, Bensin RON98, Bensin RON92, Bensin RON90, Bensin RON88.
2.
Menginput jumlah pemakaian bahan bakar dalam unit bahan bakar tertentu.
3.
Menyimpan isian form dan memperoleh hasil kalkulasi subtotal emisi dengan mengklik tombol Tambah.
Apabila form Emisi Scope 1a telah selesai diisi, pengguna dapat kembali ke Halaman Beranda melalui tombol ‘Back’ atau tombol ‘Ke Menu Awal’ dan menggunakan tombol ‘Selanjutnya’ untuk melanjutkan ke submenu Scope 1b.

Gambar 20 Fungsi Penghitungan Sumber Penambah Emisi - Scope 1a Emisi
Bahan Bakar Statis
5.2.3.2 Fungsi Penghitungan Sumber Penambah Emisi - Scope 1b Emisi Bahan Bakar Bergerak Pengguna dapat menginput sumber penambah emisi Scope 1b Emisi dari penggunaan mesin bakar bergerak, dengan cara:
1.
Memilih Dasar Penghitungan Emisi, baik dengan pendekatan Jumlah Pemakaian atau pendekatan Jarak Tempuh.

2.
Pada opsi pendekatan Jumlah Pemakaian, pengguna:
a.
Memilih jenis bahan
bakar yang digunakan
melalui dropdown opsi
bahan bakar. Opsi bahan
bakar yang dapat dipilih
antara lain mencakup:
Bensin RON98, Bensin
RON92, Bensin RON90, Bensin RON88, Minyak
Solar CN53, Minyak
Solar CN51, Minyak Solar
CN48.
b. Menginput jumlah
pemakaian bahan bakar
dalam unit bahan bakar
tertentu.
c.
Menyimpan isian form
dan memperoleh hasil
kalkulasi subtotal emisi
melalui mengklik tombol
Tambah.
Gambar 21 Fungsi Scope 1b Emisi
Bahan Bakar Bergerak – Jumlah
Pemakaian

3.
Pada opsi pendekatan Jarak Tempuh, pengguna:
a.
Memilih jenis bahan
bakar yang digunakan
melalui dropdown opsi
bahan bakar. Opsi bahan
bakar yang dapat dipilih
antara lain mencakup:
Bensin RON98, Bensin
RON92, Bensin RON90, Bensin RON88, Minyak
Solar CN53, Minyak
Solar CN51, Minyak
Solar CN48.
b. Menginput efisiensi
penggunaan bahan
bakar dalam unit Km/
Liter.
c.
Menginput jarak tempuh
kendaraan bergerak
dalam unit Kilometer
(Km).
d. Menyimpan isian form
dan memperoleh hasil
kalkulasi subtotal emisi
melalui mengklik tombol
Tambah.
Gambar 22 Fungsi Scope 1b Emisi
Bahan Bakar Bergerak – Jarak Tempuh

4.
Apabila form Emisi Scope 1b telah selesai diisikan, pengguna dapat kembali ke Halaman Beranda melalui tombol ‘Back’.
Selain itu, pengguna dapat menggunakan tombol ‘Sebelumnya’ untuk kembali ke submenu Scope 1a, dan menggunakan tombol ‘Selanjutnya’ untuk melanjutkan ke submenu Scope 2.
5.2.3.3 Fungsi Penghitungan Sumber Penambah Emisi - Scope 2 Saat pengguna mengklik sub menu ini, pengguna dapat menginput sumber penambah emisi Scope 1b Emisi yang dihasilkan dari pemakaian listrik yang berasal dari Perusahaan Listrik Negara, dengan cara:
1.
Memilih jenis sumber penambah emisi dari pemakaian listrik melalui dropdown opsi sumber penambah emisi. Opsi bahan bakar yang tersedia adalah Listrik PLN.
2.
Mengisikan informasi jumlah pemakaian listrik yang dibeli dari PLN dalam satuan kWh.
3.
Menyimpan isian form dan memperoleh hasil kalkulasi subtotal emisi melalui mengklik tombol ‘Tambah’.
Apabila form Emisi Scope 2 telah selesai diisikan, pengguna dapat kembali ke Halaman Beranda melalui tombol Back. Selain itu, pengguna dapat menggunakan tombol ‘Sebelumnya’ untuk kembali ke submenu scope 1 dan menggunakan tombol ‘Selanjutnya’ untuk melanjutkan ke submenu carbon offset.

Gambar 23 Fungsi Sumber Penambah Emisi - Scope 2
5.2.4 Modul Penghitungan Sumber Pengurang dan
Penghindaran Emisi
5.2.4.1 Fungsi Penghitungan Sumber Carbon Offset dari Pasar Karbon, Obligasi Hijau, dan Aktivitas Lainnya Pengguna dapat mengisi penghitungan sumber pengurangan dan penghindaran emisi pada sub menu Carbon Offset Pasar Karbon, Obligasi Hijau, dan Aktivitas Lainnya dengan cara:

1.
Memilih jenis sumber carbon
offset melalui dropdown opsi.
Opsi bahan bakar yang dapat
dipilih antara lain mencakup:
Pasar Karbon, Obligasi hijau, atau Aktivitas Lainnya.
2.
Mengisi nilai (Rupiah).
3.
Mengisi nilai carbon offset
(KgCO2e) dari sertifikat
pengurang emisi yang dimiliki.
4.
Menyimpan isian form dan
memperoleh hasil kalkulasi
subtotal carbon offset melalui
mengklik tombol ‘Tambah’.
Apabila form Pasar Karbon, Obligasi Hijau, dan Aktivitas Lainnya telah selesai diisikan, pengguna dapat kembali ke Halaman Beranda melalui tombol ‘Back’. Selain itu, pengguna dapat menggunakan tombol ‘Sebelumnya’ untuk kembali ke submenu Scope 2 dan menggunakan tombol ‘Selanjutnya’ untuk melanjutkan ke submenu Sumber Pengurang Emisi dari Pemanfaatan Kendaraan Listrik.
Gambar 24 Fungsi Perhitungan
Sumber Carbon offset dari Pasar
Karbon, Obligasi Hijau, dan Aktivitas
Lainnya

5.2.4.2 Fungsi Penghitungan Sumber Pengurang Emisi dari Pemanfaatan Kendaraan Listrik Pengguna dapat mengisi penghitungan sumber pengurangan dan penghindaran emisi dari Pemanfaatan Kendaraan Listrik dengan cara:
1.
Memilih Penyetaraan Jenis Bahan Bakar melalui dropdown opsi.
Opsi bahan bakar yang dapat dipilih antara lain mencakup: Bensin RON98, Bensin RON92, Bensin RON90, Bensin RON88, Minyak Solar CN53, Minyak Solar CN51, Minyak Solar CN48.
2.
Mengisi informasi Efisiensi Penggunaan Bahan Bakar dalam satuan Km/Liter.
3.
Mengisi informasi Jarak Tempuh penggunaan Kendaraan Listrik dalam satuan Km.
4.
Menyimpan isian form dan memperoleh hasil kalkulasi subtotal pengurang emisi melalui mengklik tombol Tambah.
Apabila form Pemanfaatan Kendaraan Listrik telah selesai diisikan, pengguna dapat kembali ke Halaman Beranda melalui tombol ‘Back’.
Selain itu, pengguna dapat menggunakan tombol ‘Sebelumnya’ untuk kembali ke submenu carbon offset dan menggunakan tombol ‘Selanjutnya’ untuk melanjutkan ke submenu penghitungan sumber pengurang emisi dari pemanfaatan sumber energi baru dan terbarukan (EBT).

Gambar 25 Fungsi Penghitungan Sumber Pengurangan Emisi dari Pemanfaatan
Kendaraan Listrik
5.2.4.3 Fungsi Penghitungan Sumber Pengurangan Emisi dari Pemanfaatan Sumber Energi Baru dan Terbarukan Pengguna dapat menginput penghitungan sumber pengurangan dan penghindaran emisi dari Pemanfaatan Sumber Energi Baru dan Terbarukan dengan cara:

1.
Memilih Aktivitas Penghemat Emisi melalui
dropdown opsi. Opsi yang
dapat dipilih antara lain:
PLTB (Bayu/Angin), PLTA
(Air), dan/atau PLTS (Surya).
2.
Mengisi informasi Jumlah
Pemakaian energi dari
Sumber Energi Baru dan
Terbarukan dalam satuan
kWh.
3.
Menyimpan isian form dan
memperoleh hasil kalkulasi
subtotal pengurang emisi
melalui mengklik tombol
Tambah.
Apabila form Pemanfaatan
Sumber Energi Baru dan
Terbarukan telah selesai diisi, pengguna dapat kembali ke Halaman Beranda melalui tombol ‘Back’. Selain itu, pengguna dapat menggunakan tombol ‘Sebelumnya’ untuk kembali ke submenu penghitungan sumber pengurang emisi dari pemanfaatan kendaraan listrik; dan menggunakan tombol ‘Selesai’ untuk kembali ke Halaman Beranda.
Gambar 26 Fungsi Penghitungan Sumber
Pengurangan Emisi dari Pemanfaatan
Sumber Energi Baru dan Terbarukan

5.2.5 Modul Rekapitulasi Penghitungan
5.2.5.1 Fungsi Rekapitulasi Penghitungan dalam Aplikasi Fungsi ini menampilkan rekapitulasi Penghitungan dengan data bersumber dari hasil input pada Form Sumber Penambah Emisi dan Form Sumber Pengurangan/Penghematan Emisi.
Fungsi rekapitulasi penghitungan
emisi menampilkan nama perusahaan
dan periode penghitungan emisi
yang dilakukan yang telah diinput
sebelumnya.
Pengguna dapat melihat
Rekapitulasi Penghitungan dengan
cara mengklik icon ’Rekapitulasi’
Dalam hal data belum diisi oleh
pengguna, maka hasil rekapitulasi
tidak dapat dilihat dan muncul
tambahan catatan peringatan kepada
pengguna pada halaman Rekapitulasi
Penghitungan.
5.2.5.2 Fungsi Rekapitulasi Penghitungan dalam Aplikasi Fungsi Rekapitulasi Penghitungan Aplikasi Kalkulator Hijau dalam PDF memungkinkan pengguna untuk dapat mengunduh rekapitulasi hasil Penghitungan emisi dalam format PDF sesuai dengan opsi Bahasa yang dipilih pengguna (Bahasa Indonesia atau Bahasa Inggris).
Gambar 27 Fungsi Rekapitulasi
Penghitungan dalam Aplikasi

Pengguna dapat mengunduh Rekapitulasi Penghitungan dalam format PDF dengan cara mengklik icon unduh
Gambar 28 Fungsi Rekapitulasi Penghitungan dalam PDF

5.2.6 Modul Faktor Emisi
Pengguna dapat melihat informasi Faktor Emisi yang memuat Jenis Sumber Emisi, Satuan, dan Nilai Faktor Emisi dengan cara mengakses halaman Tabel Faktor Emisi dengan mengklik menu ’Faktor Emisi’
Gambar 29 Fungsi Faktor Emisi

5.2.7 Modul Tentang
Pengguna dapat melihat informasi umum serta kebijakan privasi penggunaan aplikasi Kalkulator Hijau dengan cara mengakses halaman Tentang dengan mengklik menu ’Tentang’
Gambar 30 Fungsi Tentang

Perubahan iklim membawa dampak ganda bagi Indonesia. Di satu sisi, risiko yang signifikan muncul dalam bentuk risiko fisik dan risiko transisi. Hal ini dapat berimplikasi negatif terhadap ketahanan pangan, infrastruktur, hingga perekonomian dan sistem keuangan. Di sisi lain, peluang juga terbuka untuk pengembangan ekonomi hijau, seperti melalui pengembangan energi baru dan terbarukan, wisata ramah lingkungan, dan industri sirkular.
Indonesia telah menunjukkan komitmennya dalam mengatasi perubahan iklim dengan meratifikasi Paris Agreement pada tahun 2016, dan diperkuat dengan Enhanced NDC pada tahun 2021.
Komitmen ini diwujudkan melalui NDC yang menargetkan penurunan emisi GRK pada tahun 2030 sebesar 31,89% dari emisi pada business as usual (BAU) dengan usaha sendiri atau 43,20% dari emisi pada BAU dengan bantuan internasional.
Sebagai bagian dari upaya global, IFRS Foundation telah menerbitkan standar pengungkapan keberlanjutan global. Standar ini mengatur hal-hal yang perlu diungkapkan perusahaan mengenai tata kelola, strategi, manajemen risiko, serta target dan metrik terkait keberlanjutan. Standar ini turut mendorong perusahaan Penutup untuk menguantifikasi dan melaporkan emisi GRK yang dihasilkan aktivitasnya. Hal ini mendorong transparansi dan akuntabilitas perusahaan dalam upaya penanggulangan perubahan iklim.
Guna mendukung upaya kuantifikasi dan pelaporan emisi GRK perusahaan, Bank Indonesia dan Kementerian Koordinator bidang Kemaritiman dan Investasi bekerja sama mengembangkan Alat Penghitungan Emisi Karbon. Penjelasan atas Alat Penghitungan tersebut terdapat dalam Buku Panduan Penghitungan Emisi Karbon Perusahaan (Kalkulator Hijau). Buku panduan ini diharapkan dapat membantu perusahaan dan publik, terutama para pelaku usaha yang belum diatur secara khusus (a.l. perdagangan karbon dan lain-lain), untuk menghitung emisi karbon dari kegiatan usahanya. Kalkulator Hijau dapat digunakan secara voluntary/optional dan gratis, serta diharapkan dapat meningkatkan transparansi dan akuntabilitas perusahaan dalam pelaporan emisi GRK. Dengan demikian, Kalkulator Hijau dapat membantu perusahaan dalam mengembangkan strategi pengurangan emisi GRK.
Buku panduan ini disusun dengan mengacu pada Panduan Penghitungan Emisi Gas Rumah Kaca yang dikeluarkan oleh IPCC, GHG Protocol Corporate Accounting and Reporting, dan ISO 14064- 1:2018. Adapun, faktor emisi yang digunakan mengacu pada hasil riset Kementerian ESDM dan telah memperoleh masukan dan konfirmasi dari KLHK, serta didiskusikan dengan Tim Panel Metodologi GRK Nasional, dan berbagai pemangku kepentingan lainnya.
Kalkulator Hijau dirancang untuk memberikan panduan penghitungan emisi karbon yang berkaitan dengan pemakaian bahan bakar dan energi listrik. Apabila perusahaan memiliki sumber emisi GRK yang bersifat materiil yang berada di luar cakupan Kalkulator Hijau, maka perusahaan direkomendasikan untuk menghitung emisi

GRK dimaksud dengan metode lain. Kedepannya, Kalkulator Hijau akan diperbaharui secara bertahap (living tools) melalui perluasan ruang lingkup aktivitas penghasil emisi yang diperhitungkan, antara lain mencakup aktivitas-aktivitas dengan kontribusi tinggi terhadap emisi GRK nasional, dengan turut bersinergi dengan Kementerian/ Lembaga terkait dan industri, serta mempertimbangkan masukan stakeholders.

Daftar Pustaka
Network for Greening the Finansial System. 2020. NGFS Climate Scenarios for Central Banks and Supervisors. Publikasi NGFS.
Intergovernmental Panel on Climate Change. 2018. Special Report on the Impacts of Global Warming od 1.5oC. ippc.ch United Nations Framework Convention on Climate Change. 2022.
Enhanced Nationally Determined Contribution Republic of Indonesia. Jakarta, Indonesia.
Dafermos, Yannis & Nikolaidi, Maria & Galanis, Giorgos, 2018. “Climate Change, Financial Stability and Monetary Policy,” Ecological Economics, Elsevier, vol. 152(C), hal 219-234.
World Bank. 2021. Understanding Poverty-Sustainable Finance.
worldbank.org
United Nation Environment Programme. 2024. Mendukung Efisiensi Sumber Daya – Ekonomi Hijau. unep-org.
Internasional Finansial Reporting Standard. 2023. IFRS S1 General Requirements for Disclosure of Sustainability-related Financial Information and IFRS S2 Climate-related Disclosures. ifrs.org