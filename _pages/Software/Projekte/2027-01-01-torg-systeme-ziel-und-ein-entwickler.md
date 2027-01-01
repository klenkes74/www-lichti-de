---
redirect_from:
- /Software/2027-01-01-torg-systeme-ziel-und-ein-entwickler.html
layout: page
status: draft
published: true
title: "Drei Systeme, ein Entwickler: Warum ich auf KI setze"
thumbnail: /assets/thumbnail/torg-serie.jpg
author:
  display_name: klenkes74
  login: klenkes74
  email: roland@lichti.de
  url: ''
date: '2027-01-01 09:00:00 +0100'
categories:
- Softwareschnipsel
- Deutsch
tags:
- Torg
- Architektur
- KI
comments: []
---
Drei Systeme für eine Rollenspielkampagne, produktiv betrieben und im Wesentlichen von einer Person gebaut: Das geht bei
mir nur, weil ich sehr viel an KI abgebe. In dieser Serie schreibe ich auf, wie das läuft.

<!--more-->

## Worum geht es?

Torg Eternity ist ein Pen-&-Paper-Rollenspiel. Fremde Realitäten
fallen über die Erde her, und die Spielercharaktere, die Storm Knights, halten dagegen. 

Rund um eine groß angelegte organisierte Kampagne mit vielen Spielleitern fällt dabei erstaunlich viel an, was verwaltet werden will: Regeln und Publikationen, Agenten und ihre Missionen, Berichte, Entscheidungen und Neuigkeiten aus der Spielwelt.

Dafür gibt es jetzt drei Systeme:

- [**Torg Codex**](https://torg-codex.com) ist der Katalog der Publikationen und der Spielinhalte. 
  Manche Inhalte sieht nur, wer das zugehörige Produkt besitzt.
- [**DCIS**](https://dcis.torganized-play.org), das Delphi Council Information System, verwaltet Agenten, Fraktionen, Missionen, Briefings und Berichte.
- [**Core Earth News** (CEN)](https://core-earth-news.de) ist ein Nachrichtenportal. Es macht aus den Ereignissen der Kampagne Artikel für die Spieler.

Außerdem gibt es ein Kernmodul, das Funktionen für alle drei Systeme bereitstellt und die zentrale [Dokumentation](https://docs.paladins-inn.de/torg/) mit der [Arc42-](https://docs.paladins-inn.de/torg/arc42/index.html) und der Benutzer-Dokumentation.


## Der Anspruch

Das ist ein Hobbyprojekt, aber kein Bastelprojekt. Die Systeme laufen produktiv, mit echten Nutzerdaten und Inhalten, die
rechtlich geschützt sind. Daraus folgt einiges:

- Drei Self-contained Systems mit jeweils eigenem Datenbankschema und einem gemeinsamen Kern
- Hexagonale Architektur, deren Modulgrenzen automatisch geprüft werden
- Ein Rechtekonzept, das geschützte Inhalte zuverlässig ausblendet
- Datenschutz, Mehrsprachigkeit, Migrationen ohne Ausfallzeit, Monitoring
- 100 % Testabdeckung

Nichts davon ist exotisch. In einem Projektteam verteilt sich das auf mehrere Leute. Hier nicht.

## Das Problem: ein Entwickler

Analyse, Architektur, Code, Tests, Dokumentation, Betrieb: Alles landet auf demselben Schreibtisch, und zwar neben allem,
was sonst noch zum Leben gehört.

Am teuersten ist dabei nicht das Programmieren der eigentlichen Funktion. Es ist alles drumherum. Die letzten Prozent
Testabdeckung. Die Befunde von SonarQube und CodeQL. Die Dokumentation, die nach der dritten Änderung nicht mehr stimmt.
Das sind genau die Dinge, die man allein als erstes schleifen lässt.

Dazu kommt der Bus-Faktor von eins. Was nur in meinem Kopf steht, ist im Zweifel weg. Wissen muss also in die
Dokumentation und in Architecture Decision Records, und die schreiben sich auch nicht von selbst.

## Erst ausprobieren, dann loslegen

Das Repository beginnt am 26. April 2026. Bis Jahresende sind 943 Commits zusammengekommen, davon 861 allein im Dezember.
Diese Kurve braucht eine Erklärung.

Am Anfang stand nicht das Projekt, sondern eine Frage: Was kann KI eigentlich? Die Monate bis November waren ein Test.
Taugt das für mehr als ein paar Codeschnipsel? Hält sich ein Agent an eine Architektur? Was passiert, wenn das Projekt
größer wird als das, was in ein einzelnes Gespräch passt?

Im Dezember begann dann die eigentliche Entwicklung. Innerhalb dieses Monats gingen alle drei Systeme in Produktion.

Die Commit-Zahl ist dabei kein Maß für Qualität und auch nur ein grobes Maß für Fortschritt. Sie zeigt aber, wie sich das
Tempo ändert, wenn aus dem Experiment eine Arbeitsweise wird.

## Die Konsequenz: starker KI-Einsatz

KI-Agenten, vor allem Claude Code und daneben GitHub Copilot, schreiben mit an Code, Tests und Dokumentation und helfen
beim Betrieb. Ich gebe die Richtung vor und entscheide. Wer einen Commit mit seinem Sign-off versieht, ist dafür
verantwortlich, egal wer die Zeilen getippt hat.

Der für mich wichtigste Effekt ist nicht, dass weniger Arbeit bleibt. Es ist, dass strenge Qualitätsanforderungen für eine
einzelne Person bezahlbar werden. Ohne KI wäre das Projekt mit diesen Gates schlicht zu langsam.

Das heißt nicht, dass es von allein läuft. Ein Agent ohne klare Regeln produziert sehr schnell sehr viel, das man nicht
haben will. Deshalb geht es im nächsten Teil um den Entwicklungsprozess: die Regeln, an die sich Mensch und Maschine
halten müssen.

## Die Serie

1. Ziel und Ausgangslage (dieser Artikel)
2. [Der Entwicklungsprozess](./2027-01-02-torg-systeme-entwicklungsprozess.html)
3. [Tests und Pipeline](./2027-01-03-torg-systeme-tests-und-pipeline.html)
4. [Observability mit Metriken](./2027-01-04-torg-systeme-observability.html)
5. [Nachrichten zwischen Self-contained Systems](./2027-01-05-torg-systeme-nachrichten-zwischen-scs.html)
6. [KI in den Anwendungen](./2027-01-06-torg-systeme-ki-in-der-anwendung.html)
7. [Fazit](./2027-01-07-torg-systeme-fazit.html)


## Sourcecode

Der Code liegt öffentlich auf [GitHub](https://github.com/Paladins-Inn/torg). 
Es gibt ein weiteres privates Repository mit den geschützten Daten, das gegen die veröffentlichten Pakete baut.
