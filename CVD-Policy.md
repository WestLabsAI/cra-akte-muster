# Muster: Richtlinie zur koordinierten Offenlegung von Schwachstellen

*CRA-Akte (cra-akte.de), CC BY 4.0 · Stand 09.12.2026 · Version 1.0 · Arbeitshilfe, keine Rechtsberatung*

**Bezug:** Hersteller müssen eine Strategie für die koordinierte Offenlegung von Schwachstellen aufstellen und
umsetzen (Anhang I Teil II Nr. 5 i. V. m. Art. 13 Abs. 8 Verordnung (EU) 2024/2847) und eine Kontaktadresse für
Schwachstellenmeldungen angeben (Anhang I Teil II Nr. 6). Dieses Muster ist ein Ausgangspunkt; passen Sie Zeiten
und Abläufe an das an, was Ihr Unternehmen tatsächlich leisten kann. Versprechen Sie keine Fristen, die Sie nicht
einhalten.

So verwenden: Text in `<...>` ersetzen, Abschnitte mit „optional“ streichen oder anpassen, als Webseite
veröffentlichen und in der `security.txt` unter `Policy:` verlinken.

---

## Richtlinie zur koordinierten Offenlegung von Schwachstellen der <Firma>

Stand: <Datum> · gilt für: <Produkte/Produktfamilien, Firmware, Apps, zugehörige Cloud-Funktionen>

### 1. Worum es geht

Wir nehmen Hinweise auf Sicherheitslücken in unseren Produkten ernst. Diese Richtlinie beschreibt, wie Sie uns eine
mögliche Schwachstelle melden, was Sie von uns erwarten können und wie wir gemeinsam veröffentlichen.

### 2. So melden Sie eine Schwachstelle

- E-Mail: <security@ihre-domain.example> (verschlüsselt mit unserem Schlüssel: <Link>, optional)
- alternativ: <Webformular oder Telefonnummer>
- Sprache: Deutsch oder Englisch

Bitte nennen Sie, soweit bekannt: betroffenes Produkt und Version, Beschreibung der Schwachstelle, Schritte zum
Nachvollziehen, mögliche Auswirkungen, Ihre Kontaktdaten (optional; anonyme Meldungen nehmen wir ebenfalls an).

### 3. Was Sie von uns erwarten können

| Schritt | Unser Ziel (interne Planung, keine gesetzliche Frist) |
|---|---|
| Eingangsbestätigung | innerhalb von <3> Werktagen |
| erste Einschätzung (bestätigt/nicht bestätigt, Schwere) | innerhalb von <10> Werktagen |
| Zwischenstand | mindestens alle <14> Tage, bis die Meldung abgeschlossen ist |
| Behebung | so schnell wie im Verhältnis zum Risiko möglich; Sicherheitsaktualisierungen stellen wir kostenlos bereit |
| Veröffentlichung | abgestimmt mit Ihnen, in der Regel sobald eine Sicherheitsaktualisierung verfügbar ist, spätestens nach <90> Tagen, sofern nicht beide Seiten etwas anderes vereinbaren |

Nach einer Behebung veröffentlichen wir Informationen über die beseitigte Schwachstelle – Beschreibung, betroffene
Produkte, Auswirkungen, Schwere und Hinweise zur Abhilfe (vgl. Anhang I Teil II Nr. 4). Auf Wunsch nennen wir Sie
als Finderin oder Finder.

### 4. Aktiv ausgenutzte Schwachstellen

Wird eine Schwachstelle in einem unserer Produkte aktiv ausgenutzt, sind wir gesetzlich verpflichtet, sie dem
zuständigen CSIRT und der ENISA zu melden (Art. 14 Verordnung (EU) 2024/2847). Ihre Meldung an uns ersetzt diese
Pflicht nicht und löst sie gegebenenfalls aus. Wir können Ihnen in diesem Fall nicht immer alle Schritte mitteilen.

### 5. Bitte beachten Sie (Regeln für Testende)

- Greifen Sie nur auf Daten zu, die zum Nachweis nötig sind; löschen Sie sie danach.
- Keine Angriffe auf Verfügbarkeit (Denial of Service), kein Social Engineering, keine physischen Angriffe.
- Testen Sie nur Geräte und Konten, die Ihnen gehören oder für die Sie eine Erlaubnis haben.
- Veröffentlichen Sie Details erst nach Abstimmung mit uns (siehe Abschnitt 3).

### 6. Unsere Zusage (optional – nur nach rechtlicher Prüfung übernehmen)

Wer sich in gutem Glauben an diese Richtlinie hält, gegen den werden wir wegen der Meldung keine rechtlichen Schritte
einleiten. <Diesen Abschnitt nur nach Prüfung durch Ihre Rechtsberatung verwenden; er bindet Ihr Unternehmen.>

### 7. Komponenten Dritter

Betrifft die Schwachstelle eine Komponente, die wir von Dritten beziehen (auch Open Source), informieren wir den
Hersteller oder Verwalter dieser Komponente (Art. 13 Abs. 6) und stimmen die Veröffentlichung mit ihm ab.

### 8. Kontakt und Änderungen

Zentrale Anlaufstelle für Sicherheitsfragen: <security@ihre-domain.example>. Wir passen diese Richtlinie an, wenn sich
Abläufe oder Rechtslage ändern; die jeweils aktuelle Fassung steht unter <URL>.

---

© 2026 CRA-Akte · [cra-akte.de](https://cra-akte.de/)
