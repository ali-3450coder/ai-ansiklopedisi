# Katkı Rehberi

Bu eğitime katkı göndermek, hata bildirmek veya güncel sürüm/kaynak düzeltmesi önermek için Issue ya da Pull Request açabilirsiniz.

## Hızlı Kurallar

1. **Biçim:** Tüm `.md` dosyalarını **UTF-8 (BOM'suz)** ve **LF** satır sonuyla saklayın (`.gitattributes` bunu korur).
2. **YAML Şeması:** Her modül dosyasındaki 13 zorunlu frontmatter alanını (`id`, `baslik`, `aliases`, `katman`, `seviye`, `tur`, `durum`, `kritiklik`, `onkosul`, `cerceve`, `kaynak`, `son_dogrulama`, `tags`) koruyun.
3. **Obsidian Bağlantıları:** İç bağlantılarda `[[dosya-adi|Görünen Başlık]]` biçimini, Markdown tablolarında kaçışlı `[[dosya-adi\|Görünen Başlık]]` biçimini kullanın.
4. **Doğruluk Disiplini:** Zaman duyarlı bilgileri (model kimlikleri, API parametreleri, yasal takvimler, araç sürümleri) yalnızca resmî kaynaklara dayandırın; doğrulanamayanları `doğrulama gerekli` olarak etiketleyin.
5. **Kod Doğrulaması:** Eklenen veya değiştirilen Python bloklarında en az sözdizimi (`python -m py_compile` / `ast.parse`) kontrolü yapın ve beklenen çıktıyı çalıştırarak ekleyin.
6. **Güvenlik:** `eval(...)`, kimlik doğrulamasız `0.0.0.0`, sabitlenmemiş `npx -y`, `root` veritabanı hesabı veya kişisel API anahtarı/yerel yol içeren örnekleri çalışan öneri olarak eklemeyin.

## Değişiklik Akışı

```bash
git checkout -b duzeltme/kisa-aciklama
# değişikliklerinizi yapın ve doğrulayın
git diff
git add <degisen-dosyalar>
git commit -m "docs: kisa ve net aciklama"
```

## Lisans

Pull Request göndererek katkılarınızın **CC BY-SA 4.0** (ders metinleri — `LICENSE-CONTENT.md`) ve **MIT** (kod örnekleri — `LICENSE`) lisanslarıyla paylaşılmasını kabul etmiş olursunuz.
