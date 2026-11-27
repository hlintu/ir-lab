# Skenaario 1: SSH-murto ja pysyvyys

> Kirjaa jokainen vaihe kellonaikoineen. Niillä tarkistat myöhemmin, löysikö tutkinta kaiken.

## Hyökkäyksen vaiheet

1. Brute force Kalilta (Hydra) heikkoa testitunnusta vastaan, kunnes kirjautuminen onnistuu.
2. Tiedustelu kohteella: `id`, `uname -a`, `cat /etc/passwd`.
3. Pysyvyys: oma SSH-avain `authorized_keys`-tiedostoon ja cron-job, joka ottaa yhteyden takaisin.
4. Oikeuksien nosto, jos mahdollista.
5. Datan vienti ulos: pakkaa hakemisto ja siirrä se Kalille.

## MITRE ATT&CK

T1110 Brute Force · T1078 Valid Accounts · T1098.004 SSH Authorized Keys ·
T1053.003 Cron · T1048 Exfiltration Over Alternative Protocol

## Hyökkäysmuistiinpanot (täytä itse)

| Aika | Toimenpide | Lähde-IP | Huomio |
|------|------------|----------|--------|
|      |            |          |        |

## Havaitseminen (täytä tutkinnassa)

| Sääntö | Laukesi? | Milloin |
|--------|----------|---------|
| Onnistunut kirjautuminen brute forcen jälkeen (100101) | | |
| Uusi SSH-avain (100110) | | |
| Uusi cron-job (100120) | | |
| Iso ulosmeno (100140) | | |

➡ Tutkinta ja raportti: [docs/tapausraportti-malli.md](../docs/tapausraportti-malli.md)
