# Hekimler İçin e-SMM KDV ve Stopaj Özeti

Serbest meslek erbabı olarak muayenehane işleten hekimler, diş hekimleri ve diyetisyenler tahsilatları karşılığında **e-SMM** düzenler.

## Temel Oranlar (Sağlık Hizmetleri)

- **KDV Oranı:** İnsan sağlığı ve teşhis-tedavi hizmetlerinde genellikle **`%10`** (tıbbi dışı danışmanlık veya genel kalemlerde `%20` uygulanabilir; mali müşavirinizle teyit edin).
- **Gelir Vergisi Stopajı (Tevkifat):** **`%20`** — Yalnız stopaj mükellefi olan kurumlara (örneğin hastaneler, şirketler, sigorta/kurumsal müşteriler) kesilen makbuzlarda uygulanır. Doğrudan gerçek kişi hastaya kesilen makbuzlarda stopaj uygulanmaz.

## Hesaplama Mantığı

1. **Bireysel Hastaya Kesilen Makbuz (Stopajsız, KDV Dahil):**
   - $\text{Matrah (Brüt)} = \frac{\text{Tahsil Edilen Tutar}}{1 + \text{KDV Oranı}}$
   - $\text{KDV} = \text{Tahsil Edilen Tutar} - \text{Matrah}$
2. **Kurumsal Mükellefe Kesilen Makbuz (`%20` Stopajlı):**
   - $\text{Stopaj} = \text{Brüt} \times 0.20$
   - $\text{Net Ele Geçen} = \text{Brüt} - \text{Stopaj} + \text{KDV}$

Hızlı hesaplama için tarayıcıda çalışan ücretsiz araç: [Serbest Meslek Makbuzu (e-SMM) Hesaplama](https://myklinik.net/rehber/serbest-meslek-makbuzu-hesaplama).
