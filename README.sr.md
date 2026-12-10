# MB_AdminReindex

![MB_AdminReindex - Reindeksiranje iz Magento 2 Admina](docs/images/admin-reindex-banner-sr.png)

[![Version](https://img.shields.io/badge/version-1.0.2-0A66C2.svg)](docs/changelog.md)
[![Magento](https://img.shields.io/badge/Magento-2.4.9%20tested-EE672F.svg?logo=magento&logoColor=white)](docs/test-reports/compatibility.md)
[![PHP](https://img.shields.io/badge/PHP-8.1--8.5-777BB4.svg?logo=php&logoColor=white)](composer.json)
[![License](https://img.shields.io/badge/license-GPL--3.0--only-2EA44F.svg)](LICENSE)

**Srpski** · [English](README.md)

Pokrenite reindeksiranje iz Magento Admin panela. Modul dodaje akcije **Reindex** i **Reindex ALL** u **System → Tools → Index Management**, pa administratori mogu da osveže indekse kataloga i pretrage bez terminala.

## Sadržaj

1. [O modulu](#mb_adminreindex)
2. [Šta je novo](#2-šta-je-novo)
3. [Ključne funkcije, tehnologije, preduslovi i kompatibilnost](#3-ključne-funkcije-tehnologije-preduslovi-i-kompatibilnost)
   - [3.1 Zašto je modul koristan za Magento administratore?](#31-zašto-je-modul-koristan-za-magento-administratore)
   - [Ključne funkcije](#ključne-funkcije)
   - [Tehnologije](#tehnologije)
   - [Preduslovi](#preduslovi)
   - [Kompatibilnost](#kompatibilnost)
4. [Instalacija](#4-instalacija)
   - [Instalacija putem Composera](#instalacija-putem-composera)
   - [Ručna instalacija](#ručna-instalacija)
5. [Ažuriranje](#5-ažuriranje)
6. [Uklanjanje](#6-uklanjanje)
7. [Upotreba](#7-upotreba)
   - [Prvo podešavanje](#prvo-podešavanje)
   - [Ponašanje pri reindeksiranju](#ponašanje-pri-reindeksiranju)
8. [Konfiguracija](#8-konfiguracija)
9. [Demo i snimci ekrana](#9-demo-i-snimci-ekrana)
   - [Demo](#demo)
   - [Snimci ekrana](#snimci-ekrana)
10. [Preuzimanje arhive](#10-preuzimanje-arhive)
11. [Dokumentacija](#11-dokumentacija)
12. [Licenca](#12-licenca)

## 2. Šta je novo

Grana `main` prihvata i PHP 8.4 i 8.5 u Composer zahtevima. Verzija u metapodacima paketa je `1.0.2`. [Istorija verzija](docs/changelog.md)

## 3. Ključne funkcije, tehnologije, preduslovi i kompatibilnost

### 3.1 Zašto je modul koristan za Magento administratore?

Kada je potrebno odmah osvežiti katalog ili rezultate pretrage, administrator sa dozvolom **Index Management** može da pokrene reindeksiranje i vidi ishod na istom ekranu.

### Ključne funkcije

- **Reindex** pokreće obradu izabranih indeksera i njihovih Magento zavisnosti.
- **Reindex ALL** pokreće obradu svih konfigurisanih indeksera bez izbora redova.
- Admin prikazuje ishod za uspešne, preskočene i neuspešne indekse.

### Tehnologije

PHP i Magento Indexer API za obradu, Magento Admin layout XML i RequireJS za akcije u tabeli, Composer za distribuciju.

### Preduslovi

- Instaliran Magento 2 i pristup njegovom komandnom redu za instalaciju.
- PHP koji podržava konkretna verzija Magenta. Paket prihvata PHP 8.1–8.5.
- Composer za Composer instalaciju ili Git / ZIP arhiva za ručnu instalaciju.

### Kompatibilnost

| Magento Open Source | Testirane verzije PHP-a |
| --- | --- |
| 2.4.7-p3 | 8.1, 8.2, 8.3 |
| 2.4.9 | 8.5.4 |

Obim prethodnih provera, uključujući izolovanu Composer proveru sa PHP 8.4, naveden je u [izveštaju o kompatibilnosti](docs/test-reports/compatibility.md).

## 4. Instalacija

Izaberite jedan način instalacije. Magento i Composer komande izvršavajte iz korena Magento projekta.

### Instalacija putem Composera

Dodajte GitHub repozitorijum u Composer konfiguraciju Magento projekta i instalirajte paket sa grane `main`.

```bash
composer config repositories.mb-admin-reindex vcs https://github.com/marvikonvic/MB_AdminReindex.git
composer require marvikonvic/module-admin-reindex:dev-main
```

### Ručna instalacija

Klonirajte repozitorijum direktno u putanju modula u Magento projektu.

```bash
git clone https://github.com/marvikonvic/MB_AdminReindex.git app/code/MB/AdminReindex
```

Ako koristite [ZIP arhivu](#10-preuzimanje-arhive), raspakujte njen sadržaj u `app/code/MB/AdminReindex/`, tako da se `registration.php` nalazi direktno u tom direktorijumu.

### Aktiviranje modula

Posle izabranog načina instalacije izvršite:

```bash
bin/magento module:enable MB_AdminReindex
bin/magento setup:upgrade
bin/magento cache:clean
```

U produkcionom režimu izvršite DI kompilaciju i ponovo izgradite statičke resurse za Admin prema proceduri projekta.

## 5. Ažuriranje

Za Composer instalaciju ažurirajte paket iz korena Magento projekta.

```bash
composer update marvikonvic/module-admin-reindex
```

Za ručnu instalaciju zamenite sadržaj `app/code/MB/AdminReindex/` novom kopijom modula. Ako je modul instaliran pomoću `git clone`, pokrenite `git -C app/code/MB/AdminReindex pull --ff-only`.

Posle ažuriranja pokrenite `bin/magento setup:upgrade` i `bin/magento cache:clean`. U produkciji primenite proceduru projekta za DI kompilaciju i Admin statičke resurse.

## 6. Uklanjanje

Prvo isključite modul.

```bash
bin/magento module:disable MB_AdminReindex
```

Za Composer instalaciju pokrenite `composer remove marvikonvic/module-admin-reindex`. Za ručnu instalaciju izmestite direktorijum `app/code/MB/AdminReindex/` iz Magento projekta. Zatim pokrenite `bin/magento setup:upgrade` i `bin/magento cache:clean`. U produkciji primenite proceduru projekta za DI kompilaciju i Admin statičke resurse.

## 7. Upotreba

### Prvo podešavanje

Full Access administratori već imaju pristup. Za ograničenu Admin ulogu dodelite dozvolu **System → Tools → Index Management** u resursima uloge.

### Ponašanje pri reindeksiranju

U **System → Tools → Index Management** označite redove i izaberite **Reindex**, ili izaberite **Reindex ALL** bez označavanja redova. Potvrdite akciju i proverite poruke iznad tabele.

Modul uvažava zavisnosti između indeksera, preskače indekse čija je obrada već u toku i nastavlja obradu ako pojedinačni indekser prijavi grešku. Reindeksiranje se izvršava u istom veb zahtevu. Ako obrada velikog kataloga može da prekorači PHP ili veb-server timeout, koristite Magento CLI:

```bash
bin/magento indexer:reindex
```

## 8. Konfiguracija

Pristup se podešava kroz postojeću Magento ACL dozvolu **Index Management** (`Magento_Indexer::index`). To je jedino podešavanje pristupa akcijama modula.

## 9. Demo i snimci ekrana

### Demo

[Otvorite Stagento demo Admin](https://demo.stagento.com/admin_hooi9oz/)

### Snimci ekrana

![Reindex i Reindex ALL u Magento Admin tabeli Index Management](docs/screenshots/index-management-actions.png)

## 10. Preuzimanje arhive

[Preuzmite ZIP arhivu grane main](https://github.com/marvikonvic/MB_AdminReindex/archive/refs/heads/main.zip).

## 11. Dokumentacija

- [Tehnička dokumentacija i staging kontrolna lista](docs/technical-documentation.md)
- [Istorija verzija](docs/changelog.md)
- [Izveštaj o testiranju kompatibilnosti](docs/test-reports/compatibility.md)

## 12. Licenca

[GNU General Public License v3.0 only](LICENSE).
