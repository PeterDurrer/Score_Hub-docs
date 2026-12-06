---
title: Wettkampfstatistiken
---

# Wettkampfstatistiken

Die Seite **Statistiken** fasst die Resultate des geöffneten Wettkampfs zusammen. Welche Auswertungen erscheinen, hängt von vorhandenen Resultaten und den verfügbaren Filtern ab.

![Wettkampfstatistiken mit Kennzahlen und Filteroptionen](../../../../../screenshots/statistics.png)

## Statistiken lesen

1. Öffnen Sie den Wettkampf und wählen Sie **Statistiken**.
2. Wählen Sie verfügbare Filter wie Kategorie, Verein, Standort oder Schiesstag.
3. Prüfen Sie Kennzahlen und Tabellen im Zusammenhang mit der gewählten Auswahl.

Leere Bereiche bedeuten nicht zwingend, dass der Wettkampf keine Resultate enthält. Prüfen Sie zuerst Filter und Kategorie. Kennzahlen sind nur für die in der Anwendung dargestellten Daten und Auswahlbereiche gültig.

## Standblatt-Bestand und Rücklauf

Bei aktiviertem [Standblatt-Tracking](../competitions/data-sheet-tracking.md) zeigt die Statistik die Anzahl erhaltener, verbrauchter, verschriebener, leer zurückgesandter und ausdrücklich fehlender Blätter. Der Vereinsfilter schränkt diese Mengen ein; eingeschränkte Resultaterfassende sehen nur ihren Verein. Die einzelnen Nummern stehen auf der Wettkampfseite **Standblätter**.

**Leer / Retour** zählt nur unbenutzte, zurückgesandte Blätter. Zurückgesandte verbrauchte oder verschriebene Blätter zählen nicht dazu. Den Rücklauf bucht die Wettkampf- oder Systemadministration auf der Seite **Standblätter**.

Wenn **Abrechnung als PDF** freigeschaltet ist, übernimmt der Ausdruck die vereinsgefilterten Standblatt-Anzahlen, einschliesslich **Standblätter leer/Retour**. Nummernlisten werden nicht gedruckt.

Ohne Nummerntracking enthalten Mengenbuchungen keinen Blattstatus. Das PDF weist deshalb die gebuchte Rücksendemenge als **Standblätter Retour (ohne Status)** und die manuell als verbraucht gebuchte Menge separat aus; diese ist nicht die Anzahl verschriebener Blätter.

## PDF-Ausgabe

Falls die Seite eine PDF-Aktion anbietet, kontrollieren Sie die Auswahl und Filter vor dem Erstellen der Datei. Für weitere Auswertungen verwenden Sie die zugrunde liegenden Resultate oder wenden Sie sich an die Wettkampfadministration.

Das Abrechnungs-PDF zeigt zuerst die Statistik. Mit Munition folgen **Teilnahmen** und **Standblätter** nebeneinander, darunter **Auszeichnungen** und **Munition**. Ohne Munitionsblock stehen Teilnahmen, Standblätter und Auszeichnungen in einer Zeile. Fehlende und verschriebene Blätter stehen mit Anzahl, Stückpreis und Betrag direkt im Standblattblock. Die Zusammenfassung weist Teilnahme- und Standblattkosten getrennt aus. **Leer / Retour** ist der tatsächlich gebuchte Rücklauf und kein errechneter Restbestand.

Die Auszeichnungsmenge zählt die ausgewählten Resultate mit zugewiesener Auszeichnung. Für jede Auszeichnung gelten die in der Wettkampfeinrichtung hinterlegte Abrechnungsart und der Betrag pro Stück:

- **Bestellung** zeigt nur die Anzahl und verändert den Rechnungsbetrag nicht. Bei ausschliesslichen Bestellungen erscheint kein Betragstotal im Auszeichnungsblock.
- **Kosten** belasten den Verein: Anzahl × Betrag wird addiert.
- **Vergütung** schreibt dem Verein den Betrag gut: Anzahl × Betrag wird abgezogen.

Die Einzelpositionen zeigen ihre Abrechnungsart und ihren Betrag; die Zusammenfassung weist den Nettobetrag der Auszeichnungen aus. Je nach Gesamtsaldo steht am Schluss **Zu bezahlen**, **Guthaben für den Verein** oder bei null **Gesamttotal**. Die Mengen belegen eine zugewiesene Auszeichnung, nicht deren Versand oder tatsächliche Lieferung. Änderungen der Abrechnungseinstellungen wirken sich auf neu erstellte PDFs aus.

## PDF-Batch als ZIP

Wenn **Abrechnung als PDF** freigeschaltet ist, erscheint daneben **PDF-Batch (ZIP)**. Standardmässig erstellt der Dialog ein Abrechnungs-PDF pro Verein, mit allen ausgewählten Kategorien gemeinsam. Vereine mit Standblattdaten erhalten auch ohne passende Resultate ein eigenes Blatt zur Abrechnungskontrolle.

1. Setzen Sie zuerst die gewünschten Filter auf der Statistikseite.
2. Öffnen Sie **PDF-Batch (ZIP)** und wählen Sie die Gruppierung: Verein, Kategorie, Runde, Schiessstand oder Schiessdatum. Mehrere ausgewählte Merkmale werden kombiniert.
3. Aktivieren Sie bei Bedarf die **Gesamt-PDF**-Option. Sie erstellt ein zusätzliches Abrechnungs-PDF ohne diese Gruppierungen, aber mit den aktuellen Filtern.
4. Laden Sie das ZIP mit den einzelnen PDFs herunter.

Reine Vereins- und Gesamtblätter enthalten die zugehörigen Standblattmengen und Kosten. Sobald Kategorie, Runde, Schiessstand oder Datum als Gruppierung gewählt ist, entstehen **statistische Auswertungen, keine Abrechnungen**: Geldbeträge fehlen, nicht zuordenbare Standblattmengen stehen auf **0**. Aus Resultaten ableitbarer Verbrauch und Munitionsmengen bleiben sichtbar. Vereine ohne passende Resultate erhalten zusätzlich ein reines Vereinsblatt, statt einer erfundenen Unterteilung.

Nur Merkmale mit mindestens zwei sichtbaren Werten sind auswählbar. Eingeschränkte Resultaterfassende exportieren ausschliesslich ihren eigenen Verein; **Verein** bleibt für sie ausgegraut. Die Einschränkung gilt auch für Standblattdaten und das Gesamt-PDF.

Weiter: [Ranglisten ansehen](view-rankings.md)
