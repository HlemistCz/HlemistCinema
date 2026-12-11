# Hlemist Cinema – Kodi repository

Veřejný repozitář pro Kodi doplněk **Hlemist Cinema**.

- GitHub: https://github.com/HlemistCz/HlemistCinema
- Kodi repository ID: `repository.hlemistcinema`
- Add-on ID: `plugin.video.hlemistcinema`
- Kodi 21 Omega / Python 3

## Instalace repozitáře v Kodi

1. Stáhni ZIP repozitáře z:
   https://hlemistcz.github.io/HlemistCinema/repository.hlemistcinema-1.0.0.zip
2. V Kodi povol instalaci z neznámých zdrojů.
3. Doplňky → Instalovat ze ZIP souboru → vyber stažený ZIP.
4. Otevři Instalovat z repozitáře → Hlemist Cinema Repository.
5. Vyber Hlemist Cinema a nainstaluj.

Po instalaci repozitáře Kodi kontroluje nové verze podle nastavení automatických aktualizací.

## Vydání nové verze

1. Připrav instalační ZIP doplňku.
2. ZIP musí mít název `plugin.video.hlemistcinema-X.Y.Z.zip`.
3. Uvnitř ZIPu musí být složka `plugin.video.hlemistcinema/` a v ní `addon.xml`.
4. Verze v `addon.xml` musí přesně odpovídat názvu ZIPu.
5. Nahraj ZIP do složky `packages/` a odešli změnu do větve `main`.

GitHub Actions automaticky:
- ověří ID a číslo verze,
- vytvoří `addons.xml` a `addons.xml.md5`,
- připraví ZIP repozitáře,
- publikuje web repozitáře přes GitHub Pages.

Všechny historické ZIPy ponechávej v `packages/`. Kodi nabídne pouze vyšší verzi; pro bezpečný návrat po chybné verzi vydej opravenou verzi s vyšším číslem, postavenou na posledním funkčním kódu.

## Bezpečnost

Do veřejného repozitáře nikdy nevkládej hesla, tokeny ani osobní API klíče. Přihlašovací údaje ke zdrojům patří pouze do lokálního nastavení Kodi.
