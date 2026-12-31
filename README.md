# Infra Simplă

Site one-page pentru Infra Simplă (infrasimpla.ro). HTML static, un singur fișier (`index.html`), fără build.
E publicat pe Cloudflare Workers (static assets), din branch-ul `main`: orice push pe `main` ajunge live.

## Ce e în repo

- `index.html`: tot site-ul, cu CSS și JS inline
- `fonts/`: Noto Sans găzduit local (licență SIL OFL, vezi `fonts/OFL.txt`), ca site-ul să nu încarce nimic de la Google
- `favicon.svg`, `favicon.ico`, `apple-touch-icon.png`
- `robots.txt` și `sitemap.xml`, pentru motoarele de căutare

## Formularul de contact

Cererea se trimite la `ENDPOINT` din scriptul din `index.html`. Cât timp `ENDPOINT` e gol, formularul doar validează
și îi trimite pe vizitatori la telefon și la WhatsApp. Trimiterea pe email o face un Worker Cloudflare separat
(formular.infrasimpla.ro, prin Resend), care nu e în acest repo. Cheia Resend e secret în Cloudflare și nu se pune niciodată în cod.
