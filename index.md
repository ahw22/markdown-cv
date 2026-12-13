---
layout: cv
title: Andreas Zincke Lebenslauf
---

{% if site.data.personal %}
<div id="photo"><img src="media/photo.jpg" alt="Foto von Andreas Zincke" width="120" height="160"></div>
{% else %}
<div id="photo"><img src="media/photo-placeholder.svg" alt="Andreas Zincke" width="120" height="160"></div>
{% endif %}

# Andreas Zincke

Applikationsentwickler

<div id="webaddress">
<i class="fa-solid fa-envelope" aria-hidden="true"></i>
<a href="mailto:andreas.zincke@gmx.at">andreas.zincke@gmx.at</a>
</div>
{% if site.data.personal %}
<div id="webaddress">
<i class="fa-solid fa-phone" aria-hidden="true"></i>
<a href="tel:{{ site.data.personal.telefon | remove: ' ' | remove: '/' }}">{{ site.data.personal.telefon }}</a>
</div>
{% endif %}
<div id="webaddress">
<i class="fa-brands fa-github" aria-hidden="true"></i>
<a href="https://github.com/ahw22">https://github.com/ahw22</a>
</div>
Graz, Steiermark, am {{ site.time | date: "%d.%m.%Y" }}

## Über mich

Applikationsentwickler mit Fundament aus dem Software-Engineering-Studium an der TU Graz und Fokus auf Java/Spring Boot. Zuvor mehrere Jahre in der Gastronomie als Koch, Kellner und Barkeeper tätig — zuletzt im Linzer Musiktheater, wo ich neue Mitarbeiter:innen mit einschulte und regelmäßig eigenverantwortlich alleine Dienst hatte. Aus dieser Zeit sowie einigen Catering-Events bringe ich Teamfähigkeit unter Zeitdruck, Verlässlichkeit und Kundenorientierung mit. Fachlich vertiefe ich mich laufend durch eigene Projekte (Homelab, Spring-Boot-Webanwendungen).

## Persönliche Daten
{% if site.data.personal %}
### Geburtsdatum
{{ site.data.personal.geburtsdatum }}

### Staatsangehörigkeit
{{ site.data.personal.staatsangehoerigkeit }}
{% endif %}

### Sprachkenntnisse
Deutsch (Muttersprache), Englisch (C1, fließend in Wort und Schrift)

### Kompetenzen
**Arbeitsweise:** Problemlösungskompetenz, Genauigkeit
**Soziales:** Teamfähigkeit, Hilfsbereitschaft, Diskretion
**Mindset:** Lernfreudigkeit, Flexibilität

### Interessen
Fachliteratur & Vorträge, Tabletop RPGs, Community Management, Musik

## Spezialisiert in

### Sprachen

Java, PHP, JavaScript, HTML/CSS, SQL

### Frameworks und Libraries

Spring Boot, Lombok, JUnit, Mockito, MockMVC, JPA

### Tools

Docker, Docker Compose

### Betriebssysteme

Windows, Linux (Mint, Arch, Ubuntu)

### Datenbanken

H2, MariaDB, MySQL, MongoDB

### Design Patterns

Builder, Singleton, Factory, Strategy, Decorator, Observer

### Methoden & Konzepte

Clean Code Principles, SOLID, KISS, DRY

## Ausbildung

`15/10/2026`
**Lehrabschluss Applikationsentwickler**, WKO Graz

`2024 - 10/2026`
**Ausbildung zum Applikationsentwickler**, BBRZ Kapfenberg
- Fokus: Applikationsentwicklung, abgeschlossen 10/2026

`2018 - 2023`
**Studium Software Engineering and Management**, TU Graz
- Softwareentwicklung und Management, abgebrochenes Studium

`2010 - 2015`
**Höhere Lehranstalt für Tourismus**, Bad Leonfelden
- Matura & Diplomierter Touristikkaufmann

## Projekte

### CVPortal (LAP-Projekt)
Webanwendung für das BBRZ, mit der Teilnehmer:innen Lebensläufe erstellen und teilen können. Trainer:innen sehen in einem Dashboard die Vollständigkeit der Lebensläufe und können Accounts deaktivieren oder zu Admins machen. Getrenntes REST-Backend mit OpenAPI-Dokumentation und Thymeleaf-Frontend, Authentifizierung per JWT und Argon2id-Passwort-Hashing.
**Stack:** Java 21, Spring Boot, Spring Security, JPA, H2, Thymeleaf, Docker Compose
<div id="webaddress">
<a href="https://github.com/ahw22/CVPortal">https://github.com/ahw22/CVPortal</a>
</div>

### Iterative Prisoners Dilemma

Ein Simulator für das Iterierte Gefangenendilemma, inspiriert von Robert Axelrods Turnier. Zur Vertiefung von JavaFX-Kenntnissen und spieltheoretischen Konzepten. Strategien treten in Round-Robin-Turnieren gegeneinander an, mit konfigurierbaren Runden, Rauschsimulation und Visualisierung der Ergebnisse.
**Stack:** Java, JavaFX
<div id="webaddress">
<a href="https://github.com/ahw22/IterativePrisonersDilemma">https://github.com/ahw22/IterativePrisonersDilemma</a>
</div>

### Battleship (OOP Übung)
Konsolenbasierte Implementierung des Spieleklassikers mit Fokus auf Clean Code und Design Patterns. Robuste Architektur mit einer KI-Gegner-Logik.
**Stack:** Java 21, JUnit, Mockito, MockMVC, JPA
<div id="webaddress">
<a href="https://github.com/ahw22/Java-battleship-oop">https://github.com/ahw22/Java-battleship-oop</a>
</div>

### Homelab
Orchestrierung einer "Self-Hosted" Infrastruktur für private Dienste. Fokus auf Sicherheit und Automatisierung.
**Stack:** Docker Compose, Traefik (Reverse Proxy), Authelia (SSO), Linux (Arch)
<div id="webaddress">
<a href="https://github.com/ahw22/homelab">https://github.com/ahw22/homelab</a>
</div>

### JRM - Job Relationship Manager
Webanwendung zur strukturierten Verwaltung von Bewerbungsprozessen.
**Stack:** Spring Boot, JPA, Thymeleaf/HTML, H2/MariaDB
<div id="webaddress">
<a href="https://github.com/ahw22/jrm">https://github.com/ahw22/jrm</a>
</div>

## Berufserfahrung

`11/2017-9/2018`
**Donhauser GmbH**, Linz
- Barkeeper im Linzer Musiktheater
- Einschulung neuer Mitarbeiter:innen, regelmäßig eigenverantwortliche Alleindienste
- Event-Servicekraft (Catering-Events)

`6/2016`
**Kinderhotel Ellmauhof**, Hinterglemm
- Jungkoch

`9/2015-2/2016`
**Teekönig - Firma Büchel**, Linz
- Assistent der Geschäftsführung (Organisation, Verkauf)

`2011-2014`
**Diverse Praktika (Tourismus & Gastronomie)**
- Motel-One Salzburg Süd (Rezeption, Bar)
- Restaurant das Anton, Linz (Service)
- Hotel Restaurant Häupl & Burg Landskron (Küche)


<!-- ### Footer

Last updated: July 2026 -->
