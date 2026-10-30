# Projektdokumentation – Expenses Tracker

*Vision – Anforderungen – Architektur*

| | |
|---|---|
| **Autor** | Jaro |
| **Version** | 0.1 (Entwurf) |
| **Stand** | 26.08.2026 |

## 1 Projektvision

### 1.1 Vision

Der **Expenses Tracker** ist eine Web-Anwendung für Privatpersonen, die ihre Haushaltsfinanzen aktiv steuern möchten. Viele Menschen verlieren den Überblick, wohin ihr Geld fließt, überschreiten unbemerkt ihre Budgets in einzelnen Ausgabenbereichen und erreichen ihre Sparziele nicht. Der **Expenses Tracker** löst das, indem er alle Einnahmen und Ausgaben an einem Ort erfasst und in frei definierbaren Kategorien mit individuellen Budgets organisiert. Anders als reine Ausgaben-Dokumentation blickt die App nach vorn: Eine Prognose der kommenden Monate zeigt konkret, in welchen Kategorien Budgets angepasst werden sollten, und Sparziele visualisieren den Fortschritt auf einen Zielbetrag. So können Nutzer ihre finanziellen Ziele planvoll erreichen, statt nur rückblickend zu dokumentieren.

### 1.2 Ziele

- Klare getrennte Darstellung von Einnahmen, Ausgaben Budgets und anderen Teilbereichen
- Budgetierung und Festlegen eigener Kategorien
- Automatische Zuordnung wiederauftretender Einnahmen/Ausgaben
- Erfassen elektronischer und analoger Belege per Einscannen/Hochladen
- Ausgabe eines Übersichtdokuments für Kredite o.ä., inkl. einer Prognose der Finanzen.
- Anlegen einer Sparsumme und Festlegen eines Ziels, positiver Restbetrag beim Sparen bei Budgets und Teilbereichen geht automatisch in die Sparsumme mit ein.
- Empfehlungen über Anpassen der Budgets (falls Überschritten)
- Warnung bei extremen Kaufverhalten in kurzen Perioden

### 1.3 Scope (Projektumfang)

Das Projekt umfasst eine App, die es ermöglicht Überblicke über Finanzen im Sinne von Einnahmen und Ausgaben zu verschaffen. Zur App gehört die Grundfunktion der Einnahmen- und Ausgabenerfassung, sowie Festlegen und Zuordnen von Finanzen zu Budgets und Kategorien. Die Erfassung von Belegen wie Einkäufen oder Bestellungen die eine Rechnung ergeben sollte die Kontrolle über die Finanzen erleichtern und mehr Übersicht verschaffen. Übersichten über die letzten 12 Monate sollte als Export angeboten werden, sowie die Prognose der Finanzen auf die nächsten 3, 6 Monate. Warnungen und Empfehlungen zur Anpassung und verteilen der Ressourcen auf Budgets soll helfen mehr Kontrolle und Übersicht über versteckte Ausgaben geben.

Die erste Version erhält alle Grundfunktionen, spätere Versionen sollten eine kleine KI mit einbinden die die Finanzen nur an Hand der Beträge und Kategorien analysiert. Datenschutz und sichere Passwort und Datenverwaltung stehen im Vordergrund.

### 1.4 Nicht-Ziele (Out of Scope)

- Keine Erweiterung auf die gewerbliche Ebene
- Keine komplizierte Erweiterung der Prognosen und Belegerfassung.
- Keine Anbindung an Bankkonten mit Schnittstellen. Erfassen aller Buchungen manuell.
- Keine Steuererklärungsfeatures und keine Steuerkategorisierung, keine Anlageberatung.
- Keine Depot- oder Wertpapierverwaltung (kann später ausgearbeitet werden)
- Verschiedene Währungen sind ausgeschlossen
- Keine Benachrichtigungs-Mails, nur Systemnachrichten und E-Mails zur Verifizierung oder Zurücksetzen des Passworts
- Warnungen bei extremen Beträgen oder häufigeren Ausgaben

### 1.5 Zielgruppe und Nutzungskontext

**Zielgruppe**

Die primäre Zielgruppe sind Privatpersonen, die ihre Haushaltsfinanzen bewusst und eigenständig steuern möchten. Gemeinsam ist ihnen ein regelmäßiges Einkommen (z. B. Angestellte, Selbstständige im privaten Bereich, Studierende mit Nebenjob, Rentner) sowie wiederkehrende Ausgaben wie Miete, Versicherungen oder Abonnements.

**Voraussetzungen**

Nutzer sind bereit, ihre Einnahmen und Ausgaben selbst zu erfassen bzw. Belege hochzuladen, und verfügen über grundlegende Kenntnisse im Umgang mit einem Webbrowser. Finanzwissen wird nicht vorausgesetzt.

**Abgrenzung**

Nicht zur Zielgruppe gehören Unternehmen, Kleingewerbe und sonstige gewerbliche Nutzer. Gewerbliche Finanzverwaltung unterliegt eigenen Anforderungen (Buchführungs-, Steuer- und Aufbewahrungspflichten), die der Expenses-Tracker bewusst nicht abdeckt.

**Nutzungskontext**

Die Anwendung wird im Webbrowser auf Smartphone, Tablet oder Desktop genutzt (aktuelle Versionen von Chrome, Firefox, Safari und Edge). Dabei werden zwei Erfassungsmuster unterstützt:

- **Laufende Erfassung:** Der Nutzer erfasst jede Einnahme oder Ausgabe direkt nach dem Vorgang, meist mobil. Die Eingabe muss daher schnell und mit wenigen Schritten möglich sein.
- **Monatserfassung:** Der Nutzer trägt alle Buchungen eines Monats gesammelt nach, meist am Desktop. Hier stehen Übersicht und effiziente Mehrfacheingabe im Vordergrund.

Die Nutzung erfolgt im privaten Umfeld. Da es sich um sensible Finanzdaten handelt, werden alle Daten DSGVO-konform verarbeitet und sind ausschließlich für den jeweiligen Nutzer zugänglich. Konkrete Sicherheitsanforderungen sind in **Abschnitt 2.3** festgehalten.

## 2 Anforderungsanalyse

### 2.1 Stakeholder und Anforderungsquellen

*Wer hat Interesse am System bzw. woher stammen die Anforderungen (eigene Erfahrung, Nutzerfeedback, vergleichbare Apps, Gesetze)?*

| **Stakeholder** | **Art** | **Interesse / Beitrag** | **Einbindung** |
|---|---|---|---|
| Product Owner | Stakeholder | Fachliche und technische Entscheidungen | laufend |
| Zielnutzer | Stakeholder | Feedback zu Prototypen | z. B. Testrunden |
| Eigene Erfahrung | Quelle | Eigener Bedarf nach einer besseren Übersicht aus Sicht eines Nutzers | Grundlagen des Projekts |
| Vergleichbare Apps | Quelle | Übliche Funktionen, Bedienkonzepte, Fehler helfen bei der Abgrenzung. | Analyse zum Projektbeginn, welche Funktionen übernommen/angepasst werden |
| DSGVO | Quelle | Rechtliche Vorgaben zum Umgang mit personenbezogenen Daten | Prüfung bei Anforderungen und Architektur |

### 2.2 Funktionale Anforderungen

*Was soll die App können? Priorisierung nach Must / Should/Could. Jede Anforderung so formuliert, dass später prüfbar ist, ob sie erfüllt wurde.*

| **ID** | **Anforderung** | **Priorität** |
|---|---|---|
| US-01 | Als Nutzer kann ich ein Konto erstellen und mich mit diesem anmelden, damit ich die App vollständig nutzen kann. | Must |
| US-02 | Als Nutzer kann ich mein Konto bearbeiten, persönliche Daten ändern und Informationen ablegen. | Must |
| US-03 | Als Nutzer kann ich zwischen verschiedenen Übersichten navigieren. | Must |
| US-04 | Als Nutzer kann ich in der Übersicht Ausgaben, Budget, verbleibendes Budget, die allgemeine Budgetauslastung, alle Buchungen einzeln und nach Kategorien einsehen. | Must |
| US-05 | Als Nutzer kann ich Ausgaben und Einnahmen erfassen | Must |
| US-06 | Als Nutzer kann ich mein monatliches Budget anpassen | Must |
| US-07 | Als Nutzer kann ich Ausgaben in der Übersicht nach Monaten filtern | Must |
| US-08 | Als Nutzer kann ich alle Ausgaben in einer Übersicht sehen und nach Datum, Beschreibung Kategorie oder anderen Informationen suchen können. | Must |
| US-09 | Als Nutzer kann ich einer Ausgabe bei der Erfassung eine Beschreibung, einen Betrag, ein Datum und eine Kategorie zuordnen, außerdem ist es möglich eine Ausgabe als wiederkehrend zu markieren(monatlich). | Must |
| US-10 | Als Nutzer kann ich Kategorien anlegen und mit Farben und Namen kennzeichnen. | Must |
| US-11 | Als Nutzer kann ich mein monatlich festgelegtes Budget speichern, in Kategorien aufteilen und eine Warnung bei Ausgabe von mehr als X% erscheinen lassen. | Must |
| US-12 | Als Nutzer kann ich in dem Bereich Auswertungen, die Auswertung der letzten 3, 6, 12, 24 Monate sehen, außerdem ist ein Vergleich zum Vormonat sichtbar. | Must |
| US-13 | Als Nutzer kann ich im Bereich Prognose, eine Prognose für die nächsten 3, 6, 12 Monate sehen. | Must |
| US-14 | Als Nutzer kann ich einzelne Ausgaben per Beleg oder PDF erfassen. | Must |
| US-15 | Als Nutzer kann ich Buchungen bearbeiten und löschen | Must |
| US-16 | Als Nutzer kann ich die Übersicht und die Prognose als PDF und CSV exportieren. | Must |
| US-17 | Als Nutzer kann ich ein Sparziel mit Namen, Betrag, und Zieldatum anlegen und den Fortschritt beobachten. | Must |
| US-18 | Als Nutzer wird mir am Monatsende mein nicht genutztes Budget automatisch der Sparsumme hinzugefügt, damit das Sparziel automatisch abgeschlossen werden kann. | Must |
| US-19 | Als Nutzer erhalte ich eine Empfehlung für die Verteilung des Budgets, wenn der Betrag bei einer oder mehreren Kategorien das Limit überschreitet | Should |
| US-20 | Als Nutzer sehe ich in der App einen Hinweis, wenn meine Ausgaben ein Limit innerhalb kürzester Zeit überschreiten (Sicherheitswarnung) | Could |
| US-21 | Als Nutzer habe ich die Möglichkeit eine Buchung in folgenden Abständen als wiederkehrend zu markieren: täglich, wöchentlich, monatlich, Quartalsweise. | Should |
| US-22 | Als Nutzer kann ich mich abmelden und mein Passwort per Mail zurücksetzen. | Should |
| US-23 | Als Nutzer kann ich mein Konto mit allen Daten endgültig löschen. | Must |
| US-24 | Als Nutzer kann ich Kategorien bearbeiten und löschen und entscheide dabei, welcher Kategorie die betroffenen Buchungen zugeordnet werden. | Must |
| US-25 | Als Nutzer finde ich zu Begriffen wie Budget oder Prognose kurze Erklärungen direkt in der App. | Should |
| US-26 | Als Nutzer kann ich häufige Buchungen als Vorlage speichern, damit ich sie unterwegs mit einem Klick erfassen kann. | Could |
| US-27 | Als Nutzer kann ich mehrere Sparziele gleichzeitig anlegen und festlegen, wie der Restbetrag auf sie verteilt wird. | Could |
| US-28 | Als Nutzer kann ich zwischen hellem und dunklem Design wählen. | Could |
| US-39 | Als Nutzer kann ich sehen wie sich meine Ausgaben verändert haben und welche Kategorien am meisten Veränderungen aufweisen. | Could |

### 2.3 Qualitätsanforderungen (nicht funktionale Anforderungen)

| **ID** | **Qualitätsmerkmal** | **Anforderung (messbar formulieren)** | **Priorität** |
|---|---|---|---|
| QA-01 | Performance | z. B. App-Start unter 2 Sekunden auf Zielgerät | Must |
| QA-02 | Usability | | Must |
| QA-03 | Sicherheit / Datenschutz | Die Verifizierung eines Accounts erfolgt durch eine Bestätigungsmail. | Muss |

### 2.4 Anwendungsfälle

#### Use-Case-Diagramm

![Use-Case-Diagramm](images/2-4_Use-Case-Diagramm.png)

#### Akteure

- **Nutzer:** Privatperson, die ihre Einnahmen und Ausgaben in der Web-App verwaltet. Löst die meisten Use Cases selbst aus.
- **System (Zeitsteuerung):** Automatische Abläufe, die zu festen Zeitpunkten starten, z. B. täglich oder beim Monatsabschluss.
- **Mail-Dienst:** Externer Dienst für System-Mails wie Bestätigung der Registrierung und Passwort-Reset.

#### Lesehilfe

Die Schritte unter „Beschreibung“ zeigen den Normalablauf. Unter „Erweiterungen“ stehen Abzweigungen davon: „3a“ bedeutet eine Abweichung bei Schritt 3, „3b“ eine weitere Abweichung beim selben Schritt. «include» kennzeichnet einen Use Case, der immer mit ausgeführt wird, «extend» einen optionalen.

#### Übersicht

| **ID** | **Use Case** | **User Stories** | **Primärer Akteur** |
|---|---|---|---|
| UC-01 | Registrieren & anmelden | US-01 | Nutzer |
| UC-02 | Abmelden | US-22 | Nutzer |
| UC-03 | Passwort zurücksetzen | US-22 | Nutzer |
| UC-04 | Konto bearbeiten | US-02 | Nutzer |
| UC-05 | Konto löschen | US-23 | Nutzer |
| UC-06 | Buchung erfassen | US-05, US-09 | Nutzer |
| UC-07 | Budget prüfen & warnen | US-11, US-20 | Nutzer (indirekt über die Buchung) |
| UC-08 | Beleg hochladen | US-14 | Nutzer |
| UC-09 | Vorlage verwenden | US-26 | Nutzer |
| UC-10 | Als wiederkehrend markieren | US-09, US-21 | Nutzer |
| UC-11 | Wiederkehrende Buchungen anlegen | US-21 | System (Zeitsteuerung) |
| UC-12 | Buchung bearbeiten / löschen | US-15 | Nutzer |
| UC-13 | Buchungen suchen & filtern | US-07, US-08 | Nutzer |
| UC-14 | Kategorien verwalten | US-10, US-24 | Nutzer |
| UC-15 | Budget festlegen & aufteilen | US-06, US-11 | Nutzer |
| UC-16 | Budgetempfehlung erstellen | US-19 | System (Zeitsteuerung) |
| UC-17 | Sparziel anlegen & verfolgen | US-17, US-27 | Nutzer |
| UC-18 | Restbudget in Sparsumme übertragen | US-18 | System (Zeitsteuerung) |
| UC-19 | Übersicht ansehen | US-03, US-04 | Nutzer |
| UC-20 | Auswertung ansehen | US-12, US-30 | Nutzer |
| UC-21 | Prognose ansehen | US-13 | Nutzer |
| UC-22 | Als PDF / CSV exportieren | US-16 | Nutzer |
| UC-23 | Design wählen | US-28, US-29 | Nutzer |
| UC-24 | Erklärungen aufrufen | US-25 | Nutzer |

#### UC-01: Registrieren & anmelden

| **Zugehörige User Stories** | US-01 |
|---|---|
| **Vorbedingungen** | Der Nutzer hat die Web-App im Browser aufgerufen und ist nicht angemeldet. |
| **Erfolgreicher Endzustand** | Der Nutzer ist angemeldet und sieht die Übersicht mit seinen Daten. |
| **Nicht erfolgreicher Endzustand** | Es erfolgt keine Anmeldung. Das System zeigt eine Fehlermeldung, der Nutzer bleibt auf der Anmeldeseite. |
| **Primäre und sekundäre Akteure** | Primär: Nutzer<br>Sekundär: Mail-Dienst |
| **Trigger** | Der Nutzer klickt auf „Registrieren“ bzw. „Anmelden“. |

**Ablauf**

| Schritt | Aktion |
|---|---|
| 1 | Der Nutzer wählt „Registrieren“ und gibt E-Mail-Adresse und Passwort ein. |
| 2 | Das System prüft die Eingaben (gültige E-Mail-Adresse, Passwortrichtlinie, Adresse noch nicht vergeben). |
| 3 | Das System legt das Konto an und speichert das Passwort ausschließlich gehasht. |
| 4 | Der Mail-Dienst versendet eine Bestätigungsmail mit Verifizierungslink. |
| 5 | Der Nutzer bestätigt seine E-Mail-Adresse über den Link. |
| 6 | Der Nutzer meldet sich mit E-Mail-Adresse und Passwort an, das System leitet zur Übersicht weiter. |

**Erweiterungen**

| Schritt | Verzweigungsaktion |
|---|---|
| 1a | Der Nutzer hat bereits ein Konto: Er wählt „Anmelden“, weiter mit Schritt 6. |
| 2a | E-Mail-Adresse bereits vergeben oder Passwort zu schwach: Das System zeigt einen Hinweis, zurück zu Schritt 1. |
| 6a | Anmeldedaten falsch: Das System zeigt eine allgemeine Fehlermeldung, ohne zu verraten, welches Feld falsch ist. Nach mehreren Fehlversuchen wird die Anmeldung vorübergehend gesperrt. |
| 6b | E-Mail-Adresse noch nicht bestätigt: Das System weist darauf hin und bietet an, die Bestätigungsmail erneut zu senden. |

#### UC-02: Abmelden

| **Zugehörige User Stories** | US-22 |
|---|---|
| **Vorbedingungen** | Der Nutzer ist angemeldet. |
| **Erfolgreicher Endzustand** | Die Sitzung ist beendet und die Anmeldeseite wird angezeigt. Geschützte Seiten sind nicht mehr erreichbar. |
| **Nicht erfolgreicher Endzustand** | Die Sitzung bleibt aktiv, das System zeigt eine Fehlermeldung. |
| **Primäre und sekundäre Akteure** | Primär: Nutzer |
| **Trigger** | Der Nutzer klickt auf „Abmelden“. |

**Ablauf**

| Schritt | Aktion |
|---|---|
| 1 | Der Nutzer klickt auf „Abmelden“. |
| 2 | Das System beendet die Sitzung und macht das Sitzungstoken ungültig. |
| 3 | Das System leitet zur Anmeldeseite weiter. |

**Erweiterungen**

| Schritt | Verzweigungsaktion |
|---|---|
| 1a | Der Nutzer ist längere Zeit inaktiv: Das System beendet die Sitzung automatisch (Session-Timeout), weiter mit Schritt 3. |
| 3a | Der Nutzer klickt im Browser auf „Zurück“: Das System zeigt keine geschützten Daten, sondern die Anmeldeseite. |

#### UC-03: Passwort zurücksetzen

| **Zugehörige User Stories** | US-22 |
|---|---|
| **Vorbedingungen** | Der Nutzer hat ein Konto, ist nicht angemeldet und befindet sich auf der Anmeldeseite. |
| **Erfolgreicher Endzustand** | Das neue Passwort ist gespeichert und der Nutzer kann sich damit anmelden. |
| **Nicht erfolgreicher Endzustand** | Das Passwort bleibt unverändert, z. B. weil der Link abgelaufen oder ungültig ist. |
| **Primäre und sekundäre Akteure** | Primär: Nutzer<br>Sekundär: Mail-Dienst |
| **Trigger** | Der Nutzer klickt auf „Passwort vergessen“. |

**Ablauf**

| Schritt | Aktion |
|---|---|
| 1 | Der Nutzer klickt auf „Passwort vergessen“ und gibt seine E-Mail-Adresse ein. |
| 2 | Das System erzeugt einen zeitlich begrenzt gültigen Link zum Zurücksetzen. |
| 3 | Der Mail-Dienst versendet den Link an die E-Mail-Adresse. |
| 4 | Der Nutzer öffnet den Link und gibt das neue Passwort zweimal ein. |
| 5 | Das System prüft das Passwort, speichert es gehasht und macht den Link ungültig. |
| 6 | Das System bestätigt die Änderung und leitet zur Anmeldeseite weiter. |

**Erweiterungen**

| Schritt | Verzweigungsaktion |
|---|---|
| 2a | E-Mail-Adresse unbekannt: Das System zeigt trotzdem dieselbe Bestätigung an, damit nicht erkennbar ist, ob ein Konto existiert. Es wird keine Mail versendet. |
| 4a | Link abgelaufen: Das System zeigt einen Hinweis und bietet an, einen neuen Link anzufordern, zurück zu Schritt 1. |
| 5a | Passwörter stimmen nicht überein oder erfüllen die Richtlinie nicht: Das System zeigt einen Hinweis, zurück zu Schritt 4. |

#### UC-04: Konto bearbeiten

| **Zugehörige User Stories** | US-02 |
|---|---|
| **Vorbedingungen** | Der Nutzer ist angemeldet. |
| **Erfolgreicher Endzustand** | Die geänderten Kontodaten sind gespeichert und werden angezeigt. |
| **Nicht erfolgreicher Endzustand** | Die Daten bleiben unverändert. Das System markiert das fehlerhafte Feld. |
| **Primäre und sekundäre Akteure** | Primär: Nutzer<br>Sekundär: Mail-Dienst (bei Änderung der E-Mail-Adresse) |
| **Trigger** | Der Nutzer öffnet die Kontoeinstellungen und klickt auf „Bearbeiten“. |

**Ablauf**

| Schritt | Aktion |
|---|---|
| 1 | Der Nutzer öffnet die Kontoeinstellungen. |
| 2 | Das System zeigt die gespeicherten Daten (Name, E-Mail-Adresse, persönliche Angaben). |
| 3 | Der Nutzer ändert die gewünschten Angaben und klickt auf „Speichern“. |
| 4 | Das System prüft die Eingaben und speichert sie. |
| 5 | Das System bestätigt die Änderung. |

**Erweiterungen**

| Schritt | Verzweigungsaktion |
|---|---|
| 3a | Der Nutzer ändert sein Passwort: Das System verlangt zur Bestätigung das aktuelle Passwort. |
| 3b | Der Nutzer ändert seine E-Mail-Adresse: Der Mail-Dienst sendet einen Bestätigungslink an die neue Adresse. Die Änderung wird erst nach der Bestätigung wirksam. |
| 3c | Der Nutzer bricht ab: Es werden keine Änderungen gespeichert. |
| 4a | Ungültige Eingabe: Das System zeigt einen Hinweis am Feld, zurück zu Schritt 3. |

#### UC-05: Konto löschen

| **Zugehörige User Stories** | US-23 |
|---|---|
| **Vorbedingungen** | Der Nutzer ist angemeldet und befindet sich in den Kontoeinstellungen. |
| **Erfolgreicher Endzustand** | Das Konto und alle zugehörigen Daten (Buchungen, Belege, Kategorien, Budgets, Sparziele) sind endgültig gelöscht. Der Nutzer ist abgemeldet. |
| **Nicht erfolgreicher Endzustand** | Das Konto bleibt mit allen Daten bestehen. |
| **Primäre und sekundäre Akteure** | Primär: Nutzer<br>Sekundär: Mail-Dienst |
| **Trigger** | Der Nutzer klickt auf „Konto löschen“. |

**Ablauf**

| Schritt | Aktion |
|---|---|
| 1 | Der Nutzer klickt auf „Konto löschen“. |
| 2 | Das System weist darauf hin, dass alle Daten unwiderruflich gelöscht werden, und empfiehlt vorher einen Export. |
| 3 | Der Nutzer bestätigt die Löschung durch Eingabe seines Passworts. |
| 4 | Das System löscht das Konto und alle zugehörigen Daten einschließlich der Belegdateien. |
| 5 | Das System meldet den Nutzer ab. Der Mail-Dienst sendet eine Bestätigung der Löschung. |

**Erweiterungen**

| Schritt | Verzweigungsaktion |
|---|---|
| 2a | Der Nutzer möchte seine Daten vorher sichern: weiter mit UC-22 „Als PDF / CSV exportieren“, danach zurück zu Schritt 1. |
| 3a | Passwort falsch: Das System zeigt einen Hinweis, die Löschung wird nicht durchgeführt. |
| 3b | Der Nutzer bricht ab: Das Konto bleibt unverändert. |

#### UC-06: Buchung erfassen

| **Zugehörige User Stories** | US-05, US-09 |
|---|---|
| **Vorbedingungen** | Der Nutzer ist angemeldet. Es ist mindestens eine Kategorie vorhanden. |
| **Erfolgreicher Endzustand** | Die Buchung ist gespeichert und erscheint in der Buchungsliste. Übersicht und Budgetauslastung sind aktualisiert. |
| **Nicht erfolgreicher Endzustand** | Die Buchung wird nicht gespeichert. Das System markiert fehlende oder ungültige Pflichtfelder. |
| **Primäre und sekundäre Akteure** | Primär: Nutzer |
| **Trigger** | Der Nutzer klickt auf „Neue Buchung“. |

**Ablauf**

| Schritt | Aktion |
|---|---|
| 1 | Der Nutzer klickt auf „Neue Buchung“. |
| 2 | Der Nutzer wählt die Buchungsart: Einnahme oder Ausgabe. |
| 3 | Der Nutzer gibt Betrag, Datum, Beschreibung und Kategorie ein. Das Datum ist mit dem heutigen Tag vorbelegt. |
| 4 | Der Nutzer klickt auf „Speichern“. |
| 5 | Das System prüft die Pflichtfelder und speichert die Buchung. |
| 6 | Bei einer Ausgabe führt das System UC-07 „Budget prüfen & warnen“ aus («include»). |
| 7 | Das System zeigt die aktualisierte Übersicht. |

**Erweiterungen**

| Schritt | Verzweigungsaktion |
|---|---|
| 1a | Es ist noch keine Kategorie vorhanden: Das System weist darauf hin und bietet an, eine Kategorie anzulegen (UC-14). |
| 3a | Der Nutzer fügt einen Beleg hinzu: weiter mit UC-08 „Beleg hochladen“ («extend»). |
| 3b | Der Nutzer verwendet eine Vorlage: weiter mit UC-09 „Vorlage verwenden“ («extend»). |
| 3c | Der Nutzer markiert die Buchung als wiederkehrend: weiter mit UC-10 „Als wiederkehrend markieren“ («extend»). |
| 5a | Pflichtfeld fehlt oder Betrag ist nicht größer als 0: Das System markiert das Feld, zurück zu Schritt 3. |

#### UC-07: Budget prüfen & warnen

| **Zugehörige User Stories** | US-11, US-20 |
|---|---|
| **Vorbedingungen** | Eine Ausgabe wurde gespeichert oder geändert (UC-06, UC-11, UC-12). Für den Monat ist ein Budget festgelegt (UC-15). |
| **Erfolgreicher Endzustand** | Die Budgetauslastung ist neu berechnet. Bei Erreichen der Warnschwelle sieht der Nutzer einen Hinweis in der App. |
| **Nicht erfolgreicher Endzustand** | Die Auslastung kann nicht berechnet werden, weil kein Budget festgelegt ist. Es wird kein Hinweis angezeigt. |
| **Primäre und sekundäre Akteure** | Primär: Nutzer (indirekt über die Buchung) |
| **Trigger** | Das Speichern einer Ausgabe. |

**Ablauf**

| Schritt | Aktion |
|---|---|
| 1 | Das System summiert alle Ausgaben der betroffenen Kategorie im aktuellen Monat. |
| 2 | Das System berechnet die Auslastung im Verhältnis zum Kategoriebudget und zum Gesamtbudget. |
| 3 | Das System vergleicht die Auslastung mit der eingestellten Warnschwelle (Standard: 80 %). |
| 4 | Das System aktualisiert die Anzeige der Budgetauslastung in der Übersicht. |

**Erweiterungen**

| Schritt | Verzweigungsaktion |
|---|---|
| 1a | Für die Kategorie ist kein eigenes Budget festgelegt: Es wird nur das Gesamtbudget geprüft. |
| 3a | Warnschwelle erreicht: Das System zeigt einen Hinweis in der App, z. B. „Lebensmittel: 85 % des Budgets verbraucht“. |
| 3b | Budget überschritten (über 100 %): Das System zeigt eine deutliche Warnung und hebt die Kategorie farblich hervor. |
| 3c | Die Ausgaben liegen innerhalb weniger Tage deutlich über dem üblichen Durchschnitt (US-20): Das System zeigt zusätzlich eine Ausgabenwarnung. |

#### UC-08: Beleg hochladen

| **Zugehörige User Stories** | US-14 |
|---|---|
| **Vorbedingungen** | Der Nutzer erfasst gerade eine Buchung (UC-06) oder bearbeitet eine bestehende Buchung (UC-12). |
| **Erfolgreicher Endzustand** | Der Beleg ist gespeichert, mit der Buchung verknüpft und über die Buchung abrufbar. |
| **Nicht erfolgreicher Endzustand** | Der Beleg wird nicht gespeichert. Die Buchung kann trotzdem ohne Beleg gespeichert werden. |
| **Primäre und sekundäre Akteure** | Primär: Nutzer |
| **Trigger** | Der Nutzer klickt auf „Beleg hinzufügen“. |

**Ablauf**

| Schritt | Aktion |
|---|---|
| 1 | Der Nutzer klickt auf „Beleg hinzufügen“. |
| 2 | Der Nutzer wählt ein Foto oder eine PDF-Datei aus oder nimmt am Smartphone direkt ein Foto auf. |
| 3 | Das System prüft Dateityp und Dateigröße. |
| 4 | Das System speichert die Datei geschützt und verknüpft sie mit der Buchung. |
| 5 | Das System zeigt eine Vorschau des Belegs in der Buchung. |

**Erweiterungen**

| Schritt | Verzweigungsaktion |
|---|---|
| 3a | Dateityp nicht unterstützt oder Datei zu groß: Das System nennt die erlaubten Formate (JPG, PNG, PDF) und die Maximalgröße, zurück zu Schritt 2. |
| 4a | Optional, falls Texterkennung umgesetzt wird: Das System liest Betrag und Datum aus dem Beleg aus und schlägt sie im Formular vor. Der Nutzer prüft und korrigiert die Werte. |

#### UC-09: Vorlage verwenden

| **Zugehörige User Stories** | US-26 |
|---|---|
| **Vorbedingungen** | Der Nutzer ist angemeldet. Es ist mindestens eine Vorlage gespeichert. |
| **Erfolgreicher Endzustand** | Aus der Vorlage ist eine neue Buchung erstellt und gespeichert. |
| **Nicht erfolgreicher Endzustand** | Es wird keine Buchung angelegt. |
| **Primäre und sekundäre Akteure** | Primär: Nutzer |
| **Trigger** | Der Nutzer wählt bei „Neue Buchung“ die Option „Aus Vorlage“. |

**Ablauf**

| Schritt | Aktion |
|---|---|
| 1 | Der Nutzer öffnet „Neue Buchung“ und wählt „Aus Vorlage“. |
| 2 | Das System zeigt die gespeicherten Vorlagen. |
| 3 | Der Nutzer wählt eine Vorlage aus. |
| 4 | Das System füllt Buchungsart, Beschreibung, Betrag und Kategorie vor. Das Datum ist der heutige Tag. |
| 5 | Der Nutzer prüft die Angaben und speichert, weiter mit UC-06, Schritt 5. |

**Erweiterungen**

| Schritt | Verzweigungsaktion |
|---|---|
| 2a | Es ist keine Vorlage vorhanden: Das System erklärt, wie eine Vorlage angelegt wird. |
| 4a | Der Nutzer passt Betrag oder Datum vor dem Speichern an. |
| 5a | Der Nutzer speichert eine erfasste Buchung über „Als Vorlage speichern“ als neue Vorlage. |

#### UC-10: Als wiederkehrend markieren

| **Zugehörige User Stories** | US-09, US-21 |
|---|---|
| **Vorbedingungen** | Der Nutzer erfasst gerade eine Buchung (UC-06) oder bearbeitet eine bestehende Buchung (UC-12). |
| **Erfolgreicher Endzustand** | Die Regel für die wiederkehrende Buchung ist gespeichert. Die Buchung ist in der Liste als wiederkehrend gekennzeichnet. |
| **Nicht erfolgreicher Endzustand** | Die Buchung wird als einmalige Buchung gespeichert. |
| **Primäre und sekundäre Akteure** | Primär: Nutzer |
| **Trigger** | Der Nutzer aktiviert die Option „Wiederkehrend“. |

**Ablauf**

| Schritt | Aktion |
|---|---|
| 1 | Der Nutzer aktiviert die Option „Wiederkehrend“. |
| 2 | Der Nutzer wählt den Rhythmus: täglich, wöchentlich, monatlich oder quartalsweise. |
| 3 | Der Nutzer legt optional ein Enddatum fest. |
| 4 | Das System speichert Buchung und Regel und kennzeichnet die Buchung in der Liste. |

**Erweiterungen**

| Schritt | Verzweigungsaktion |
|---|---|
| 2a | Monatliche Buchung am 29., 30. oder 31.: In kürzeren Monaten wird die Buchung am letzten Tag des Monats angelegt. |
| 3a | Kein Enddatum angegeben: Die Buchung wiederholt sich bis auf Weiteres. |
| 4a | Der Nutzer beendet die Wiederholung später: Die Regel wird deaktiviert, bereits angelegte Buchungen bleiben erhalten. |

#### UC-11: Wiederkehrende Buchungen anlegen

| **Zugehörige User Stories** | US-21 |
|---|---|
| **Vorbedingungen** | Es gibt mindestens eine aktive Regel für eine wiederkehrende Buchung, deren Fälligkeitsdatum erreicht ist. |
| **Erfolgreicher Endzustand** | Alle fälligen Buchungen sind automatisch angelegt und in Übersicht und Budget berücksichtigt. |
| **Nicht erfolgreicher Endzustand** | Die Buchungen werden nicht angelegt. Der Fehler wird protokolliert und der nächste Lauf holt die Buchungen nach. |
| **Primäre und sekundäre Akteure** | Primär: System (Zeitsteuerung) |
| **Trigger** | Der tägliche automatische Lauf der Zeitsteuerung. |

**Ablauf**

| Schritt | Aktion |
|---|---|
| 1 | Die Zeitsteuerung startet den täglichen Lauf. |
| 2 | Das System ermittelt alle aktiven Regeln, die heute fällig sind. |
| 3 | Das System legt für jede Regel eine neue Buchung mit den gespeicherten Werten und dem Fälligkeitsdatum an. |
| 4 | Für neue Ausgaben führt das System UC-07 „Budget prüfen & warnen“ aus. |
| 5 | Das System berechnet für jede Regel das nächste Fälligkeitsdatum. |

**Erweiterungen**

| Schritt | Verzweigungsaktion |
|---|---|
| 2a | Ein Lauf wurde verpasst, z. B. weil der Server nicht erreichbar war: Das System legt beim nächsten Lauf alle versäumten Buchungen nach. |
| 3a | Das Enddatum der Regel ist überschritten: Es wird keine Buchung angelegt und die Regel wird deaktiviert. |
| 3b | Für dieses Datum existiert die Buchung bereits: Es wird keine doppelte Buchung angelegt. |

#### UC-12: Buchung bearbeiten / löschen

| **Zugehörige User Stories** | US-15 |
|---|---|
| **Vorbedingungen** | Der Nutzer ist angemeldet. Die Buchung existiert. |
| **Erfolgreicher Endzustand** | Die Buchung ist geändert bzw. gelöscht. Übersicht und Budgetauslastung sind aktualisiert. |
| **Nicht erfolgreicher Endzustand** | Die Buchung bleibt unverändert. |
| **Primäre und sekundäre Akteure** | Primär: Nutzer |
| **Trigger** | Der Nutzer wählt eine Buchung in der Liste aus. |

**Ablauf**

| Schritt | Aktion |
|---|---|
| 1 | Der Nutzer wählt eine Buchung in der Buchungsliste aus. |
| 2 | Das System zeigt die Details der Buchung. |
| 3 | Der Nutzer klickt auf „Bearbeiten“, ändert die Angaben und speichert. |
| 4 | Das System prüft und speichert die Änderung und führt UC-07 „Budget prüfen & warnen“ aus. |

**Erweiterungen**

| Schritt | Verzweigungsaktion |
|---|---|
| 3a | Der Nutzer klickt auf „Löschen“: Das System fragt nach einer Bestätigung und löscht die Buchung danach einschließlich eines verknüpften Belegs. |
| 3b | Die Buchung ist wiederkehrend: Das System fragt, ob nur diese Buchung oder auch alle zukünftigen Buchungen geändert bzw. gelöscht werden sollen. |
| 4a | Ungültige Eingabe: Das System zeigt einen Hinweis am Feld, zurück zu Schritt 3. |

#### UC-13: Buchungen suchen & filtern

| **Zugehörige User Stories** | US-07, US-08 |
|---|---|
| **Vorbedingungen** | Der Nutzer ist angemeldet und hat die Buchungsliste geöffnet. |
| **Erfolgreicher Endzustand** | Die Liste zeigt alle passenden Buchungen sowie deren Anzahl und Summe. |
| **Nicht erfolgreicher Endzustand** | Es werden keine passenden Buchungen gefunden. Das System zeigt einen entsprechenden Hinweis. |
| **Primäre und sekundäre Akteure** | Primär: Nutzer |
| **Trigger** | Der Nutzer gibt einen Suchbegriff ein oder wählt einen Filter. |

**Ablauf**

| Schritt | Aktion |
|---|---|
| 1 | Der Nutzer gibt einen Suchbegriff ein, der in der Beschreibung gesucht wird. |
| 2 | Der Nutzer wählt optional Filter: Zeitraum bzw. Monat, Kategorie, Buchungsart und Betragsbereich. |
| 3 | Das System aktualisiert die Liste nach jeder Änderung. |
| 4 | Das System zeigt Anzahl und Summe der angezeigten Buchungen. |

**Erweiterungen**

| Schritt | Verzweigungsaktion |
|---|---|
| 2a | Der Nutzer setzt die Filter zurück: Das System zeigt wieder alle Buchungen des aktuellen Monats. |
| 3a | Keine Treffer: Das System zeigt „Keine Buchungen gefunden“ und eine Schaltfläche „Filter zurücksetzen“. |

#### UC-14: Kategorien verwalten

| **Zugehörige User Stories** | US-10, US-24 |
|---|---|
| **Vorbedingungen** | Der Nutzer ist angemeldet und hat den Bereich „Kategorien“ geöffnet. |
| **Erfolgreicher Endzustand** | Die Kategorie ist angelegt, geändert oder gelöscht. Alle Buchungen sind einer gültigen Kategorie zugeordnet. |
| **Nicht erfolgreicher Endzustand** | Die Kategorien bleiben unverändert. Das System zeigt einen Hinweis. |
| **Primäre und sekundäre Akteure** | Primär: Nutzer |
| **Trigger** | Der Nutzer klickt auf „Neue Kategorie“, „Bearbeiten“ oder „Löschen“. |

**Ablauf**

| Schritt | Aktion |
|---|---|
| 1 | Der Nutzer öffnet den Bereich „Kategorien“. |
| 2 | Das System zeigt alle Kategorien mit Farbe und Anzahl der zugeordneten Buchungen. |
| 3 | Der Nutzer klickt auf „Neue Kategorie“, gibt einen Namen ein und wählt eine Farbe. |
| 4 | Das System prüft, ob der Name eindeutig ist, und speichert die Kategorie. |

**Erweiterungen**

| Schritt | Verzweigungsaktion |
|---|---|
| 3a | Der Nutzer bearbeitet eine Kategorie: Name und Farbe werden geändert, bestehende Buchungen bleiben zugeordnet. |
| 3b | Der Nutzer löscht eine Kategorie mit Buchungen: Das System fragt, welcher Kategorie die betroffenen Buchungen zugeordnet werden sollen, und löscht die Kategorie danach. |
| 3c | Der Nutzer löscht eine Kategorie ohne Buchungen: Die Kategorie wird nach Bestätigung direkt gelöscht. |
| 4a | Der Name existiert bereits: Das System zeigt einen Hinweis, zurück zu Schritt 3. |

#### UC-15: Budget festlegen & aufteilen

| **Zugehörige User Stories** | US-06, US-11 |
|---|---|
| **Vorbedingungen** | Der Nutzer ist angemeldet. Es ist mindestens eine Kategorie vorhanden. |
| **Erfolgreicher Endzustand** | Das monatliche Gesamtbudget und die Kategoriebudgets sind gespeichert. Die Auslastung ist in der Übersicht sichtbar. |
| **Nicht erfolgreicher Endzustand** | Das Budget wird nicht gespeichert. Das System zeigt einen Hinweis. |
| **Primäre und sekundäre Akteure** | Primär: Nutzer |
| **Trigger** | Der Nutzer klickt auf „Budget festlegen“. |

**Ablauf**

| Schritt | Aktion |
|---|---|
| 1 | Der Nutzer öffnet den Bereich „Budget“. |
| 2 | Der Nutzer gibt das monatliche Gesamtbudget ein. |
| 3 | Der Nutzer verteilt das Budget auf die Kategorien. |
| 4 | Der Nutzer legt die Warnschwelle fest (Standard: 80 %). |
| 5 | Das System prüft, dass die Summe der Kategoriebudgets das Gesamtbudget nicht übersteigt, und speichert. |
| 6 | Das System zeigt den noch nicht verteilten Restbetrag an. |

**Erweiterungen**

| Schritt | Verzweigungsaktion |
|---|---|
| 2a | Der Nutzer übernimmt das Budget aus dem Vormonat: Das System füllt alle Werte vor, weiter mit Schritt 3. |
| 5a | Die Summe der Kategoriebudgets überschreitet das Gesamtbudget: Das System zeigt die Differenz an, zurück zu Schritt 3. |
| 5b | Das Budget wird im laufenden Monat geändert: Die Änderung gilt sofort, die Auslastung wird neu berechnet (UC-07). |

#### UC-16: Budgetempfehlung erstellen

| **Zugehörige User Stories** | US-19 |
|---|---|
| **Vorbedingungen** | Budgets sind festgelegt. Mindestens ein Monat mit Buchungen ist abgeschlossen. |
| **Erfolgreicher Endzustand** | Der Nutzer sieht eine Empfehlung zur Umverteilung seines Budgets und hat sie übernommen oder verworfen. |
| **Nicht erfolgreicher Endzustand** | Es wird keine Empfehlung erstellt, weil zu wenige Daten vorliegen. |
| **Primäre und sekundäre Akteure** | Primär: System (Zeitsteuerung)<br>Sekundär: Nutzer |
| **Trigger** | Der Monatsabschluss am ersten Tag des neuen Monats. |

**Ablauf**

| Schritt | Aktion |
|---|---|
| 1 | Die Zeitsteuerung startet die Auswertung des abgeschlossenen Monats. |
| 2 | Das System ermittelt Kategorien mit überschrittenem Budget und Kategorien mit ungenutztem Budget. |
| 3 | Das System berechnet einen Vorschlag zur Umverteilung bei gleichem Gesamtbudget. |
| 4 | Das System zeigt dem Nutzer beim nächsten Login einen Hinweis mit der Empfehlung. |
| 5 | Der Nutzer übernimmt die Empfehlung, das System passt die Kategoriebudgets an. |

**Erweiterungen**

| Schritt | Verzweigungsaktion |
|---|---|
| 2a | Kein Budget wurde überschritten: Es wird keine Empfehlung erstellt. |
| 3a | Das Gesamtbudget wurde überschritten: Das System empfiehlt zusätzlich, das Gesamtbudget anzupassen oder die Ausgaben zu senken. |
| 5a | Der Nutzer verwirft die Empfehlung: Die Budgets bleiben unverändert, die Empfehlung wird ausgeblendet. |
| 5b | Der Nutzer möchte den Vorschlag anpassen: weiter mit UC-15 „Budget festlegen & aufteilen“ mit vorausgefüllten Werten. |

#### UC-17: Sparziel anlegen & verfolgen

| **Zugehörige User Stories** | US-17, US-27 |
|---|---|
| **Vorbedingungen** | Der Nutzer ist angemeldet und hat den Bereich „Sparen“ geöffnet. |
| **Erfolgreicher Endzustand** | Das Sparziel ist gespeichert. Der Fortschritt wird als Balken angezeigt. |
| **Nicht erfolgreicher Endzustand** | Das Sparziel wird nicht gespeichert. Das System markiert die fehlerhaften Felder. |
| **Primäre und sekundäre Akteure** | Primär: Nutzer |
| **Trigger** | Der Nutzer klickt auf „Neues Sparziel“. |

**Ablauf**

| Schritt | Aktion |
|---|---|
| 1 | Der Nutzer klickt auf „Neues Sparziel“. |
| 2 | Der Nutzer gibt Namen, Zielbetrag und Zieldatum ein. |
| 3 | Das System prüft die Eingaben und speichert das Sparziel. |
| 4 | Das System zeigt den Fortschritt (Betrag und Prozent) sowie die nötige monatliche Sparrate bis zum Zieldatum. |

**Erweiterungen**

| Schritt | Verzweigungsaktion |
|---|---|
| 1a | Es gibt bereits ein Sparziel (US-27): Der Nutzer legt fest, wie der Restbetrag prozentual auf die Sparziele verteilt wird. Die Anteile müssen zusammen 100 % ergeben. |
| 3a | Zielbetrag ist nicht größer als 0 oder Zieldatum liegt in der Vergangenheit: Das System zeigt einen Hinweis, zurück zu Schritt 2. |
| 4a | Der Zielbetrag ist erreicht: Das System markiert das Sparziel als erreicht. |
| 4b | Der Nutzer bearbeitet oder löscht das Sparziel: Das System fragt beim Löschen nach einer Bestätigung. |

#### UC-18: Restbudget in Sparsumme übertragen

| **Zugehörige User Stories** | US-18 |
|---|---|
| **Vorbedingungen** | Ein Monat ist abgeschlossen. Ein Gesamtbudget ist festgelegt und es gibt mindestens ein aktives Sparziel. |
| **Erfolgreicher Endzustand** | Das nicht genutzte Budget ist dem Sparziel gutgeschrieben und der Fortschritt ist aktualisiert. |
| **Nicht erfolgreicher Endzustand** | Der Monatsabschluss schlägt fehl. Er wird beim nächsten Lauf wiederholt, ohne dass ein Betrag doppelt übertragen wird. |
| **Primäre und sekundäre Akteure** | Primär: System (Zeitsteuerung) |
| **Trigger** | Der Monatsabschluss am ersten Tag des neuen Monats. |

**Ablauf**

| Schritt | Aktion |
|---|---|
| 1 | Die Zeitsteuerung startet den Monatsabschluss. |
| 2 | Das System berechnet den Restbetrag: Gesamtbudget minus Summe der Ausgaben des Monats. |
| 3 | Das System schreibt den Restbetrag dem aktiven Sparziel gut. |
| 4 | Das System aktualisiert den Fortschritt und zeigt dem Nutzer beim nächsten Login einen Hinweis. |

**Erweiterungen**

| Schritt | Verzweigungsaktion |
|---|---|
| 2a | Das Budget wurde ausgeschöpft oder überschritten: Es erfolgt kein Übertrag, der Nutzer erhält einen Hinweis. |
| 3a | Es gibt mehrere Sparziele: Der Restbetrag wird nach den eingestellten Prozentanteilen verteilt. |
| 3b | Der Übertrag würde den Zielbetrag überschreiten: Nur die Differenz bis zum Zielbetrag wird gutgeschrieben, der Rest geht an das nächste Sparziel bzw. die allgemeine Sparsumme. |

#### UC-19: Übersicht ansehen

| **Zugehörige User Stories** | US-03, US-04 |
|---|---|
| **Vorbedingungen** | Der Nutzer ist angemeldet. |
| **Erfolgreicher Endzustand** | Die Übersicht zeigt die aktuellen Werte des gewählten Monats. |
| **Nicht erfolgreicher Endzustand** | Die Daten können nicht geladen werden. Das System zeigt eine Fehlermeldung mit der Option „Erneut laden“. |
| **Primäre und sekundäre Akteure** | Primär: Nutzer |
| **Trigger** | Die Anmeldung oder ein Klick auf „Übersicht“ in der Navigation. |

**Ablauf**

| Schritt | Aktion |
|---|---|
| 1 | Der Nutzer öffnet die Übersicht (Startseite nach der Anmeldung). |
| 2 | Das System lädt die Daten des aktuellen Monats. |
| 3 | Das System zeigt Einnahmen, Ausgaben, Budget, verbleibendes Budget und Gesamtauslastung. |
| 4 | Das System zeigt die Ausgaben je Kategorie mit Auslastung sowie die letzten Buchungen. |
| 5 | Der Nutzer wechselt über die Navigation in andere Bereiche. |

**Erweiterungen**

| Schritt | Verzweigungsaktion |
|---|---|
| 2a | Es gibt noch keine Buchungen: Das System zeigt eine leere Übersicht mit der Schaltfläche „Erste Buchung erfassen“. |
| 3a | Der Nutzer wählt einen anderen Monat: Das System lädt die Daten dieses Monats. |
| 4a | Der Nutzer klickt auf eine Kategorie: Das System zeigt die gefilterte Buchungsliste (UC-13). |
| 5a | Der Nutzer exportiert die Übersicht: weiter mit UC-22 „Als PDF / CSV exportieren“ («extend»). |

#### UC-20: Auswertung ansehen

| **Zugehörige User Stories** | US-12, US-30 |
|---|---|
| **Vorbedingungen** | Der Nutzer ist angemeldet. Es gibt Buchungen aus mindestens einem abgeschlossenen Monat. |
| **Erfolgreicher Endzustand** | Die Auswertung für den gewählten Zeitraum wird mit Diagrammen und Vergleich zum Vormonat angezeigt. |
| **Nicht erfolgreicher Endzustand** | Es liegen zu wenige Daten vor. Das System zeigt einen entsprechenden Hinweis. |
| **Primäre und sekundäre Akteure** | Primär: Nutzer |
| **Trigger** | Der Nutzer klickt auf „Auswertungen“. |

**Ablauf**

| Schritt | Aktion |
|---|---|
| 1 | Der Nutzer öffnet den Bereich „Auswertungen“. |
| 2 | Der Nutzer wählt den Zeitraum: 3, 6, 12 oder 24 Monate. |
| 3 | Das System berechnet Einnahmen, Ausgaben und Saldo je Monat sowie die Ausgaben je Kategorie. |
| 4 | Das System zeigt die Ergebnisse als Diagramme und den Vergleich zum Vormonat. |
| 5 | Das System hebt die Kategorien mit den größten Veränderungen hervor. |

**Erweiterungen**

| Schritt | Verzweigungsaktion |
|---|---|
| 2a | Es liegen weniger Monate vor als gewählt: Das System zeigt die vorhandenen Monate und einen Hinweis. |
| 4a | Der Nutzer wählt eine Kategorie: Das System zeigt deren Verlauf über den gewählten Zeitraum. |

#### UC-21: Prognose ansehen

| **Zugehörige User Stories** | US-13 |
|---|---|
| **Vorbedingungen** | Der Nutzer ist angemeldet. Es gibt Buchungen aus mindestens einem abgeschlossenen Monat. |
| **Erfolgreicher Endzustand** | Die Prognose für den gewählten Zeitraum wird angezeigt. |
| **Nicht erfolgreicher Endzustand** | Es liegen zu wenige Daten vor. Das System zeigt, ab wann eine Prognose möglich ist. |
| **Primäre und sekundäre Akteure** | Primär: Nutzer |
| **Trigger** | Der Nutzer klickt auf „Prognose“. |

**Ablauf**

| Schritt | Aktion |
|---|---|
| 1 | Der Nutzer öffnet den Bereich „Prognose“. |
| 2 | Der Nutzer wählt den Zeitraum: 3, 6 oder 12 Monate. |
| 3 | Das System berechnet die erwarteten Einnahmen und Ausgaben aus den wiederkehrenden Buchungen und dem Durchschnitt der variablen Ausgaben der letzten Monate. |
| 4 | Das System zeigt den voraussichtlichen Saldo je Monat und die Entwicklung der Sparsumme. |
| 5 | Das System zeigt, ob das Sparziel bis zum Zieldatum erreicht wird. |

**Erweiterungen**

| Schritt | Verzweigungsaktion |
|---|---|
| 3a | Es liegen nur wenige Monate vor: Das System zeigt die Prognose mit einem Hinweis auf die geringe Aussagekraft. |
| 4a | Der Nutzer exportiert die Prognose: weiter mit UC-22 „Als PDF / CSV exportieren“ («extend»). |
| 5a | Es ist kein Sparziel angelegt: Schritt 5 entfällt. |

#### UC-22: Als PDF / CSV exportieren

| **Zugehörige User Stories** | US-16 |
|---|---|
| **Vorbedingungen** | Der Nutzer befindet sich in der Übersicht (UC-19) oder in der Prognose (UC-21). |
| **Erfolgreicher Endzustand** | Die Datei mit den angezeigten Daten ist heruntergeladen. |
| **Nicht erfolgreicher Endzustand** | Es wird keine Datei erstellt. Das System zeigt eine Fehlermeldung. |
| **Primäre und sekundäre Akteure** | Primär: Nutzer |
| **Trigger** | Der Nutzer klickt auf „Exportieren“. |

**Ablauf**

| Schritt | Aktion |
|---|---|
| 1 | Der Nutzer klickt auf „Exportieren“. |
| 2 | Der Nutzer wählt das Format: PDF oder CSV. |
| 3 | Das System erstellt die Datei mit den aktuell angezeigten Daten und Filtern. |
| 4 | Der Browser lädt die Datei herunter. |

**Erweiterungen**

| Schritt | Verzweigungsaktion |
|---|---|
| 2a | PDF gewählt: Die Datei enthält Zusammenfassung und Diagramme. |
| 2b | CSV gewählt: Die Datei enthält die Buchungen als Tabelle, mit Semikolon als Trennzeichen, damit sie direkt in Excel geöffnet werden kann. |
| 3a | Im gewählten Zeitraum gibt es keine Daten: Das System zeigt einen Hinweis, es wird keine Datei erstellt. |

#### UC-23: Design wählen

| **Zugehörige User Stories** | US-28, US-29 |
|---|---|
| **Vorbedingungen** | Der Nutzer ist angemeldet und hat die Einstellungen geöffnet. |
| **Erfolgreicher Endzustand** | Das gewählte Design ist angewendet und bleibt auch nach erneuter Anmeldung erhalten. |
| **Nicht erfolgreicher Endzustand** | Das bisherige Design bleibt aktiv. |
| **Primäre und sekundäre Akteure** | Primär: Nutzer |
| **Trigger** | Der Nutzer wählt in den Einstellungen unter „Darstellung“ ein Design. |

**Ablauf**

| Schritt | Aktion |
|---|---|
| 1 | Der Nutzer öffnet „Einstellungen“ → „Darstellung“. |
| 2 | Der Nutzer wählt hell, dunkel oder „wie Gerät“ und optional eine Akzentfarbe. |
| 3 | Das System wendet das Design sofort an. |
| 4 | Das System speichert die Auswahl im Nutzerkonto. |

**Erweiterungen**

| Schritt | Verzweigungsaktion |
|---|---|
| 2a | „Wie Gerät“ gewählt: Das Design folgt der Einstellung des Betriebssystems. |
| 4a | Speichern fehlgeschlagen: Das Design gilt nur für die aktuelle Sitzung, das System zeigt einen Hinweis. |

#### UC-24: Erklärungen aufrufen

| **Zugehörige User Stories** | US-25 |
|---|---|
| **Vorbedingungen** | Der Nutzer ist angemeldet und befindet sich auf einer Seite mit einem Fachbegriff, z. B. Budget oder Prognose. |
| **Erfolgreicher Endzustand** | Die Erklärung wird angezeigt. Der Nutzer kehrt ohne Verlust seiner Eingaben zur Seite zurück. |
| **Nicht erfolgreicher Endzustand** | Zu dem Begriff ist keine Erklärung hinterlegt. Es wird kein Info-Symbol angezeigt. |
| **Primäre und sekundäre Akteure** | Primär: Nutzer |
| **Trigger** | Der Nutzer klickt auf das Info-Symbol neben einem Begriff. |

**Ablauf**

| Schritt | Aktion |
|---|---|
| 1 | Der Nutzer klickt bzw. tippt auf das Info-Symbol neben dem Begriff. |
| 2 | Das System zeigt eine kurze Erklärung in einem Pop-up direkt am Begriff. |
| 3 | Der Nutzer schließt das Pop-up über „Schließen“ oder einen Klick daneben. |

**Erweiterungen**

| Schritt | Verzweigungsaktion |
|---|---|
| 2a | Der Nutzer möchte mehr wissen: Über „Mehr erfahren“ öffnet sich die ausführliche Erklärung im Glossar. |

### 2.5 Rahmenbedingungen und Annahmen

*Technische, rechtliche oder zeitliche Randbedingungen (z. B. Zielplattform, Budget, Datenschutzvorgaben) sowie Annahmen, auf denen das Projekt beruht.*

## 3 Architektur

Dieses Kapitel beschreibt, wie der Expenses Tracker technisch aufgebaut ist: aus welchen Teilen das System besteht, wie diese zusammenarbeiten, wie die Daten abgelegt werden und warum die Entscheidungen so getroffen wurden.

### 3.1 Systemübersicht

Der Expenses Tracker ist eine Webanwendung aus drei Schichten: einer Single-Page-App im Browser, einem Backend mit REST-API und einer Datenbank. Alle serverseitigen Teile laufen als Docker-Container und werden gemeinsam mit Docker Compose gestartet.

- **Frontend:** Eine React-App in TypeScript, die im Browser auf Smartphone, Tablet oder Desktop läuft. Sie enthält die gesamte Oberfläche und kommuniziert ausschließlich über die REST-API mit dem Backend.
- **Nginx:** Der einzige von außen erreichbare Dienst. Er stellt die HTTPS-Verbindung bereit, liefert die gebauten Frontend-Dateien aus und leitet Anfragen an /api an das Backend weiter.
- **Backend:** Eine Spring-Boot-Anwendung in Java. Sie enthält die gesamte Fachlogik, prüft Anmeldung und Zugriffsrechte, führt die zeitgesteuerten Abläufe aus (wiederkehrende Buchungen, Monatsabschluss) und erzeugt die Exporte.
- **MongoDB:** Speichert alle Fachdaten als Dokumente in Collections. Belegdateien werden über GridFS ebenfalls in der Datenbank abgelegt. Die Daten liegen auf einem Docker-Volume und bleiben bei Neustarts erhalten.
- **SMTP-Mail-Dienst:** Ein externer Anbieter mit Sitz in der EU versendet die System-Mails (Bestätigung der Registrierung, Passwort-Reset, Bestätigung der Kontolöschung). Lokal fängt Mailpit alle Mails ab.

**Betrieb:** Das System wird zunächst lokal auf dem Entwicklungsrechner betrieben. Später läuft derselbe Aufbau auf einem eigenen Server unter einer eigenen Domain. Von außen sind nur die Ports 80 (Weiterleitung auf HTTPS) und 443 erreichbar, Backend und Datenbank sind nur im internen Docker-Netz sichtbar.

![Systemübersicht](images/3-1_Systemuebersicht.png)

*Abbildung 3.1: Systemübersicht und Betriebsumgebung*

### 3.2 Komponenten und Schnittstellen

Das System ist als **modularer Monolith** aufgebaut: Frontend und Backend werden jeweils als ein Paket gebaut und ausgeliefert, sind innen aber nach Fachbereichen in Module gegliedert. Die Leitprinzipien werden so umgesetzt:

- **KISS:** Ein Backend, eine Datenbank, ein Deployment. Es gibt keine verteilten Dienste, keine Message-Queue und keinen zusätzlichen Cache, solange die Anforderungen das nicht verlangen.
- **Separation of Concerns:** Das Backend ist in Schichten getrennt. Controller nehmen Anfragen an und prüfen Eingaben, Services enthalten die Fachlogik, Repositories den Datenzugriff. Abhängigkeiten zeigen nur nach unten.
- **Lose Kopplung, hohe Kohäsion:** Code wird nach Fachbereich gruppiert (package by feature), nicht nach technischer Art. Ein Modul enthält Controller, Service, Repository und DTOs seines Bereichs. Andere Module greifen nur über die Service-Schnittstelle darauf zu, nie direkt auf fremde Repositories.

![Komponenten](images/3-2_Komponenten.png)

*Abbildung 3.2: Komponenten von Frontend und Backend*

#### Frontend

Das Frontend ist ebenfalls nach Fachbereichen gegliedert. Jedes Feature-Modul enthält seine Seiten, Komponenten und Formulare. Gemeinsam genutzt werden Routing, allgemeine UI-Komponenten, Diagramm-Bausteine und der API-Client. Feature-Module rufen das Backend nie direkt auf, sondern immer über den API-Client. Dieser kapselt URLs, Typen und Fehlerbehandlung an einer Stelle. Die Erklärungstexte zu Fachbegriffen (UC-24) liegen als statische Inhalte im Frontend.

#### Backend-Module

| **Modul** | **Aufgabe** | **REST-Schnittstelle** | **Use Cases** |
|---|---|---|---|
| Konto & Auth | Registrierung, Anmeldung, Abmeldung, E-Mail-Bestätigung, Passwort-Reset, Konto bearbeiten und löschen, Einstellungen (Design, Warnschwelle) | /api/auth/…<br>/api/account<br>/api/account/settings | UC-01 – UC-05, UC-23 |
| Buchungen | Buchungen anlegen, ändern, löschen, suchen und filtern; Vorlagen; Regeln für wiederkehrende Buchungen | /api/transactions<br>/api/templates<br>/api/recurring-rules | UC-06, UC-09 – UC-13 |
| Kategorien | Kategorien anlegen, ändern und löschen; betroffene Buchungen umhängen | /api/categories | UC-14 |
| Budget & Warnungen | Monatsbudget und Aufteilung, Berechnung der Auslastung, Warnschwelle, Erkennen von Ausgabenspitzen, Budgetempfehlung | /api/budgets/{JJJJ-MM} | UC-07, UC-15, UC-16 |
| Sparziele | Sparziele verwalten, Fortschritt berechnen, Restbudget übertragen | /api/savings-goals | UC-17, UC-18 |
| Auswertung & Prognose | Kennzahlen für Übersicht und Auswertung, Vergleich zum Vormonat, Prognose | /api/overview<br>/api/analytics<br>/api/forecast | UC-19 – UC-21 |
| Belege | Upload mit Prüfung von Dateityp und Größe, Abruf, Löschen | /api/receipts | UC-08 |
| Export | PDF- und CSV-Dateien aus Übersicht und Prognose erzeugen | /api/exports | UC-22 |
| Hinweise | Hinweise speichern, abrufen und als gelesen markieren | /api/notifications | UC-07, UC-16, UC-18 |

| **Querschnitt** | **Aufgabe** |
|---|---|
| **Security** | Spring Security prüft bei jeder Anfrage die Sitzung und schützt vor CSRF. Jede Datenabfrage wird zusätzlich auf die userId des angemeldeten Nutzers eingeschränkt, damit niemand fremde Daten sieht. |
| **Scheduler** | Startet die zeitgesteuerten Abläufe: täglich die wiederkehrenden Buchungen (UC-11), am Monatsersten den Monatsabschluss mit Sparübertrag und Budgetempfehlung (UC-16, UC-18). Er ruft dafür nur die Services der Module auf. |
| **Mail-Adapter** | Kapselt den Mailversand hinter einer eigenen Schnittstelle. Die Fachmodule wissen nicht, welcher Anbieter genutzt wird; lokal wird an Mailpit gesendet. |

#### Konventionen der REST-API

- Alle Endpunkte liegen unter /api, Ressourcen werden im Plural benannt und mit den üblichen HTTP-Methoden angesprochen (GET, POST, PUT, DELETE).
- Daten werden als JSON übertragen. Datumsangaben folgen ISO 8601 (z. B. 2026-10-30). **Geldbeträge werden als String übertragen** (z. B. "12.50"), damit keine Rundungsfehler durch Gleitkommazahlen entstehen.
- Statuscodes: 200/201/204 bei Erfolg, 400 bei ungültigen Eingaben, 401 ohne Anmeldung, 403 ohne Berechtigung, 404 bei unbekannten Ressourcen, 409 bei Konflikten (z. B. Kategoriename doppelt).
- Fehler haben ein einheitliches Format nach RFC 9457 (Problem Details), damit das Frontend sie an einer Stelle behandeln kann.
- Die Buchungsliste wird seitenweise ausgeliefert, damit auch bei vielen Buchungen schnell geladen wird.
- Die API wird mit OpenAPI dokumentiert und ist während der Entwicklung über Swagger UI testbar.

### 3.3 Datenmodell

![Datenmodell](images/3-3_Datenmodell.png)

*Abbildung 3.3: Collections, Felder und Beziehungen*

Die Daten werden in MongoDB gespeichert, also als Dokumente in Collections statt in Tabellen. Für jede Beziehung wird entschieden, ob die Daten **eingebettet** oder über eine ID **referenziert** werden:

- **Eingebettet** wird, was immer zusammen mit dem übergeordneten Dokument gelesen wird und nur begrenzt wächst: die Einstellungen im Nutzer, die Aufteilung auf Kategorien im Monatsbudget und die Einzahlungen im Sparziel.
- **Referenziert** wird, was eigenständig abgefragt, gefiltert oder unbegrenzt mehr wird: Buchungen, Kategorien, Regeln, Belege und Hinweise.

#### Collections und Indizes

| **Collection** | **Inhalt** | **Wichtige Indizes** |
|---|---|---|
| **users** | Konto, gehashtes Passwort, Einstellungen | email (eindeutig) |
| **authTokens** | Einmal-Tokens für E-Mail-Bestätigung und Passwort-Reset, nur als Hash gespeichert | tokenHash; TTL-Index auf expiresAt (abgelaufene Tokens löscht MongoDB automatisch) |
| **categories** | Kategorien mit Name und Farbe | userId + name (eindeutig) |
| **transactions** | Einnahmen und Ausgaben | userId + date; userId + categoryId + date; Textindex auf description für die Suche |
| **recurringRules** | Regeln für wiederkehrende Buchungen | active + nextDueDate (für den täglichen Lauf) |
| **templates** | Vorlagen für häufige Buchungen | userId |
| **budgets** | Ein Dokument pro Nutzer und Monat mit eingebetteter Aufteilung | userId + month (eindeutig) |
| **savingsGoals** | Sparziele mit eingebetteten Einzahlungen | userId + status |
| **receipts (GridFS)** | Belegdateien mit Metadaten | metadata.userId; metadata.transactionId |
| **notifications** | Hinweise in der App (Warnungen, Empfehlungen, Sparübertrag) | userId + readAt + createdAt |

#### Datenintegrität und Datentypen

- **Keine Fremdschlüssel:** MongoDB prüft Beziehungen nicht selbst. Die Services stellen deshalb sicher, dass referenzierte Dokumente existieren und dem angemeldeten Nutzer gehören.
- **Transaktionen:** Vorgänge über mehrere Collections laufen in einer Transaktion, z. B. Kategorie löschen und Buchungen umhängen (UC-14) oder Konto mit allen Daten löschen (UC-05). Dafür läuft MongoDB als Replica Set, auch wenn es nur aus einem Knoten besteht.
- **Idempotente Abläufe:** Der tägliche Lauf schreibt nextDueDate fort, der Monatsabschluss setzt closedAt im Budget. Dadurch entstehen auch bei Neustarts oder doppelten Läufen keine doppelten Buchungen oder Überträge.
- **Geldbeträge** werden als Decimal128 gespeichert und im Backend als BigDecimal verarbeitet. **Buchungsdaten** sind reine Kalenderdaten ohne Uhrzeit, technische Zeitstempel werden in UTC gespeichert.

### 3.4 Technologiestack

Die Spalte „Version“ wird beim Aufsetzen des Projekts ausgefüllt, damit später nachvollziehbar ist, mit welchem Stand gearbeitet wurde.

| **Bereich** | **Technologie** | **Zweck** | **Version** |
|---|---|---|---|
| **Frontend** | TypeScript, React | Oberfläche als Single-Page-App | |
| | Vite, npm | Entwicklungsserver und Build | |
| | React Router | Navigation zwischen den Bereichen | |
| | TanStack Query | Laden und Zwischenspeichern der API-Daten | |
| | Recharts | Diagramme für Übersicht, Auswertung und Prognose | |
| **Backend** | Java (LTS-Version) | Programmiersprache | |
| | Spring Boot (Web, Validation, Security, Data MongoDB, Mail) | REST-API, Eingabeprüfung, Anmeldung, Datenzugriff, Mailversand | |
| | Maven | Build und Abhängigkeiten | |
| | OpenPDF, Apache Commons CSV | PDF- und CSV-Export | |
| | springdoc-openapi | API-Dokumentation mit Swagger UI | |
| **Datenbank** | MongoDB mit GridFS | Fachdaten und Belegdateien | |
| **Tests** | JUnit 5, Mockito, Testcontainers | Unit- und Integrationstests im Backend mit echter MongoDB | |
| | Vitest, React Testing Library | Tests im Frontend | |
| **Betrieb** | Docker, Docker Compose | Container lokal und auf dem Server | |
| | Nginx, Let’s Encrypt | Reverse Proxy, Auslieferung des Frontends, HTTPS-Zertifikat | |
| | Mailpit | Abfangen der Mails in der Entwicklung | |
| **Werkzeuge** | Git | Versionsverwaltung, Issues für den Umsetzungsstand | |
| | IntelliJ IDEA, VS Code | Entwicklungsumgebungen | |
| **Zielplattform** | Aktuelle Browser (Chrome, Firefox, Safari, Edge) | Nutzung auf Smartphone, Tablet und Desktop | |
| | Linux-Server mit Docker | Betrieb unter eigener Domain | |

### 3.5 Architekturentscheidungen (Entscheidungslog)

| **Datum** | **Entscheidung** | **Alternativen** | **Begründung** |
|---|---|---|---|
| **30.10.2026** | Modularer Monolith mit getrennter SPA und REST-API | Microservices; serverseitig gerenderte Webanwendung | Ein Entwickler, ein Deployment: Microservices würden nur Aufwand erzeugen. Die Module sind fachlich trotzdem getrennt. Die SPA ermöglicht schnelle Eingaben am Smartphone ohne Neuladen der Seite. |
| **30.10.2026** | Frontend mit React und TypeScript | Angular, Vue | Sehr verbreitet, großes Ökosystem für Formulare und Diagramme. TypeScript erkennt Fehler bei API-Typen und Beträgen schon beim Entwickeln. |
| **30.10.2026** | Backend mit Java und Spring Boot | Node.js (NestJS), ASP.NET Core | Anmeldung, CSRF-Schutz, MongoDB-Zugriff, Zeitsteuerung und Mailversand sind in Spring direkt verfügbar. BigDecimal rechnet Geldbeträge exakt. |
| **30.10.2026** | Datenbank MongoDB | PostgreSQL, MySQL | Die Daten sind stark nutzerbezogen und passen gut als Dokumente (Budget mit Aufteilung, Sparziel mit Einzahlungen). Flexibles Schema für optionale Felder, Belege über GridFS. Folge: Integrität wird im Backend geprüft, Transaktionen brauchen ein Replica Set. |
| **30.10.2026** | Geldbeträge als Decimal128 / BigDecimal, in JSON als String | double; Beträge in Cent als long | Gleitkommazahlen erzeugen Rundungsfehler (0,1 + 0,2 ≠ 0,3). Decimal128 wird von Spring Data direkt auf BigDecimal abgebildet und bleibt lesbar. |
| **30.10.2026** | Belege in GridFS speichern | Dateisystem-Volume; Objektspeicher (S3) | Alle Daten in einer Datenbank: ein Backup, Kontolöschung erfasst auch die Belege, Zugriff nur über das Backend. Ein Objektspeicher lohnt sich erst bei sehr vielen Dateien. |
| **30.10.2026** | Anmeldung über serverseitige Session mit HttpOnly-Cookie | JWT im localStorage; JWT im Cookie | Abmelden macht die Sitzung sofort ungültig (UC-02). Das Cookie ist für JavaScript nicht lesbar und damit vor Diebstahl über XSS geschützt. Von Spring Security ohne Zusatzaufwand unterstützt. Mehrere Server sind nicht geplant. |
| **30.10.2026** | Passwörter mit BCrypt hashen | Argon2, PBKDF2 | Standard in Spring Security und bewährt. Ein späterer Wechsel auf Argon2 ist ohne Zurücksetzen der Passwörter möglich. |
| **30.10.2026** | Zeitgesteuerte Abläufe mit Spring Scheduling im Backend | Cronjob auf dem Server; Quartz | Kein zusätzlicher Dienst nötig. Die Abläufe sind idempotent (nextDueDate, closedAt), damit Neustarts keine doppelten Buchungen erzeugen. |
| **30.10.2026** | Prognose aus wiederkehrenden Buchungen und Durchschnitt der variablen Ausgaben | Statistische Zeitreihenmodelle; Machine Learning | Für Nutzer ohne Finanzwissen nachvollziehbar, funktioniert schon mit wenigen Monaten Daten und ist gut testbar. |
| **30.10.2026** | Betrieb mit Docker Compose: zuerst lokal, später auf eigenem Server mit eigener Domain | Hosting-Plattform (Render, Railway); Cloud (AWS, Azure) | Gleiche Umgebung lokal und produktiv, volle Kontrolle über den Speicherort der Daten (DSGVO), geringe laufende Kosten. |
| **30.10.2026** | System-Mails über externen SMTP-Anbieter in der EU, lokal Mailpit | Eigener Mailserver | Eigene Mailserver landen schnell im Spam und sind wartungsintensiv. Mit dem Anbieter wird ein Auftragsverarbeitungsvertrag (AVV) nach DSGVO geschlossen. |
| **30.10.2026** | Build mit Maven (Backend) und Vite (Frontend) | Gradle; Webpack | Maven ist der verbreitete Standard bei Spring und einfach zu konfigurieren. Vite startet schnell und ist heute Standard für React-Projekte. |

## Anhang

### A. Glossar

*Zentrale Fachbegriffe des Projekts und ihre Bedeutung.*

| **Begriff** | **Definition** |
|---|---|
| | |
| | |

### B. Änderungshistorie

| **Datum** | **Version** | **Änderung** |
|---|---|---|
| [Datum] | 0.1 | Erste Fassung des Dokuments |
