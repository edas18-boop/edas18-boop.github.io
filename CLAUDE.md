# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Kas tai per projektas

GitHub Pages naudotojo svetainė `https://edas18-boop.github.io`, kurios vienintelė paskirtis – talpinti **Tesla Fleet API** viešąjį raktą. Tesla reikalauja, kad partnerio domenas pateiktų raktą tiksliai šiuo adresu:

```
https://edas18-boop.github.io/.well-known/appspecific/com.tesla.3p.public-key.pem
```

Nėra jokio build'o, priklausomybių, linterio ar testų. Svetainė publikuojama tiesiai iš `main` šakos.

## Kaip viskas susiję (svarbu nesugadinti)

- `.well-known/appspecific/com.tesla.3p.public-key.pem` – EC **P-256 (prime256v1)** viešasis raktas PEM formatu. Kelias, failo vardas ir formatas privalo likti tokie, kokie yra – juos nustato Tesla.
- `.nojekyll` – išjungia Jekyll, kad GitHub Pages publikuotų taškais prasidedančius aplankus (`.well-known`).
- `_config.yml` (`include: [".well-known"]`) – atsarginis variantas: jei Jekyll kada nors vėl įsijungtų, jis vis tiek įtrauktų `.well-known`. Netrinti nė vieno iš šių dviejų failų.
- `index.html` – tik minimalus placeholder'is pagrindiniam puslapiui.
- Privatusis raktas, susietas su šiuo viešuoju, šioje repozitorijoje **nelaikomas** ir čia nepriklauso.

Pakeitus raktą (rotacija), jis turi atitikti Tesla programėlės naudojamą privatųjį raktą, domeną reikia iš naujo užregistruoti Tesla Fleet API, o automobiliuose iš naujo pridėti virtualų raktą. Todėl rakto failo nekeisk, nebent naudotojas to aiškiai paprašo.

## Naudingos komandos

```bash
# Patikrinti, ar rakto failas yra galiojantis P-256 viešasis raktas
openssl ec -pubin -in .well-known/appspecific/com.tesla.3p.public-key.pem -text -noout

# Peržiūrėti svetainę lokaliai
python3 -m http.server 8000
# tada: curl http://localhost:8000/.well-known/appspecific/com.tesla.3p.public-key.pem

# Po sujungimo į main – patikrinti gyvą adresą (turi grąžinti 200 ir tą patį PEM turinį)
curl -i https://edas18-boop.github.io/.well-known/appspecific/com.tesla.3p.public-key.pem
```

## Darbo eiga

- Naudotojas bendrauja lietuviškai – atsakyk lietuviškai.
- Pakeitimai keliauja per atskirą šaką ir PR į `main`; svetainė atsinaujina tik po sujungimo.
