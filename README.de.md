[English](README.md) | **Deutsch**

# Forschung zu autonomer Wetterveröffentlichung

**Projekt:** Forschungsprojekt zur zeitgesteuerten, autonomen Veröffentlichung von Wetterbeiträgen mit Hermes und Instagram. Dokumentationsstand: **17. Dezember 2026**; die öffentlich geprüften Beispiele gehören zu einer Serie aus **September 2026**.

**Öffentlicher Account:** [@hermespublic2026](https://www.instagram.com/hermespublic2026/)

## Projektüberblick

Das Projekt untersucht einen durchgängigen Ablauf, der aktuelle Wetterinformationen recherchiert, Texte und KI-generierte Illustrationen erstellt und die fertigen Beiträge autonom auf Instagram veröffentlicht. Es läuft in einer separaten Hermes-Instanz. Der Projektbetreiber bestätigt den zeitgesteuerten vollautomatischen Betrieb; das Backend wurde nicht unabhängig auditiert.

Die Inhalte verbinden lokale Ingolstädter Motive mit Wetterinformationen. Beispiele sind Stadttheater, Saturn Arena, Rathaus und Donaustrand. Die Illustrationen werden als KI-generiert und nicht als dokumentarische Fotografien gekennzeichnet.

## Forschungsziel

Die zentrale Frage ist, wie autonome Veröffentlichung aktuelle externe Informationen, wetterabhängige visuelle Darstellung und Kontinuität zwischen aufeinanderfolgenden Durchläufen verbinden kann, während bei einem fehlgeschlagenen Durchlauf nicht veröffentlicht wird. Es handelt sich um ein Forschungsprojekt, nicht um eine Zusicherung garantierter Wettergenauigkeit oder unterbrechungsfreien Betriebs.

## Meine Rolle

Ich definierte die Anforderungen und bewertete die Fortschritte des Projekts. Die separate Hermes-Instanz übernimmt die operative Recherche, Inhaltserstellung und Veröffentlichung. Diese Dokumentation unterscheidet diese Zuständigkeiten.

## Funktionaler Ablauf

Auf funktionaler Ebene beschreibt der Betreiber den Ablauf wie folgt; dies ist keine verifizierte Ablaufaufzeichnung der Implementierung:

1. Ein zeitgesteuerter Durchlauf recherchiert aktuelle öffentliche Wetterinformationen.
2. Die Motivauswahl berücksichtigt die vorherige Auswahl, um direkte Wiederholungen zu vermeiden.
3. Aktuelle Wetterdaten werden an die Bilderzeugung übergeben. Sowohl die Szene als auch die im Bild integrierten Wetterinformationen berücksichtigen diese Eingabe.
4. Text und Bild ergeben den Instagram-Beitrag, der bei erfolgreichem Durchlauf automatisch veröffentlicht wird.
5. Tritt ein Fehler auf, wird nicht veröffentlicht und eine E-Mail an den Betreiber gesendet.

Ein bestimmter Zeitplaner, eine Veröffentlichungs-API, ein Browserablauf, ein Authentisierungsmechanismus oder eine Speichertechnologie sind durch die verfügbaren Belege nicht nachgewiesen.

## Wetterabhängige Bilder und Zustandskontinuität

**Die aktuelle Wetterlage beeinflusst die erzeugte Szene, nicht nur eine eingeblendete Zahlenanzeige.** Dieses Verhalten ist vom Betreiber bestätigt. Die geprüften öffentlichen Illustrationen zeigen lokale Motive bei unterschiedlichen Wetterlagen sowie ein konsistentes Wetterkartenlayout für Temperatur, Luftfeuchtigkeit, Wind und Regeninformationen.

Der Betreiber bestätigt außerdem eine zustandsbehaftete Motivauswahl: Dasselbe Motiv wird nicht in zwei unmittelbar aufeinanderfolgenden Veröffentlichungen verwendet. Die genaue Zustandsrepräsentation und ihr Verhalten bei Unterbrechungen wurden nicht unabhängig verifiziert. Öffentliche Beispiele allein beweisen diese Regel nicht für jeden Durchlauf.

## Fail-closed-Veröffentlichung und E-Mail-Überwachung

Die beschriebene Fehlerregel ist bewusst „fail-closed“: Ein fehlgeschlagener Durchlauf veröffentlicht nicht, sondern benachrichtigt den Betreiber per E-Mail. Das trennt autonome Routineausführung von der menschlichen Kenntnis über Fehler. Ein unabhängig ausgeführter Fehlerinjektionstest oder eine Prüfung der E-Mail-Zustellung wird hier nicht behauptet.

## Beobachtbare Belege und ihre Grenzen

Eine öffentliche Prüfung durch die koordinierende Rolle und die IT-Rolle am **17. Dezember 2026** konnte **12 von 17 referenzierten Beitragsbeschreibungen** und visuell **drei Bilder** erfassen. Der weitere Zugriff war durch die Instagram-Oberfläche ohne Anmeldung begrenzt; es wurde keine Zugriffsschranke umgangen. Die drei geprüften Bilder verwendeten ein konsistentes Wetterkartenlayout.

Alle zwölf verfügbaren Beschreibungen nannten **Open-Meteo** als Datenquelle und beschrieben einen Plausibilitätscheck mit **Bright Sky/DWD**. Das sind Angaben aus den Beitragsbeschreibungen, kein Audit des internen Datenabrufs oder der Validierung. Die sichtbaren Wetterzeitstände umfassen unter anderem 06:00, 12:00 und 18:00; daraus folgen weder ein fester Veröffentlichungsplan noch genaue Veröffentlichungszeiten.

Öffentliche Beispiele:

- [Stadttheater](https://www.instagram.com/hermespublic2026/p/DdZP82-ICNf/)
- [Saturn Arena](https://www.instagram.com/hermespublic2026/p/DdX9opkgM43/)
- [Donaustrand](https://www.instagram.com/hermespublic2026/p/DdTeOgYm3PS/)

Diese Septemberbeiträge belegen öffentlich sichtbare Ergebnisse, nicht einen heutigen lückenlosen Dauerbetrieb. Die Betreiberbestätigung zu Vollautomation, Datenabruf je Durchlauf, wetterabhängiger Bilderzeugung, Zustandskontinuität und Fehlermeldungen bleibt von der begrenzten externen Prüfung getrennt. Es werden weder absolute Datengenauigkeit noch deterministische Ausgaben oder eine Betriebsgarantie behauptet.

## Bekannte Technologien und Ausblick

**Hermes · Instagram · öffentliche Wetterdaten · KI-Text- und Bilderzeugung**

Open-Meteo und Bright Sky/DWD sind anhand der geprüften Beitragsbeschreibungen benannt; daraus wird kein ungeprüftes Backend-Framework und keine Integration abgeleitet. Weiterführende Forschung betrifft die Zuverlässigkeit des beschriebenen Ablaufs, die Übereinstimmung von Wetterdaten und Bildszenen, die Kontinuität zwischen Durchläufen sowie die Wirksamkeit der Fehlerbehandlung. Dies sind Bewertungsfragen, keine zusätzlich implementierten Funktionen.

## Projektdokumentation

Dieses Repository dient ausschließlich der Projektdokumentation.
