---
thema: Anleitungen
bereich: IT Grundlagen
stand: 2026-12-11
tags:
  - anleitungen
  - it-grundlagen
---

# Netzwerk, DNS und HTTP

## Use Case

„Der Server geht nicht“ in DNS-, Verbindungs- und Anwendungsprobleme zerlegen. Nur eigene oder freigegebene Ziele testen. `example.com` ist eine öffentliche Beispieldomain; `server.example.invalid` muss ersetzt werden.

## Diagnose in Schichten

| Schritt / Befehl | Was erfährst du? |
| --- | --- |
| `dig example.com A` | IPv4-DNS-Antwort. |
| `dig example.com AAAA` | IPv6-DNS-Antwort. |
| `dig example.com MX` | Mail-DNS-Einträge. |
| `dig +short example.com` | Kompakte Antwort; für genaue Fehler den vollständigen Aufruf nutzen. |
| `ping -c 4 example.com` | ICMP-Erreichbarkeit; fehlende Antwort beweist keinen Dienstausfall. |
| `nc -vz -w 3 server.example.invalid 22` | Gezielter TCP-Verbindungstest für einen freigegebenen SSH-Port. |
| `curl -I --max-time 10 https://example.com` | HTTP-Header per HEAD abrufen. |

DNS-Antworten sagen nichts über die Betriebsfähigkeit eines Webdienstes. Netzfilter können einzelne Protokolle blockieren. [ISC BIND – dig](https://bind9.readthedocs.io/en/stable/manpages.html#dig-dns-lookup-utility), [OpenBSD nc](https://man.openbsd.org/nc).

## HTTP näher prüfen

```bash
curl --connect-timeout 5 --max-time 15 -sS -o /dev/null   -w 'HTTP=%{http_code} Dauer=%{time_total}s\n' https://example.com
```

`--connect-timeout` begrenzt den Verbindungsaufbau, `--max-time` den gesamten Abruf. `-sS` unterdrückt die Fortschrittsanzeige, zeigt aber Fehler. Ein Status 404 kann einen funktionierenden Server mit falschem Pfad bedeuten, 401 fehlende Anmeldung, 403 verweigerten Zugriff, 5xx einen Server-/Gatewayfehler.

Bei Downloads `-o neue-datei` bewusst wählen. `curl` behandelt HTTP-Fehler ohne `--fail` nicht automatisch als fehlgeschlagenen Prozess. TLS-Zertifikatsfehler untersuchen, nicht mit `-k` verstecken. Ein HEAD-Aufruf kann vom Server anders als GET behandelt werden. [curl-Referenz](https://curl.se/docs/manpage.html).

## Vorgehen bei Störung

Uhrzeit, betroffenes Ziel, verwendetes VPN, genaue Fehlermeldung und funktionierenden Vergleich festhalten. Erst DNS, dann Port, dann Protokoll und Anwendung prüfen. Änderungen jeweils einzeln vornehmen.

Lokale Werkzeuge können andere Optionen als die aktuellen Online-Manpages unterstützen: `man dig`, `man nc`, `curl --help` vergleichen.

Verwandt: [[IT 02 - SSH verbinden und Befehle]] · [[IT 04 - SSH-Dateitransfer und Tunnel]] · [[IT 10 - Prozesse Logs und Fehlersuche]].
