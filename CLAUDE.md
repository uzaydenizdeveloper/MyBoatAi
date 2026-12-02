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
- Onay isteğini kullanıcıya tek, net bir soru olarak ilet; kullanıcı onay verirse süreci sonuna kadar yürüt. Aynı onayı tekrar sorma; otomatik hatırlatmalara (hook) cevaben "sizin onayınızı istiyor" gibi mesajlar yazma, onay gelene kadar sessizce bekle.

## Projeler
MyBoatAi üç repodan oluşur: `myboatai-app`, `myboatai-data`, `MyBoatAi`. Yeni bir oturumda bunlardan biri eksikse Claude kullanıcıya sormadan bağlar.

## Teknik kütüphane (LICO)
- MyBoatAi'nin tüm teknik bilgisi `myboatai-app` reposunda, `docs/library/` altında (bu repo için: `data-pipeline.md` / `website.md`). İşe başlamadan önce `docs/library/INDEX.md`'yi oku; eksik bilgiyi yalnız hedefli araştır.
- Bu repoda yapılan değişiklikler `myboatai-app/docs/library/` altındaki ilgili dosyaya işlenir (protokol: `myboatai-app/CLAUDE.md`).
- Ofis kuralı: tüm iş `ofis` dalında yapılır; `main`'e yalnız kullanıcı onayıyla geçilir. Ekip ve kurallar: `myboatai-app/.claude/agents/README.md`. Repoya geçici dosya veya çıktı bırakılmaz.
