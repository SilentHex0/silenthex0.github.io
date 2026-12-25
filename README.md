# SilentHEX — TikTok LIVE Proqramları

Bu repo iki proqram və ana səhifədən ibarətdir. Hamısı tək HTML faylıdır, server tələb etmir.

## Fayllar
- `index.html` — ana səhifə (printer və VS üçün linklər, önizləmə)
- `printer.html` — hədiyyə printeri
- `vs.html` — VS döyüş oyunu

## GitHub-a yükləmək
1. GitHub-da `silenthex0.github.io` adlı repo yaradın (public).
2. Üç faylı (`index.html`, `printer.html`, `vs.html`) repoya yükləyin. Hamısı eyni qovluqda, kökdə olmalıdır.
3. Settings → Pages → Source: `Deploy from a branch`, Branch: `main`, folder: `/ (root)`.
4. Bir neçə dəqiqə sonra açın: `https://silenthex0.github.io/`

## Yayımda istifadə
- Printer: `https://silenthex0.github.io/printer.html`
- VS: `https://silenthex0.github.io/vs.html?min=5`
- Panel yayımda gizlidir. Açmaq üçün `?panel=1` və ya klaviaturada **T**.
- Test: `?test=1` (klaviatura: L/R bal, S başla/dayandır, X sıfırla).

## Tələb
TikFinity Desktop işləməlidir. Proqramlar `ws://localhost:21213/` ünvanından məlumat alır.
