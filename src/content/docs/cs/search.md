---
title: Hledání
description: Filtruj všechny prostory psaním a klávesou > otevři akce Omarchy, aplikace a uložené příkazy.
---

Piš kdekoli v menu. Megamenu filtruje záložky a příkazy ve **všech prostorech**. Shody z jiného prostoru se ukážou ve vlastním sloupci, vedle systémových akcí Omarchy a nainstalovaných aplikací `.desktop`.

Stejný dotaz najde i [poznámky](/cs/notes/) podle názvu, jména souboru nebo štítku. Výběr shody poznámku otevře. Pro hledání v obsahu použij režim `#`.

Akce používají názvy, které už v Omarchy vidíš, třeba `Style › Theme`, `Style › Background`, `System › Lock`, `Trigger › Capture › Screenshot` a `Setup › Monitors`.

## Pohled `>`

Dotaz začni znakem `>`, otevře se seznam akcí Omarchy, aplikací a uložených příkazů přes celou šířku:

```text
> theme
> ghostty
> restic
```

Ze seznamu spustíš položku `Enter`, nebo akci či aplikaci připneš do kategorie Megamenu.

## Hledání v obsahu poznámek

Dotaz začni znakem `#`, pokud chceš výsledky omezit na poznámky. Názvy, soubory a štítky fungují hned. Pro hledání v textu zapni v **Nastavení** volbu **Hledat přes # i v obsahu poznámek**. MegaMenu vytvoří místní index Markdown souborů z nastavených složek. Zkus `# izolace` nebo `# "izolace střechy"`. Index můžeš v nastavení obnovit nebo smazat.

## Hledání na webu

`? linux omarchy` otevře po stisku `Enter` výchozí vyhledávač, zpočátku DuckDuckGo. `?gh quickshell` hledá na GitHubu, `?aw bluetooth` v ArchWiki. Samotné `?` vypíše dostupné služby. V **Nastavení → Hledání na webu** můžeš vybrat výchozí službu a prohlížeč nebo přidat vlastní službu. Její HTTPS adresa musí obsahovat jeden zástupný výraz `{query}` za názvem serveru.

## Řazení výsledků

V nastavení hledání můžeš zapnout tolerantnější shody a místní učení z vybraných výsledků. Naučené volby lze vymazat. Webové dotazy se do historie tohoto učení nezapisují.

## Nejčastější

Otevři Megamenu s prázdným polem hledání. Pruh **Nejčastější** ukáže záložky, aplikace a příkazy, které spouštíš nejvíc, seřazené podle počtu spuštění. Slot `1`–`6` pořád spouští Orbit, dokud je to pole prázdné.
