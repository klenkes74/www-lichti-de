---
layout: page
status: draft
published: false
title: "KI nicht nur beim Bauen: KI in den Anwendungen"
thumbnail: /assets/thumbnail/torg-serie.jpg
author:
  display_name: klenkes74
  login: klenkes74
  email: roland@lichti.de
  url: ''
date: '2027-01-06 09:00:00 +0100'
categories:
- Softwareschnipsel
- Deutsch
tags:
- KI
- LLM
- MCP
- Spring AI
- Datenschutz
comments: []
---
Bisher ging es um KI als Werkzeug der Entwicklung. Jetzt steckt sie auch in den Systemen, und dort gelten andere Regeln.

<!--more-->

## Zwei Richtungen

KI trifft die Anwendungen von zwei Seiten. Entweder ruft die Anwendung ein Sprachmodell auf, dafür gibt es das
Kernmodul `torg-ai`. Oder der Assistent eines Nutzers ruft die Anwendung auf, dafür gibt es einen MCP-Server im Modul
`torg-mcp`.

## Texte mit `torg-ai`

Die Redakteure von Core Earth News schreiben Artikel aus den Ereignissen der Kampagne, auf Englisch, Deutsch,
Französisch und Spanisch. Das kostet die meiste Zeit. Jetzt können sie sich auf Knopfdruck einen englischen Entwurf
formulieren und übersetzen lassen. Für das DCIS ist etwas Ähnliches geplant: die Auswertung von Entscheidungspunkten,
nur für die Redaktion.

Dahinter steckt Spring AI hinter einer eigenen Schnittstelle, die Antworten kommen strukturiert nach einem JSON-Schema.
Wichtiger als die Technik ist der Grundsatz: Das Ergebnis ist immer nur ein Vorschlag. Er landet ungespeichert im
Formular, und erst ein Redakteur gibt den Artikel frei.

## Schutzmaßnahmen

- **Anweisungen und Daten sind getrennt.** Dem Modell wird gesagt, Daten nie als Anweisung zu lesen.
- **Namen der Agenten gehen als Platzhalter** an das Modell. Erfindet die Antwort einen Platzhalter oder eine Adresse,
  wird sie abgelehnt.
- **Grenzen** für Eingabegröße, gleichzeitige Anfragen und Anfragen pro Stunde halten die Kosten im Rahmen.
- **Keine Prompts und Antworten** in Logs, Metriken oder Traces.
- **Ohne API-Key** verschwinden die KI-Funktionen einfach.

## Der MCP-Server

Über MCP kann ein Nutzer seinen eigenen Assistenten nach Katalog, Agenten oder Nachrichten fragen. Die Werkzeuge sind
dünn und nutzen dieselben Anwendungsfälle wie Weboberfläche und REST-API, mit denselben Rechten und derselben Zensur.
Löschende Werkzeuge verlangen eine ausdrückliche Bestätigung, Schreibzugriffe sind begrenzt. Die KI bekommt keine
Hintertür.

## Recht und Transparenz

Der AI Act verlangt eine Kennzeichnung für veröffentlichte KI-Texte zu Themen von öffentlichem Interesse, sofern kein
Mensch die redaktionelle Verantwortung übernimmt. CEN zeigt bei Artikeln mit KI-Anteil das EU-Symbol. Ein Redakteur, der
den Text geprüft hat und dafür geradesteht, kann es ausblenden, und das wird protokolliert.

Beim Datenschutz gilt: Der Anbieter verarbeitet die Daten in den USA. Die Datenschutzerklärung nennt das, und Daten
eines Agenten gehen nur mit Einwilligung dorthin. Ohne Einwilligung gibt es für diesen Fall keine KI-Unterstützung.
