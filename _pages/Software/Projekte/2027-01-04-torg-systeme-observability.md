---
layout: page
status: draft
published: false
title: "Observability: Was machen die Systeme eigentlich gerade?"
thumbnail: /assets/thumbnail/torg-serie.jpg
author:
  display_name: klenkes74
  login: klenkes74
  email: roland@lichti.de
  url: ''
date: '2027-01-04 09:00:00 +0100'
categories:
- Softwareschnipsel
- Deutsch
tags:
- Observability
- Logging
- Prometheus
- Grafana
comments: []
---
Code, den ich nicht vollständig selbst geschrieben habe, muss im Betrieb umso besser erklären, was er tut.

<!--more-->

## Logging

Über Logging habe ich hier schon geschrieben, 2017 in [Logging in Java](../Konzepte/2017-01-03-logging-in-java.html) und 2021 in
[Logging in Java II](../Konzepte/2021-05-24-logging-in-java-ii.html). Die Linie gilt weiter und steht jetzt als Entscheidung im
Projekt: Das Log gehört dem Betrieb. Ein `ERROR` heißt Bereitschaft, ein `WARN` heißt „schau morgen drauf“, fachliche
Fehler sind `INFO`.

Spring Boot schreibt strukturiertes JSON im ECS-Format. Geheimnisse, Schlüssel und Sitzungs-IDs haben darin nichts zu
suchen. `traceId` und `spanId` verfolgen einen Request, eine eigene `sessionId` verfolgt eine ganze Sitzung, ohne die
echte Session-ID preiszugeben.

## Metriken

Die Anwendungen liefern ihre Metriken mit Micrometer unter `/actuator/prometheus`:

- **Technik:** Antwortzeiten, Sitzungen, Datenbankverbindungen
- **Fachliches:** Katalognutzung und Artikelaufrufe
- **Nachrichten:** `torg.events.published`, `torg.events.consumed` und die Dead-Letter-Zähler
- **KI:** `torg.ai.requests` und `torg.ai.tokens`
- **MCP:** `torg.mcp.tool.calls`, `torg.mcp.writes` und `torg.mcp.rate.limited`

Die Korrelations-IDs aus dem Log werden nie zu Metrik-Tags. Jede neue ID wäre eine neue Zeitreihe, und Prometheus ginge
in die Knie.

## Dashboards und Alerts

Jedes System hat ein öffentliches Status-Dashboard:

- [Status Torg Codex](https://grafana.pandur.org/public-dashboards/f1fefdf8876e4e1bb1a770dc1ef78500)
- [Status DCIS](https://grafana.pandur.org/public-dashboards/7ba6624e6e04459b89d162182255b776)
- [Status Core Earth News](https://grafana.pandur.org/public-dashboards/6f1483009b98402baa2f2d20dae50ddb)

**Torg Codex**

[![Antwortzeiten im Betriebsdashboard des Torg Codex](/assets/img/torg-dashboard-codex.png)](/assets/img/torg-dashboard-codex.png)

**DCIS**

[![Antwortzeiten im Betriebsdashboard des DCIS](/assets/img/torg-dashboard-dcis.png)](/assets/img/torg-dashboard-dcis.png)

**Core Earth News**

[![Antwortzeiten im Betriebsdashboard von Core Earth News](/assets/img/torg-dashboard-cen.png)](/assets/img/torg-dashboard-cen.png)

Prometheus alarmiert zum Beispiel bei `SlowHttpRequest`, bei `HistoryEntriesMissing`, wenn Änderungshistorie verloren
ging, und bei `AiTokenUsageHigh`, wenn die KI teurer wird als erwartet. Die Regel dahinter: Ein Alarm braucht eine
Handlung. Wenn niemand etwas tun muss, ist es eine Kurve im Dashboard und kein Alarm.


## Dashboards für den Betrieb

Die Betriebsdashboards sind nicht öffentlich. Oben stehen Alarme und die Einhaltung der Antwortzeiten, getrennt nach
Web, API und Discord. Darunter folgen die Details zu Anwendung, Datenbank, Messaging und Nutzung. Wie das
alles zusammen aussieht, zeigt das vollständige Betriebsdashboards hier am Beispiel des Torg Codex:

![vollständige Dashboard des Torg Codex](/assets/img/torg-dashboard-codex-full.png)

