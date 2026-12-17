---
slug: vlastni-uloziste
lang: cs
title: Jak připojit vlastní úložiště
products: [kodi, stremio]
priority: 1
when: {storage: [unreachable, bad_login]}
templates:
  kodi: |
    Ahoj, Nokturno se nemůže spojit s tvým vlastním úložištěm.
    1. Nokturno → Nastavení → Vlastní úložiště: zkontroluj Adresu složky, uživatelské jméno a heslo. Adresa může být WebDAV (https://…) nebo sdílená složka SMB (smb://server/složka), SMB jen v domácí síti.
    2. Adresa v domácí síti (například 192.168.…) funguje jen doma. Mimo domov je potřeba veřejná adresa nebo VPN.
    3. Úložiště, které nepoužíváš, vypni volbou Používat toto úložiště. Zůstane vyplněné, jen se v něm nebude hledat.
    4. Pak dej Nastavení → Pokročilé → Ověřit zdroje (ve starších verzích Otestovat zdroje).
    Návod: https://nokturno-app.github.io/nokturno-napoveda/cs/vlastni-uloziste
    Tým Nokturno
---

# Jak připojit vlastní úložiště

Vlastní úložiště je hlavní funkce Nokturna: přehrává **tvoje vlastní soubory** z NAS, Nextcloudu, domácího počítače nebo jiného serveru –
přes **WebDAV** (adresa `http://` nebo `https://`) nebo ze **sdílené složky SMB** (adresa `smb://`, tedy Windows nebo Samba na NAS).
Soubor, který k titulu patří, se ukáže **mezi streamy jako první** a pustí se stejně jako ostatní.
Nastavit jde až **tři úložiště**, každé může být jiného druhu. Zdroje třetích stran (WebShare, HellSpy a další) jsou jen volitelné doplnění,
u nové instalace jsou všechny vypnuté.

Stejná úložiště umí i [integrace pro Home Assistant](../navody/ha/nastaveni.md#vlastni-uloziste)
a [Nokturno pro Stremio](../navody/stremio/zdroje-a-nastaveni.md#vlastni-uloziste).

## Co je potřeba
- Složka dostupná přes **WebDAV** (`http://` nebo `https://`, tvar `davs://` z Kodi jde taky). Umí to Synology a QNAP
  (balíček WebDAV Server), Nextcloud, ownCloud i obyčejný Apache nebo nginx. Stačí i server, který umí jen **výpis
  složky** v HTML.
- **Nebo** sdílená složka **SMB** (Samba) – Windows, Synology, QNAP, router s diskem, Raspberry Pi se Sambou. Adresa má tvar `smb://server/sdílená-složka/podsložka`, třeba `smb://nas/video/` nebo `smb://192.168.1.10/filmy/`. SMB funguje jen v domácí síti, viz [SMB (sdílená složka)](#smb-sdilena-slozka).
- Jméno a heslo, pokud je úložiště chráněné (HTTP Basic). Bez hesla nech pole prázdná.
- Úložiště musí být **dosažitelné ze zařízení, na kterém přehráváš**. Adresa v domácí síti funguje jen doma,
  mimo domov je potřeba veřejná adresa nebo VPN.

Do úložiště se nic nezapisuje a nic se v něm nevytváří – žádné `.nfo`, `.strm` ani XML. Nokturno soubory jen čte.

## Kodi
![Kategorie Vlastní úložiště v nastavení](../navody/kodi/images/kodi-nastaveni.jpg)

**Nokturno → Nastavení → Vlastní úložiště**, pro každé ze tří úložišť:

| Pole | K čemu | Příklad |
|---|---|---|
| **Používat toto úložiště** (dřív **Použít toto úložiště**) | vypnuté úložiště zůstane vyplněné, jen se v něm nehledá a v menu se neukáže | |
| **Adresa složky** | WebDAV nebo SMB složka s filmy a seriály, prázdné = úložiště vypnuté | `https://nas.example.cz:5006/video/` · `https://cloud.example.cz/remote.php/dav/files/jmeno/Video/` · `smb://nas/video/` |
| **Uživatelské jméno**, **Heslo** | přihlášení k úložišti | |
| **Název** | ukáže se u streamů, ať je jasné, odkud soubor je; prázdné = jméno serveru | `NAS` |

Pak dej **Nastavení → Pokročilé → Ověřit zdroje** (ve starších verzích **Otestovat zdroje**). U každého úložiště
ukáže, jestli se přihlášení povedlo, nebo `NAS neodpovídá` / `NAS: špatné jméno nebo heslo`.

## SMB (sdílená složka)
Do **Adresy složky** napiš `smb://server/sdílená-složka`, případně i s podsložkou (`smb://nas/video/filmy/`). Jméno a heslo vyplň, když je sdílená složka chráněná; u veřejné složky bez hesla je nech prázdné. Pak dej **Nastavení → Pokročilé → Ověřit zdroje**.
- SMB funguje v **domácí síti**. Na sdílenou složku musí dosáhnout zařízení, kde Nokturno běží: Kodi, Home Assistant, nebo počítač či telefon s aplikací Nokturno pro Stremio. Přes internet se SMB nepoužívá – mimo domov potřebuješ WebDAV s veřejnou adresou nebo VPN.
- Cestu piš normálně, s mezerami a diakritikou, ne `%20`.
- Filmy, seriály, vlastní katalogy i koncerty fungují stejně jako u WebDAV a soubor se přehrává přímo, nic se předem nestahuje.
- Jazyk zvuku se u souborů ze SMB bere jen z **názvu souboru** (hlavička souboru se nečte). Dej proto do názvu `CZ`, `SK` a podobně, viz [Jak pojmenovat soubory](#jak-pojmenovat-soubory).

## Stremio
V nastavení doplňku (ve Stremiu **Doplňky → Nokturno → ozubené kolo**, nebo `http://<IP zařízení s aplikací>:7140/configure`) vyplň v sekci
**Vlastní úložiště a zdroje** první kartu **Vlastní úložiště** a dej **Ověřit úložiště**. Pak ulož změny. Když už doplněk
ve Stremiu máš, změny platí hned a znovu ho přidávat nemusíš.

Ve Stremiu platí čtyři věci navíc:
- Úložiště může být WebDAV i SMB (`smb://server/složka`). SMB čte aplikace Nokturno, takže na sdílenou složku musí dosáhnout přímo ona: běží doma, nebo má do domácí sítě VPN. Na sdílené veřejné instanci SMB nejde (hláška „SMB jen z domácí sítě“).
- Úložiště může být i **místní složka** na zařízení s aplikací. Do adresy napiš cestu, třeba `/media` nebo `file:///media`. Hodí se, když aplikace běží v Dockeru a složku s filmy do kontejneru namapuješ.
- Úložiště musí být dosažitelné **ze zařízení, kde běží aplikace Nokturno**. Ta v něm hledá soubory a od verze 9.6.1
  je přehrávači i předává, přehrávač potřebuje dosáhnout jen na aplikaci. Když je aplikace doma, stačí adresa z domácí sítě.
- Ve Stremiu v prohlížeči se soubory `.mkv`, `.avi` a podobné nepřehrají, o přehrání rozhoduje formát souboru.
  V aplikaci Stremio nebo Nuvio hrají. Viz [„⚠️ Ve webovém přehrávači se nepřehraje“](stremio-webovy-prehravac.md).

## Jak pojmenovat soubory
Nokturno soubor k titulu přiřazuje **podle názvu souboru a podle složek nad ním** – přísně, aby se k titulu
nepřimíchal jiný. Na struktuře složek jinak nezáleží, prochází se celé úložiště.

### Filmy
```
Filmy/Pelíšky (1999).mkv
Filmy/National Lampoon's Vacation (1983)/Bláznivá dovolená (1983) 2160p CZ SK.mkv
```

- **Název na začátku**, za ním **rok** v závorce. Rok odliší stejnojmenné filmy a pokračování („Bláznivá dovolená“ 1983 × „Bláznivá dovolená v Evropě“ 1985).
- **Složka s originálním názvem** se vyplatí u filmů, které mají český název úplně jiný než originál. Kodi s TMDB zná film česky, Stremio a Cinemeta jen anglicky – se složkou `National Lampoon's Vacation (1983)` a souborem `Bláznivá dovolená (1983)…` se najde oběma cestami.
- **Kvalita a jazyky v názvu** (`2160p`, `1080p`, `CZ`, `SK`, `titulky`) pomůžou řazení a filtru streamů. Zvukové stopy si Nokturno stejně dočte z hlavičky souboru (MKV, MP4, AVI).

### Seriály
```
Seriály/Okresní přebor/Okresní přebor S01E02 - Nábor.mkv
Seriály/Hospoda/Hospoda S02E04 - Úraz.avi
```

- **Nejjistější je značka dílu `S01E02`** (jde i `1x02`). Soubor bez ní se ale taky najde, když je v jeho názvu **název dílu** (`1. Závěť.avi`) nebo **datum vysílání** (`07.03.2025`, `2025-03-07`) a sedí s katalogem. Samotné číslo dílu bez názvu nestačí. Pro jistotu dej značku dílu do názvu.
- Název seriálu může být v názvu souboru, nebo jen ve složce nad ním (`Seriály/Sherlock/Season 1/S01E02.mkv` taky projde).
- Číslo série a dílu musí sedět na katalog (TMDB). Když má seriál v katalogu dvě série po 26 dílech, je 27. díl `S02E01`.

Podporované přípony: `mkv mp4 avi m4v mov ts m2ts wmv webm mpg mpeg flv iso`. Soubory a složky začínající tečkou
a systémové složky NAS (`@eaDir`, `#recycle`) se přeskakují.

## Kde se soubory objeví
- **U titulu mezi streamy** – vždy **první**, na začátku řádku zelený název úložiště, za ním kvalita, zvuk, velikost a délka. V Kodi se pouští rovnou z úložiště, ve Stremiu jde soubor přes aplikaci Nokturno.
- **Moje úložiště** v hlavním menu Kodi – procházení úložiště po složkách; u složky je počet videí uvnitř. Napřed se vždy vybírá úložiště (i když máš jen jedno). U souborů se podle názvu souboru nebo složky doplní z TMDB plakát, popis, rok a žánr (u dílu seriálu série a epizoda); popisek zůstává název souboru. Popis se načte u prvních 60 souborů ve složce; chybí u souborů, jejichž název nejde přiřadit k titulu, a tam, kde se ještě nestihl načíst.
- **Poslední přidané** – v Kodi nahoře v kořeni úložiště, ve Stremiu samostatný katalog **Vlastní úložiště – poslední přidané**. Řadí se podle data změny souboru, od nejnovějšího. Když server datum neposílá, v Kodi se položka neukáže a katalog ve Stremiu je prázdný.
- **Katalog Vlastní úložiště** ve Stremiu – na domovské stránce jsou dva katalogy (filmy a seriály) se všemi tituly, které se podle názvu souborů podařilo poznat, seřazené podle abecedy. Ukáže se, jen když máš nastavené vlastní úložiště. Soubor, který se k titulu přiřadit nepodařilo, v katalogu chybí, viz [Jak pojmenovat soubory](#jak-pojmenovat-soubory).
- Ve **výsledcích hledání** se soubory mezi tituly neukazují – hledání je o titulech, soubor přijde na řadu až u titulu. V Kodi je výjimka: po zadání dotazu v hlavním menu v **Hledat** je položka **Jen v mém úložišti**, která hledá dotaz jen mezi soubory ve vlastním úložišti (počet nálezů se u ní neukazuje; ukáže se jen s nastaveným vlastním úložištěm).

![Moje úložiště: filmy ve složkách Název (rok)](../navody/kodi/images/kodi-uloziste.jpg)

## Kdy doplněk uvidí nový soubor
Seznam souborů si Nokturno pamatuje **hodinu**, takže nově nahraný soubor se ukáže nejpozději do hodiny. Chceš-li to
rychleji, ulož do kořene složky soubor `.nokturno-rev` a po každé změně v úložišti změň jeho obsah (třeba na aktuální
čas). Jakmile se obsah změní, Nokturno seznam načte znovu hned.

## Hlášky a řešení problémů
| Kde nebo co | Hláška | Co udělat |
|---|---|---|
| nahoře v menu, Ověřit zdroje | „Úložiště: neodpovídá“, „<název> neodpovídá“ | adresa není ze zařízení dosažitelná: jiná síť, vypnutý server, nevystavený port. Zkus adresu otevřít v prohlížeči ve stejné síti. |
| nahoře v menu | „Úložiště: nesedí jméno nebo heslo“ | přihlašovací údaje k úložišti, ne k Nokturnu |
| při hledání | „<název>: špatné jméno nebo heslo“, „<název>: složka neexistuje“ | oprav jméno, heslo nebo cestu ke složce |
| soubor se u titulu nenabídne | – | zkontroluj [pojmenování](#jak-pojmenovat-soubory); nový soubor se ukáže nejpozději do hodiny |
| díly seriálu se nenabídnou, film ano | – | soubory nemají značku dílu (`S01E02`) ani název dílu nebo datum vysílání, nebo nesedí číslování sérií s katalogem |
| Stremio, Ověřit úložiště | „SMB jen z domácí sítě“ | ověřuješ úložiště na sdílené veřejné instanci aplikace, ta SMB nepovoluje. Vlastní aplikace (doma i na VPS) SMB použije, když na sdílenou složku dosáhne přímo (domácí síť, VPN). Na sdílené instanci použij WebDAV. |
| Ověřit zdroje | „v adrese chybí sdílená složka (smb://server/složka)“ | adresa končí jménem serveru. Doplň název sdílené složky, třeba `smb://nas/video/`. |
| Ověřit zdroje, WebDAV | chyba přesměrování nebo „HTTP 301“ | server adresu přesměrovává (třeba z http na https). Aktuální Nokturno přesměrování sleduje samo; když to přesto nejde, zadej rovnou konečnou adresu tak, jak ji ukáže prohlížeč (obvykle `https://…/` s lomítkem na konci). |
| stream se nabídne, ale nepřehraje | – | úložiště vrací soubor pomalu nebo přeruší přenos; zkus soubor stáhnout prohlížečem. U 4K přes internet rozhoduje hlavně rychlost linky. |

---
[Všechny návody](../) · [Slovensky](../sk/vlastni-uloziste)
