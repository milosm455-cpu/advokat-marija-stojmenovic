# Advokat Marija Stojmenović — sajt

Statični sajt, spreman za besplatno objavljivanje na **GitHub Pages**.

## Sadržaj

| Fajl / folder | Šta je |
|---|---|
| `index.html` | početna stranica (ceo sajt) |
| `politika-privatnosti.html` | politika privatnosti; povezana iz podnožja i iz banera za kolačiće |
| `slike/` | fotografije i logo sa opisnim nazivima |
| `fonti/` | fontovi Playfair Display i Raleway (latinica i ćirilica) |
| `js/` | kod koji pokreće sajt (meni, pitanja, izbor pisma, kolačići, ekran za učitavanje) |
| `sitemap.xml` | mapa sajta za Google i Bing |
| `robots.txt` | dozvoljava indeksiranje i pokazuje gde je mapa sajta |
| `.nojekyll` | govori GitHub-u da fajlove objavi tačno kakvi jesu (skriven fajl, mora da se otpremi) |

Domen `https://advokatmarijastojmenovic.rs/` je već upisan u sajt, mapu sajta i podatke za Google.

## 1. Objavljivanje na GitHub Pages

1. Na **github.com** napravite nalog (**Sign up**) i prijavite se.
2. Gore desno **+ → New repository**. Ime: `advokat-marija-stojmenovic`. Izaberite **Public**. Kliknite **Create repository**.
3. Na stranici novog repozitorijuma kliknite link **uploading an existing file**.
4. Prevucite **sav sadržaj** ovog foldera (ne sam folder): `index.html`, `politika-privatnosti.html`, `robots.txt`, `sitemap.xml`, `.nojekyll` i foldere `slike`, `fonti`, `js`.
   - Na Mac-u se `.nojekyll` ne vidi: u Finder-u pritisnite **Cmd + Shift + .** da se prikažu skriveni fajlovi.
5. Dole kliknite **Commit changes** i sačekajte da se otpremi.
6. **Settings → Pages** (levo). Pod **Build and deployment → Source** izaberite **Deploy from a branch**, grana **main**, folder **/ (root)** → **Save**.
7. Posle 1–2 minuta gore na toj stranici piše adresa sajta, npr. `https://korisnik.github.io/advokat-marija-stojmenovic/`. Otvorite je i proverite.

## 2. Povezivanje domena

8. Na istoj stranici (**Settings → Pages**) u polje **Custom domain** upišite `advokatmarijastojmenovic.rs` → **Save**.
9. Na **DreamWeb-u** (Moji domeni → izaberite domen → Upravljanje DNS-om) obrišite stare A zapise za `@`, pa dodajte:

| Tip | Ime (host) | Vrednost |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | `korisnik.github.io` (vaše korisničko ime na GitHub-u + `.github.io`) |

10. Sačekajte (od nekoliko minuta do 24 h). Kada na **Settings → Pages** piše da je DNS provera uspela, uključite **Enforce HTTPS**.

## 3. Posle objavljivanja

1. **Google Search Console** → Dodaj resurs → Domen → potvrda TXT zapisom kod DreamWeb-a → Mape sajta: `sitemap.xml` → Pošalji.
2. **Google profil kancelarije** → Uredi profil → Kontakt → Veb-sajt: `https://advokatmarijastojmenovic.rs`.
3. **Google Analytics** → Administrator → Strimovi podataka → promenite URL na pravi domen.
4. **Bing Webmaster Tools** → uvoz iz Google Search Console-a.

## Izmene sajta kasnije

Novu verziju fajla otpremite u isti repozitorijum (**Add file → Upload files**, isto ime fajla zameni stari) i kliknite **Commit changes**. Sajt se osveži sam za minut-dva.
