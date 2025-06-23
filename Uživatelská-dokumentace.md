# PPL Modul pro PrestaShop

## Obsah
- [Stažení souboru](#stažení-souboru)
- [Instalace do PrestaShop](#instalace-do-prestashop)
- [Nastavení přihlašovacích údajů](#nastavení-přihlašovacích-údajů)
- [Kontrola údajů](#kontrola-údajů)
- [Nastavení etiket](#nastavení-etiket)
- [Synchronizace stavů objednávek](#synchronizace-stavů-objednávek)
- [Napojení dopravců](#napojení-dopravců)
- [Tisk etiket](#tisk-etiket)
- [Zrušit zásilku](#zrušit-zásilku)
- [Objednání svozu](#objednání-svozu)

---

## Stažení souboru

Stáhněte si zip soubor s modulem od PPL.  
[Oficiální stránky společnosti PPL – ZDE](#)

---

## Instalace do PrestaShop

Nahrajte a nainstalujte stažený zip soubor do PrestaShop.

1. Klikněte v PrestaShop na kategorii **„Moduly“** a poté **„Správce modulu“**.
2. Klikněte na **„vyberte soubor“** a vyhledejte zip soubor s modulem.
3. Po instalaci naleznete modul na levé straně v nabídce PrestaShop.
4. V sekci **„Nastavení“** lze zadat přístupové údaje a údaje pro etiketu.

---

## Nastavení přihlašovacích údajů

Po instalaci se zobrazí upozornění na nutnost zadat přihlašovací údaje, které obdržíte od PPL.  
Klikněte na **„přihlašovací údaje“** a zadejte je.

---

## Kontrola údajů

Po uložení údajů budete informováni, zda jsou správné a funkční.  
> ⚠️ Pokud údaje nebudou vyplněné, modul a dopravní služby nebudou fungovat.

---

## Nastavení etiket

Údaje budou následně vloženy do nastavení etikety.  
Chybějící údaje budou oznámeny.

---

## Synchronizace stavů objednávek

Nastavte, jak budou stavy objednávek synchronizovány během odesílání.  
Funguje na základě **cron úloh**.  
Maximální počet zásilek nastavte dle toho, zda je cron volán PrestaShopem, nebo samostatně.

---

## Napojení dopravců

Přiřaďte naše služby k vámi vytvořeným dopravcům v PrestaShop.

- **Levý sloupec** – vámi vytvoření dopravci.
- **Pravý sloupec** – propojení služeb PPL.

---

## Tisk etiket

Klikněte na detail objednávky, poté na **„Tisk etiket“**.

Možnosti tisku:
- 1× etiketa na stránku A4
- A4 – 4× etiketa (možnost výběru pozice na stránce)

> Poznámka: Pokud zásilka obsahuje více balíků, vygenerují se etikety pro každý zvlášť.  
> Při opakovaném tisku lze formát změnit pomocí tlačítka **„Změnit“**.

---

## Zrušit zásilku

Klikněte na **„Zrušit tuto zásilku“**.

- Zásilka se v databázi PPL přepne na **„Storno“**
- Stav zásilky se automaticky aktualizuje po cca 5 minutách

---

## Objednání svozu

1. V levém menu klikněte na **„Svozy“ → „Objednat svoz“**
2. Vyplňte údaje a klikněte na **„Vytvořit a objednat svoz“**

Na stránce seznamu svozů:
- Klikněte na ikonu tří teček
- Zvolte **„Objednat“** nebo **„Zrušit“**, pokud chcete svoz zrušit

---
