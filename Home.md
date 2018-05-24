![Run program with CLI](https://github.com/mareklovci/ite/wiki/images/cli-run.png)

![Program diagram](https://raw.githubusercontent.com/wiki/mareklovci/ite/images/diagram.svg?sanitize=true)

## Authors

* Jakub Kratochvíl
* Marek Lovčí
* Tomáš Honzík

## Web user interface

Jako uživatelské prostředí pro zadávání dotazů k vyhledání slouží HTML stránka založená na [Bootstrap 4.1][50]. Tento HTML/CSS farmework nám vyřešil veškerou práci se vzhledem aplikace. Nebylo nutné navrhovat vzhled a následně ho stylovat pomocí CSS, vše bylo po stažení připraveno k použití.

## Poznámky k programu

1) Aby bylo zřejmé, že probíhá načítání stránky do iframe, do prostoru jeho načtení jsme přidali 'loader', který slouží jako zpětná vazba pro uživatele, zdali se iframe stále načítá, nebo jestli se již načetl a daná stránka jej pouze nepodporuje.

2) Z důvodů irelevantnosti (nemožnosti zobrazit iframe a nesmyslnost získaných informací) a bugu kvůli kterému byly stránky z facebooku po stažení do souboru poněkud velké (cca 15 MB), jsme vynechali z url ke stažení Youtube a facebook.

3) Pro scrapování textu je v bs4 funkce 'get_text()', bohužel nefunguje podle očekávání a vrací list, kde každá položka je jeden znak. Proto tuto funkci nepoužíváme.

4) Při opětovném spuštění websrapping robota se stránky duplikují v případě, že se ručně nesmaže obsah složky storage.

[50]: https://getbootstrap.com/
