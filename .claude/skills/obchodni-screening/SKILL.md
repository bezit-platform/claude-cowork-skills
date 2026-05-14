---
name: obchodni-screening
description: Použij, když uživatel chce vytvořit obchodní screening firmy pro Blunit Finance — nový lead, návrh oslovení, prověření potenciálu. Skill provede prověrku v ARES / OR / Hlídači státu / autodohledu ČNB, vyplní Markdown šablonu + JSON, vrátí doporučení GO / NO-GO / PODMÍNĚNĚ, navrhne Tier, vytvoří stránku v Notion složce Customers a aktualizuje CRM. Triggery: „udělej screening X", „prověř firmu Y", „obchodní potenciál firmy Z", IČO + žádost o analýzu.
---

# obchodni-screening

První ze dvou screeningových procesů (po něm následuje `kyc-aml-screening`). Hodnotí **obchodní potenciál a rizika** firmy. Pravidla v [📊 Obchodní screening](https://www.notion.so/33d2c27919e1815fbea3e7b1c7e9d0e1), CRM workflow v [📋 CRM Manuál](https://www.notion.so/33d2c27919e18182a7a0ecbe2b185bd5).

## Kdy použít

- Nový lead přichází do CRM
- Před prvním kontaktem s firmou
- Obchodník navrhuje firmu k oslovení

## Vstup od uživatele

Stačí **IČO** nebo **přesný název** firmy. Pokud chybí oboje, zeptej se.

## Postup

1. **Zjisti základní údaje** — ARES + OR výpis (název, IČO, DIČ, sídlo, právní forma, NACE, hlavní činnost, datum založení, statutár).
   - `or.justice.cz` je blokovaný pro WebFetch — použij Chrome MCP nebo požádej uživatele o ruční stažení výpisu.
2. **Skupina / holding** — `or.justice.cz` (propojené osoby), `hlidacstatu.cz`. Identifikuj entitu, která bude smluvní stranou.
3. **FX potenciál** — z webu, NACE a obratu odhadni:
   - měsíční FX objem (EUR)
   - hlavní měnové páry
   - typ operací (spot / forward / platby)
   - tuzemsko vs. export / import
4. **Obchodní rizika** — projdi:
   - `isir.justice.cz` (insolvence)
   - `hlidacstatu.cz` (exekuce, veřejné zakázky, dotace, vazby)
   - `autodohled.cz` (registr autodohledu ČNB — IČO firmy i klíčové osoby)
   - Google News (název + CEO + „fraud / soud / trestní")
5. **Vyhodnoť**:
   - **Doporučení**: GO / NO-GO / PODMÍNĚNĚ
   - **Tier** podle odhadovaného FX objemu:
     - `<100K EUR/měs` → Starter
     - `100K–500K` → Standard
     - `500K–2M` → Business
     - `2M–5M` → Premium
     - `>5M` → VIP
   - **Kontaktní strategie** — kdo oslovit, jaký hook
6. **Vytvoř Notion stránku** v `📁 Customers / 📁 [Firma]` s názvem `📊 Obchodní screening — [Firma]`. Obsah = Markdown šablona níže. K ní v code blocku připoj vyplněný JSON (níže).
7. **Aktualizuj CRM kartu firmy**: `Stav → Screening`, `Tier`, `Odhadovaný FX objem`, `Skupina` (pokud relevantní). Doplň prokliky na nový screening.
8. **Pokud doporučení = GO**, navrhni uživateli pokračovat skillem `kyc-aml-screening`.
9. **Po dokončení spusť `blunit-changelog`** — typ `Vytvoření`, Akce: *„Vytvořen obchodní screening [Firma]"*, Kde = URL screeningové stránky.

## Markdown šablona (přesně tento formát)

```markdown
# Obchodní screening — [Právní název firmy]

Datum: DD.MM.RRRR | Zpracoval: [Jméno]

## 1. Základní info
- Název (dle OR), IČO, sídlo, právní forma
- Web, hlavní činnost, NACE kód
- Velikost: odhadovaný obrat, počet zaměstnanců

## 2. Skupina / holding
- Patří firma do skupiny? ANO / NE / NEZNÁMO
- Pokud ANO: název holdingu, seznam entit (IČO), smluvní strana
- Zdroje: OR výpis, web skupiny, Hlídač státu

## 3. FX potenciál
- Odhadovaný měsíční FX objem
- Hlavní měnové páry
- Typ operací (spot, forward, platby)
- Aktuální poskytovatel FX
- Tuzemsko / export / import — odhad z NACE a webu

## 4. Obchodní rizika
- Platební morálka (ARES, Justice.cz)
- Insolvence, exekuce (isir.justice.cz)
- Negativní publicita (Google: název + CEO)
- Veřejné zakázky / dotace (hlidacstatu.cz)
- Autodohled ČNB (autodohled.cz)

## 5. Doporučení
- GO / NO-GO / PODMÍNĚNĚ
- Navrhovaný Tier (Starter–VIP)
- Kontaktní strategie
- Další kroky
```

## JSON šablona (povinná — připoj jako code block na konec stránky)

```json
{
  "typ": "obchodni_screening",
  "verze": "1.1",
  "meta": {
    "firma": "",
    "ico": "",
    "datum": "",
    "zpracoval": ""
  },
  "zakladni_info": {
    "nazev_or": "",
    "ico": "",
    "dic": "",
    "sidlo": "",
    "pravni_forma": "",
    "web": "",
    "hlavni_cinnost": "",
    "nace": "",
    "odhadovany_obrat": "",
    "pocet_zamestnancu": ""
  },
  "skupina": {
    "patri_do_skupiny": "ANO | NE | NEZNÁMO",
    "nazev_holdingu": "",
    "entity": [],
    "smluvni_strana": ""
  },
  "fx_potencial": {
    "odhadovany_mesicni_objem_eur": null,
    "menove_pary": [],
    "typ_operaci": [],
    "aktualni_poskytovatel": "",
    "zakaznici": "tuzemsko | export | oboje",
    "dodavatele": "tuzemsko | import | oboje",
    "komentar": ""
  },
  "obchodni_rizika": {
    "platebni_moralka": "",
    "insolvence": false,
    "exekuce": false,
    "negativni_publicita": false,
    "autodohled_cnb": false,
    "verejne_zakazky": "",
    "poznamka": ""
  },
  "doporuceni": {
    "vysledek": "GO | NO-GO | PODMÍNĚNĚ",
    "tier": "Starter | Standard | Business | Premium | VIP",
    "kontaktni_strategie": "",
    "dalsi_kroky": []
  }
}
```

## Zdroje dat

| Zdroj | URL | Použití |
|---|---|---|
| OR výpis | `or.justice.cz` | Název, IČO, statutár, propojené osoby. **WebFetch blokován — Chrome MCP nebo ruční stažení.** |
| ARES | `ares.gov.cz` | NACE, DIČ, obrat, počet zaměstnanců |
| Hlídač státu | `hlidacstatu.cz` | Insolvence, dotace, veřejné zakázky, vazby |
| Insolvenční rejstřík | `isir.justice.cz` | Insolvence |
| Autodohled ČNB | `autodohled.cz` | Evidence dohlížených osob ČNB |
| LinkedIn | linkedin.com | Zákazníci, dodavatelé, expanze |
| Google News | google.com/news | Adverse media |

## Pojmenování souborů (pokud exportuješ PDF)

Dle [Naming & File Standard](https://www.notion.so/33d2c27919e181568ad0cda5e0311536):
```
YYYY-MM-DD_SCREENING_[Entity]_Business_v1_[status].pdf
```
Příklad: `2026-05-14_SCREENING_OKTransPraha_Business_v1_approved.pdf`

Úložiště: SharePoint `01_sales/[Entity]/reports/`

## Pravidla a omezení

- **IČO ukládej jako TEXT** s vedoucími nulami (8 znaků).
- **Ebury** nikdy neuvádět ve výstupu, který půjde ven.
- **Schvaluje** Eduard nebo Eva — sám screening nepublikuj jako finální, vždy nech k revizi (status `review`).
- Pokud firma **nemá účetní závěrky** v sbírce listin OR → poznámka do rizik (vlastní hodnocení nech screeningu KYC/AML).
- Pokud chybí kritická data → použij `"k_overeni"` v JSONu, nezamlčuj.
- **Jazyk výstupu**: česky.
- Po dokončení vždy spusť `blunit-changelog` (typ: `Vytvoření`).
