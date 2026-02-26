# EzanVakitleri (0-hata Netlify + Admin)
Bu paket statik site + Decap CMS (admin panel) + Netlify Identity şifre oluşturma/reset akışı içerir.

## Çalıştırma (Netlify)
1) Netlify'de yeni site aç (Import from Git veya Drag&Drop).
2) Site ayarları:
   - Identity -> Enable
   - Identity -> Git Gateway -> Enable
3) Admin panel:
   /admin/
4) Şifre oluşturma / reset:
   /set-password.html

## Önemli
- Netlify Build settings -> Publish directory: boş veya "." olmalı.
- Bu pakette netlify.toml ile publish="." tanımlı.
