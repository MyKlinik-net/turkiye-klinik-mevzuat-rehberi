# Klinik Cihazları İçin DICOM ve PACS Bağlantı Rehberi

Ultrason, RVG, fosfor plak tarayıcı, panoramik röntgen ve CBCT (3D tomografi) cihazlarından çıkan görüntülerin otomatik olarak hasta dosyasına düşmesi için temel kavramlar:

1. **DICOM C-STORE:** Cihazın çekim tamamlandığında görüntüyü yerel ağdaki DICOM alıcıya (`AE Title` + `IP` + `Port`) otomatik göndermesi.
2. **DICOM Modality Worklist (MWL):** Günün randevulu hasta listesinin cihaza otomatik çekilmesi; teknisyenin veya hekimin hasta adını cihaz ekranında yeniden yazma ihtiyacını ortadan kaldırır.
3. **Klinik Yönetim Sistemi ile Eşleştirme:**
   - Görüntülerin klinik bilgisayarı veya yerel köprü yazılımı üzerinden şifreli biçimde doğrudan doğru hasta dosyasına bağlanması.
   - Web tarayıcı ve mobilden pencereleme/yakınlaştırma/ölçüm yapılabilmesi.

Ayrıntılı teknik rehber, cihaz bazında DICOM / klasör aktarımı uyumluluk listesi ve desteklenen iş akışı için:
- [Uyumlu Cihazlar Kataloğu — Ultrason, Panoramik, CBCT ve 3B Tarayıcılar](https://myklinik.net/uyumlu-cihazlar)
- [PACS ve DICOM Görüntü Arşivleme Rehberi](https://myklinik.net/rehber/pacs-ve-dicom-goruntu-arsivleme)
- [Ultrason ve Röntgen Görüntüsü Hasta Dosyasına Nasıl Aktarılır?](https://myklinik.net/rehber/ultrason-goruntusunu-hasta-dosyasina-aktarma)
- [MyKlinik Görüntüleme ve Cihaz Köprüsü](https://myklinik.net/goruntuleme)
