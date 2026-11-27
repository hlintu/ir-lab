# Arkkitehtuuri

## Verkkojen eristys

Labran tärkein periaate: **hyökkäykset eivät saa päästä kotiverkkoon.**

- `vmbr1` on Proxmoxin Linux-silta ilman fyysistä porttia ja ilman yhdyskäytävää — puhdas
  sisäinen kytkin. Kali ja kohteet ovat vain tässä verkossa.
- `vmbr0` on kotiverkko. Vain **Wazuhilla** on toinen verkkokortti tässä, jotta pääset
  dashboardiin ja hälytykset lähtevät ulos.
- Wazuhissa **IP-forwarding on pois päältä**, joten se ei reititä liikennettä labran ja
  kotiverkon välillä. Se on valvoja, ei silta.

```
Koti-LAN (vmbr0)                 Eristetty labra (vmbr1)
┌───────────────┐                ┌──────────────────────────┐
│ Työasema      │                │ Kohde 1 (Ubuntu, DVWA)   │
│ Proxmox-host  │                │ Kali (hyökkääjä)         │
│ Ilmoitukset   │                │ Skanneri                 │
└──────┬────────┘                └───────────┬──────────────┘
       │            ┌─────────────┐          │
       └────────────┤ Wazuh SIEM  ├──────────┘
      (dashboard,   │ 2 NIC, fwd  │   (agenttilokit)
       hälytykset)  │ pois        │
                    └─────────────┘
```

## IP-suunnitelma (labra, vmbr1)

| Kone | IP |
|---|---|
| Wazuh | 10.10.10.5 |
| Kohde 1 | 10.10.10.11 |
| Kali | 10.10.10.20 |

Wazuhin vmbr0-kortti saa osoitteen kotiverkosta (DHCP tai staattinen).

## Rakennusvaiheen poikkeus

Kohteet ja Kali tarvitsevat nettiä pakettien asennukseen. Anna niille asennuksen ajaksi
**väliaikainen vmbr0-kortti**, asenna kaikki, ja **poista kortti ennen hyökkäyksiä**. Ota
snapshot jokaisesta koneesta puhtaassa tilassa ennen ensimmäistä skenaariota.

## Resurssit

Minimaalinen mitoitus 8 GB RAM -isännälle:

| VM | RAM | Levy | Huom |
|---|---|---|---|
| Wazuh | 4 GB | 50 GB | OpenSearch-heap rajattu 1 GB:hen |
| Kohde 1 | 2 GB | 25 GB | Suricata kevennettynä |
| Kali | 1 GB | 20 GB | headless, ei työpöytää |

16 GB RAM:illa Wazuhin voi nostaa 6–7 GB:hen (2 GB heap) ja lisätä erillisen skannerin.
