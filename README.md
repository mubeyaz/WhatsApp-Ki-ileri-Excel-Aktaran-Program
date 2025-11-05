# 🤖 WhatsApp Grup Üyeleri Excel Bot

Bu bot, WhatsApp Web kullanarak belirtilen bir grubun üyelerini otomatik olarak çeker ve Excel tablosuna kaydeder. Gelişmiş analiz özellikleri ve çoklu format desteği ile profesyonel bir çözüm sunar.

## 🚀 Özellikler

- ✅ WhatsApp Web üzerinden grup üyelerini otomatik çekme
- 📱 Üye adları ve telefon numaralarını alma
- 📊 Excel, CSV ve JSON formatlarında kaydetme
- 📈 Grup üye istatistikleri ve analizi
- 🔧 Telefon numarası temizleme ve formatlama
- 🎨 Kullanıcı dostu arayüz
- 🚀 Otomatik Chrome WebDriver yönetimi
- 🇹🇷 Türkçe dil desteği
- 💾 Desktop'a otomatik kaydetme
- 📋 Tekrarlanan üyeleri tespit etme

## 📋 Gereksinimler

- Python 3.7+
- Google Chrome tarayıcısı
- WhatsApp hesabı
- İnternet bağlantısı
- macOS, Windows veya Linux

## 🛠️ Hızlı Kurulum

### macOS için:
```bash
# Kurulum scriptini çalıştırın
chmod +x install.sh
./install.sh
```

### Manuel Kurulum:
```bash
# Virtual environment oluşturun (önerilen)
python3 -m venv .venv
source .venv/bin/activate  # Linux/macOS
# veya
.venv\Scripts\activate  # Windows

# Gerekli paketleri yükleyin
pip install -r requirements.txt
```

## 📱 Kullanım

### Adım Adım Kullanım:

1. **Bot'u çalıştırın:**
```bash
# Virtual environment etkinse
python whatsapp_group_bot.py

# Veya tam yol ile
python3 whatsapp_group_bot.py
```

2. **Grup adını girin:**
   - Terminal'de istenen grup adını tam olarak yazın
   - Büyük/küçük harf fark etmez
   - Grup adı boş bırakılamaz

3. **Dosya adını belirleyin (opsiyonel):**
   - Excel dosyasının adını girin
   - Boş bırakırsanız otomatik isim verilir
   - Örnek: `aile_grubu_2024.xlsx`

4. **QR Kod tarayın:**
   - Açılan Chrome penceresinde WhatsApp Web'e giriş yapın
   - Telefonunuzla QR kodu tarayın
   - Giriş yapılana kadar bekleyin

5. **İşlemin tamamlanmasını bekleyin:**
   - Bot otomatik olarak grubu bulacak
   - Üyeleri çekecek ve analiz edecek
   - Desktop'a dosyaları kaydedecek

### 📊 Çıktı Dosyaları:
- `grup_adi.xlsx` - Ana Excel dosyası
- `grup_adi.csv` - CSV formatı
- `grup_adi.json` - JSON formatı  
- `grup_adi_istatistikler.xlsx` - Detaylı analiz
Bot otomatik olarak grubu bulacak, üyeleri çekecek ve Excel dosyasına kaydedecektir.

## 📊 Çıkış Formatı

Excel dosyası şu sütunları içerir:
- **Ad**: Üyenin WhatsApp'taki görünen adı
- **Telefon**: Telefon numarası (varsa)
- **Tarih**: Verinin çekildiği tarih ve saat

## ⚠️ Önemli Notlar

1. **Gizlilik**: Bu bot yalnızca halihazırda üyesi olduğunuz gruplardan veri çekebilir.

2. **WhatsApp Kuralları**: WhatsApp'ın kullanım şartlarına uygun şekilde kullanın.

3. **Güvenlik**: 
   - Kişisel verilerinizi koruyun
   - Excel dosyalarını güvenli bir yerde saklayın
   - Bot oturumunu kapatmayı unutmayın

4. **Hız Sınırları**: Çok sık kullanım WhatsApp tarafından geçici olarak engellenebilir.

## 🔧 Gelişmiş Kullanım

### Batch İşleme
Birden fazla grubu aynı anda işlemek için:

```python
from whatsapp_group_bot import WhatsAppGroupMemberBot

bot = WhatsAppGroupMemberBot()
groups = ["Grup1", "Grup2", "Grup3"]

for group in groups:
    bot.run(group, f"{group}_uyeleri.xlsx")
```

### Özelleştirme
Bot ayarlarını değiştirmek için `whatsapp_group_bot.py` dosyasındaki parametreleri düzenleyebilirsiniz:

- Bekleme süreleri
- Chrome ayarları  
- Excel formatı

## 🐛 Sorun Giderme

### Yaygın Sorunlar:

1. **Chrome WebDriver hatası:**
```bash
pip install --upgrade webdriver-manager
```

2. **Element bulunamadı hatası:**
- İnternet bağlantınızı kontrol edin
- WhatsApp Web güncellemelerini bekleyin
- Farklı bir grup adı deneyin

3. **QR kod taranamıyor:**
- Telefonunuzun interneti açık olduğundan emin olun
- WhatsApp uygulamasının güncel olduğunu kontrol edin
- Tarayıcı penceresini tam ekran yapın

## 📝 Lisans

Bu proje MIT lisansı altında dağıtılmaktadır.

## 🤝 Katkıda Bulunma

1. Bu depoyu fork edin
2. Feature branch oluşturun (`git checkout -b feature/amazing-feature`)
3. Değişikliklerinizi commit edin (`git commit -m 'Add amazing feature'`)
4. Branch'inizi push edin (`git push origin feature/amazing-feature`)
5. Pull Request oluşturun

## 📞 Destek

Herhangi bir sorun yaşarsanız, lütfen GitHub Issues bölümünde bildirin.

---

⚡ **Not**: Bu bot eğitim amaçlıdır. Ticari kullanım için WhatsApp Business API'sini kullanmanız önerilir.
