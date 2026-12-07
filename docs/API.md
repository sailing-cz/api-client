# API sailing.cz

Stav k 7. 12. 2026 podle implementace serveru a PHP klienta. OpenAPI má verzi 1.5.6; u známých rozdílů níže uvádíme chování implementace. Nejde o inventář interních rozhraní ani potvrzení nasazení každé změny v produkci. Otevřené nesrovnalosti: [ISSUES.md](ISSUES.md).

## Začínáme

- Produkce: https://api.sailing.cz. PHP klient má také vývojový režim (druhý argument konstruktoru `true`).
- Metody a cesty rozlišujte přesně, stejně jako velikost písmen v názvech JSON polí. Pro JSON požadavky použijte `Content-Type: application/json` a pro odpovědi `Accept: application/json`.
- Instalace PHP klienta: `composer require sailing-cz/api-client`. Klient nepokrývá všechny HTTP operace. Katalogové metody klienta posílají veřejný požadavek i po přihlášení; pro rozšířené katalogové odpovědi použijte vlastní HTTP volání s Bearer tokenem.
- Identifikátory nejsou zaměnitelné: `clubId` je číslo klubu (např. `2103`), členské `regId` pro evidenci je řetězec s pomlčkou (např. `2103-0001`), `sailingId` v přihlášení je interní číselné ID osoby, `eventId` je identifikátor závodu ČTL. Identifikátor mandátu v některých katalozích a výsledcích má naopak formát bez pomlčky; nepřevádějte všechny identifikátory plošně na čísla.

## Autentizace

### Uživatelské přihlášení a Bearer token

Uživatel se přihlásí svým účtem sailing.cz. `POST /auth/login` přijímá `username`, `password` (v transportním formátu používaném klientem) a `software` (identifikace aplikace). Odpověď 200 obsahuje `token`, `roles`, `fullName`, `sailingId` a `regId`. Právě hodnotu **`token` z přihlášení** přikládejte k chráněným voláním:

```http
Authorization: Bearer <TOKEN_Z_PRIHLASENI>
```

`GET /auth/check` ověří relaci; `POST /auth/logout` zneplatní aktuální Bearer token. Token má omezenou platnost, kterou úspěšná autorizovaná volání prodlužují. Na vypršení reagujte novým přihlášením; nespoléhejte na pevnou životnost. `401` znamená chybějící či neplatnou autentizaci, `403` nedostatečná oprávnění nebo odmítnutí operace; u zápisů kontrolujte také tělo odpovědi.

### Systémový token pro integrace

Systémový token **není Bearer token**. Jde o pověření svázané s účtem, ne o přidělení samostatné role aplikaci.

1. Přihlaste se uživatelským účtem, pod kterým má integrace pracovat. S jeho Bearer tokenem zavolejte `POST /auth/system/create` s poli `title` a `secret` (v transportním formátu). Úspěšná odpověď je objekt s `token`: uložte tento systémový identifikátor a vlastní tajemství bezpečně, mimo zdrojový kód a logy.
2. Pro běh integrace zavolejte `POST /auth/login` s poli `system` (systémový identifikátor), `secret` (v transportním formátu) a `software`. Dostanete stejný typ odpovědi jako při uživatelském přihlášení; do hlavičky patří až nový Bearer token z této odpovědi.
3. `GET /auth/system/list` vrací aktivní systémové tokeny účtu s poli `token`, `title`, `createdAt`, `lastUsed`. `DELETE /auth/system/{token}` zruší systémové pověření pro další přihlášení; nespoléhejte na okamžité zneplatnění už vydaných relací. Správa tokenů vyžaduje Bearer token.

Používejte HTTPS. Při integraci z PHP přenechte přípravu transportního formátu klientovi; hodnoty hesla ani tajemství neposílejte přímo jako nezaobalený JSON text. `createSystemToken()` se dočasně přihlásí uživatelsky, založí token a odhlásí se. Při běžném provozu stačí `loginSystem()`.

```php
use Sailing\ApiClient\ApiClient;

$api = new ApiClient('klubova-evidence/1.0', false, '2103');

if (!$api->loginSystem($systemToken, $systemSecret)) {
    throw new \RuntimeException('Přihlášení k API sailing.cz selhalo.');
}

$members = $api->getMembers('2103');
```

U interaktivní aplikace lze místo `loginSystem()` použít `loginUser($username, $password)`. Práva se odvozují od účtu: samotné přihlášení nepřiděluje role `evidence` ani `referee` a nezaručuje přístup k libovolnému klubu.

## Evidence členů

Všechny operace potřebují Bearer token, roli `evidence` a oprávnění pro daný klub. Zápis cílu identifikuje klubem a mandátem, nikoli ID osoby.

| Metoda a cesta | Chování |
| --- | --- |
| `GET /evidence/members/{clubId}` | Výpis členských mandátů klubu. |
| `PUT /evidence/members/{clubId}` | Přidání člena a založení členského mandátu. |
| `POST /evidence/members/{clubId}/member/{regId}/details` | Změní zaslaná pole existujícího člena. |
| `POST /evidence/members/{clubId}/member/{regId}/license/activate` | Aktivuje licenci aktuálního mandátu. Bez těla. |
| `POST /evidence/members/{clubId}/member/{regId}/license/deactivate` | Deaktivuje licenci aktuálního mandátu. Bez těla. |

### Co vrací výpis

Položky podle serveru: `regId`, `firstName`, `lastName`, `birthDate`, `birthCode`, `email`, `from`, `till`, `mandate`, `comment`, `status`. Datum je ve formátu `YYYY-MM-DD`, některé hodnoty mohou být `null`. Odpověď **neobsahuje** `phone`, adresu, `birthYear` ani `sex`, i když starší schéma slibuje část těchto polí. Nezaměňujte s katalogem `/catalogs/members`; ten není plnou evidencí klubu. Členské údaje uchovávejte jen v rozsahu potřebném pro oprávněnou práci.

### Co lze zapsat do detailu

| JSON pole | Hodnota |
| --- | --- |
| `firstName`, `lastName`, `title` | Řetězce: křestní jméno, příjmení a titul. |
| `email` | Kontaktní e-mail jako řetězec. |
| `phone` | Kontaktní telefon jako řetězec, např. `+420 123 456 789` (ukázka formátu). |
| `street` | Ulice a číslo domu v jednom řetězci. |
| `city` | Město/obec. |
| `zip` | PSČ jako řetězec, ne číslo. |
| `country` | Země adresy jako ISO 3166-1 alpha-3, např. `CZE`; viz číselník států. |

Posílejte jen pole, která chcete změnit. Vynechané pole ani `null` nejsou příkaz k vymazání. Neexistuje vnořený objekt `address` ani samostatné vstupy `houseNumber`, `orientationNumber`, `registrationNumber` v členské evidenci.

```http
POST /evidence/members/2103/member/2103-0001/details
Authorization: Bearer <TOKEN_Z_PRIHLASENI>
Content-Type: application/json

{
  "email": "clen@example.org",
  "phone": "+420 123 456 789",
  "street": "Ukázková 12/4",
  "city": "Brno",
  "zip": "60200",
  "country": "CZE"
}
```

V PHP: `$api->setMemberDetails('2103-0001', ['phone' => '+420 123 456 789']);` Výsledek změny rozlišuje pole `success`, `info` a `errors`; při chybě jedné hodnoty mohly jiné změny už proběhnout. Nenásledujte neúspěch slepým opakováním celého požadavku. PHP klient vrací pro 200 úspěch a u většiny ostatních stavů vyhazuje `ApiClientException`; případné dekódované tělo po úspěšném volání je v `getLastResults()`.

### Založení člena

`PUT` přijímá `firstName`, `lastName`, `nationality` (ISO alpha-3) a `sex` (`male` nebo `female`; na jiné hodnoty nyní nespoléhejte). Pro českou státní příslušnost je vyžadováno `birthCode` jako řetězec, pro ostatní `birthDate` ve formátu `YYYY-MM-DD`. Volitelné jsou `title`, `email`, `phone`, `street`, `city`, `zip`, `country`, `license` (boolean) a `privacy`. `nationality` je státní příslušnost, `country` země adresy. Kvůli nesouladu kódu a OpenAPI u `privacy` pole raději vynechte, pokud nepotřebujete změnit výchozí režim pro přihlášené; publikaci údajů nedomýšlejte z názvu hodnoty. Nové registrační číslo je v `success.regId`. Zkontrolujte i případné `info` a `errors`; založení a doplnění kontaktů nejsou jeden nedělitelný krok.

## Katalogy

Všechny níže jsou `GET` pod `/catalogs/` a vracejí seznam. U osobních katalogů je přihlášení volitelné: bez něj je odpověď omezená; rozšířená varianta vyžaduje roli `member`. Pokud pošlete neplatný Bearer token, server ho může odmítnout místo anonymního výpisu. Překlady typicky používají objekt `{cs, en}`.

| Cesta za `/catalogs/` | Hlavní klíče jedné položky |
| --- | --- |
| `countries` | `id`, `shortcut`, `name`, `iso2`, `iso3`, `sailCode` |
| `clubs` | `id`, `name`, `shortcut`, `ico`, `street`, `city`, `zip`, `manager`, `phone`, `email`, `web`, `geo.lat`, `geo.lng` |
| `venues` | `id`, `name`, `geo.lat`, `geo.lng`, `country`, `maxCircuits` |
| `classes` | `id`, `name`, `shortcut`, `flag`, `crewSize`, `ageConstraints.from`, `ageConstraints.till`, `scoringSystem`, `useBoatNames`, `useHandicaps`, `canBeRenamed`, `mainClass`, `subclasses`, `intClassId` |
| `members` | `id` (číslo mandátu bez pomlčky), `firstName`, `lastName`, `birthDate`, `licenseLimits`, `clubId`, `phone`, `email`, `sex`, `isLicensed`. Osoba může mít více mandátů. |
| `referees`, `coaches`, `lifeguards` | `id` mandátu, `memberId`, `firstName`, `lastName`, `region`, `sex`, `phone`, `email`, `titles` (u HZS bez titulů). |
| `refereeTitles`, `coachTitles` | `id`, `shortcut`, `title`; u rozhodčích také `weight`. |
| `refereeRoles`, `lifeguardRoles`, `orgRoles` | `id`, `shortcut`, `title`, `points` |
| `eventCoefficients` | `name`, `shortcut`, `value`, `note`, `raceMin`, `raceMax`, `weight` |

## Závody a přihlášky

| Metoda a cesta | Vstup a výstup |
| --- | --- |
| `GET /events/list` | Termínová listina aktuálního roku. |
| `GET /events/list/{year}` | Termínová listina zadaného roku. |
| `GET /events/{eventId}` | Detail jednoho závodu; neznámé ČTL vrací 404. |
| `GET /events/{eventId}/boats` | Přihlášené lodě a posádky. Veřejná varianta je omezená; rozšířená vyžaduje roli `referee`. Nejde o zápis přihlášky. |

Závod používá `id`, `name`, `clubId`, `organizer`, `venue`, `venueId`, `from`, `to`, `days`, `courses`, `note` (překlady), `registrationUrl`, `noticeboardUrl`, `isCancelled` (implementace posílá 0/1), `regattaDirector`, `nominations`, `classes`. Detail přidává např. `referees` a `lifeguards`. Třída závodu má mj. `classId`, `eventType`, `shortcut`, `weight`, `className`, `publicLicenseExceptionType`, `startDate`, `days`. Nominace má `memberId` a `roleId`.

Loď používá `classId`, `country`, `sailNumber`, `paid`, `detail`, `registeredAt` a `crew`. U člena posádky jsou např. `memberId`, `isCaptain`, `firstName`, `lastName`, `sex` a podle oprávnění další osobní údaje. Nespoléhejte, že skryté pole bude vždy chybět; může být prázdné.

## Nástěnka závodu

- `GET /events/{eventId}/noticeboard`: veřejný seznam příspěvků, položky `id`, `when`, `desc`, `url`, `files`. Metadata přílohy: `id`, `name`, `title`, `desc`, `size`.
- `GET /events/{eventId}/noticeboard/file/{fileId}`: stažení přílohy; obsah reprezentují `fileName` a `content` (Base64).
- `GET /events/{eventId}/noticeboard/check`: role `referee`; vrací `exists`, `creatable`, `editable` jako boolean. Tyto příznaky samy o sobě neznamenají, že API vystavuje zápisové metody.
- Zápis příspěvku, založení nástěnky, správa uživatelů a mazání jsou v OpenAPI, nikoliv v ověřeném kontroleru. Nepoužívejte je jako existující API.

## Pracovní soubory a výsledky

Všechny operace zde vyžadují roli `referee`. U pracovních souborů záleží také na oprávnění ke konkrétnímu souboru.

| Metoda a cesta | Chování |
| --- | --- |
| `GET /events/cloud/list` | Aktuální pracovní verze po závodech. |
| `GET /events/cloud/list/{eventId}` | Historie pracovních verzí jednoho závodu. |
| `GET /events/cloud/{fileId}` | Obsah dostupného pracovního souboru; 404 pro nedostupný soubor. |
| `POST /events/cloud` | Uloží verzi: `ctlId`, `eventTitle`, `workFile` (řetězec s pracovním obsahem), volitelně `scorers` (registrační identifikátory hodnotitelů). Úspěch 202; neposílá ID souboru. |
| `POST /events/{eventId}/provisional-results` | Předá průběžné výsledky. |
| `POST /events/{eventId}/results` | Předá konečné výsledky. |

Položka seznamu cloudu: `id`, `ctlId`, `eventTitle`, `timestamp`, `finalResults`, `provisionalResults`, `author.regId`, `author.name`.

Tělo pro výsledky má `event`, `results` a `storeToCloud` (objekt ve stejném formátu jako zápis pracovního souboru). `event.id` musí souhlasit s `eventId` v URL. Do `event` patří také `name`, `from`, `to`, `clubId`, `venueId`; při pořadateli či místě mimo číselník slouží `organizer` a `otherVenue`. Konečné výsledky zpracují i `event.referees` a `event.lifeguards`. Přehled vnořených polí:

- Třída: `classId`, `plannedCoefficient`, `calculatedCoefficient`, `longDistance`, `raceMode`, `categories`, `scoreboard`.
- Kategorie: `shortcut`, `name`, `shortcutEn`, `nameEn`, `sexLimit`, `ageUnderLimit`, `ageOverLimit`, `otherLimit`.
- Loď ve výsledcích: `country`, **`sailNo`** (na rozdíl od `sailNumber` v přihláškách), `name`, `rank`, `points`, `logPoints`, `categories`, `races`, `crew`, volitelně `note`.
- Posádka ve výsledcích: `memberId`, `firstName`, `lastName`, `isCaptain`, `sex`, `birthYear`; další identifikační pole podle typu posádky zahrnují `citizenship`, `nationality`, `birthDate` či `birthCode`.
- Rozjížďka: `rank`, `points`, `other`, `discarded`, volitelně `formula`, `formulaEn`.

Úspěšné předání vrací 202. Importní chyba může vrátit 400 s `error`. S vlastní integrací výsledků začněte v testovacím prostředí, ne opakovaným zasíláním do produkce. Tento přehled nedokládá všechny kombinace závodních formátů ani netvrdí, že PHP klient umí sestavit celý výsledkový payload.
