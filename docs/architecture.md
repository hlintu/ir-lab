# Arkkitehtuuri

## Verkkojen eristys

Labran tärkein periaate: **hyökkäykset eivät saa päästä kotiverkkoon.**

- `vmbr1` on Proxmoxin Linux-silta ilman fyysistä porttia ja ilman yhdyskäytävää — puhdas
  sisäinen kytkin. Kali ja kohteet ovat vain tässä verkossa.
- `vmbr0` on kotiverkko. Vain **Wazuhilla** on toinen verkkokortti tässä, jotta pääset
  dashboardiin ja hälytykset lähtevät ulos. (Rakennusvaiheessa myös Kohteella 1 ja Kalilla on
  vielä väliaikainen `vmbr0`-kortti, ks. alla.)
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

| Kone | IP (vmbr1) | Labrakortti | Kotiverkkokortti (vmbr0) | Verkkoasetusten hallinta |
|---|---|---|---|---|
| Wazuh | 10.10.10.5/24 | `ens20` | `ens18`, DHCP (pysyvä) | netplan: `/etc/netplan/60-lab-ens20.yaml` |
| Kohde 1 | 10.10.10.11/24 | `ens19` | `ens18`, DHCP (väliaikainen) | netplan: `/etc/netplan/60-lab-ens19.yaml` |
| Kali | 10.10.10.20/24 | `eth1` | `eth0`, DHCP (väliaikainen) | **ifupdown** (ei NetworkManageria): `/etc/network/interfaces.d/eth1` |

Labrakorteille on asetettu staattinen osoite ilman yhdyskäytävää ja DNS:ää, joten ainoa
oletusreitti kulkee `vmbr0`-kortin kautta. Kalissa ei ole NetworkManageria (`nmcli` puuttuu),
joten sen labrakortti on määritetty Debianin ifupdownilla samaan tapaan kuin `eth0`.
Labrayhteys on todettu pingillä: Kali → Kohde 1 ja Kali → Wazuh.

Wazuhissa IP-forwarding on pois päältä (`net.ipv4.ip_forward = 0`), samoin Kohteessa 1 ja Kalissa.

## Rakennusvaiheen poikkeus

Kohteet ja Kali tarvitsevat nettiä pakettien asennukseen. Anna niille asennuksen ajaksi
**väliaikainen vmbr0-kortti**, asenna kaikki, ja **poista kortti ennen hyökkäyksiä**. Ota
snapshot jokaisesta koneesta puhtaassa tilassa ennen ensimmäistä skenaariota.

Tilanne nyt: asennukset on tehty, mutta väliaikaiset kortit (Kohde 1 `ens18`, Kali `eth0`)
ovat vielä paikallaan, eikä snapshoteja ole vielä otettu.

## Kohteen 1 tarkoitukselliset heikkoudet

Kohde 1 on tahallaan haavoittuva, ja heikkoudet on kirjattu myös koneelle tiedostoon
`/etc/ir-lab/WEAKNESSES-AND-MONITORING.md`:

- SSH-salasanakirjautuminen sallittu (`/etc/ssh/sshd_config.d/01-lab-weakness.conf`)
- Testikäyttäjä `labuser` (ei sudo-oikeuksia), jolla on heikko salasana
- DVWA osoitteessa `http://10.10.10.11/dvwa/`. Apache kuuntelee vain labraosoitteessa ja
  localhostissa, ja DVWA:n oletustaso on `impossible`, joka lasketaan harjoituksia varten.

## Resurssit

Minimaalinen mitoitus 8 GB RAM -isännälle:

| VM | vCPU | RAM | Levy | Huom |
|---|---|---|---|---|
| Wazuh | 2 | 4 GB | 50 GB | OpenSearch-heap rajattu 1 GB:hen. Juuriosio laajennettu LVM:llä 24 → 48 GB, koska haavoittuvuustietokanta (`/var/ossec`, n. 12 GB) täytti levyn ensimmäisellä asennuskerralla |
| Kohde 1 | 1 | 2 GB | 32 GB | Suricata kevennettynä: 1 af-packet-säie, n. 3 400 ET Open -sääntöä, `MemoryMax=600M` |
| Kali | 2 | 1 GB | 32 GB | headless, ei työpöytää |

16 GB RAM:illa Wazuhin voi nostaa 6–7 GB:hen (2 GB heap) ja lisätä erillisen skannerin.
