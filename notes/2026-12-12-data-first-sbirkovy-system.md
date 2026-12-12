---
title: Data first i pro sbírkový systém
date: 2026-12-12
status: draft
type: working note
related:
  - "README.md, Planned: Data first repository"
  - docs/02-publishing-collection-data.md
---

# Data first i pro sbírkový systém

> Pracovní poznámka zapsaná slovy autora z rozhovoru 12. 12. 2026. Úvaha, ne hotový návrh. Doplněna jen diakritika a opraveny překlepy.

## Nápad

Na chvíli bych se rád vrátil k myšlence data first. Máme celkem definované, jak by to fungovalo pro pipeline a obrazová data, ale myslím, že stejný potenciál to má i pro sbírkový systém. Že aplikace bude projekcí dat. Zápisem změn vznikne nová verze dat a aplikace zobrazí, že nyní se díváme na vx.y.z. Je otázka, co vše je verzování dat a co je jiná agenda a zda má být princip data first aplikovaný na vše. Ve sbírkovém systému evidujeme i pohyby díla, jeho vydání z depozitáře, zápůjčky, evidujeme žádosti o poskytnutí digitalizátů. Vedeme restaurátorskou a digitalizační agendu.

Jak by „ideální“ systém mohl fungovat, aby idea data first byla stále přínosem a ne zátěží bez užitku, která jen generuje nekonečné verze dat?

## Záznam složený z odkazů

Nevázat se nyní na Museion, ten můžeme mít jako referenční aplikaci, která je rozšířená, ale nepracuje tak, jak o tom uvažuji.

Myslím, že bychom se mohli trochu inspirovat jednotlivými vazebními tabulkami v SQL sbírkových databází. Mít zvlášť autory, materiály, techniky, ale i další procesy a popisy. Jeden záznam by se pak skládal provazováním na odkazy (PID/URI).

## Verze katalogového popisu

U katalogového popisu díla je major změna, když změníme atribuci autora z Rembrandta na Rembrandt-kopie, minor změna je doplnění literatury, patch info o tom, že vznikl pohyb díla?

## Citlivá data a GDPR

Tímto řetězením bychom mohli i přirozeně chránit data ve smyslu citlivých dat a GDPR. V katalogovém záznamu bude provenience: 1856 dar. V provenienčním záznamu budou podrobnosti a mohou být v JSON nebo jiném zapsané tak, aby byly oddělené citlivé údaje od veřejných.
