---
layout: page
status: draft
published: false
title: "Der Entwicklungsprozess: Regeln für Menschen und Agenten"
thumbnail: /assets/thumbnail/torg-serie.jpg
author:
  display_name: klenkes74
  login: klenkes74
  email: roland@lichti.de
  url: ''
date: '2027-01-02 09:00:00 +0100'
categories:
- Softwareschnipsel
- Deutsch
tags:
- Prozess
- ADR
- arc42
- KI
comments: []
---
Im [ersten Teil](./2027-01-01-torg-systeme-ziel-und-ein-entwickler.html) ging es darum, warum ich so viel an KI abgebe.
Das funktioniert nur mit einem Prozess, der dem Agenten klare Grenzen setzt.

<!--more-->

## Die Verfassung des Projekts

Im Repository liegt eine Datei namens `CLAUDE.md`. Sie heißt dort „Constitution“ und ist genau so gemeint: Sie legt
Modulgrenzen, Sicherheit, Datenbankmigrationen, Tests und sogar die Sprache der Dokumentation verbindlich fest. Startet
ein Agent weitere Agenten, muss er diese Regeln mitgeben.

Eine der unscheinbarsten Regeln steht in meinen persönlichen Vorgaben für alle Projekte: **Eine Frage ist kein Auftrag.**
Wenn ich frage, ob etwas geht, will ich eine Antwort und keinen Umbau.

## Erst entscheiden, dann bauen

Die Architekturdokumentation folgt arc42. Entscheidungen stehen in Architecture Decision Records, inzwischen 71 Stück,
dazu kommen Konzeptpapiere für Themen wie Datenschutz, Migrationen oder Ereignisse. Will ein Agent davon abweichen, muss
er das begründen und sich die Zustimmung holen.

Für größere Vorhaben kommt vor dem Code noch eine Spezifikation und ein Plan. Angefangen habe ich dabei mit Spec Kit,
seit Ende Dezember nutze ich Superpowers: Erst wird geklärt, was gebaut werden soll, dann entstehen Design und Plan, und
erst danach Code.

## Arbeiten mit Agenten

- Größere Änderungen leben auf einem eigenen Branch in einem eigenen `git worktree` und landen als ein Squash-Commit auf
  `main`.
- Unabhängige Arbeitspakete gehen an parallele Subagenten, das Modell wähle ich nach Aufgabe.
- Ein dateibasiertes Gedächtnis hält über Sitzungen hinweg fest, was ich korrigiert oder entschieden habe. Ideen und
  To-dos haben eigene Werkzeuge.

Die Parallelität hat ihren Preis. Zwei Sitzungen im selben Checkout treten sich gegenseitig auf die Füße: Die eine
verschiebt Module, während die andere gerade baut. Deshalb der eigene Worktree.

## Nachvollziehbarkeit

Commits folgen Conventional Commits, tragen mein Sign-off und nennen den beteiligten Agenten in einer
`Co-Authored-By`-Zeile. Aus denselben Commits entstehen Versionsnummern und Changelogs. Wer schlampig committet, bekommt
also ein schlampiges Release, und das gilt für Mensch und Maschine.

## Was ich gelernt habe

**Die größte Wirkung** hat eine Regel für Tests: Bestehende Tests dürfen nur mit meiner Freigabe geändert werden. Sonst
wird der Agent zu kreativ, und aus einem roten Test wird ein grüner, ohne dass sich am Fehler etwas geändert hat.

**Wichtig** sind ADRs und Konzeptpapiere, aus demselben Grund: Ohne festgehaltene Entscheidungen erfindet der Agent bei
jeder Aufgabe eine neue Architektur.

**Im Alltag** merke ich „Eine Frage ist kein Auftrag“ am stärksten. Ohne die Regel wird zu viel umgesetzt, und vieles
muss wieder zurückgenommen werden.

Regeln allein reichen aber nicht. Im nächsten Teil geht es darum, was automatisch prüft, ob sich alle daran halten.
