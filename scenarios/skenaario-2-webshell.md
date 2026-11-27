# Skenaario 2: Web-haavoittuvuudesta webshelliin

> Kirjaa jokainen vaihe kellonaikoineen.

## Hyökkäyksen vaiheet

1. Hyödynnä DVWA:n tiedostonlatausta tai komentoinjektiota.
2. Lataa yksinkertainen PHP-webshell ja aja sen kautta komentoja.
3. Avaa reverse shell ja yritä nostaa oikeuksia.

## MITRE ATT&CK

T1190 Exploit Public-Facing Application · T1505.003 Web Shell ·
T1059 Command and Scripting Interpreter

## Hyökkäysmuistiinpanot (täytä itse)

| Aika | Toimenpide | Lähde-IP | Huomio |
|------|------------|----------|--------|
|      |            |          |        |

## Havaitseminen (täytä tutkinnassa)

| Sääntö | Laukesi? | Milloin |
|--------|----------|---------|
| Webshell-epäily, uusi .php (100130) | | |
| www-data käynnistää shellin (auditd) | | |

➡ Tutkinta ja raportti: [docs/tapausraportti-malli.md](../docs/tapausraportti-malli.md)
