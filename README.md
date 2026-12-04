# Jarvis: Architektur einer agentischen Softwareabteilung

> Dieses Repo beschreibt die Architektur. Der Code liegt in einem privaten Repo, weil dort laufend Agenten arbeiten. Das System führe ich auf Anfrage vor.

**Ziel:** Ich beschreibe eine App-Idee kurz am Handy. Jarvis macht eine Vorprüfung auf rechtliche Zulässigkeit, Ethik, Datenschutz und Machbarkeit, plant, baut, lässt unabhängig prüfen und liefert die signierte Android-App aus. Ich entscheide an zwei Stellen: bei der Annahme des Auftrags und bei der Abnahme des Ergebnisses.

**Stand:** Jarvis ist im Aufbau, Phase 4 von 8. Die Steuerzentrale läuft, ebenso der abgesicherte Agentenlauf: KI-Agenten arbeiten in abgeschotteten Containern auf einer eigenen Werkbank. In Arbeit ist die automatische Prüf- und Auslieferungskette mit Sicherheitsprüfungen, Signierung und eigener App-Auslieferung. Die Bedienoberfläche folgt danach.

## Worauf die Architektur ausgelegt ist

- **Risiko:** Agenten arbeiten in einer eigenen, abgeschotteten Umgebung. Ein fehlgeleiteter Agent erreicht weder das Heimnetz noch Zugangsdaten, und die Werkbank kann technisch keine Freigabe auslösen.
- **Qualität:** Ausgeliefert wird nur, was die automatischen Prüfungen und die Prüfung durch einen zweiten, unabhängigen Agenten bestanden hat.
- **Leistung:** Der Ablauf kommt ohne ständige Betreuung aus. Der Mensch wird nur für Entscheidungen gebraucht.

## Architektur (Zielbild)

```mermaid
flowchart TB
    subgraph Handy
      A[Auftrag, Annahme und Abnahme]
    end
    subgraph Server[Eigener Server, virtualisiert]
      subgraph Z[Steuerzentrale]
        T[Ablaufsteuerung als Code]
        F[Codeverwaltung]
        L[Live-Ansicht und Protokoll]
        D[App-Auslieferung]
      end
      subgraph W[Werkbank]
        C1[Ein abgeschotteter Container je Arbeitsschritt]
        GA[Automatische Prüfungen]
      end
    end
    A -- privates Netz --> T
    T --> L
    T --> C1
    C1 --> F
    F --> GA
    GA --> D
    D -- signierte App --> A
```

## Entscheidungen

| Entscheidung | Warum |
| --- | --- |
| Die Ablaufsteuerung ist Code (Temporal), kein Agent | Abläufe sind nachvollziehbar und laufen nach einer Unterbrechung dort weiter, wo sie standen |
| Agenten in eigener virtueller Maschine, ein Container je Arbeitsschritt, Netzzugriff nur auf freigegebene Ziele | Ein Fehler eines Agenten bleibt auf seinen Arbeitsschritt begrenzt |
| Die Werkbank erreicht die Ablaufsteuerung nur über eine schmale Schnittstelle | Selbst ein Ausbruch auf der Werkbank kann nichts freigeben |
| Automatische Prüfungen für Build, Tests, Codequalität, Abhängigkeiten, versehentlich enthaltene Zugangsdaten, App-Sicherheit und Lizenzen | Ob ein Ergebnis gut genug ist, entscheidet ein festes Prüfprotokoll und nicht die Selbstauskunft des Agenten |
| Feste Rollen: Planung, Recherche, Umsetzung, Prüfung, Sicherheitsprüfung. Die Prüfung nutzt ein anderes Modell als die Umsetzung | Wer umsetzt, prüft nicht selbst |
| Protokoll, an das nur angehängt werden kann | Jeder Schritt bleibt nachträglich überprüfbar |
| Zugriff nur über ein privates Netz (Tailscale), keine offenen Ports | Von außen ist nichts erreichbar |
| Datenklassen Rot, Gelb, Grün | Aufträge mit roten Daten werden abgelehnt, Zugangsdaten bleiben auf dem eigenen Server |

## Vorgehen

Gebaut wird in Phasen. Jede Phase umfasst einen schriftlichen Auftrag, die Umsetzung durch Agenten und ein unabhängiges Review mit automatischen Abnahmetests. Ich entscheide an wenigen, vorab festgelegten Punkten. Schwere Befunde werden vor der nächsten Phase behoben, Restrisiken nehme ich ausdrücklich an.

## Technik

C# · .NET · Temporal · PostgreSQL · Blazor · Podman · Forgejo · Proxmox · Tailscale · Claude Code
