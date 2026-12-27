# Moskee Arrahmaan Dordrecht — website

Statische site. Nieuwe, nette structuur:

```
/assets/
    /css/style.css
    /js/main.js
    /images/        (WebP-foto's + favicon.png)
    /fonts/
/index.html, /over-ons.html, /onderwijs.html, ...   (bestanden)
/.htaccess          (schone URL's, HTTPS, caching, gzip)
/404.html
```

## Schone URL's
Dankzij `.htaccess` (Apache) worden de pagina's bediend zonder `.html`:
`/contact`, `/onderwijs`, enz. Oude `.html`-adressen leiden met een 301 door.
De interne links en asset-paden zijn root-absoluut (`/assets/...`, `/contact`),
dus de site draait vanaf de domein-root. Lokaal openen via dubbelklik (file://)
werkt daarom niet meer; test via een server of op de hosting zelf.

## Afbeeldingen
Alle foto's zijn losse, geoptimaliseerde **WebP**-bestanden met `width`, `height`,
`loading="lazy"` en `decoding="async"`. Geen base64.

## Let op — header/footer
Dit is een statische site zonder build-stap, dus header en footer staan per pagina
herhaald. Dat is bewust en prima voor 7 pagina's. Wil je ze écht op één centrale
plek beheren, dan is de nette weg een kleine build-stap (Astro of Eleventy) of
server-side includes. Dat kan als vervolgstap.
