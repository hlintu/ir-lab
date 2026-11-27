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
(`vmbr1`), jolla ei ole reittiä kotiverkkoon. Vain Wazuhilla on jalka molemmissa verkoissa.

| VM | Tarkoitus | IP (labra) |
|---|---|---|
| Wazuh | SIEM: lokien keräys, hälytykset, FIM, haavoittuvuustunnistus | 10.10.10.5 |
| Kohde 1 (Ubuntu) | SSH + haavoittuva web-sovellus (DVWA), Suricata, auditd | 10.10.10.11 |
| Kali | Hyökkääjä (Hydra, webshell, exfil) | 10.10.10.20 |
| Skanneri | OpenVAS / Nessus Essentials (valinnainen) | — |

Yksityiskohdat ja eristyksen perustelut: [docs/architecture.md](docs/architecture.md).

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

- Onnistunut SSH-kirjautuminen brute forcen jälkeen
- Uusi SSH-avain (`authorized_keys`-muutos, FIM)
- Uusi cron-job (`/var/spool/cron`, FIM)
- Webshell-epäily (uusi `.php` web-juuressa)
- Iso ulosmenevä siirto (Suricata)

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
│   └── local_rules.xml
└── scenarios/
    ├── skenaario-1-ssh.md
    ├── skenaario-2-webshell.md
    └── skenaario-3-haavoittuvuus.md
```

## Tila

- [ ] Eristetty verkko + Wazuh
- [ ] Kohde 1: agentti, FIM, Suricata
- [ ] Omat hälytyssäännöt
- [ ] Skenaario 1 + tutkinta + raportti
- [ ] Skenaario 2 + tutkinta + raportti
- [ ] Skenaario 3 (bonus)
