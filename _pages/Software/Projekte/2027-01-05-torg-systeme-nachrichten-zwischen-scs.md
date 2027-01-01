---
layout: page
status: draft
published: false
title: "Nachrichten statt Aufrufe: Daten zwischen Self-contained Systems"
thumbnail: /assets/thumbnail/torg-serie.jpg
author:
  display_name: klenkes74
  login: klenkes74
  email: roland@lichti.de
  url: ''
date: '2027-01-05 09:00:00 +0100'
categories:
- Softwareschnipsel
- Deutsch
tags:
- SCS
- RabbitMQ
- CloudEvents
- Architektur
comments: []
---
Torg Codex, DCIS und CEN teilen keine Datenbank und rufen sich nicht synchron auf. Trotzdem braucht CEN die Missionen
des DCIS und das DCIS die Fraktionen des Codex.

<!--more-->

## Warum keine REST-Aufrufe?

Fällt ein System aus, sollen die anderen weiterlaufen. Deshalb hält jedes System eine eigene Kopie der Daten, die es von
den anderen braucht, und erfährt Änderungen über Ereignisse. Der Preis heißt Eventual Consistency: Die Kopie hinkt einen
Moment hinterher.

![Ereignisfluss vom Torg Codex über das DCIS zu Core Earth News](/assets/img/torg-ereignisfluss.svg)

## Der Aufbau

Dazwischen steht RabbitMQ, angebunden über Spring Cloud Stream und gekapselt im Kernmodul `torg-events`. Jedes Ereignis
ist ein CloudEvent 1.0, jedes sendende System hat einen eigenen Topic-Exchange. Der Routing Key folgt dem Muster
`<system>.<area>.<event>`, etwa `dcis.mission.created`, und die Version steckt im CloudEvent-Typ.

## Regeln für die Ereignisse

- Ein Ereignis trägt den **vollen Zustand** des Objekts, nicht nur die Änderung.
- Empfänger sind **idempotent**, denn der Broker liefert mindestens einmal.
- **Keine Zugangs- oder Kontaktdaten.** Von Benutzerprofilen gehen nur UUID und Name auf die Reise.
- Eine inkompatible Änderung bekommt eine **neue Version**, und beide laufen mindestens sechs Monate parallel.

## Wenn es schiefgeht

Scheitert ein Empfänger, wandert die Nachricht in eine Dead Letter Queue. Von dort wird sie mit wachsenden Abständen
erneut zugestellt, von fünf Sekunden bis zu einer Stunde. Hilft auch das nicht, wird sie geparkt und wartet auf einen
Menschen.

Auf der Senderseite habe ich bewusst auf eine Outbox verzichtet. Gesendet wird nach dem Commit, „best effort“: Fällt der
Broker genau dazwischen aus, ist das Ereignis weg. Weil jedes Ereignis den vollen Zustand trägt, heilt die nächste
Änderung desselben Objekts die Lücke. Kommt keine, bleibt die Kopie veraltet. Dieses Restrisiko ist der Preis für
deutlich weniger Technik. Die Zähler dazu stehen in den Dashboards aus dem Artikel über
[Observability](./2027-01-04-torg-systeme-observability.html).

## Auch innerhalb eines Systems

Derselbe Mechanismus verbindet die Replikas eines Systems. Im Modus `group` teilen sie sich die Arbeit, jedes Ereignis
erreicht genau eine Instanz. Im Modus `broadcast` liest jede Instanz alles mit, so wandern zum Beispiel
Fortschrittsmeldungen zu allen.

## Lehrgeld

Technisch ist eine Nachricht schnell verschickt. Systemübergreifender Datenschutz ist komplex. Sobald Daten kopiert
werden, muss die Einwilligung mitreisen: Darf ein Agent in den Nachrichten genannt werden, und was passiert mit den
Kopien, wenn sich das ändert? Dazu kommt Handwerk am Broker. Die Anwendungen dürfen dort selbst nichts anlegen, Queues,
Bindings und Rechte kommen aus dem Helm-Chart. Das ist sicherer, aber ein fehlendes Recht merkt man erst im Cluster.
