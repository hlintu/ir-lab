# IR-labra — Incident Response -kotilaboratorio

SIEM-pohjainen tietoturvaloukkausten tutkintalabra: hyökkäys → havainto → tutkinta → raportti.
Rakennettu osoittamaan osaamista tietoturvaloukkaustapausten selvittämisestä ja koordinoinnista.

![Arkkitehtuuri](docs/architecture.svg)

## Mistä on kyse

Labrassa simuloidaan oikeita hyökkäysketjuja omassa **eristetyssä verkossa**, kerätään
kohteiden lokit **Wazuh-SIEMiin**, havaitaan hyökkäykset hälytyssäännöillä ja tutkitaan
jokainen tapaus pelkkien lokien varassa. Tutkinnoista laaditaan tapausraportit aikajanoineen,
IOC-tietoineen ja korjaussuosituksineen.

Koko ketju on tarkoituksella mukana, koska se on se, mitä CERT-työssä tehdään:

```
Hyökkäys  →  Havainto (SIEM)  →  Tutkinta (lokit)  →  Raportti  →  Suositukset
```

## Ympäristö

Kaikki ajetaan Proxmoxilla. Hyökkääjä ja kohteet ovat omassa eristetyssä verkossaan
(`vmbr1`, 10.10.10.0/24, ei yhdyskäytävää), jolla ei ole reittiä kotiverkkoon. Tavoitetilassa
vain Wazuhilla on jalka molemmissa verkoissa.

> **Rakennusvaihe:** Kohteella 1 ja Kalilla on vielä asennuksia varten väliaikainen
> `vmbr0`-kortti (kotiverkko, DHCP). Ne poistetaan ennen hyökkäysskenaarioita.

| VM | Tarkoitus | IP (labra) | Ohjelmistot (todettu 27.11.2026) |
|---|---|---|---|
| Wazuh | SIEM: lokien keräys, hälytykset, FIM, haavoittuvuustunnistus | 10.10.10.5 | Ubuntu 24.04.5 · Wazuh 4.14.11 all-in-one (indexer, manager, dashboard) · Filebeat 7.10.2 |
| Kohde 1 (Ubuntu) | SSH + haavoittuva web-sovellus (DVWA), Suricata, auditd | 10.10.10.11 | Ubuntu 24.04.5 · Wazuh-agentti 4.14.11 · Suricata 7.0.3 · auditd 3.1.2 · Apache 2.4.58 · MariaDB 10.11.14 · DVWA |
| Kali | Hyökkääjä | 10.10.10.20 | Kali Rolling · hydra 9.7 · nmap 7.991 · netcat-traditional 1.10 · curl 8.23.0 · exploitdb/searchsploit 20261027 · wordlists 2026.2.0 (`rockyou.txt` purettu) |
| Skanneri | OpenVAS / Nessus Essentials (valinnainen) | — | ei asennettu |

Yksityiskohdat ja eristyksen perustelut: [docs/architecture.md](docs/architecture.md).

## Ympäristön tila

Havaintoketju on rakennettu ja testattu päästä päähän: kohteen lokit, auditd, FIM ja
Suricata kulkevat Wazuh-agentin kautta Wazuhiin, ja tason ≥ 10 hälytykset lähtevät
ntfy-ilmoituksina.

- **FIM-säännöt** 100101 (`authorized_keys`), 100102 (cron) ja 100103 (`.php` web-juuressa)
  laukesivat haitattomista testitiedostoista Kohteella 1, ja ntfy-ilmoitus toimi.
- **Suricata-sääntö** 100104 laukesi 20 Mt:n testilatauksesta labraverkossa.
- **SSH-sääntö** 100100 on toistaiseksi testattu vain `wazuh-logtest`illä (lokirivit), ei vielä
  oikealla kirjautumisella.

Seuraavaksi vuorossa ovat hyökkäysskenaariot Kalilta, niiden tutkinta ja raportit. Niistä ei
ole vielä tuloksia.

## Hyökkäysskenaariot

| # | Skenaario | Keskeiset tekniikat (MITRE ATT&CK) |
|---|---|---|
| 1 | SSH-murto ja pysyvyys | T1110, T1078, T1098.004, T1053.003, T1048 |
| 2 | Web-haavoittuvuudesta webshelliin | T1190, T1505.003, T1059 |
| 3 | Haavoittuvuus ennen ja jälkeen (bonus) | — (skannaus → hyväksikäyttö → paikkaus) |

Muistiinpanot: [scenarios/](scenarios/).

## Havaitseminen

Omat Wazuh-säännöt: [rules/local_rules.xml](rules/local_rules.xml). Ne täydentävät Wazuhin
oletussääntöjä ja osoittavat havaintologiikan kirjoittamista:

| Sääntö | Taso | Havainto |
|---|---|---|
| 100100 | 13 | Onnistunut SSH-kirjautuminen brute forcen jälkeen (≥ 5 väärää salasanaa samasta IP:stä / 5 min) |
| 100101 | 12 | `authorized_keys` lisätty, muutettu tai poistettu (FIM) |
| 100102 | 10 | Uusi tiedosto `/var/spool/cron`-hakemistossa (FIM) |
| 100103 | 12 | Webshell-epäily: uusi `.php`/`.phtml`/`.phar` web-juuressa (FIM) |
| 100104 | 10 | Iso ulosmenevä siirto kohteelta, > 10 Mt yhdessä TCP-yhteydessä (Suricata, [omat SID:t](rules/suricata/irlab-local.rules)) |

Tason ≥ 10 hälytykset lähetetään ntfy-palveluun Wazuhin integraatiolla (`custom-ntfy`).
Ilmoituskanavan nimi on tarkoituksella jätetty pois reposta.

## Raportit

- [Tapausraportin malli](docs/tapausraportti-malli.md) — yksi per skenaario
- [Haavoittuvuustiedotteen malli](docs/haavoittuvuustiedote-malli.md) — skenaariosta 3

## Repon rakenne

```
ir-lab/
├── README.md
├── docs/
│   ├── architecture.md / architecture.svg
│   ├── tapausraportti-malli.md
│   └── haavoittuvuustiedote-malli.md
├── rules/
│   ├── local_rules.xml          # Wazuh-palvelimelle asennetut omat säännöt
│   └── suricata/
│       └── irlab-local.rules    # Kohteen 1 Suricata-säännöt (sääntö 100104)
└── scenarios/
    ├── skenaario-1-ssh.md
    ├── skenaario-2-webshell.md
    └── skenaario-3-haavoittuvuus.md
```

## Tila

- [x] Eristetty labraverkko (`vmbr1`, 10.10.10.0/24, ei yhdyskäytävää)
- [x] Wazuh 4.14.11 all-in-one (indexer-heap 1 GB), dashboard toiminnassa
- [x] Kohde 1: Wazuh-agentti, auditd, FIM (reaaliaikainen), Suricata (kevennetty), DVWA
- [x] Omat hälytyssäännöt 100100–100104 + ntfy-ilmoitukset (taso ≥ 10)
- [x] Kali: labra-IP 10.10.10.20 ja työkalut asennettu
- [ ] Väliaikaisten `vmbr0`-korttien poisto Kohteelta 1 ja Kalilta + snapshotit
- [ ] Skenaario 1 + tutkinta + raportti
- [ ] Skenaario 2 + tutkinta + raportti
- [ ] Skenaario 3 (bonus) — skanneria ei vielä asennettu
