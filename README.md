# Hardware-inventaris

Mobielvriendelijke web-app om hardware (apparatuur, kabels, componenten) te beheren. Eén HTML-bestand: `inventaris.html`.
VC2 les1 -Applicatie om mijn equipement de archiveren via Claude

## Functies

- Overzicht met thumbnail, naam, merk, locatie, prijs en tags
- Zoekbalk over naam, merk, model, serienummer, barcode, locatie, notities en tags, met filterknoppen voor de meestgebruikte tags
- Formulier om items toe te voegen en te bewerken, met foto uit de camera of galerij
- Scan van een QR-code of streepjescode via een foto. Het barcodeveld mag ook een link naar de productpagina bevatten
- Claude stelt naam, specificaties, tags en een indicatieve prijs incl. btw voor. Dit komt uit zijn eigen kennis en je foto's, niet uit een live webzoekopdracht, dus controleer het
- Past zich aan het scherm aan: compact op een telefoon, breed met meerdere kolommen op een pc
- Knop "SQL-export" die een script voor MariaDB maakt (`INSERT ... ON DUPLICATE KEY UPDATE`)

## Let op: draait in Claude

De app gebruikt de opslag, foto-opslag en het Claude-opzoeken van een gepubliceerde Claude-pagina (`window.claude`). Buiten Claude staat de lijst op "Opslag niet beschikbaar". Wil je de app zelf hosten, dan moet je die onderdelen vervangen door een eigen backend.

## MariaDB-structuur

```sql
CREATE DATABASE IF NOT EXISTS Inventaris CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE Inventaris;

CREATE TABLE IF NOT EXISTS Hardware (
  id             VARCHAR(40)   NOT NULL,
  naam           VARCHAR(200)  NOT NULL,
  merk           VARCHAR(100)  NULL,
  modelnummer    VARCHAR(100)  NULL,
  serienummer    VARCHAR(100)  NULL,
  barcode        VARCHAR(1000) NULL,
  prijs_incl_btw DECIMAL(10,2) NULL,
  specificaties  MEDIUMTEXT    NULL,
  locatie        VARCHAR(150)  NULL,
  foto_id        CHAR(32)      NULL,
  thumb_id       CHAR(32)      NULL,
  aangemaakt_op  DATETIME      NULL,
  gewijzigd_op   DATETIME      NULL,
  PRIMARY KEY (id),
  KEY idx_naam (naam),
  KEY idx_serienummer (serienummer),
  KEY idx_barcode (barcode(191))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE IF NOT EXISTS Tag (
  id   INT UNSIGNED NOT NULL AUTO_INCREMENT,
  naam VARCHAR(40)  NOT NULL,
  PRIMARY KEY (id),
  UNIQUE KEY uq_tag_naam (naam)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE IF NOT EXISTS HardwareTag (
  hardware_id VARCHAR(40)  NOT NULL,
  tag_id      INT UNSIGNED NOT NULL,
  PRIMARY KEY (hardware_id, tag_id),
  CONSTRAINT fk_ht_hw  FOREIGN KEY (hardware_id) REFERENCES Hardware (id) ON DELETE CASCADE,
  CONSTRAINT fk_ht_tag FOREIGN KEY (tag_id)      REFERENCES Tag (id)      ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

De foto's zelf zitten niet in de export, alleen hun verwijzing (`foto_id`, `thumb_id`). Items die je in de app verwijdert, blijven in de database staan.
