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

![image](https://github.com/user-attachments/assets/01dd111d-d935-4e4b-b463-5c04547b7efa)


2. Klikněte na **„vyberte soubor“** a vyhledejte zip soubor s modulem.

![image](https://github.com/user-attachments/assets/02266b0e-f0f6-4748-b090-6110b326dce5)


3. Po instalaci naleznete modul na levé straně v nabídce PrestaShop.

![image](https://github.com/user-attachments/assets/ea557580-1831-491d-bfe1-ecfee6135023)


4. V sekci **„Nastavení“** lze zadat přístupové údaje a údaje pro etiketu.

![image](https://github.com/user-attachments/assets/c5416642-6ea6-4c73-8e74-a8c4bebcd7ab)


---

## Nastavení přihlašovacích údajů

Po instalaci se zobrazí upozornění na nutnost zadat přihlašovací údaje, které obdržíte od PPL.  
Klikněte na **„přihlašovací údaje“** a zadejte je.

![image](https://github.com/user-attachments/assets/5fd443e9-dfe4-4e5d-a79c-684b50b987bc)


---

## Kontrola údajů

Po uložení údajů budete informováni, zda jsou správné a funkční.  
> ⚠️ Pokud údaje nebudou vyplněné, modul a dopravní služby nebudou fungovat.

![image](https://github.com/user-attachments/assets/db79d867-bb80-429e-b5b2-54d251569e90)


---

## Nastavení etiket

Údaje budou následně vloženy do nastavení etikety.  
Chybějící údaje budou oznámeny.

<img width="989" height="721" alt="image" src="https://github.com/user-attachments/assets/84055531-cfa3-45aa-a89e-b0c4f32e5e8d" />

---

## Synchronizace stavů objednávek

Nastavte, jak budou stavy objednávek synchronizovány během odesílání.  
Funguje na základě **cron úloh**.  
Maximální počet zásilek nastavte dle toho, zda je cron volán PrestaShopem, nebo samostatně.

![image](https://github.com/user-attachments/assets/69238509-cdfc-440a-84ec-c58ac93d68f1)


---

## Napojení dopravců

Přiřaďte naše služby k vámi vytvořeným dopravcům v PrestaShop.

![image](https://github.com/user-attachments/assets/47b046a9-328a-4b3f-8088-7f7b4a0dbe88)


- **Levý sloupec** – vámi vytvoření dopravci.
- **Pravý sloupec** – propojení služeb PPL.

![image](https://github.com/user-attachments/assets/6703e2a2-09bb-4c83-ac53-f997275a09ed)


---

## Tisk etiket

Klikněte na detail objednávky, poté na **„Tisk etiket“**.

![image](https://github.com/user-attachments/assets/67e29d9d-efc7-4d51-9e97-c663d11cfeec)


Možnosti tisku:
- 1× etiketa na stránku A4
- A4 – 4× etiketa (možnost výběru pozice na stránce)

![image](https://github.com/user-attachments/assets/2a84d15f-0d3d-49ea-a2ae-27e0232ff764)


> Poznámka: Pokud zásilka obsahuje více balíků, vygenerují se etikety pro každý zvlášť.  
> Při opakovaném tisku lze formát změnit pomocí tlačítka **„Změnit“**.

![image](https://github.com/user-attachments/assets/f89e4495-d50c-44e1-818f-450b5c1a4534)


---

## Zrušit zásilku

Klikněte na **„Zrušit tuto zásilku“**.

- Zásilka se v databázi PPL přepne na **„Storno“**
- Stav zásilky se automaticky aktualizuje po cca 5 minutách

![image](https://github.com/user-attachments/assets/440249c1-2031-4874-b7ab-1bc8e97f5ca5)


---

## Objednání svozu

1. V levém menu klikněte na **„Svozy“ → „Objednat svoz“**
2. Vyplňte údaje a klikněte na **„Vytvořit a objednat svoz“**

![image](https://github.com/user-attachments/assets/d8bd3425-7792-444f-9f08-39118c469df1)


Na stránce seznamu svozů:
- Klikněte na ikonu tří teček
- Zvolte **„Objednat“** nebo **„Zrušit“**, pokud chcete svoz zrušit

![image](https://github.com/user-attachments/assets/561b1a13-3b16-4c8d-9e00-5d93a869b98b)


![image](https://github.com/user-attachments/assets/35658021-ed79-418f-956e-5b8edc867f8f)


---
![image](https://github.com/user-attachments/assets/1ba66e96-0095-467e-bb87-6223dccd2837)


## Novinky

Sekce **Novinky** slouží k informování uživatelů o nejnovějších aktualizacích, vylepšeních a opravách v rámci pluginu.


## Odkazy

Zde naleznete odkazy na dokumentaci a další užitečné informace související s PPL Pluginem.


## Nahlásit problém

Tato sekce slouží k nahlášení problému týkajícího se pluginu. V případě, že máte nějaký problém, lze vyplnit Váš kontaktní e-mail a popsat svůj problém. Tlačítkem odeslat se k nám dostanou zmíněné údaje a výpis systémových logů, který nám pomůže v následném řešení. 

Tlačítkem Do schránky se zkopírují všechny údaje do Vaší schránky a ty nám potom můžete odeslat, jakýmkoliv způsobem uznáte za vhodné.

![image](https://github.com/user-attachments/assets/a02a481d-a8ea-42f4-b3a3-6d4bb22fcdcd)
