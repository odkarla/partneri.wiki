## Základní XML feed

Základní XML feed slouží pro vytvoření produktových karet a produktů v určených jakostech. Zároveň obsahuje i dostupné množství.
Pokud váš systém neumí rychle generovat tento feed, lze tvořit i dostupnostní feed v častějších intervalech.

## Specifikace

```xml
<SHOP>
  <PRODUCT_CARD>
    <ID></ID> <!-- REQUIRED: Jednoznačné ID produktové karty, musí být unikátní v celém feedu -->
    <TITLE></TITLE> <!-- REQUIRED: Název produktové karty, musí být unikátní v celém feedu -->
    <IMGURL></IMGURL> <!-- REQUIRED: Obrázek pro produktovou kartu -->
    <DELIVERY>
      <SIZE></SIZE> <!-- S/M/L/XL/XXL - obecná velikost -->
      <STORE_CATEGORY></STORE_CATEGORY> <!-- Číselník skladových velikostí kompatibilní se skladem OdKarla.cz -->
    </DELIVERY>
    <CODES> <!-- OPTIONAL: Vazební kódy pro párování na produktové karty OdKarla.cz -->
      <EAN></EAN>
      <UPC></UPC>
      <ASIN></ASIN>
      <ISBN10></ISBN10>
      <ISBN13></ISBN13>
      <PN></PN>
    </CODES>
    <CATEGORIES> <!-- REQUIRED: Vazební kategorie pro napárování produktové karty na kategorie OdKarla.cz -->
      <ODKARLA></ODKARLA> <!-- Přesné číselné ID kategorie z OdKarla.cz -->
      <SHOP></SHOP> <!-- Název kategorie ze zdrojového shopu -->
      <HEUREKA></HEUREKA> <!-- Název kategorie dle Heureka.cz -->
      <GMC></GMC> <!-- Název kategorie pro Google Merchant Center -->
    </CATEGORIES>
    <BRAND></BRAND> <!-- OPTIONAL: Název značky, např. Dell -->
    <DESCRIPTION></DESCRIPTION> <!-- OPTIONAL: Textový popis produktové karty, může obsahovat jednoduché HTML -->
    <IMGURL_ALTERNATIVE></IMGURL_ALTERNATIVE> <!-- Dodatečné obrázeky, tagů IMGURL_ALTERNATIVE může být více -->
    <PARAM><NAME></NAME><VALUE></VALUE></PARAM> <!-- Veřejné parametry, tagů PARAM může být více -->
    <DATA><NAME></NAME><VALUE></VALUE></DATA> <!-- Interní parametry pro aplikaci pravidel, tagů DATA může být více -->
    <PRODUCT> <!-- Konkrétní produkt v určené jakosti, tagů PRODUCT může být více -->
      <ID></ID> <!-- Unikátní ID konkrétního produktu, toto ID uvidíte v objednávce -->
      <DESCRIPTION></DESCRIPTION> <!-- Pokud není vyplněn popis u produktové karty, musí být vyplněn zde -->
      <PRICE_VAT></PRICE_VAT> <!-- Cena včetně DPH -->
      <VAT></VAT> <!-- DPH za kterou produkt prodáváte -->
      <CONDITION>
        <APPEARANCE></APPEARANCE> <!-- Hodnocení vzhledu, číselná hodnota 0-100 (100 = jako nové) -->
        <COMPLETENESS></COMPLETENESS> <!-- Hodnocení kompletnosti, číselná hodnota 0-100 (100 = obsahuje vše, co obsahuje nový produkt) -->
        <FUNCTIONALITY></FUNCTIONALITY> <!-- Hodnocení funkčnosti, číselná hodnota 0-100 (100 = plně kompletní) -->
        <DESCRIPTION></DESCRIPTION> <!-- Krátký textový popis stavu zboží, tento text uvidí zákazník -->
      </CONDITION>
      <QUANTITY></QUANTITY> <!-- Množství skladem produktů v této konkrétní jakosti -->
      <URL></URL> <!-- Odkaz do shopu na tuto konkrétní jakost produktu -->
      <IMGURL></IMGURL> <!-- Reálná fotografie konkrétní jakosti produktu -->
      <IMGURL_ALTERNATIVE></IMGURL_ALTERNATIVE> <!-- ... -->
      <PARAM><NAME></NAME><VALUE></VALUE></PARAM> <!-- ... -->
      <DATA><NAME></NAME><VALUE></VALUE></DATA> <!-- ... -->
    </PRODUCT>
  </PRODUCT_CARD>
</SHOP>
```