# Lastenheft — Open IAM Janssen Adapter

**Version:** 0.1.0

**Status:** Draft

**Datum:** 2026-12-20

<!--
**Version:** 0.1.0 (`Major.Minor.Patch`). Ab `Accepted` ist der Bump der
Fußabdruck des Change Requests; **welche Stelle** steigt, deklariert dein Repo
in `harness/conventions.md`.
-->

<!--
**Status:** Draft | In Review | Accepted — gilt dem **Dokument**, nicht der
einzelnen Anforderung. Vor `Accepted` frei änderbar, ohne Change Request, ohne
Historie-Zeile; ab `Accepted` ist jede Änderung eine Vertragsänderung.
-->

## 1. Zweck und Geltungsbereich

Open IAM Janssen Adapter ist eine unabhängig veröffentlichbare Bibliothek zur Provisionierung
von Identitäten, Gruppen und erlaubten Attributen im Janssen Server (Komponente `jans-scim`).
Open IAM bestimmt Sollzustand, Freigaben, Übernahme und Verifikation. Der Adapter setzt
ausschließlich die freigegebene Zielvorgabe um und implementiert den öffentlichen Zielvertrag
(`ProvisioningTarget`); keine eigene Runtime, keine eigene Datenbank, keine Änderungen am Kern.

Der Adapter adressiert den Janssen Server **als Provisionierungsziel** über die SCIM-2.0-Schnittstelle
der Komponente `jans-scim` (Endpunktprefix `/jans-scim/restv1/v2`, Ressourcen `Users` und `Groups`,
SCIM gemäß RFC 7642/7643/7644, Version gepinnt). Der Janssen Server kann in derselben Installation
zusätzlich als Identity Provider über den generischen OIDC-Adapter des Frameworks dienen; Anmeldung,
MFA (inkl. FIDO2) und Single Sign-on sind Aufgabe des Janssen Servers und **nicht** Gegenstand
dieses Lastenhefts.

Bezugsgrundlage: <https://github.com/ida-open/open-iam> (SPEC-137, SPEC-138, SPEC-139, SPEC-140,
SPEC-141, SPEC-150, SPEC-156, ADR-0018; LH-FA-46 Bestandsaufnahme der Zielsysteme und verwaiste
Konten).

**Geltungsbereich im Ziel:**

- Ein Janssen-Server-**Ableger (Installation)** je Zielbindung; die `jans-config-api` und weitere
  Verwaltungskomponenten bleiben außerhalb.
- Eine Janssen-Installation ist kein Open-IAM-Mandant. Die Mandanten der Open-IAM-Installation
  gehören zu deren Datenhaltung; welchen ein Auftrag meint, trägt der Aufruf.
- Physisches Löschen ist nicht vorgesehen.

**Abgrenzung zum SCIM-2.0-Connector des Kerns:** Der Janssen Server spricht SCIM nativ; Identitäten
und Gruppen lassen sich über den generischen SCIM-2.0-Connector des Kern-Repos provisionieren.
Dieser Adapter deckt die Bestandteile ab, die außerhalb des RFC-Kernschemas liegen, und setzt
diese voraus:

1. **Erweiterungsattribute:** Custom Attributes mit Erweiterungs-Kennzeichen in einer
   instanzabhängigen Erweiterungs-URI mit Positivliste und Schemaprüfung (LH-FA-11).
2. **Ziel-seitige Ownership-Kennzeichnung:** das Eigentumsmerkmal zur
   Fremdübernahme-Verhinderung als Custom Attribute im Ziel (LH-FA-12).
3. **Dokumentierte Zielsemantik:** PUT-Abweichung (`null` = unverändert, leeres Array = leeren),
   sequenzielle PATCH-Anwendung, 409/400-Mapping und Scope-Minimalität als geprüfte
   Zielbindung (LH-FA-10/11, RB-03/04).

Der Adapter provisioniert ausschließlich Objektarten, für die ihn die Zielbindung benennt; die
Doppelbindung desselben Ziels für dieselbe Objektart mit dem Kern-SCIM-Connector ist
ausgeschlossen (LH-RB-05).

## 2. Stakeholder

| Stakeholder                | Erwartung                               |
| -------------------------- | --------------------------------------- |
| Maintainer                 | Unabhängige Releases                    |
| IAM-Betreiber              | Sichere, überprüfbare Provisionierung   |
| Janssen-Administrator      | Delegierte Rechte und geschützte Konten |
| Sicherheitsverantwortliche | Keine unkontrollierte Rechtevergabe     |

## 3. Funktionale Anforderungen

<!--
Regeln dieser Sektion: ID-Schema `LH-FA-<NN>`. Jede Anforderung trägt drei
Pfade — Happy · Boundary · Negative — plus Out-of-Scope. Eine Anforderung,
deren Bedarf ersatzlos entfällt, wird nicht gelöscht, sondern trägt den
Vermerk *zurückgezogen* im Titel; die Nummer bleibt vergeben.
-->

### LH-FA-01 — Einbindung als Provisionierungsziel

**Beschreibung:** Der Adapter implementiert den öffentlichen Zielvertrag ohne Änderungen am Kern.

**Akzeptanzkriterien:**

- **Happy Path:** Given kompatible Komposition, when ein Ziel registriert wird, then ist der
  Zieltyp `janssen` verfügbar.
- **Boundary:** Given mehrere Zielbindungen auf verschiedene Janssen-Installationen, when
  Aufträge ausgeführt werden, then bleiben Sitzungen und Bestände getrennt.
- **Negative:** Given inkompatible Janssen-Version oder abweichendes SCIM-Schema, when die
  Bindung geprüft wird, then wird der Adapter nicht freigegeben.

**Out-of-Scope:** Kernänderungen; ein Janssen-OIDC-Verbund über dieses Artefakt.

### LH-FA-02 — Betreiberbindung, Installation und Zugang

**Beschreibung:** Zugriffe erfolgen ausschließlich über freigegebene Gegenstellen und delegierte
technische Rechte. Die Zielbindung nennt Installations-Adresse und technische Identität. Die
technische Identität ist ein dedizierter OAuth-2.0-Client, der Träger-Tokens nur mit den
mindestens benötigten SCIM-Scopes (`https://jans.io/scim/users.read`,
`https://jans.io/scim/users.write`, `https://jans.io/scim/groups.read`,
`https://jans.io/scim/groups.write`) erhält; Scopes für FIDO-Ressourcen, Bulk und
Root-Suche sind unzulässig, ebenso ein Client mit Administrationsrechten auf die
`jans-config-api`. Die Schutzstufe `BYPASS` der SCIM-API ist unzulässig. Zugangsdaten
ausschließlich über den Secret-Port, nie aus Quelltext oder Repository.

**Akzeptanzkriterien:**

- **Happy Path:** Given gültige Bindung, when ein Auftrag ausgeführt wird, then wird nur die
  gebundene Janssen-Installation angesprochen.
- **Boundary:** Given ein Wechsel der Installations-Adresse im Ziel, when derselbe Auftrag erneut
  läuft, then bleibt die Zuordnung über die stabile Kennung erhalten.
- **Negative:** Given ungültigen oder abgelaufenen Token oder fehlenden Scope, when ein Schreiben
  verlangt wird, then werden keine Änderungen durchgeführt.

**Out-of-Scope:** Verwaltung der Janssen-Administratoren; Konfiguration von Agama-Flows,
OpenID-Clients, Auth-Richtlinien und der `jans-config-api`.

### LH-FA-03 — Abbildungsprüfung

**Beschreibung:** Nicht unterstützte Ressourcen, Attribute und Zuordnungen werden vor Ausführung
abgelehnt. Abbildbar sind die SCIM-Kernattribute von `Users` (userName, name, E-Mail, active),
die Gruppenressource `Groups` sowie freigegebene Erweiterungsattribute (Custom Attributes).

**Akzeptanzkriterien:**

- **Happy Path:** Given gültige Benutzerabbildung, when `checkMapping` aufgerufen wird, then wird
  sie ohne Netzwerk geprüft.
- **Boundary:** Given ein Grenzfall, when der Vertrag ausgeführt wird, then bleiben fehlende
  optionale Felder unverändert.
- **Negative:** Given ein Schutzfall, when er erkannt wird, then erzeugen gesperrte Felder
  (Passwort, FIDO-/FIDO2-Geräte, OAuth-Clients, Agama-Flows, Konfigurationsobjekte) Verstöße mit
  Feldpfad.

**Out-of-Scope:** beliebige SCIM-Ressourcen und Endpunkte; LDAP-Direktzugriff; Bulk-Endpunkt;
Zugriff auf die `jans-config-api`.

### LH-FA-04 — Istzustand und Kontenidentifikation

**Beschreibung:** Konten werden eindeutig identifiziert; Namenswiederverwendung darf keine fremden
Konten übernehmen. Stabile Kennung ist die Janssen-`inum`; `userName` und E-Mail sind
Abgleichsmerkmale, nicht Identität.

**Akzeptanzkriterien:**

- **Happy Path:** Given verwaltetes Konto, when `readState` aufgerufen wird, then werden Kennungen,
  Zustand und Differenzen geliefert.
- **Boundary:** Given umbenanntes Konto (geänderter `userName`), when der Vorab-Abgleich läuft,
  then wird es über die stabile Kennung erkannt.
- **Negative:** Given mehrdeutige Treffer im Vorab-Abgleich, when geschrieben werden soll, then
  findet kein Schreiben statt.

**Out-of-Scope:** automatische Übernahmeentscheidung.

### LH-FA-05 — Kontenanlage und Attributpflege

**Beschreibung:** Der Adapter legt Benutzer gemäß Auftrag an (SCIM `POST /Users`) und setzt
erlaubte Attribute. Das initiale Passwort ist ein Zufallssecret, das nie zurückgemeldet,
protokolliert oder persistiert wird; die reguläre Anmeldung erfolgt über den Identity Provider
bzw. die vorgesehene Login-Methode.

**Akzeptanzkriterien:**

- **Happy Path:** Given freigegebener Anlageauftrag, when `apply` ausgeführt wird, then entsteht
  genau das verlangte Konto in der gebundenen Installation.
- **Boundary:** Given erneuter Auftrag für dasselbe Konto, when er erneut ausgeführt wird, then
  entsteht kein zweites Konto.
- **Negative:** Given fehlender Eigentumsnachweis, when ein fremdes Konto betroffen wäre, then
  verhindert der Adapter die Änderung.

**Out-of-Scope:** Passwortvergabe außer dem einmaligen Zufallssecret, Verwaltung von FIDO-/Passkey-
Geräten, Ausgabe von OAuth-/SCIM-Clients; die technische Identität des Adapters richtet die
Einrichtung der Zielumgebung ein.

### LH-FA-06 — Aktivierung und Deaktivierung

**Beschreibung:** Der Adapter setzt den verlangten Kontenzustand über das SCIM-Attribut `active`
um; der Lebenszyklus (Eintritt, Sperre, Austritt) bleibt Sache von Open IAM.

**Akzeptanzkriterien:**

- **Happy Path:** Given verwaltetes aktives Konto, when `DISABLED` verlangt wird, then wird es
  deaktiviert.
- **Boundary:** Given bereits deaktiviertes Konto, when derselbe Auftrag wiederholt wird, then
  erfolgt kein unnötiger Schreibzugriff.
- **Negative:** Given geschütztes Konto (technische Identität, Positivlisten-Eintrag), when es
  nicht auf der Positivliste geführt wird, then wird es nicht geändert.

**Out-of-Scope:** physisches Löschen; sofortige Beendigung bestehender Sitzungen und Token.

### LH-FA-07 — Gruppenzuordnungen

**Beschreibung:** Direkte Benutzerzuordnungen zu bestehenden freigegebenen SCIM-Gruppen werden
abgeglichen (Ressource `Groups`, Mitgliederverwaltung).

**Akzeptanzkriterien:**

- **Happy Path:** Given freigegebene Gruppe, when eine Zuordnung verlangt wird, then wird die
  direkte Mitgliedschaft hergestellt.
- **Boundary:** Given nicht verwaltete Gruppen, when der Abgleich läuft, then bleiben sie
  unverändert.
- **Negative:** Given privilegierte oder nicht freigegebene Gruppe, when sie betroffen wäre, then
  wird sie nicht verändert.

**Out-of-Scope:** Anlage und Pflege von Gruppen selbst, soweit nicht freigegeben; Verschachtelung
und indirekte Rechteableitung.

### LH-FA-08 — Bestandsaufnahme

**Beschreibung:** Konten und Gruppen im vereinbarten Geltungsbereich werden vollständig und ohne
Schreibzugriff aufgezählt (SCIM-Filterung, Seitenvertrag); verwaiste Konten sind erkennbar.

**Akzeptanzkriterien:**

- **Happy Path:** Given mehrere Konten, when `listAccounts` aufgerufen wird, then werden alle
  Konten gemäß Seitenvertrag geliefert (SCIM-Paginierung über `startIndex` und `count`;
  `itemsPerPage` ist Antwortfeld des Ziels).
- **Boundary:** Given leerer Bestand, when er aufgezogen wird, then wird er von einem Fehler
  unterschieden.
- **Negative:** Given abgeschnittenes Suchergebnis, when es erkannt wird, then wird es nicht als
  vollständig ausgegeben.

**Out-of-Scope:** Inventarisierung von FIDO-Geräten, Agama-Flows, Konfigurationsobjekten und
OAuth-Clients.

### LH-FA-09 — Sichere Auftragsausführung

**Beschreibung:** Jeder Schreibschritt respektiert die Freigabe und Sperren der ApplySession.

**Akzeptanzkriterien:**

- **Happy Path:** Given freigegebener Auftrag, when ein Schreibschritt ansteht, then wird die
  Sitzung vor dem Schreiben geprüft.
- **Boundary:** Given STOP nach Teilerfolg, when die Sitzung unterbrochen wird, then werden keine
  weiteren Änderungen ausgeführt.
- **Negative:** Given unbekannter Ausgang, when er eintritt, then führt er nicht zu blindem
  Wiederholen.

**Out-of-Scope:** eigene Auftragswarteschlange; der SCIM-Bulk-Endpunkt.

### LH-FA-10 — Fehler und Schutzgrenzen

**Beschreibung:** Fehler werden vertragsgemäß klassifiziert; geschützte Konten und Gruppen bleiben
unberührt. HTTP-Statuscodes und SCIM-Fehlerdetails werden auf die Fehlercodes des Vertrags
abgebildet, ohne Secrets oder interne Angaben weiterzugeben. Bekannte Ziel-Semantik: 409 bei
Doppelanlage bzw. belegtem `userName` (`DuplicateEntryException`), 400 bei
Validierungsverstößen (INVALID_VALUE, MUTABILITY), ID-Mismatch zwischen Pfad und Ressource bei
PUT wird abgewiesen.

**Akzeptanzkriterien:**

- **Happy Path:** Given HTTP- oder SCIM-Fehler, when eine Antwort ausgewertet wird, then wird ein
  bereinigter Vertragsfehler geliefert.
- **Boundary:** Given Teilerfolg eines Auftrags, when er gemeldet wird, then wird er nicht als
  vollständiger Erfolg gemeldet.
- **Negative:** Given Timeout nach dem Schreiben, when es eintritt, then wird es als unbekannter
  Ausgang behandelt.

**Out-of-Scope:** eigene Freigabe- oder Lebenszykluslogik.

### LH-FA-11 — Erweiterungsattribute

**Beschreibung:** Freigegebene Custom Attributes werden gemäß Auftrag gesetzt (SCIM-PATCH am
`Users`-Objekt gemäß RFC 7644; Operationen werden serverseitig sequenziell angewendet, das
Endergebnis abschließend validiert). Custom Attributes müssen im Ziel als Erweiterungsattribute
registriert sein („Include in SCIM Extension"); die Erweiterungs-URI ist Bestandteil der
Zielbindung, Standard ist aus Kompatibilität
`urn:ietf:params:scim:schemas:extension:gluu:2.0:User`.
Die zulässigen Attribut-URIs stehen in der Positivliste; der Schemata-Katalog des Ziels wird vor
der Ausführung geprüft (`GET /Schemas`).

**Abweichung PUT:** `PUT /Users/{id}` übernimmt `null`-Werte als unverändert und leert
mehrwertige Attribute bei leerem Array. Einzelwert-Löschungen erfolgen daher ausschließlich über
PATCH, nie über `null` in PUT.

**Akzeptanzkriterien:**

- **Happy Path:** Given freigegebenes Erweiterungsattribut, when es verlangt wird, then erhält das
  Konto genau dieses Attribut.
- **Boundary:** Given bereits konformer Attributwert, when derselbe Auftrag wiederholt wird, then
  erfolgt kein unnötiger Schreibzugriff.
- **Negative:** Given Attribut außerhalb der Positivliste oder nicht im Zielschema, when es
  verlangt wird, then wird der Auftrag abgewiesen.

**Out-of-Scope:** Anlage und Änderung des Attribut-Schemas im Ziel (`jans-config-api`); Agama-Flows.

### LH-FA-12 — Ownership-Kennzeichnung

**Beschreibung:** Der Adapter kennzeichnet von Open IAM verwaltete Objekte über ein dediziertes
Custom Attribute an Benutzern und Gruppen (Schlüssel fest, Werte aus dem Auftrag), damit der
Eigentumsnachweis (LH-FA-05) und der Bestandsabgleich ohne Annahmen über Namensräume funktionieren.
Das Ownership-Attribut muss im Ziel als Custom Attribute mit Erweiterungs-Kennzeichen registriert
und in der Positivliste geführt sein. Für Gruppen ist die Erweiterungsfähigkeit vor Freigabe am
Schemata-Katalog zu prüfen (`GET /Schemas`); steht keine Gruppen-Erweiterung bereit, erfolgt die
Eigentumszuordnung für Gruppen modellseitig über die stabile Kennung.

**Akzeptanzkriterien:**

- **Happy Path:** Given verwaltetes Objekt, when es angelegt wird, then trägt es die
  Eigentums-Merkmale.
- **Boundary:** Given Objekt ohne Merkmale mit gleichem Namen, when der Vorab-Abgleich läuft,
  then wird es als fremd behandelt.
- **Negative:** Given widersprüchliche oder fremde Merkmale, when sie gelesen werden, then führt
  das Schreiben nicht zur Übernahme.

**Out-of-Scope:** beliebige, vom Kunden frei konfigurierbare Zusatzattribute; vom Janssen Server
selbst verwaltete Systemattribute.

## 4. Nichtfunktionale Anforderungen und Randbedingungen

### LH-QA-01 — Sicherheit

**Anforderung:** TLS mit Hostprüfung; delegierte Rechte, keine globalen Admin-Zugangsdaten;
Schutzstufe `BYPASS` der SCIM-API ist ausgeschlossen.

**Nachweis:** Negativtests für Zertifikat, fremde Gegenstelle und geschützte Objekte.

### LH-QA-02 — Mandantentrennung

**Anforderung:** Keine gemeinsam genutzten Sitzungen oder personenbezogenen Logs.

**Nachweis:** Zwei Bindungen und Logprüfung.

### LH-QA-03 — Ressourcenlimits

**Anforderung:** Begrenzte Antwortgrößen, Laufzeiten und Bestände; SCIM-Seitengrößen begrenzen;
die dokumentierten Performance-Grenzen der Gruppen-Endpunkte respektieren.

**Nachweis:** Grenztests; konkrete Abnahmewerte vor Freigabe festlegen.

### LH-QA-04 — Vertragskompatibilität

**Anforderung:** Öffentliche API und Ziel-Port-Contract-Testkit (`open-iam-testing`) verwenden.

**Nachweis:** Alle anwendbaren TGT-CT-Fälle der Vertrags- und Isolationsfälle bestehen.

### LH-QA-05 — Reale Integrationstests

**Anforderung:** Reproduzierbare Janssen-Testinstallation mit installierter SCIM-Komponente und
synthetischen Konten; Anlage, Sperre, Gruppen, Erweiterungsattribute und Wiederholung gegen die
echte Instanz prüfen, analog `make keycloak-e2e-embedded`. Der Lauf weist die OpenAPI-Beschreibung
der gepinnten Version gegen die implementierten Endpunkte ab.

**Nachweis:** E2E-Lauf gegen gepinntes Janssen-Container-Image.

### LH-QA-06 — Dokumentation

**Anforderung:** Bindung, Client-Scopes, unterstützte Janssen-Version, Schema-Erweiterung, Grenzen
und Wiederanlauf dokumentieren.

**Nachweis:** Integration anhand Anleitung nachvollziehen.

### LH-QA-07 — Redaction und Bedrohungsregister

**Anforderung:** Kein Secret, Token, Zufallspasswort oder interne Fehlermeldung des Ziels in Logs,
Audit oder Berichten; Eintrag im Bedrohungsregister der Provisionierungsziele mit den Risiken von
SCIM-Clients, Schutzstufe `BYPASS`, Attribut-Schema-Drift und Attribut-Spoofing
(Ownership-Merkmale im Ziel).

**Nachweis:** Log- und Auditprüfung; Register-Sicht.

### LH-RB-01 — Library-First

**Anforderung:** Keine eigene Runtime, Datenbank oder Kernänderung.

**Nachweis:** Abhängigkeitsprüfung.

### LH-RB-02 — Lizenz

**Anforderung:** MIT für eigenständigen Adapter vorgesehen; Janssen-Testimage separat betreiben.

**Nachweis:** Lizenzprüfung aller Abhängigkeiten und Testimages.

### LH-RB-03 — Schnittstelle

**Anforderung:** SCIM-2.0-Schnittstelle der Komponente `jans-scim` (Endpunktprefix
`/jans-scim/restv1/v2`, RFC 7642/7643/7644) als Kandidat; Authentisierung der technischen
Identität als OAuth-2.0-Client mit Bearer-Tokens und minimalen SCIM-Scopes; Zugangsdaten
ausschließlich über den Secret-Port. Schemata-Katalog und unterstützte Janssen-Version vor
Freigabe gegen eine reale Installation bestätigen.

**Nachweis:** API-Vertrag und unterstützte Janssen-Version vor Freigabe bestätigen.

### LH-RB-04 — Rechte im Ziel

**Anforderung:** Die technische Identität erhält nur die vier minimalen SCIM-Scopes für
`Users` und `Groups`; Scopes für FIDO-Ressourcen, Bulk und Root-Suche bleiben verwehrt; die
Positivliste für Konten, Gruppen und Erweiterungsattribute ist Bestandteil der Zielbindung.

**Nachweis:** Prüfung der Client-Scopes gegen die Positivliste; Negativtest mit überhöhten
Rechten.

### LH-RB-05 — Abgrenzung zum SCIM-2.0-Connector des Kerns

**Anforderung:** Nutzt die Komposition den SCIM-2.0-Connector des Kern-Repos gegen den Janssen
Server, deckt dieser Identitäten und Gruppen ab. Dieser Adapter ist die Erweiterung für
Erweiterungsattribute, Custom Attributes und die Ziel-seitige Ownership-Kennzeichnung; beide
Zielbindungen dürfen dasselbe Ziel nicht gleichzeitig für dieselbe Objektart führen.

**Nachweis:** Doppelbindung im Test abgewiesen.

## 5. Globale Out-of-Scope-Punkte

Anmeldung, MFA, FIDO2-Authentisierung und Single Sign-on im Janssen Server (IdP-Rolle; der
generische OIDC-Adapter des Frameworks prüft nur Token), Passwortvergabe außer dem einmaligen
Zufallssecret, Verwaltung von FIDO-/Passkey-Geräten, OAuth-Clients, Agama-Flows und
Konfigurationsobjekten über die `jans-config-api`, Cedarling-Policy-Entscheidungen, LDAP-Direktzugriff
und Schemaänderungen im Ziel, Administrationsoberflächen, Auditing auf Janssen-Seite,
Benutzeroberflächen, physisches Löschen, Quelladapter.

## 6. Glossar

- **Janssen Server:** Open-Source-IAM unter der Linux Foundation mit OAuth 2.0, OIDC, SAML 2.0,
  FIDO2, SCIM und UMA 2.0.
- **jans-scim:** SCIM-2.0-Komponente des Janssen Servers (Endpunktprefix `/jans-scim/restv1/v2`).
- **jans-config-api:** Verwaltungs-REST-API des Janssen Servers; nicht Teil dieses Adapters.
- **ProvisioningTarget:** Öffentlicher Driven Port von Open IAM.
- **Installation:** Eine Janssen-Server-Installation mit eigener Datenhaltung; kein Open-IAM-Mandant.
- **inum:** Stabile, unveränderliche Janssen-Identifikationsnummer eines Objekts.
- **Agama:** Low-Code-Orchestrierung von Authentisierungsflüssen im Janssen Server.
- **Cedarling:** Eingebetteter Policy Decision Point des Janssen-Projekts; kein
  Provisionierungsziel.
- **Positivliste:** Ausschließlich durch die Abbildung verwaltete Zuordnungen.

## 7. Historie

<!--
Ab Status `Accepted` ist jede Änderung an diesem Dokument eine Vertragsänderung;
sie entsteht nur aus einem Change Request. Fußabdruck pro angenommenem CR:
Version-Bump oben plus eine Zeile hier, mit dem CR unter „Verweis“.
-->