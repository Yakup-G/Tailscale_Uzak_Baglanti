# Tailscale Auto VPN Kurulum Scripti

PLC sistemleri için otomatik Tailscale VPN kurulum aracı.

**Repo:** [Yakup-G/Tailscale_Uzak_Baglanti](https://github.com/Yakup-G/Tailscale_Uzak_Baglanti)

> Bu proje, [Görkem Güray](https://github.com/GorkemGuray)'ın [Tailscale-Auto-VPN](https://github.com/GorkemGuray/Tailscale-Auto-VPN) çalışmasından referans alınarak geliştirilmiştir.

## 🚀 Hızlı Kurulum

PowerShell'i **Yönetici olarak** açın ve aşağıdaki komutu çalıştırın:

```powershell
irm https://raw.githubusercontent.com/Yakup-G/Tailscale_Uzak_Baglanti/main/kurulum.ps1 | iex
```

## 📋 Ne Yapar?

1. **Ağ Kartı Yapılandırması**: Seçilen ağ kartına `192.168.250.x` IP atar
2. **Tailscale Kurulumu**: Tailscale'i otomatik indirir ve kurar
3. **VPN Bağlantısı**: Cihazı Tailscale ağına bağlar ve route advertise eder

## ⚙️ Parametreli Kullanım

Sessiz/otomatik kurulum için parametreler kullanabilirsiniz:

```powershell
.\kurulum.ps1 -AuthKey "tskey-auth-xxx" -DeviceName "Musteri-PLC" -Silent
```

### Tüm Parametreler

| Parametre | Açıklama | Varsayılan |
|-----------|----------|------------|
| `-AuthKey` | Tailscale Auth Key | (interaktif sorulur) |
| `-DeviceName` | Cihaz ismi | (interaktif sorulur) |
| `-Subnet` | Hedef subnet | `192.168.250` |
| `-IpMin` | IP aralığı alt sınır | `30` |
| `-IpMax` | IP aralığı üst sınır | `200` |
| `-LoginServer` | Headscale sunucu adresi | (boş) |
| `-Silent` | Onay istemeden çalıştır | `false` |

## 📝 Gereksinimler

- Windows 10/11
- PowerShell 5.1+
- Yönetici izinleri
- İnternet bağlantısı (Tailscale indirmek için)

## 🔧 Özellikler

- ✅ Tailscale otomatik indirme ve kurulum
- ✅ IP çakışma kontrolü (ping testi)
- ✅ Tüm fiziksel ağ kartlarını listeleme
- ✅ Renkli terminal çıktısı
- ✅ Log dosyası oluşturma
- ✅ Uzaktan tek satırda kurulum

## ⚠️ Güvenlik Notu

`kurulum_yedek.bat` ve `kurulum.ps1` dosyalarında sabit bir Auth Key bulunuyorsa, repo'yu **public** yapmadan önce bu değeri kaldırın ve script'i çalıştırma anında `-AuthKey` parametresiyle veya interaktif olarak girin. Sabit key içeren bir repo'yu public paylaşmak, tailnet'inize yetkisiz cihaz eklenmesine yol açabilir.

## 🙏 Referans / Teşekkür

Bu script, [Görkem Güray](https://github.com/GorkemGuray)'ın orijinal **Tailscale-Auto-VPN** projesinden referans alınarak, ihtiyaçlara göre uyarlanmıştır.

## 📄 Lisans

MIT License
