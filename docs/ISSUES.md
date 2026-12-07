# Otevřené body API sailing.cz

Zjištění při porovnání implementace, PHP klienta a OpenAPI 1.5.6 k 7. 12. 2026. Toto není příslib, že navržené změny už fungují. Aktuální použití je v [API.md](API.md).

## Evidence členů

- [ ] **Rozdělit adresu na ulici a čísla.** U zápisu i při založení člena přidat `houseNumber` (číslo popisné), `orientationNumber` (číslo orientační) a `registrationNumber` (číslo evidenční) jako samostatné řetězce. Interní adresní vrstva rozlišení zná, ale členské požadavky nabízejí jen `street`, `city`, `zip`, `country`. Nové údaje vracet i při čtení. Dokumentovat, zda se smí kombinovat č.p. a č.ev., jak se zapisuje třeba `12a`, a co má přednost při současném zaslání starého a nového formátu. Stávající `street` s číslem musí dál fungovat; existující textové adresy nerozdělovat bez ověření. Přidat testy pro č.p. + č.o., č.ev., ulici bez čísla i starý formát.
- [ ] **Doplnit čtení toho, co lze měnit.** Výpis `GET /evidence/members/{clubId}` vrací `email` a `birthDate`, ale ne `phone` ani adresu, nevrací ani `birthYear` či `sex` ze schématu. Rozhodnout, zda doplnit pole do seznamu, nebo nabídnout autorizovaný detail jednoho člena. Rozsah osobních údajů zvolit podle role a účelu.
- [ ] **Sjednotit identifikátory a schémata.** `EvidenceMember.regId` je v OpenAPI integer, ale server vrací např. `"2103-0001"`. Upřesnit odlišnost vůči katalogovému ID mandátu a vůči `sailingId`. U `MemberAddRequest` opravit povinné `sex`, podmíněnou povinnost `birthCode`/ `birthDate` a shodu hodnot pohlaví s tím, co server opravdu zpracuje. Nepřevádět chybějící či nepodporované hodnoty bez explicitní domluvy.
- [ ] **Upřesnit význam `privacy` a otestovat výchozí režim.** Popis v OpenAPI a větev implementace si odporují. Zvolit jednoznačné hodnoty, dokumentovat kompatibilitu se stávajícími klienty a ověřit, že nastavení nezveřejní údaje nechtěně.
- [ ] **Popsat změnu, vymazání a dílčí úspěch.** Vynechané pole ani `null` dnes nemaže hodnotu; neznámý ISO kód země nemusí vrátit použitelnou validační chybu. Zápis může aplikovat část změn před chybou a založení může proběhnout před doplněním kontaktů. Definovat validaci, stavy a možnost ověřit výsledek bez slepého opakování požadavku.

## Autentizace a PHP klient

- [ ] **Popsat transportní formát přihlášení pro ne-PHP integrace.** Rozlišit uživatelské přihlášení, založení systémového pověření, systémové přihlášení a použití krátkodobého Bearer tokenu. Doplnit očekávaný průběh expirace a pravidla odvolání. Přidat příklady s fiktivními hodnotami, ne skutečné přístupové údaje.
- [ ] **Umožnit rozšířené katalogy i v klientovi.** Současný `getCatalog()` neposílá Bearer hlavičku ani po přihlášení; doplnit opt-in nebo veřejné varianty metod s jasným chováním. Opravit také neplatné `my $systemToken` v ukázce PHP v README.
- [ ] **Sjednotit odesílání a interpretaci JSON.** Zápis detailu a založení člena v PHP klientovi používá ručně kódované tělo; posílat výslovný JSON typ a otestovat. U validačních chyb má integrátor dostat strukturovaná `errors`, `info` a `success`, nejen výjimku se surovým tělem.

## Číselníky, závody a výsledky

- [ ] **Srovnat deklarovaný kontrakt s odpověďmi.** Příklady: `Club.ico` ve schématu chybí, `Event.note` je objekt `{cs, en}` místo řetězce, `isCancelled` na serveru 0/1 místo boolean; detail závodu a přihlášené lodě se od části schémat liší. Popsat i rozdíl mezi chybějícím, prázdným a `null` polem v anonymní a oprávněné odpovědi. Opravit neplatné OpenAPI typy jako `bool`, `date`, `datetime`, `timestamp`, `email` na standardní typy a formáty.
- [ ] **Oddělit deklarované zápisy na nástěnku od skutečných služeb.** U založení nástěnky, přidání a smazání příspěvku a správy uživatelů se OpenAPI a kontroler rozcházejí. Doplnit implementaci a testy, nebo tyto metody odstranit z veřejné specifikace do doby nasazení.
- [ ] **Připravit přesné schéma výsledků a testovací fixtures.** Zápis používá `sailNo`, seznam přihlášených lodí `sailNumber`; odlišit vstupní model `event` od čtecího detailu. Promítnout `storeToCloud`, pravidla pro dílčí a finální výsledky, vnořené kategorie/posádky/rozjížďky a skutečné chybové stavy. Neověřená či nepoužitá pole nelíčit jako garantovaný kontrakt.
- [ ] **Doplnit automatickou kontrolu kontraktu.** V CI validovat OpenAPI a porovnávat cesty, metody a typické odpovědi s kontrolery a testovacími daty; zahrnout autentizaci, evidenci, výsledky a nestandardní případy. Otestovat výhradně na syntetických datech v testovacím prostředí.
