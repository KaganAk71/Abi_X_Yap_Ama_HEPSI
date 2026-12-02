<div align="center">

# Abi_X_Yap_Ama_HEPSI

<p>
  <a href="#tech-stack">🛠️ Teknoloji Stack</a> •
  <a href="#içerik">📦 İçerik</a> •
  <a href="#kullanım">🚀 Kullanım</a> •
  <a href="#örnek-sorgular">🔍 Örnek Sorgular</a> •
  <a href="#star-history">📈 Star History</a>
</p>

<p>
  <img src="https://img.shields.io/badge/status-stable-brightgreen?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/type-dataset-blue?style=for-the-badge" alt="Dataset" />
  <img src="https://img.shields.io/badge/format-SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/records-1.8M+-purple?style=for-the-badge" alt="Records" />
</p>

<p>
  <strong>Abi_X_Yap_Ama_HEPSI</strong>, Goblinhan'ın yaptığı <strong>“AbiXYap”</strong> sitesindeki tüm kelimelerin olası tüm ikili kombinasyonlarıyla oluşturulmuş eksiksiz bir cümle veri setidir.
</p>

</div>

---

<h2 id="tech-stack">🛠️ Teknoloji Stack (Tech Stack)</h2>

<div align="center">

![Python](https://img.shields.io/badge/Python_3-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

</div>

| Katman | Teknoloji | Açıklama |
| :--- | :--- | :--- |
| **Veri Üretimi** | **Python 3 (`sqlite3`)** | Kelime listesindeki tüm benzersiz ikili kombinasyonları 1000'li batch'ler halinde veritabanına yazar (`hepini_yazdır.py`) |
| **Veri Depolama** | **SQLite (`Abi_X_Yap_TUMHEPSI.db`)** | 1.809.996 cümle kaydını tek dosyada, düşük bellek ve yüksek okuma hızıyla saklar |
| **Okuma & Önizleme** | **Python 3 (`ilk_100_satiri_oku.py`)** | Veritabanındaki ilk 100 kaydı sorgular (`ilk_100.txt` örnek çıktısı ile birlikte) |
| **Bağımlılık** | **Sıfır Harici Bağımlılık** | Yalnızca Python standart kütüphanesi (`sqlite3`) kullanır; `pip install` gerektirmez |

---

<h2 id="içerik">📦 İçerik & Veritabanı Şeması</h2>

- **Veritabanı Dosyası:** `Abi_X_Yap_TUMHEPSI.db`
- **Format:** SQLite 3
- **Tablo:** `sentences` (`id INTEGER PRIMARY KEY AUTOINCREMENT`, `text TEXT`)
- **Toplam Kayıt:** **1.809.996**
- **Cümle Yapısı:** `Abi {kelime_1} kullanarak {kelime_2} yap.`

### ⚡ Neden SQLite?
- Milyonlarca satırda **yüksek okuma ve filtreleme performansı**
- Tek dosya yapısı ve **düşük disk/RAM kullanımı**
- Python, Node.js, Rust, Go ve SQL araçlarıyla **ek kurulum olmadan** doğrudan uyumluluk
- NLP, fine-tune ve metin analizi deneyleri için pratik erişim

---

<h2 id="kullanım">🚀 Kurulum & Kullanım</h2>

1. Repoyu klonlayın:
   ```bash
   git clone https://github.com/KaganAk71/Abi_X_Yap_Ama_HEPSI.git
   cd Abi_X_Yap_Ama_HEPSI
   ```
2. İlk 100 satırı terminalde görüntülemek için:
   ```bash
   python3 ilk_100_satiri_oku.py
   ```
3. Veri setini sıfırdan yeniden üretmek isterseniz:
   ```bash
   python3 hepini_yazdır.py
   ```

---

<h2 id="örnek-sorgular">🔍 Örnek SQL Sorguları</h2>

```sql
-- İlk 10 kayıt
SELECT id, text FROM sentences LIMIT 10;

-- Rastgele 10 kayıt
SELECT text FROM sentences ORDER BY RANDOM() LIMIT 10;

-- Belirli kelime içeren kayıtlar
SELECT text FROM sentences WHERE text LIKE '%kalem%';

-- Toplam kayıt sayısı
SELECT COUNT(*) FROM sentences;
```

---

## 🤝 Katkıda Bulunma (Contributing)

Bu proje basit bir veri seti projesidir ancak iyileştirme ve düzenlemelere açıktır:

1. Projeyi **Forklayın**
2. Yeni bir dal (branch) açın (`git checkout -b ozellik/YeniOzellik`)
3. Değişikliklerinizi commit edin (`git commit -m 'Yeni özellik eklendi'`)
4. Dalınızı pushlayın (`git push origin ozellik/YeniOzellik`)
5. Bir **Pull Request (PR)** oluşturun.

---

<h2 id="star-history">📈 Star History</h2>

<a href="https://www.star-history.com/?repos=KaganAk71%2FAbi_X_Yap_Ama_HEPSI&type=date&legend=top-left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/image?repos=KaganAk71/Abi_X_Yap_Ama_HEPSI&type=date&theme=dark&legend=top-left" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/image?repos=KaganAk71/Abi_X_Yap_Ama_HEPSI&type=date&legend=top-left" />
    <img alt="Star History Chart" src="https://api.star-history.com/image?repos=KaganAk71/Abi_X_Yap_Ama_HEPSI&type=date&legend=top-left" />
  </picture>
</a>

---

## Destek / Support

Eğer bu projeyi beğendiyseniz sağ üstten `☆ Star` vererek destek olabilirsiniz!

<p>
  <a href="https://github.com/KaganAk71/Abi_X_Yap_Ama_HEPSI/stargazers">
    <img src="https://img.shields.io/github/stars/KaganAk71/Abi_X_Yap_Ama_HEPSI?style=social" alt="Star on GitHub" />
  </a>
</p>
