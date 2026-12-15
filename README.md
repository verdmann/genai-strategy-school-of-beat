# KI-Strategie und Agentendesign für eine Musikproduktionsschule

Kursprojekt aus dem Coursera-Kurs „Generative and Agentic AI“ (Dezember 2026, mit 100 % bewertet).
Die „School of Beat“ ist eine **fiktive** Musikproduktionsschule in Berlin. Alle Namen, Preise, E-Mail-Adressen und Links in diesem Repository sind erfunden oder Platzhalter.

Dieses Repository gehört zu meinem Portfolio (Projekt 2). Dort steht die Zusammenfassung auf Deutsch, hier liegen das Originaldokument (Englisch) und der Prototyp.

## Worum geht es?

Wie kann ein Kleinstunternehmen ohne IT-Personal generative KI sinnvoll einsetzen? Das Projekt entwickelt eine Strategie in zwei Stufen (erst Automatisierung, dann ein Online-Kurs aus vorhandenem Unterrichtsmaterial) und entwirft einen KI-Agenten, den „Admissions Assistant“, der Anfragen von Interessent:innen bearbeitet. Den Agenten habe ich als Prototyp in n8n mit Claude umgesetzt und getestet.

## Inhalt

| Pfad | Inhalt |
|---|---|
| `docs/School_of_Beat_GenAI_Strategy_and_Agent_Design.pdf` | Abgabedokument (Englisch): Strategie, Entscheidungen, Risiken, Agentendesign |
| `agent/agent-config.json` | Export der Agentenkonfiguration aus n8n: Anweisungen, Tools, Modell (ohne Zugangsdaten) |
| `agent/school_faq.md` | Mock-FAQ der fiktiven Schule, die Wissensbasis des Agenten |
| `screenshots/` | Testdialog, Eskalations-E-Mail und Eintrag im Anfragen-Log |

## Der Agent in Kürze

- **Aufgabe:** unterstützt die Koordinatorin bei Anfragen von Interessent:innen über den Website-Chat und bei Follow-ups.
- **Ablauf:** klassifiziert jede Anfrage (Frage, Terminwunsch, Beschwerde, Sonstiges), fragt früh nach Name und E-Mail, antwortet nur aus der FAQ, gibt den Buchungslink für ein Kennenlerngespräch und protokolliert jede Anfrage.
- **Eskalation:** bei Beschwerden, sensiblen Themen (z. B. finanzielle Härte, Rabatte), Buchungsproblemen und allem außerhalb der FAQ schickt er der Koordinatorin eine strukturierte E-Mail mit Zusammenfassung, Grund und Empfehlung.
- **Follow-up:** ein geplanter Lauf erinnert nach 3 Tagen ohne Antwort, höchstens zweimal.
- **Technik:** n8n-Agent mit Claude (Sonnet 5.5) und 6 Tools: Wissensbasis (Data Table), Anfragen-Log (4 Operationen, Data Table) und E-Mail (Gmail).

## Testdialog

Ein fiktiver Interessent fragt nach Ausstattung und Preisen, bucht ein Kennenlerngespräch und fragt nach einem Studierendenrabatt.

1. `screenshots/01-chat-faq-antwort.png`: Antwort ausschließlich aus der FAQ
2. `screenshots/02-chat-buchungslink-eskalation.png`: Buchungslink (Dummy) und Eskalation, weil die FAQ zu Rabatten nichts enthält
3. `screenshots/03-eskalations-email.png`: E-Mail an die Koordinatorin
4. `screenshots/04-anfragen-log.png`: Log-Eintrag mit Status „escalated“

## Was der Prototyp nicht kann

- Er wurde nur mit einer Mock-FAQ und einem Testpostfach getestet, nicht mit echten Anfragen.
- Er sendet E-Mails ohne Freigabe. Im Konzept ist ein überwachter Start vorgesehen.
- Einwilligung für Follow-ups und aktive KI-Kennzeichnung sind im Konzept gefordert, im Prototyp aber nicht umgesetzt. Die Regeln stehen nur in den Anweisungen, nicht als technische Sperre.
- Die FAQ wird vollständig in den Kontext geladen. Ein Retrieval-Verfahren (RAG) kommt im Prototyp nicht zum Einsatz.
- Der geplante Follow-up-Lauf ist angelegt, wurde aber nicht durchgespielt.

## Hinweise zu den Dateien

- Das Abgabedokument enthält Screenshots einer früheren Version des Agenten, in der die FAQ als Datei hochgeladen war. `agent-config.json` und der Testdialog zeigen die spätere Version, in der die FAQ und das Anfragen-Log als n8n-Data-Tables angelegt sind.
- In `agent-config.json` sind Koordinator-Adresse und Buchungslink Platzhalter. Die Tabellen- und Task-IDs stammen aus meiner n8n-Instanz und sind außerhalb davon ohne Bedeutung.
- Die Dokumente sind meine eigenen Arbeiten. Eine Lizenz zur Weiterverwendung habe ich nicht vergeben.

## Autorin

Valeria Erdmann, München · [LinkedIn](https://www.linkedin.com/in/valeria-erdmann)
