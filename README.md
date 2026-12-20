# FinAnaliz — Türkiye için enflasyona göre değer analizi

Bu depo yalnız **kurulum / indirme dosyalarını** içerir (Releases). Kaynak kod burada değildir.

## İndir

En son sürüm: **[Releases → Latest](../../releases/latest)** → `FinAnaliz_X.Y.Z_Tasinabilir.zip`

1. ZIP'e sağ tıklayın → **Tümünü ayıkla**. Klasörü kalıcı bir yere koyun (örn. `Belgeler\FinAnaliz`).
   ZIP'in içinden doğrudan çalıştırmayın.
2. `FinAnaliz.exe`'ye çift tıklayın. "Windows bilgisayarınızı korudu" uyarısı çıkarsa: **Ek bilgi → Yine de çalıştır**.
3. Ayrıntı: ZIP içindeki `NASIL_CALISTIRILIR.txt`.

Gereksinim: Windows 10 / 11 (ek kurulum gerekmez).

## Anahtarlar

- Döviz, altın, gümüş ve BIST 100 **anahtarsız** güncellenir.
- Yeni ayların enflasyonu (TÜFE) için ücretsiz **EVDS** anahtarı (evds3.tcmb.gov.tr).
- **AI YORUM** için kendi yapay zekâ anahtarınız (Claude veya ChatGPT). Anahtarlar yalnız sizin bilgisayarınızda saklanır.

## Doğrulama

Her sürümde `SHA256SUMS.txt` vardır. İndirdiğiniz dosyayı PowerShell ile denetleyebilirsiniz:

```powershell
Get-FileHash .\FinAnaliz_X.Y.Z_Tasinabilir.zip -Algorithm SHA256
```

`guncelleme.manifest` dosyası FinAnaliz'in imza anahtarıyla imzalıdır (`guncelleme.manifest.imza`, RSA-SHA256);
açık anahtar her sürümde `finanaliz_acik_anahtar.xml` olarak verilir.

## Önemli

- **YATIRIM TAVSİYESİ DEĞİLDİR.** Program geçmiş verilerle hesap yapar; sonuçlar bilgi amaçlıdır.
- Verileriniz yalnız kendi bilgisayarınızda (`%LOCALAPPDATA%\FinansAnalizVB6Port`) saklanır; hiçbir sunucuya gönderilmez.
  AI YORUM'u kullanırsanız ekrandaki sonuç, seçtiğiniz yapay zekâ hizmetine gönderilir.
- Kullanım koşulları: `LISANS.txt`.

© 2000–2026 Ali Ünsal — Ünsal Bilişim. Tüm hakları saklıdır.
