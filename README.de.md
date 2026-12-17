[English](README.md) | **Deutsch**

# Forschung zu autonomer Wetterveröffentlichung

**Projekt:** Forschungsprojekt zur zeitgesteuerten, autonomen Veröffentlichung von Wetterbeiträgen mit Hermes und Instagram. Dokumentationsstand: **17. Dezember 2026**; die verlinkten öffentlichen Beispiele gehören zu einer Serie aus **September 2026**.

**Öffentlicher Account:** [@hermespublic2026](https://www.instagram.com/hermespublic2026/)

## Projektüberblick

Das Projekt setzt einen durchgängigen Ablauf um, der aktuelle Wetterinformationen recherchiert, Texte und KI-generierte Illustrationen erstellt und die fertigen Beiträge autonom auf Instagram veröffentlicht. Der Ablauf wird in einer Hermes-Agent-Instanz automatisch nach einem festen Zeitplan ausgeführt.

Die Inhalte verbinden lokale Ingolstädter Motive mit Wetterinformationen. Beispiele sind Stadttheater, Saturn Arena, Rathaus und Donaustrand. Die Illustrationen werden als KI-generiert und nicht als dokumentarische Fotografien gekennzeichnet.

## Forschungsziel

Das Projekt untersucht, wie autonome Veröffentlichung aktuelle externe Informationen, wetterabhängige visuelle Darstellung und Kontinuität zwischen aufeinanderfolgenden Durchläufen verbinden kann, während bei einem fehlgeschlagenen Durchlauf nicht veröffentlicht wird.

## Systemaufbau

Eine Hermes-Agent-Instanz verbindet Wetterrecherche, Text- und Bilderzeugung, zustandsbehaftete Motivauswahl und Instagram-Veröffentlichung. Aktuelle Wetterdaten bestimmen sowohl die erzeugte Szene als auch die im Bild integrierten Wetterinformationen mit. Der Auswahlzustand verbindet aufeinanderfolgende Durchläufe und verhindert die unmittelbare Wiederverwendung desselben Motivs.

## Funktionaler Ablauf

![Ablauf der autonomen Wetterveröffentlichung mit Motivkontinuität und durchlaufweiter Fehlerregel](assets/weather-publishing-workflow.de.png)

Funktionaler Ablauf einer Hermes-Agent-Instanz mit Motivkontinuität und einer Fehlerregel für den gesamten Durchlauf.

1. Ein zeitgesteuerter Durchlauf ruft aktuelle öffentliche Wetterdaten ab. Das Projekt verwendet **Open-Meteo** sowie Plausibilitätschecks mit **Bright Sky/DWD**.
2. Die Motivauswahl berücksichtigt die vorherige Auswahl, um direkte Wiederholungen zu vermeiden.
3. Aktuelle Wetterdaten werden an die Bilderzeugung übergeben. Sowohl die Szene als auch die im Bild integrierten Wetterinformationen berücksichtigen diese Eingabe.
4. Text und Bild ergeben den Instagram-Beitrag, der bei erfolgreichem Durchlauf automatisch veröffentlicht wird.
5. Tritt ein Fehler auf, wird nicht veröffentlicht und eine E-Mail-Benachrichtigung versendet.

## Wetterabhängige Bilder und Zustandskontinuität

**Die aktuelle Wetterlage beeinflusst die erzeugte Szene, nicht nur eine eingeblendete Zahlenanzeige.** Lokale Motive erscheinen in passenden Wettersituationen mit einem konsistenten Wetterkartenlayout für Temperatur, Luftfeuchtigkeit, Wind und Regeninformationen.

Die Motivauswahl ist zustandsbehaftet: Dasselbe Motiv wird nicht in zwei unmittelbar aufeinanderfolgenden Veröffentlichungen verwendet. Das erhält die Abwechslung zwischen den Beiträgen, ohne für jeden Durchlauf eine manuelle Auswahl zu benötigen.

## Fail-closed-Veröffentlichung und E-Mail-Überwachung

Die Fehlerregel ist „fail-closed“: Ein fehlgeschlagener Durchlauf veröffentlicht nicht. Stattdessen wird eine E-Mail-Benachrichtigung versendet, die den Fehler signalisiert.

## Öffentliche Beispiele

Die verlinkten Septemberbeiträge aus 2026 veranschaulichen die Verbindung lokaler Motive, KI-generierter Szenen, Wetterinformationen und begleitender Texte. Ihre Wetterzeitstempel kennzeichnen den Bezugszeitpunkt der Daten, nicht notwendigerweise den genauen Veröffentlichungszeitpunkt.

- [Stadttheater](https://www.instagram.com/hermespublic2026/p/DdZP82-ICNf/)
- [Saturn Arena](https://www.instagram.com/hermespublic2026/p/DdX9opkgM43/)
- [Donaustrand](https://www.instagram.com/hermespublic2026/p/DdTeOgYm3PS/)

Die unveränderten Browseraufnahmen vom 17. Dezember 2026 zeigen die deutschsprachigen Originalbeiträge; die Beitragsbeschreibung ist wegen des Instagram-Scrollbereichs in zwei Ansichten statt als Montage dargestellt.

### Profilübersicht – 12 öffentlich geladene Beiträge

![Originale Instagram-Profilübersicht mit 12 öffentlich geladenen Wetterbeiträgen](assets/instagram-profile-grid.png)

Originalaufnahme des Profilrasters; die sichtbare Serie stammt aus September 2026.

### Beitragsbild und Anfang der Beschreibung

![Originaler Stadttheater-Beitrag mit Wetterillustration und Anfang der deutschen Beitragsbeschreibung](assets/instagram-post-caption-start.png)

Stadttheater-Beitrag mit Wetterinformationen und dem Anfang seiner Beschreibung.

### Derselbe Beitrag – Fortsetzung der Beschreibung

![Derselbe originale Stadttheater-Beitrag mit zur Fortsetzung gescrollter deutscher Beschreibung](assets/instagram-post-caption-end.png)

Fortsetzung derselben Beschreibung mit Datenquellen und Kennzeichnung als KI-Illustration.

Diese Beispiele dokumentieren veröffentlichte Inhalte, keine heutige durchgängige Verfügbarkeit.

## Technologien und Forschungsausblick

**Hermes · Instagram · öffentliche Wetterdaten · KI-Text- und Bilderzeugung · Open-Meteo · Bright Sky/DWD**

Die Forschung konzentriert sich auf die Zuverlässigkeit des Ablaufs, die Übereinstimmung von Wetterdaten und Bildszenen, die Kontinuität zwischen Durchläufen sowie die Wirksamkeit der Fehlerbehandlung. Dies sind Bewertungsfragen, keine zusätzlich implementierten Funktionen.

## Projektdokumentation

Dieses Repository dient ausschließlich der Projektdokumentation.
