# 🤖 DeskLine — IT Destek AI Asistanı

Kullanıcıların yaşadığı teknik sorunları doğal dilde tanımlayıp anlık tanı ve çözüm adımları alabildiği, tek dosyalık interaktif bir IT destek chatbot'u.

**[🔴 Canlı Demo için index.html dosyasını tarayıcıda açın]**

## 💡 Fikir

Gerçek IT destek ekiplerinde gelen taleplerin büyük kısmı (yazıcı, wifi, şifre, yavaş bilgisayar vb.) tekrar eden, standartlaştırılmış sorunlardır. Bu proje, kullanıcıyı birebir bir teknisyene yönlendirmeden önce **ilk seviye (L1) triyaj** yapan bir asistanı simüle eder — gerçek şirketlerde kullanılan "self-service" IT destek botlarının basitleştirilmiş bir versiyonu.

## ⚙️ Nasıl Çalışır

- Kullanıcı sorunu serbest metin olarak yazar (örn: *"yazıcım çıktı vermiyor"*)
- Script, cümledeki anahtar kelimeleri bilgi tabanındaki 7 senaryo ile karşılaştırır (**keyword-scoring algoritması**)
- En yüksek skoru alan senaryo seçilir, bir **güven yüzdesi (confidence score)** ile birlikte adım adım çözüm sunulur
- Eşleşme bulunamazsa kullanıcıdan daha fazla detay istenir

Kapsanan senaryolar: yazıcı sorunları, wifi/ağ, yavaş performans, şifre/giriş, mavi ekran (BSOD), VPN, e-posta.

## 🛠️ Teknik Detaylar

- **Tek dosya, bağımlılık yok:** Sadece HTML + CSS + vanilla JavaScript. Kurulum gerekmez, tarayıcıda açmak yeterli.
- **Genişletilebilir mimari:** `knowledgeBase` dizisine yeni senaryo eklemek, yeni bir obje eklemekten ibaret.
- **Gerçekçi arayüz:** Yazıyor... animasyonu, zaman damgaları, oturum ticket numarası gibi gerçek bir destek sistemi hissi veren detaylar.

## 🚀 Geliştirme Fikirleri

Bu proje bilinçli olarak basit bir keyword-matching algoritması kullanıyor (harici API/maliyet gerektirmeden çalışsın diye). İleri seviye versiyonu için:

- [ ] `knowledgeBase`'i bir JSON dosyasına/veritabanına taşıma
- [ ] Gerçek bir LLM API'si (örn. Anthropic Claude API) ile doğal dil anlama kalitesini artırma
- [ ] Çözülemeyen sorunları otomatik ticket'a dönüştürüp e-posta ile IT ekibine iletme
- [ ] Kullanıcı geri bildirimi ("çözüldü mü?") ile bilgi tabanını zamanla iyileştirme (basit bir öğrenme döngüsü)
- [ ] Çoklu dil desteği

## 📸 Önizleme

Koyu temalı, "network operasyon merkezi" estetiğinde bir arayüz: sol tarafta hızlı erişim butonları ve canlı istatistikler, sağda sohbet akışı. Her yanıt bir referans kodu (örn. `PRN-01`) ve güven yüzdesiyle gelir — gerçek bir tanı sisteminin nasıl çalıştığını hissettirir.

## 👤 Yazar

[Adın Soyadın] — YBS Mezunu. IT Destek pozisyonlarına başvuru sürecinde, hem teknik problem çözme hem de kullanıcı deneyimi tasarımı becerilerini göstermek amacıyla geliştirildi.

## 📄 Lisans

MIT License
