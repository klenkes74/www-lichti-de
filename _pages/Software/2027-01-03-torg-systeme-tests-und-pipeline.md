---
layout: page
status: draft
published: false
title: "Tests und Pipeline: Vertrauen ist gut, Gates sind besser"
thumbnail: /assets/thumbnail/torg-serie.jpg
author:
  display_name: klenkes74
  login: klenkes74
  email: roland@lichti.de
  url: ''
date: '2027-01-03 09:00:00 +0100'
categories:
- Softwareschnipsel
- Deutsch
tags:
- Testing
- CI/CD
- GitHub Actions
comments: []
---
Wenn ein großer Teil des Codes von Agenten kommt
([siehe Prozess](./2027-01-02-torg-systeme-entwicklungsprozess.html)), kann ich nicht jede Zeile so lesen, als hätte ich
sie selbst geschrieben. Die Prüfung muss automatisch sein.

<!--more-->

## Die Testarten

- Unit-Tests mit JUnit 5, AssertJ und Mockito
- Integrationstests gegen ein echtes PostgreSQL in Testcontainers, externe Dienste als WireMock
- Architekturtests mit ArchUnit, die die Modulgrenzen bewachen
- UI-Tests mit Playwright: echte Anwendung, echter OIDC-Login gegen einen `mock-oauth2-server`, verschiedene Geräte.
  Statt Bilder zu vergleichen, prüfen sie Regeln, etwa dass nichts seitlich aus dem Bildschirm läuft.

Zum Jahreswechsel sind das gut 1.200 `*Test`- und knapp 270 `*IT`-Klassen. Es gibt mehr Testcode (rund 230.000 Zeilen)
als Produktivcode (rund 184.000 Zeilen Java).

## Die Gates

- **100 % Abdeckung** bei Zeilen, Verzweigungen und Methoden.
- **Zensur-Nachweis:** Ein Test für geschützte Inhalte muss zeigen, dass sich die Ausgabe zwischen zwei Besitzständen
  unterscheidet. Zweimal dieselbe Ausgabe beweist nichts.
- **Bestehende Tests** ändern sich nur mit meiner Freigabe.
- **Nur synthetische Testdaten.** Ein Leak-Check sucht vor dem Push nach geschützten Texten.
- **CodeQL und SonarQube Cloud** analysieren den Code.

## Die Pipeline

[![Prozessübersicht vom Commit bis zum Pod](/assets/img/torg-commit-bis-pod.svg)](/assets/img/torg-commit-bis-pod.svg)

GitHub Actions baut Maven-Pakete und Container-Images, getrennt nach Anwendung und Daten. SonarQube Cloud läuft bei Pull
Requests und nachts über `main`. release-please liest die Commits und pflegt je Komponente einen Release-Pull-Request.
Den zu mergen ist der Moment, in dem ein Mensch „ja, das geht raus“ sagt. Im Cluster holt sich der Argo CD Image Updater
die neuen Images: Die Entwicklungsumgebung bekommt auch SNAPSHOTs, die Produktion nur Releases. Dependabot sorgt
nebenbei dafür, dass die Abhängigkeiten nicht veralten.

## Die Grenzen des Release-Zugs

Das Repository enthält viele Komponenten mit eigenen Versionen: Eltern-POMs, Kernmodule, drei Anwendungen, je System
Schema und Daten. Dazu kommt ein privates Repository mit den geschützten Daten, das gegen die veröffentlichten Pakete
baut. Zunächst sollte ein „Release-Zug“ all das in der richtigen Reihenfolge durchschieben.

Am 22. Dezember fuhr er nicht. Releases verwiesen am Ende noch auf SNAPSHOT-Versionen, und die Daten-Images erlaubten
Schema-Versionen, zu denen das gerade neue Schema nicht mehr gehörte. Jeder Schritt für sich war grün, die Kette als
Ganzes kaputt.

Seit dem 26. Dezember werden die Komponenten unabhängig voneinander released. Eine Komponente bleibt bei ihrer
Release-Version, bis sich an ihr wirklich etwas ändert. Verbraucher verweisen auf Releases, und ein Release-Pull-Request
wird rot, solange er noch auf einen SNAPSHOT zeigt. Die Abhängigkeiten sind damit nicht verschwunden, aber sie sind
sichtbar.

## Die Kehrseite

Die Builds sind lang, die API-Kontingente von GitHub endlich, und im Cluster ist beim Ausrollen nicht beliebig viel
Speicher frei. Und die wichtigste Grenze: Gates messen Abdeckung, nicht den Sinn eines Tests. Ein Test, den derselbe
Agent geschrieben hat wie den Code, kann denselben Irrtum bestätigen.
