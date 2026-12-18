# KON-SPAW

Strona firmy KON-SPAW, która wykonuje konstrukcje stalowe oraz cięcie laserem, CNC i strumieniem
wody (waterjet).

Podgląd: https://mafu2k.github.io/kon-spaw/

## Zawartość strony

- hero i opis firmy,
- oferta usług i park maszynowy (sekcja technologii),
- realizacje i galeria zdjęć,
- dane kontaktowe z odnośnikami do telefonu i poczty oraz formularz. Formularz na razie tylko
  potwierdza wysłanie i nie przekazuje wiadomości dalej.

Każda sekcja to osobny komponent w `src/components`. Komponent `Clients` jest gotowy, ale
na razie nie jest wyświetlany.

## Technologie

React 19 i Vite, style w Tailwind CSS 4. Animacje przy przewijaniu korzystają z GSAP
(`useGSAP`, ScrollTrigger), a płynne przewijanie z biblioteki Lenis.

## Uruchomienie

Wymagany jest Node.js 20.19 lub nowszy (wymóg Vite 7).

```bash
npm install
npm run dev      # serwer deweloperski
npm run lint
npm run build    # wynik w dist/, ścieżki pod /kon-spaw/
```

## Wdrożenie

Workflow `.github/workflows/deploy.yml` przy każdym pushu na `main` buduje stronę i publikuje
ją na GitHub Pages.
