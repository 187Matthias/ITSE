# Burp Suite Intro

| Kategorie | Wert |
| ---- | ---- |
| Klasse | 5AHITS |
| Verfasser | Xu Matthias Chen |
| Datum | 06.11.2026 |
| Fach | ITSE (Übungen) |
| Link | https://www.franzmatejka.at/htl/doc/ITSI_5/itsi5-lecture/04_burp.html |

## Übung 3.1 (Port Swigger Account)

Der Account wurde erstellt.

## Übung 3.2 (Burp Suite Intro)

- Intercepting a request:
  Der Anleitung folgen um einen Request abzufangen.

- Modifying HTTP requests with Burp Proxy:

<img width="600" height="250" alt="image" src="https://github.com/user-attachments/assets/203baf89-f6fc-4665-bb58-2cee9fdc2ec3" />

<img width="600" height="250" alt="image" src="https://github.com/user-attachments/assets/4b9b8668-e7ae-4b63-842c-4ee02828568d" />

- Set the target scope:
  Die Seite scopen die man haben will und diese dann Filtern in HTTP History bei Proxy.

  <img width="1300" height="137" alt="image" src="https://github.com/user-attachments/assets/b1cd1a2b-7e2f-43dc-a2a5-0408db39c856" />

- Sending a request to Burp Repeater:

  <img width="1652" height="318" alt="image" src="https://github.com/user-attachments/assets/1ce1411c-c99d-4087-94ef-0d92a86ced15" />

## Übung 3.3 (TryHackMe Account)

Der Account wurde erstellt.

## Übung  3.4 (TryHackMe – Neighbour)
### Übung (Neighbour – Vorbereitung)

Über https://tryhackme.com/access OpenVPN auf Kali installieren. Danach mit dem Befehl `sudo openvpn ~/Downloads/username.ovpn` sich mit der LabMachine verbinden. 

Ping test:   
<img width="515" height="203" alt="image" src="https://github.com/user-attachments/assets/5cdc1620-92e9-475b-9ef0-78a3ccebd417" />

### Übung (URL und Quelltext untersuchen)

Auf welcher Verzeichnisdatei man derzeit ist (in dem Fall sind wir in index.php oder login.php). Die daten in dem Formular werden über POST geschickt und werden nicht in der URL angezeigt. Und es gibt einen User = guest mit Password = guest in den Kommentaren dem Code.

Kommentar:   
<img width="787" height="47" alt="image" src="https://github.com/user-attachments/assets/4a975d1f-3a90-40f0-8cdc-2d8537d512db" />

Guest login:   
<img width="1493" height="296" alt="image" src="https://github.com/user-attachments/assets/d60a19d0-7452-4276-8da5-ecd77a643be1" />

### Übung (Die Schwachstelle)

Man muss sich als erstes mit User = guest und Password = guest sich anmelden, da diese im Kommentar der Login Page steht. Danach sieht man in der URL das man mit User = guest angemeldet ist. Wenn man den Wert in der Url auf User = admin setzt kommt man ohne Passwort Abfrage auf die Admin Page.   

<img width="1852" height="252" alt="image" src="https://github.com/user-attachments/assets/4da7c054-ac90-46a9-a59f-c03378ea2438" />


### Übung (Flag und Dokumentation)   

<img width="1571" height="200" alt="image" src="https://github.com/user-attachments/assets/6e2f0bb6-cd64-4a76-a058-be94ac06bc3c" />

Im Code wurde nicht abgefragt, ob der User die Berechtigung hat, diese Seite öffnen zu dürfen (es gibt keine Authorization Abfrage).
`Broken Access Control` heißt dieser Exploit über die URL.

`Serverseitige Berechtigungsprüfung bei jedem Zugriff`: Vor der Auslieferung prüfen, ob das Objekt dem Benutzer aus der Session gehört oder er dafür berechtigt ist.

### Challenge (IDOR in der OWASP Top 10)

Insecure Direct Object Reference hat in den aktuellen OWASP Top 10 (Ausgabe 2025) keinen eigenen Punkt. Es fällt unter `Broken Access Control`. Diese Kategorie steht weiterhin auf Platz 1.

#### Reales Beispiel: First American Financial (2019)

Der US-Versicherer für Immobilientitel First American betrieb ein webbasiertes Dokumentensystem. Jedes Dokument bekam eine fortlaufende Nummer, die direkt in der URL stand (z. B. `DocumentID=000000121`). Ein Immobilienentwickler bemerkte, dass er fremde Dokumente öffnen konnte, wenn er in einem gültigen Link nur eine Ziffer änderte.

KrebsOnSecurity bestätigte den Fund im Mai 2019. Rund **885 Millionen Dateien** aus bis zu 16 Jahren waren ohne Anmeldung abrufbar, darunter Kontonummern, Kontoauszüge, Hypotheken- und Steuerunterlagen, Sozialversicherungsnummern und Führerscheinbilder. Fachleute (u. a. von HackerOne) stuften den Fall als IDOR ein. Danach ermittelte die US-Börsenaufsicht SEC, und die New Yorker Finanzaufsicht (NYDFS) schloss mit dem Unternehmen eine Einigung (Consent Order).

**Kern des Problems:** Der Server prüfte nur, ob die Dokument-ID existiert, aber nicht, ob der Anfragende das Dokument sehen darf. Die fortlaufenden IDs machten das massenhafte Abrufen zusätzlich leicht.



