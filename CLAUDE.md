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

## Projeler
MyBoatAi üç repodan oluşur: `myboatai-app`, `myboatai-data`, `MyBoatAi`. Yeni bir oturumda bunlardan biri eksikse Claude kullanıcıya sormadan bağlar.
