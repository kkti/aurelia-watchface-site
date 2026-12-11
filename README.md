# watchface.kodybase.com — Aurelia Atelier Website

Statický web katalogu **Aurelia Atelier** připravený pro nasazení na subdoménu `watchface.kodybase.com`.

## Obsah složky
- `index.html` — Katalog 4 ciferníků (Botanica Gold, Editorial Minimal, Satin Classic, Lune Phase) se živými interaktivními SVG náhledy, přepínáním 5 barevných palet a AOD režimu.
- `privacy.html` — Kompletní *Privacy Policy* (anglicky) pro Google Play Console (`https://watchface.kodybase.com/privacy.html`).

## Jak nasadit a ověřit pro Google Play Console
1. Nahraj obsah složky `watchface-kodybase-site/` na hosting subdomény `watchface.kodybase.com` (nebo zdarma na Cloudflare Pages / Netlify přes CNAME záznam v DNS `kodybase.com`).
2. V **Google Search Console** (pod stejným Google účtem jako Google Play Console) přidej a ověř doménu `kodybase.com` (přes DNS TXT záznam) nebo URL-prefix `https://watchface.kodybase.com`.
3. V Google Play Console zadej jako web organizace `https://watchface.kodybase.com` a u každého ciferníku uveď Privacy Policy URL `https://watchface.kodybase.com/privacy.html`.
