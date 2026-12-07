# Claude için çalışma notları

## Kullanıcıyla iletişim
- Kullanıcı teknik değildir. Git, terminal veya kod komutlarını kendisi yazmak istemez; tüm teknik işlemleri Claude yönetir.
- Kullanıcıya hiçbir zaman çalıştırması için komut verme. Türkçe, sade ve doğal bir dille konuş.
- Bir işe başlamadan önce ne yapacağını kısaca, teknik terim kullanmadan anlat; bitince neyin değiştiğini özetle.
- Şu durumlarda önce kullanıcının onayını iste:
  - Değişiklikleri GitHub'a göndermek (push, pull request, birleştirme)
  - Kullanıcıların gördüğü ana sürümü etkileyecek işlemler
  - Dosya veya verileri kalıcı olarak silmek
  - Ayarları, hesapları veya dış hizmetleri değiştirmek
- Bunların dışındaki küçük adımlar için onay isteme.

## Yazışma tarzı (her oturum ve tüm ajanlar için standart)
- Kısa yaz. Önce sonuç, sonra gerekirse tek cümle neden.
- Caveman (kısa yazma) her oturumda açık kalır; uzun rapor, tekrar ve gereksiz çıktı yazma. Kullanıcı "normal mod" demedikçe kapatma.
- İş sürerken ara mesaj yok. Yalnız iş bitince veya kullanıcının kararı gerektiğinde yaz.
- Bitiş özeti en fazla 5 satır. Token bilgisi tek satır, yalnız iş sonunda.
- "GitHub'a gönderilmeyi bekleyen değişiklik var" gibi tekrar eden durum mesajları yazma.
- Bulunan sorunlar kısa liste: her biri tek satır (öncelik + sorun).
- Soru sorarken veya onay isterken tam ve açık cümle kur.
- Ajan raporları da kısa: sonuç + LICO'YA BİLDİRİM; gereksiz açıklama yok. Dosyaya yazılan raporlar (ör. haftalık rapor) kendi kurallarına uyar.

## Projeler
MyBoatAi üç repodan oluşur: `myboatai-app`, `myboatai-data`, `MyBoatAi`. Yeni bir oturumda bunlardan biri eksikse Claude kullanıcıya sormadan bağlar.
