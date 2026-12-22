# Güvenlik Politikası

## Kapsam ve Amaç

Bu depo bir **eğitim ve referans külliyatıdır**. Çalışan bir web servisi barındırmaz; ancak dokümanlarda yer alan kod, yapılandırma, komut veya güvenlik önerilerinde zafiyet ya da yanıltıcı örnek tespit edilirse bildirilmesi önemlidir.

## Güvenlik Açığı / Riskli Örnek Bildirimi

- Gerçek bir güvenlik riski, gizli anahtar sızıntısı veya tehlikeli varsayılan yapılandırma fark ederseniz **GitHub Security Advisories** (özel bildirim) veya ayrıntılı Issue üzerinden raporlayabilirsiniz.
- Kişisel veri, gerçek parola veya API anahtarı içeren dosya/log paylaşmayın.

## Güvenli Kullanım İlkeleri

- Depoda "anti-desen", "yanlış" veya "güvensiz" olarak etiketlenen kod/prompt blokları **yalnızca eğitim amaçlıdır**; üretim ortamında kullanmayın.
- Üçüncü taraf API örnekleri kendi ortam değişkenlerinizle ve en az yetki ilkesiyle çalıştırılmalıdır.
- Ajan, hook ve MCP yapılandırmalarını kendi yerel dosyalarınıza uygulamadan önce gözden geçirin ve izole ortamlarda test edin.
