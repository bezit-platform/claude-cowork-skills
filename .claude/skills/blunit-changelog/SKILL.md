---
name: blunit-changelog
description: Použij PO KAŽDÉM dokončeném úkolu v Blunit Cowork — zapíše záznam do Notion databáze "📝 CHANGELOG" (Akce, Datum, Zadal, Typ, Kde). Spouštěj automaticky na konci jakékoli operace v rámci Blunit (vytvoření / úprava / přesun / rozhodnutí / smazání / migrace stránky, souboru, CRM záznamu apod.). Skill vynechej pouze pokud uživatel explicitně řekne "nelogovat".
---

# blunit-changelog

Povinná logovací rutina po každém dokončeném úkolu v Blunit Cowork. Pravidlo je definováno v **AI Instrukce → sekce 5** ([Notion](https://www.notion.so/33d2c27919e18117b7f3e134670edba0)). Bez tohoto záznamu úkol není uzavřený.

## Cílová databáze

- **Název:** 📝 CHANGELOG
- **Parent page:** 🧠 Team Brain
- **Data source ID:** `5fcf8a45-8563-4a63-952e-9d23468f005e`
- **URL:** https://www.notion.so/c159f54950354ebcb140b8029674848d

## Schema (musí sedět přesně)

| Pole | Typ | Pravidlo |
|---|---|---|
| `Akce` | title (text) | 1 věta — co jsi udělal. Aktivní tvar, sloveso na začátku. |
| `Datum` | date | Skutečné datum a čas dokončení úkolu. **`is_datetime = 1`** (vždy s časem). |
| `Zadal` | select | Přesně jedna z: `Eduard`, `Eva`, `Petr`. |
| `Typ` | select | Přesně jedna z: `Vytvoření`, `Úprava`, `Přesun`, `Rozhodnutí`, `Smazání`, `Migrace`. |
| `Kde` | url | Plné URL dotčené stránky / databáze / souboru. Pokud nic relevantního není, nech prázdné. |

## Postup

1. **Identifikuj zadavatele** — kdo úkol zadal (Eduard / Eva / Petr). Pokud z kontextu jasné není, zeptej se před zápisem.
2. **Vyber typ** podle povahy akce:
   - `Vytvoření` — nová stránka, soubor, databázový záznam, screening
   - `Úprava` — změna obsahu existující věci
   - `Přesun` — změna umístění (Notion strom, složka)
   - `Rozhodnutí` — strategické / procesní rozhodnutí bez fyzické změny artefaktu
   - `Smazání` — odstranění
   - `Migrace` — strukturální přesun většího rozsahu (refactor, reorganizace)
3. **Napiš Akce** jako jednu krátkou větu v aktivu, česky, bez tečky na konci (např. *„Vytvořen obchodní screening OK Trans Praha"*, *„Aktualizována Naming směrnice na v1.4"*).
4. **Doplň URL** dotčené stránky do `Kde`.
5. **Vlož záznam** voláním `mcp__...__notion-create-pages` s `parent.data_source_id = 5fcf8a45-8563-4a63-952e-9d23468f005e`.

## Šablona volání

```json
{
  "parent": {
    "type": "data_source_id",
    "data_source_id": "5fcf8a45-8563-4a63-952e-9d23468f005e"
  },
  "pages": [
    {
      "properties": {
        "Akce": "<co jsi udělal — 1 věta>",
        "date:Datum:start": "<ISO-8601 datetime, např. 2026-05-14T19:05:00+02:00>",
        "date:Datum:is_datetime": 1,
        "Zadal": "<Eduard | Eva | Petr>",
        "Typ": "<Vytvoření | Úprava | Přesun | Rozhodnutí | Smazání | Migrace>",
        "Kde": "<URL nebo prázdné>"
      }
    }
  ]
}
```

## Hotový příklad

```json
{
  "parent": {
    "type": "data_source_id",
    "data_source_id": "5fcf8a45-8563-4a63-952e-9d23468f005e"
  },
  "pages": [
    {
      "properties": {
        "Akce": "Vytvořen KYC screening Auta Super (Petr Suchánek)",
        "date:Datum:start": "2026-05-14T19:05:00+02:00",
        "date:Datum:is_datetime": 1,
        "Zadal": "Eduard",
        "Typ": "Vytvoření",
        "Kde": "https://www.notion.so/33d2c27919e181899d36f53180cc0afa"
      }
    }
  ]
}
```

## Pravidla a hraniční případy

- **Jeden úkol = jeden záznam.** Nedělej souhrnný „dnešní log"; každá samostatná akce má svůj řádek.
- **Větší dávky** (např. migrace 20 stránek) zapiš jako **jeden** záznam typu `Migrace` s počtem v textu (*„Migrace 20 klientských složek do 01_sales"*), ne 20 samostatných řádků.
- **Časová zóna:** vždy `+02:00` (Europe/Prague), letní/zimní čas respektuj.
- **Neznámý zadavatel:** zeptej se, nezapisuj `Claude` ani `AI` — pole `Zadal` má pouze 3 lidské volby.
- **Bez URL:** pole `Kde` nech prázdné, neuváděj placeholder.
- **Jazyk:** Akce vždy česky, bez emoji v textu (emoji jsou v Typ/select).
- **Po zápisu** stručně potvrď uživateli: *„CHANGELOG: <Typ> — <Akce>"*. Nic víc.

## Co NEdělat

- Nezapisovat dotazy / čtení / screening rešerše bez výstupu — log je pro **dokončené akce s artefaktem nebo rozhodnutím**.
- Nepoužívat `Typ = Úprava` pro nově vytvořené stránky.
- Nepřidávat extra pole nad rámec schématu — Notion API to odmítne.
