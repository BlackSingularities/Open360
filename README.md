<!-- header:start -->
<h1 align="center">Open360</h1>

<p align="center">
  <a href="https://redzikowski.com/portfolio/open360"><img src="docs/readme/icon.png" alt="Open360" width="128" height="128"></a>
</p>

<p align="center">
  <strong>Wodzisz telefonem, a sfera wypełnia się na ekranie w czasie rzeczywistym. Zapisujesz w dowolnej chwili.</strong><br>
  <em>Sweep the phone around and the sphere fills in on screen in real time. Save whenever you like.</em>
</p>

<p align="center">
  <a href="https://redzikowski.com/portfolio/open360"><img alt="download" src="https://img.shields.io/github/v/release/BlackSingularities/Open360?label=download&color=fe7d37&filter=v*"></a>
  <a href="https://buycoffee.to/adamredzikowski"><img alt="support buycoffee.to" src="https://img.shields.io/badge/support-buycoffee.to-ff5f5f"></a>
  <a href="https://paypal.me/AdamRedzikowski"><img alt="support PayPal" src="https://img.shields.io/badge/support-PayPal-0070ba"></a>
  <img alt="Android 10+" src="https://img.shields.io/badge/Android-10%2B-34A853">
</p>

<p align="center">
  <img src="docs/readme/screenshot-1.webp" alt="Malowanie panoramy na żywo z podglądem kadru" width="260">
  <img src="docs/readme/screenshot-2.webp" alt="Open360 – Perspektywa (Android)" width="260">
  <img src="docs/readme/screenshot-3.webp" alt="Open360 – Mała planeta (Android)" width="260">
</p>
<!-- header:end -->

Panoramy 360° na żywo z aparatu telefonu (Android 10+). Wodzisz telefonem, a sfera wypełnia się na ekranie w czasie rzeczywistym — nie trzeba robić całej sfery, zapisujesz w dowolnej chwili.

## Możliwości

- **Podgląd na żywo** – kadr kamery nałożony na rosnącą panoramę, siatka sfery w pustych miejscach, poziomica.
- **Zszywanie na GPU** (OpenGL ES 3) do płótna równoprostokątnego 2K–16K (16K w kafelkach, zapis strumieniowy).
- **Tylko ostre klatki** – rozmycie liczone z ruchu i czasu naświetlania oraz mierzone w obrazie; rozmazane klatki są odrzucane, a pasek tempa, komunikaty i wibracja ostrzegają przed zbyt szybkim ruchem.
- **Dokładne dopasowanie** – zgrubne przeszukanie (NCC) i Gauss-Newton na sferze: obrót, skala ogniskowej i jasność, dokładność ułamka piksela; korekta migawki szczelinowej.
- **Czyste szwy** – każdy fragment z klatki, w której był najbliżej środka kadru, wąskie przenikanie, bez duchów.
- **Tryby**: malowanie albo punkty (siatka celów, automatyczne zdjęcie po ustabilizowaniu kadru).
- **Zakresy**: pełna sfera, bez nadiru, pas horyzontu, pół panoramy.
- **Eksport** JPEG z metadanymi GPano (Google Zdjęcia, Facebook), wypełnianie dziur, kadrowanie do treści.
- **Wybór pliku dla innych aplikacji** – przy przesyłaniu zdjęcia w przeglądarce (lub gdziekolwiek trzeba wybrać plik) można wskazać panoramę z Open360 albo zrobić nową.
- **Przeglądarka**: perspektywa, mała planeta, tunel, mapa; rozglądanie telefonem, automatyczny obrót, tryb VR, zapis widoku jako zdjęcia.

## Budowanie

```bash
gradle :app:assembleRelease
```

Wydanie buduje się po wypchnięciu na `main` nowej wersji z pliku `VERSION` albo tagu `v*` (np. `v1.0.0`).

## Podziękowania

Metody łączenia klatek, ważenie od brzegu kadru i wyrównanie ekspozycji są wzorowane na projekcie OpenPano (Yuxin Wu, licencja MIT).

---

**Pomysł i wykonanie: Adam Rędzikowski · [redzikowski.com](https://redzikowski.com)**

<a href="https://buycoffee.to/adamredzikowski" target="_blank"><img src="https://buycoffee.to/static/img/share/share-button-dark--pl.png" style="width: 351px; height: 92px" width="351" height="92" alt="Postaw kawę dla adamredzikowski na buycoffee.to"></a>
<a href="https://paypal.me/AdamRedzikowski" target="_blank"><img src="https://img.shields.io/badge/PayPal-Wesprzyj%20przez%20PayPal-0070ba?style=for-the-badge&logo=paypal&logoColor=white" height="46" alt="Wesprzyj przez PayPal"></a>

## Plakaty

<!-- posters:start -->
<p align="center">
  <img src="docs/posters/android.png" alt="Open360 – Android" width="460">
</p>

<p align="center"><a href="https://redzikowski.com/portfolio/open360">redzikowski.com/portfolio/open360</a></p>
<!-- posters:end -->
