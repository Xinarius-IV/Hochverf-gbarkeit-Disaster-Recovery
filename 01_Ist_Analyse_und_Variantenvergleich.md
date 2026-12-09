# Ist-Analyse und Variantenvergleich – LogiTrack GmbH

## 1. Ist-Analyse

### 1.1 Betriebliche Ausgangslage

Die LogiTrack GmbH ist ein mittelständischer Logistikdienstleister mit 150 Mitarbeitenden. An sechs Tagen pro Woche arbeitet das Unternehmen rund um die Uhr im Schichtbetrieb. Die digitale Auftrags- und Lagerverwaltung und das Kundenportal gehören zur geschäftskritischen IT. Ein längerer Ausfall kann daher den laufenden Betrieb innerhalb einer Schicht und die Arbeit nachfolgender Schichten beeinträchtigen.

### 1.2 Systembestand und Abhängigkeiten

Das ERP-System, die PostgreSQL-Datenbank und das Webportal für Kunden laufen auf **einem physischen Server im eigenen Serverraum**.

| Bestandteil | Funktion im betrachteten Betrieb |
| --- | --- |
| ERP-System | Unterstützt die digitale Bearbeitung von Aufträgen und die Lagerverwaltung. |
| PostgreSQL-Datenbank | Stellt den angebundenen Anwendungen die Daten zum Lesen und Schreiben bereit. |
| Webportal | Bietet Kunden einen externen Zugang zu den Online-Funktionen des Unternehmens. |

Der Host ist ein **Single Point of Failure (SPOF)**. Ein einzelner Defekt an einer zentralen Hostkomponente wie dem Mainboard kann alle drei Dienste gleichzeitig unterbrechen. Die konkreten Datenflüsse zwischen ERP, PostgreSQL und Kundenportal sowie weitere Schnittstellen sind offen.

### 1.3 Dokumentierter Ausfall und betriebliche Folgen

Ein Festplatten- und Netzteilausfall führte laut Projektauftrag zu **14 Stunden Stillstand** und einem hohen finanziellen Schaden. Die genaue Schadenssumme, der zeitliche Ablauf der Wiederherstellung und ein möglicher Datenverlust sind offen.

Bei einem solchen Ausfall stehen die digitale Auftragsbearbeitung und die Lagerbuchungen im ERP vorübergehend still. Kunden verlieren den Zugriff auf das Portal. Offene Aufträge und Lagerbuchungen können sich stauen und nach dem Wiederanlauf zu zusätzlichem Aufwand führen. Ob die Fachbereiche während des Stillstands auf Ersatzprozesse ausweichen konnten, ist offen.

### 1.4 Ausfallpunkte und Wiederherstellungsrisiken

| Bereich | Befund zum Ist-Zustand | Mögliche Auswirkung |
| --- | --- | --- |
| Festplatten und Speicher | Ein Festplattenausfall ist dokumentiert. Speicheraufbau und Laufwerksredundanz sind offen. | Fällt der produktive Speicher aus, können Systemdateien oder Geschäftsdaten unzugänglich werden. Bei beschädigten Daten kann eine Wiederherstellung nötig sein. |
| Netzteil und Stromversorgung | Ein Netzteilausfall ist dokumentiert. Redundante Netzteile, unabhängige Stromkreise und eine unterbrechungsfreie Stromversorgung (USV) sind offen. | Ein vollständiger Verlust der Stromversorgung stoppt den Host und seine Dienste. |
| Serverraum | Der Produktivserver steht im eigenen Serverraum. Ob Ausweichkapazitäten außerhalb des Raums bereitstehen, ist offen. | Brand, Wassereintritt oder ein Ausfall der Kühlung können den gesamten Betrieb in diesem Raum unterbrechen. |
| Datenbank und Anwendungsbetrieb | PostgreSQL und die Anwendungen laufen auf dem gemeinsamen Host. Standby, Replikation und Mechanismen zum Wiederanlauf einzelner Dienste sind offen. | Ein Ausfall des Datenbankdienstes kann datenbankabhängige Funktionen auch bei laufendem Server unterbrechen. |
| Wartung und Updates | Wartungsfenster und die Möglichkeit, Updates ohne Betriebsunterbrechung einzuspielen, sind offen. | Erfordert ein planmäßiges Update einen Neustart des Hosts, stehen alle drei Dienste auf diesem Server vorübergehend still. Ein fehlerhaftes Update kann die Unterbrechung verlängern. |
| Netzwerk und externe Erreichbarkeit | Netzplan, Zugangspfade und deren Redundanz sind offen. | Ein Fehler an einem nur einmal vorhandenen Switch, Gateway oder Internetanschluss kann Arbeitsplätze vom System trennen oder das Kundenportal von außen unerreichbar machen. |
| Datensicherung und Wiederherstellung | Sicherungsintervall, Aufbewahrungsort, Schutz vor Veränderung oder Löschung und Ergebnisse von Wiederherstellungstests sind offen. | Bei Fehlbedienung, Datenkorruption oder Ransomware kann eine intakte Sicherung erforderlich sein. Wenn Sicherungen denselben Ausfallbereich oder dieselben kompromittierten Zugänge teilen, können sie zusammen mit dem Produktivsystem verloren gehen. |
| Monitoring und Notfallorganisation | Offen sind die automatische Erkennung, die Alarmierungswege, die verbindlichen Zuständigkeiten, die Erreichbarkeit im Störungsfall und das Vorliegen eines Notfallhandbuchs. | Werden Störungen spät erkannt oder Zuständigkeiten erst im Ernstfall geklärt, kann sich der Wiederanlauf verzögern. Das ist bei einem Ausfall am Samstagabend besonders relevant. |

### 1.5 Abgleich mit den Zielvorgaben

| Vorgabe | Bedeutung für LogiTrack | Befund |
| --- | --- | --- |
| **RTO ≤ 30 Minuten** (Recovery Time Objective) | Ab Beginn der Störung sollen die betroffenen geschäftskritischen Funktionen innerhalb von 30 Minuten wieder nutzbar sein. | Der dokumentierte Stillstand von 14 Stunden lag **13 Stunden und 30 Minuten** über dem künftigen Zielwert. |
| **RPO ≤ 15 Minuten** (Recovery Point Objective) | Der letzte konsistente, wiederherstellbare Datenstand darf beim Ausfall höchstens 15 Minuten zurückliegen. | Für die Bewertung fehlen der wiederhergestellte Datenstand zum Vorfall und Angaben zu Sicherungen und gegebenenfalls Replikation. |

Für den Umbau stehen **höchstens 25.000 € einmalig** und **höchstens 800 € pro Monat** für laufende Cloud- und Betriebskosten zur Verfügung. Beide Grenzen gelten für die spätere Bewertung der Lösungsvarianten.

### 1.6 Offene Nachweise für die weitere Planung

| Thema | Zu erhebende Angaben und Nachweise |
| --- | --- |
| Hardware und Standort | Server- und Speicherinventar, Redundanz der Datenträger und Stromversorgung, Standortpläne mit Brandabschnitten und gemeinsam genutzter Infrastruktur. |
| Software und Wartung | Betriebssystem und gegebenenfalls Virtualisierung, ERP- und PostgreSQL-Versionen, Dienste und Schnittstellen des Kundenportals, technische Startreihenfolge, Wartungsfenster und Dauer etwaiger Betriebsunterbrechungen bei Updates. |
| Netzwerk | Aktueller Netzplan mit internen und externen Zugriffspfaden, Switches, Firewall, Internetanbindungen sowie DNS- und Authentifizierungsabhängigkeiten, soweit vorhanden. |
| Auslastung und Datenvolumen | Größe, Wachstum und Änderungsrate der Datenbank, Spitzenwerte für Prozessorlast, Arbeitsspeicher und Datenträgerzugriffe sowie verfügbare Bandbreite. Diese Werte sind Grundlage für die Dimensionierung der Ausweichumgebung und die Abschätzung der Wiederherstellungsdauer. |
| Sicherung und Wiederanlauf | Sicherungs- und gegebenenfalls Replikationsprotokolle, Speicherorte und Zugriffsrechte, Zeitpunkt des letzten erfolgreichen Wiederherstellungstests und dabei gemessene Zeiten. |
| Vorfall und Notfallorganisation | Zeitpunkt der Störung, Erkennung und Alarmierung, Beginn der Wiederherstellung, Zeitpunkt der betrieblichen Freigabe und Zeitpunkt des letzten konsistenten Datenstands. Zur Bestandsaufnahme gehören vorhandene Wiederanlaufabläufe, Verantwortlichkeiten, Bereitschaftsregelung und mögliche Ersatzprozesse der Fachbereiche. |

### 1.7 Anforderungen für den Architekturvergleich

- **Ausfall eines Hosts und Ausfall des Serverraums prüfen.** Für beide Szenarien muss die Variante einen Wiederanlaufpfad für ERP, PostgreSQL und Kundenportal vorsehen. Beim Totalausfall des Serverraums müssen die dafür benötigten Systeme und Daten außerhalb des betroffenen Raums verfügbar sein.
- **RTO und RPO anhand von Ausfallproben belegen.** Für die Wiederanlaufzeit zählt die fachliche Nutzbarkeit, etwa wenn ein Testauftrag im ERP bearbeitet, eine Lagerbuchung durchgeführt und das Kundenportal von außen aufgerufen werden kann. Testbuchungen mit Zeitstempel zeigen, bis zu welchem Zeitpunkt die Daten konsistent wiederhergestellt wurden.
- **Störungen automatisch erkennen und melden.** Die Alarmierung muss die zuständige Person auch während des Schichtbetriebs erreichen. Für beschädigte, gelöschte oder verschlüsselte Daten muss eine getrennt aufbewahrte, gegen Veränderung und Löschung geschützte Sicherung wiederherstellbar sein.

*Grundlage sind die Abschnitte 1 und 3 des Projektauftrags „Hochverfügbarkeit & Disaster-Recovery-Konzept für die LogiTrack GmbH“ (Aufgabe.md), insbesondere AP 1–2 und AP 6–7.*

## 2. Rahmen für den Variantenvergleich

Beide Varianten müssen den Wiederanlauf von **ERP, PostgreSQL und Kundenportal bei Ausfall des Produktionshosts oder des bisherigen Serverraums** vorsehen. Die Zielvorgaben sind **RTO ≤ 30 Minuten** bis zur fachlichen Nutzbarkeit und **RPO ≤ 15 Minuten** für den letzten konsistent wiederherstellbaren Stand der Geschäftsdaten. Die Zeiten im Entwurf sind Planwerte. Die Abnahme erfordert Ausfalltests mit Geschäftsvorgängen und belastbare Angebote innerhalb der beiden eigenständigen Budgetgrenzen von **25.000 € einmalig** und **800 € monatlich**.

| Planungsannahme | Bedeutung für den Entwurf |
| --- | --- |
| **ERP und Portal können an beiden vorgesehenen Betriebsorten ausgeführt werden.** PostgreSQL ist die führende Datenhaltung. | Herstellerfreigabe, Cloud- und Standby-Lizenzrechte sowie externe Schnittstellen sind zu prüfen. ERP- oder Portaldaten außerhalb von PostgreSQL müssen ebenfalls innerhalb des RPO geschützt werden. Konfigurationen, Zertifikate, Anwendungsstände und Anmeldedienste müssen am Ausweichort verfügbar sein. |
| **Für die Kalkulation werden bis zu 80 GiB PostgreSQL-Daten und rund 1 TB durchschnittlich belegter Backup-Speicher angesetzt.** | Die Werte sind Größenannahmen. Datenwachstum, Schreibspitzen, CPU-, RAM- und I/O-Bedarf, WAN-Latenz und Speicherbelegung sind zu messen. |
| **Netzanbindung und Standortzugang lassen sich außerhalb des Produktionsraums absichern.** | Auch bei intakter Ersatzumgebung brauchen verbleibende Arbeitsplätze funktionierende Switches, DNS, Authentifizierung und einen erreichbaren Zugang. Variante A benötigt zusätzlich einen zweiten geeigneten Brandabschnitt. |

## 3. Zwei Lösungsvarianten

### 3.1 Variante A – Lokaler Zwei-Knoten-Cluster mit externem Backup

Zwei Proxmox-VE-Hosts stehen in **getrennten Brandabschnitten**. Jeder Host kann ERP, PostgreSQL und Kundenportal allein unter Spitzenlast ausführen. Die Hosts erhalten je einen lokalen, gespiegelten ZFS-Speicher, eine getrennte USV- und Stromversorgung sowie redundante Netzpfade. Corosync und Speicherreplikation nutzen getrennte Verkehrswege. Firewall, Portalzugang und interne Netzübergänge werden so verteilt, dass der Verlust eines Brandabschnitts den Zugriff auf den verbleibenden Host zulässt.

Ein **Corosync QDevice** bezieht seine Stimme von einem externen qnetd in einem dritten Ausfallbereich. Ein verbliebener Host kann mit dieser Stimme die Mehrheit erreichen. Ein getesteter Watchdog setzt einen Knoten zurück, wenn er seine Berechtigung zum Betrieb der HA-Dienste verliert. So kann Proxmox die VMs nach der Absicherung des alten Hosts auf dem verbliebenen Knoten starten. Der qnetd trägt ausschließlich zur Abstimmung bei. [Proxmox VE Administration Guide, Cluster Manager und QDevice](https://pve.proxmox.com/pve-docs/pve-admin-guide.pdf#page=149).

**RPO und RTO.** Die VM-Datenträger werden im Abstand von fünf Minuten asynchron auf den zweiten Host repliziert. Alle für die Datenbankkonsistenz erforderlichen Dateien einschließlich WAL liegen auf demselben replizierten virtuellen Datenträger. Entscheidend für den RPO ist das Alter des letzten **erfolgreich übertragenen und wiederanlauffähigen** Replikats. Dafür sind Überwachung und eine Startfreigabe mit Datenstandsprüfung vorgesehen. Liegt der verfügbare Stand außerhalb des RPO, meldet der Ablauf einen RPO-Verstoß und fordert eine Entscheidung anhand der verfügbaren Sicherungen. Für Quorum und Absicherung sind 5 Minuten, für den Neustart in der Reihenfolge Datenbank, ERP und Portal 12 Minuten und für die fachliche Prüfung 8 Minuten eingeplant. Das ergibt **25 Minuten Planzeit** und 5 Minuten Reserve. [Proxmox VE Administration Guide, Storage Replication](https://pve.proxmox.com/pve-docs-7/pve-admin-guide.pdf#page=197).

Ein externes, unveränderliches Backup enthält PostgreSQL-Basissicherungen und WAL sowie die für den Wiederaufbau nötigen Anwendungsstände und Konfigurationen. Fällt der gesamte Standort aus, bleibt ein Wiederaufbau aus dem externen Backup möglich. Dafür muss zunächst eine Ersatzumgebung bereitstehen. Für diesen Fall ist in Variante A kein 30-Minuten-Wiederanlauf ausgelegt.

### 3.2 Variante B – Hybrid-Cloud mit automatischem Failover

Im Normalbetrieb laufen ERP, Portal und die schreibende PostgreSQL-Instanz auf einem lokalen Host. In der Hetzner Cloud stehen **zwei vorbereitete Anwendungsumgebungen und zwei laufende PostgreSQL-Standbys** in Nürnberg und Falkenstein. Jede Cloud-Anwendungsumgebung ist für den vollständigen Ausweichbetrieb dimensioniert. Versionen, Konfigurationen und benötigte Geheimnisse werden vorab bereitgestellt und bei jedem Release synchron gehalten. Der gewählte Anbieter dokumentiert beide deutschen Standorte und stellt einen Auftragsverarbeitungsvertrag bereit. Vor Produktivbetrieb sind AVV, Datenflüsse, Zugriffsrechte und Löschkonzept mit den zuständigen Personen zu prüfen. [Hetzner Cloud-Standorte](https://docs.hetzner.com/de/cloud/general/locations/), [Datenschutz und AVV bei Hetzner](https://docs.hetzner.com/de/general/company-and-policy/data-protection-at-hetzner/).

**RPO.** PostgreSQL überträgt WAL direkt an beide Cloud-Standbys. Patroni koordiniert synchrones Streaming mit striktem Modus und einer erforderlichen synchronen Replik. Erfolgreich bestätigte Schreibtransaktionen müssen vor der Bestätigung zusätzlich auf mindestens einer geeigneten Replik dauerhaft geschrieben sein. Beim Verlust des lokalen Hosts wählt Patroni anhand von Quorum und Replikationszustand einen geeigneten Cloud-Knoten. Die zweite Cloud-Datenbank übernimmt die Replikation vom neuen Primary. Verlieren beide Standbys den Kontakt zum Primary, warten Schreibtransaktionen auf eine synchrone Bestätigung. Das schützt die Daten auf Kosten der Schreibverfügbarkeit. Die Anwendung darf die synchrone Bestätigung nicht pro Sitzung oder Transaktion abschalten. Abgebrochene oder vom Client nicht eindeutig bestätigte Buchungen sind beim Test gesondert zu prüfen. [Patroni, Replication modes](https://patroni.readthedocs.io/en/latest/replication_modes.html), [PostgreSQL, Synchronous Replication](https://www.postgresql.org/docs/18/warm-standby.html#SYNCHRONOUS-REPLICATION).

**RTO-Planung.** Zwei Cloud-Zugangsknoten dienen als VPN-Gateways und Reverse-Proxys. Die Proxys sind Ziele eines öffentlichen Portal-Load-Balancers und eines privaten ERP-Load-Balancers. Im Normalbetrieb leiten sie zur lokalen Anwendung weiter. Fällt der lokale Serverraum aus, schalten sie auf den freigegebenen Cloud-Anwendungsstandort um, sobald dessen Bereitschaftstest erfolgreich ist. Die Anwendungen sind vorbereitet. Die regulären DNS-Ziele bleiben bei diesem Rollenwechsel gleich. Für den Ausfall eines Load-Balancers stehen zusätzlich vorbereitete Notfalladressen je Cloud-Standort zur Verfügung. [Hetzner Load Balancer, private Ziele und Standortgrenzen](https://docs.hetzner.com/networking/load-balancers/faq/), [Hetzner Cloud Provider, private Load-Balancer-Schnittstelle](https://registry.terraform.io/providers/hetznercloud/hcloud/latest/docs/resources/load_balancer_network).

Die Abhängigkeit von der WAN-Verbindung ist im Normalbetrieb höher als bei Variante A. Schreibvorgänge im ERP und Portal müssen die zusätzliche Latenz der synchronen WAN-Replikation vertragen. Die Lastprobe umfasst daher Spitzenzeiten, den Ausfall eines WAN-Pfads und den vorübergehenden Verlust beider Pfade. Auch die Zugänge sind von der Cloud-Infrastruktur abhängig. Eine größere Störung beim Cloud-Anbieter kann sie selbst bei intaktem lokalem Host unterbrechen. Beide Varianten benötigen einen vom Produktivzugang getrennten, getesteten Wiederherstellungsweg für logisch beschädigte oder verschlüsselte Daten.

### 3.3 Budgetabgleich für die Vorauswahl

Die Werte sind eine Planrechnung mit **Bruttobeträgen für externe Leistungen** und kalkulatorischen internen Personentagen. Grundlage für umsatzsteuerpflichtige Positionen ist der Regelsteuersatz von 19 %. Der Ansatz setzt voraus, dass die bestehenden Verträge den lokalen Betrieb und beide vorbereiteten Cloud-Umgebungen abdecken. Die Lizenzfreigabe des ERP-Herstellers ist offen. [§ 12 UStG](https://www.gesetze-im-internet.de/ustg_1980/__12.html).

| Einmaliger Aufwand | Variante A | Variante B |
| --- | ---: | ---: |
| Produktionshardware einschließlich Datenträger und Garantie | 9.600 € (zwei Hosts) | 5.000 € (ein Host mit Hardware-Watchdog) |
| Netzwerk, Firewall, USV und Anschlussarbeiten | 6.300 € | 5.400 € |
| Zubehör und Einrichtung der Datensicherung | 1.000 € | 800 € |
| Ausstattung eines mobilen Notfallarbeitsplatzes einschließlich Zugangstechnik (Planwert) | – | 600 € |
| Einrichtung, Migration und Ausfalltests bei 600 € pro Personentag | 5.400 € (9 PT) | 7.200 € (12 PT) |
| Einmalige Reserve | 2.000 € | 2.000 € |
| **Summe** | **24.300 €** | **21.000 €** |
| Abstand zur Obergrenze von 25.000 € | **700 €** | **4.000 €** |

| Monatlicher Aufwand | Variante A | Variante B |
| --- | ---: | ---: |
| Proxmox Basic (zwei belegte Sockel) und externer Quorum-Dienst | 84 € | – |
| Zwei CCX23 für PostgreSQL, zwei CPX32 für Anwendungen, zwei CPX22 für Zugang und zwei IPv4-Adressen (aufgerundet) | – | 337 € |
| Zwei Cloud-Load-Balancer (Planwert) | – | 30 € |
| Zusätzlicher Cloud-Speicher und Verkehr (Planwert) | – | 25 € |
| Externes S3-Backup einschließlich Zugriffen (Planwert) | 50 € | 50 € |
| Strom (0,60 kW bzw. 0,30 kW im Mittel bei 730 Std./Monat und 0,30 €/kWh, aufgerundet) | 132 € | 66 € |
| Zusätzliche WAN-Kosten für die Standortpfade (Planwert) | 100 € | 100 € |
| Separater Mobilfunkvertrag für den Notfallarbeitsplatz (Planwert) | – | 20 € |
| Laufender Betriebsanteil für Wartung und Alarmierung (Planwert) | 140 € | 140 € |
| **Summe pro Monat** | **506 €** | **768 €** |
| Abstand zur Obergrenze von 800 € | **294 €** | **32 €** |

Für den Hosting-Richtwert wurden monatlich netto 85,99 € je CCX23, 35,49 € je CPX32, 19,49 € je CPX22 und 0,50 € je öffentlicher Gateway-IPv4 kalkuliert. Für Variante A wurden 370 € netto je Proxmox-Basic-Abonnement pro Sockel und Jahr sowie 10 € monatlich für die Quorum-VM angesetzt. Tarifbasis **08.12.2026**, Planstand **09.12.2026**. [Hetzner Cloud-Preistabelle für Deutschland](https://docs.hetzner.com/general/infrastructure-and-availability/price-adjustment/), [Hetzner IPv4-Preise](https://docs.hetzner.com/general/infrastructure-and-availability/ipv4-pricing/), [Proxmox-Abonnements](https://www.proxmox.com/en/products/proxmox-virtual-environment/pricing).

Die Notfalladressen in B nutzen die zwei vorhandenen Zugangsknoten und deren IPv4-Adressen. Quorum-Dienst und Aktivierungsdienst laufen auf den bereits kalkulierten Datenbank- bzw. Anwendungsservern. Für DNS, TLS-Zertifikate, Anmeldedienste und den extern erreichbaren Statuskanal setzt die Rechnung nutzbare bestehende Dienste voraus. Der zusätzliche Mobilfunkzugang deckt einen definierten ERP-Notfallarbeitsplatz ab. Für die Standby-Lizenzen, die Unabhängigkeit und Tarife der WAN-Anschlüsse, Wiederherstellungsverkehr und zusätzlichen Speicher bei externen Anwendungsdaten fehlen belastbare Angebote oder Bestandsnachweise. Rolle 4 klärt diese Positionen in der 36-Monats-TCO. Wiederkehrende Mehrkosten von mehr als 32 € im Monat würden bei sonst gleichen Planwerten die Budgetgrenze von B überschreiten.

## 4. Gewichtete Nutzwertanalyse

Bewertet wird von **1 bis 5**. Eine 1 bedeutet eine geringe Eignung, eine 3 eine grundsätzliche Eignung mit relevanten Auflagen und eine 5 eine sehr hohe Eignung im jeweiligen Kriterium. 2 und 4 sind Zwischenstufen. Die gewichteten Punkte ergeben sich aus **Gewicht in Prozent × Bewertung ÷ 5**. Die Gewichte priorisieren die Ausfallsicherheit, weil ein Hardwarevorfall bereits einen langen Produktionsstillstand verursacht hat. Budget und Wiederanlaufziele sind unabhängig vom Punktestand nachzuweisen.

| Kriterium | Gewicht | A | A gewichtet | B | B gewichtet | Begründung |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Räumliche Ausfallsicherheit am Firmensitz | 25 % | 3 | 15 | 5 | 25 | A deckt bei nachgewiesener Trennung den Verlust eines Brandabschnitts ab. B verlagert die Ausweichdienste in zwei deutsche Cloud-Standorte und kann sie bei Verlust des Firmengeländes für Nutzer mit einem unabhängigen Zugang bereitstellen. |
| Fachlicher Wiederanlauf (RTO) | 20 % | 4 | 16 | 4 | 16 | A bietet automatischen VM-Neustart nach Quorum und Fencing. B hält Anwendungsumgebungen und Zugänge für die Umschaltung bereit. Bei beiden müssen Anwendungsstart und fachliche Funktion im Ausfalltest belegt werden. |
| Aktualität der Daten (RPO) | 15 % | 4 | 12 | 5 | 15 | A hängt vom Alter des letzten erfolgreichen asynchronen Replikats ab. B repliziert bestätigte Schreibtransaktionen synchron an eine entfernte Kopie und prüft die Eignung vor einer Promotion. |
| Investition und laufende Kosten | 15 % | 3 | 9 | 3 | 9 | A hat mehr Spielraum im monatlichen Betrieb. B hat mehr Spielraum für die einmalige Investition. Beide Planwerte liegen unter den Grenzen und hängen von noch einzuholenden Angeboten ab. |
| Betriebsaufwand und technische Abhängigkeiten | 15 % | 4 | 12 | 2 | 6 | A hat im Normalbetrieb lokale Datenpfade und eine Clusterplattform. B benötigt WAN-Replikation, abgestimmte VPN-Pfade, Cloud- und lokale Betriebskenntnisse sowie eine abgesicherte Rollensteuerung. |
| Schutz und Wiederherstellbarkeit | 10 % | 4 | 8 | 4 | 8 | Beide Entwürfe sehen isolierte, unveränderliche Sicherungen und verschlüsselte Pfade vor. Für beide bleiben der Wiederherstellungstest und die Kontrolle der Berechtigungen entscheidend. |
| **Gesamtnutzwert** | **100 %** | | **72 / 100** | | **79 / 100** | |

**Empfehlung für Variante B.** Der Vorsprung von 7 Punkten beruht vor allem auf der größeren räumlichen Trennung vom Firmensitz und der synchronen Datenreplikation. Diese Eigenschaften passen zum Notfall eines unbenutzbaren Serverraums. Der höhere Betriebsaufwand und der monatliche Spielraum von 32 € bleiben entscheidende Prüfpunkte.

**Sensitivität der Entscheidung.** Werden 10 Prozentpunkte vom Kriterium räumliche Ausfallsicherheit auf Betriebsaufwand und technische Abhängigkeiten verlagert, erreicht A 74 und B 73 Punkte. A ist damit eine tragfähige Alternative, wenn zwei unabhängige Brandabschnitte verfügbar sind und das Team die lokale Betriebsführung stärker gewichtet. Ergibt die Lastprobe unzureichende ERP-Leistung oder überschreiten belastbare Angebote eine Budgetgrenze, muss B neu dimensioniert oder durch A ersetzt werden, sofern A die Anforderungen erfüllt.

## 5. Zielarchitektur für Variante B

[Detailliertes Architektur- und Netzwerkdiagramm (AP 2)](02_Zielarchitektur.png)

### 5.1 Zonen, Erreichbarkeit und Verbindungen

Die Adressen und Namen sind Planwerte. Bei der Umsetzung sind sie mit dem Bestandsnetz, vorhandenen VPN-Adressräumen und der internen DNS-Zone abzugleichen. Die Cloud-Präfixe gehören zum privaten Hetzner Cloud Network **10.40.0.0/16** in der Netzwerkzone **eu-central**. Subnetze und Host-Firewalls trennen die Zugangs-, Anwendungs- und Datenpfade.

| Zone | Beispieladressierung und Funktion |
| --- | --- |
| Lokaler Standort außerhalb des Produktionsraums | Clients **10.10.10.0/24**, Administration **10.10.99.0/24**. Firewall-Paar mit gemeinsamem LAN-Standardgateway und zwei unabhängigen WAN-Pfaden. Stromversorgung, Namensauflösung und Zugang zum Anmeldedienst liegen außerhalb des Produktionsraums. |
| Bisheriger Serverraum | Anwendung **10.10.20.10** im App-Netz **10.10.20.0/24**, PostgreSQL und etcd **10.10.30.10** im Datennetz **10.10.30.0/24** auf demselben physischen Host. PostgreSQL und Patroni laufen mit Zugriff auf dessen Hardware-Watchdog. |
| Cloud-Zugangsnetz | **10.40.10.0/24**. Zwei Zugangsknoten **.11 (NBG1)** und **.12 (FSN1)** als VPN-Endpunkte und Reverse-Proxys. Privater ERP-LB in FSN1 mit geplanter IP **10.40.10.31** und öffentlicher Portal-LB in NBG1 mit fester Anbieteradresse. Beide LBs erreichen beide Proxys über das private Netz. |
| Cloud-Anwendungsnetz | **10.40.20.0/24**. Warme Anwendungsumgebungen mit ERP und Portal auf **.11 (NBG1)** und **.12 (FSN1)**. |
| Cloud-Datennetz | **10.40.30.0/24**. Je ein PostgreSQL-Standby und ein etcd-Mitglied auf **.11 (NBG1)** und **.12 (FSN1)**. Ressourcen und Datenträger für etcd werden gegenüber PostgreSQL abgesichert. |
| Externe Sicherungsumgebung | Separates AWS-Konto mit S3 in Frankfurt (**eu-central-1**). Versionierung und Object Lock im Compliance-Modus schützen Sicherungsversionen während der Aufbewahrungsfrist. Sicherungsprozess und Wiederherstellung nutzen getrennte Rollen. AWS wird in die Prüfung von AVV, Datenflüssen und Löschkonzept einbezogen. [AWS-Region für S3 in Frankfurt](https://docs.aws.amazon.com/general/latest/gr/s3.html), [Amazon S3 Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html), [AWS Data Processing Addendum](https://docs.aws.amazon.com/whitepapers/latest/navigating-gdpr-compliance/aws-data-processing-addendum-dpa.html). |

| Datenpfad | Protokoll und Freigabe |
| --- | --- |
| Kunden → öffentlicher Portal-LB → Cloud-Proxys | HTTPS **TCP 443**. Der LB reicht TLS bis zu den Proxys durch. Die Proxys terminieren TLS und verschlüsseln die Verbindung zur aktiven Anwendung erneut. |
| Schichtbetrieb → Standort-VPN → privater ERP-LB → Cloud-Proxys | HTTPS **TCP 443** bis zum privaten LB, dann TLS auf dem getrennten Proxy-Listener **TCP 8443**. ERP-Zugriff ist auf das VPN und authentifizierte Nutzer beschränkt. Der Portal-Listener veröffentlicht ausschließlich das Portal. |
| Firewall-Paar ↔ beide Cloud-Zugangsknoten | Geroutete WireGuard-Tunnel zu beiden Cloud-Gateways über **UDP 51820/51821**. Der mobile Notfallzugang verwendet **UDP 51822** und die privaten DB-Tunnel verwenden **UDP 51830/51831**. Die Auswahl des Routingpfads erfolgt mit BGP und BFD gemäß Abschnitt 5.2. |
| Cloud-Proxys → aktive Anwendung → schreibende Datenbank am selben Betriebsort | HTTPS **TCP 443** (zum lokalen Standort über VPN) und danach PostgreSQL über TLS **TCP 5432**. Anwendungen und Hintergrundjobs werden nur am freigegebenen Betriebsort aktiv. |
| PostgreSQL ↔ PostgreSQL, Patroni ↔ Zustandsdienst | Replikation über PostgreSQL/TLS **TCP 5432**. etcd-Client und -Peer über TLS **TCP 2379/2380**, Patroni-Readiness **TCP 8008** nur aus freigegebenen internen Netzen. Standortübergreifend zur lokalen Seite laufen diese Verbindungen durch das VPN. |
| Aktiver Sicherungsdienst → S3 Frankfurt | HTTPS **TCP 443** aus dem lokalen Netz bzw. über einen der beiden Cloud-Zugangsknoten mit beschränktem HTTPS-Egress. Gesichert werden verschlüsselte PostgreSQL-Basis-Backups, fortlaufend archiviertes WAL sowie ausgewählte Anwendungs- und Konfigurationsstände. Schreibberechtigungen zur Ablage schließen Löschen und Verkürzen der Aufbewahrung aus. Die Wiederherstellung verwendet geprüfte Sicherungsversionen und eine eigene Rolle. |

#### Reguläre Zugänge und Notfalladressen

| Dienst | Regulärer Zugang | Direkte Notfalladressen bei Ausfall des Load-Balancers |
| --- | --- | --- |
| Kundenportal | `https://portal.logitrack.example` → öffentlicher LB in NBG1 | `https://portal-not-nbg1.logitrack.example` bzw. `https://portal-not-fsn1.logitrack.example` → öffentlicher HTTPS-Listener des jeweiligen Reverse-Proxys auf **TCP 443**. |
| ERP | `https://erp.intern.logitrack.example` → privater LB in FSN1 über VPN | `https://erp-not-nbg1.intern.logitrack.example:8443` bzw. `https://erp-not-fsn1.intern.logitrack.example:8443` → **10.40.10.11** bzw. **10.40.10.12** über VPN. |

Alle Namen sind Platzhalter. Bei Ausfall des Portal-LB oder seines Standorts ist die reguläre Portaladresse betroffen. Entsprechend ist bei Ausfall des ERP-LB oder seines Standorts der reguläre ERP-Zugang betroffen. Die Rufbereitschaft gibt den erreichbaren Notfalllink über den vorab eingerichteten Statuskanal bekannt. Die Nutzer rufen den Link manuell auf. Ein noch funktionierender Anwendungsstack behält seine Rolle. Bei Ausfall eines Cloud-Standorts können der lokale Knoten und der verbleibende Cloud-Knoten weiterhin ein etcd-Quorum bilden. Schreibzugriffe setzen zusätzlich eine betriebsbereite synchrone Replik voraus. Fallen der lokale Serverraum und ein Cloud-Standort gleichzeitig aus, fehlt das Quorum. Der automatische Schreibbetrieb bleibt gesperrt. [Hetzner Load-Balancer-FAQ zum Infrastruktur-Failover](https://docs.hetzner.com/networking/load-balancers/faq/), [etcd FAQ zum Quorum](https://etcd.io/docs/v3.6/faq/).

Öffentlich erreichbar sind der Portal-LB, die beiden Portal-Notfalllistener und die WireGuard-Endpunkte. Die direkten Portaladressen unterliegen denselben TLS-, Zugriffs- und Protokollierungsvorgaben wie der reguläre Portalzugang. ERP (auch über die Notadressen), Datenbank und Administration bleiben im privaten Netz. DNS, gültige Zertifikate und Anmeldedienst einschließlich der zusätzlichen Anmelde-URLs stehen für alle Zugänge vorab bereit. Bei Verlust beider Standort-WAN-Pfade kann ein definierter Notfallarbeitsplatz über einen unabhängigen Mobilfunkanschluss eines von zwei vorinstallierten VPN-Profilen nutzen. ERP und Administration erfordern jeweils die vorgesehenen Rollen und MFA.

Externe Prüfungen erfassen den regulären Portalzugang und beide Portal-Notadressen. Interne Prüfungen erfassen ERP, VPN-Pfade, Replikation, Quorum, Speicher und den jüngsten aus dem Backup wiederherstellbaren Stand. Die Rufbereitschaft muss die Alarmierung und die Notfallinformationen auch ohne den Produktionsraum erreichen.

### 5.2 VPN-Routing und Umschaltung

Je Standort-Firewall ist ein eigener WAN-Pfad vorgesehen. Beide Firewalls halten jeweils einen WireGuard-Tunnel zu NBG1 und zu FSN1 offen. Je Tunnel wird eine separate Punkt-zu-Punkt-Schnittstelle mit eigenen Transitadressen eingerichtet. Pro Cloud-Gateway sind die UDP-Ports **51820** für Firewall A, **51821** für Firewall B und **51822** für den mobilen Notfallzugang vorgesehen. Die Firewalls stellen das gemeinsame Standardgateway per VRRP im lokalen LAN bereit. Verliert die aktive Firewall ihre Tunnelpfade, übernimmt die zweite Firewall die LAN-Gateway-Rolle, sofern sie einen funktionsfähigen Pfad hat. Die aktive Firewall kündigt die freigegebenen lokalen Anwendungs- und Datenbanknetze an.

Auf den Tunnelpfaden verteilt **FRRouting per BGP** die freigegebenen Präfixe. BFD überwacht die Pfade in beide Richtungen. Fällt ein Pfad aus, wird die zugehörige BGP-Route zurückgezogen und der vorhandene Ersatzpfad genutzt. Jeder Cloud-Datenbankknoten hält geroutete WireGuard-Tunnel zu beiden Cloud-Gateways über das private Cloud-Netz. Die beiden DB-Tunnel je Gateway verwenden getrennte UDP-Ports **51830/51831**, die nur für die vorgesehenen privaten Gegenstellen freigegeben sind. Darüber erreichen WAL-Replikation und etcd den lokalen Knoten auch nach einem Gateway-Wechsel. Die Verbindungen zwischen den beiden Cloud-Datenbank- und etcd-Knoten laufen direkt über TLS im privaten Cloud-Netz. Die Pfadauswahl liegt auf den Routern und Hosts. Hetzner unterstützt je Zielpräfix nur ein Gateway in der Netzroute. [FRRouting, BGP und BFD](https://docs.frrouting.org/en/latest/bfd.html), [Hetzner Cloud Networks, Netzrouten](https://docs.hetzner.com/networking/networks/faq/).

Beim ERP-Zugriff über den privaten LB setzt das gewählte Cloud-Gateway die VPN-Quelladresse auf seine private Cloud-IP um. Die Antwort erreicht so dasselbe Gateway. Beim Gateway-Ausfall können aktive Sitzungen abbrechen. Die Abnahme prüft den Neuaufbau von Sitzungen, den Hin- und Rückweg sowie die Wiederaufnahme des WAL-Transfers unter Last.

### 5.3 Automatischer Rollenwechsel und kontrollierte Rückkehr

Im Normalbetrieb sind PostgreSQL, das ERP und das Portal lokal aktiv. Die Proxys prüfen die Betriebsfreigabe der Anwendungen. Die drei etcd-Mitglieder verteilen sich auf den lokalen Serverraum, Nürnberg und Falkenstein. **Zwei von drei Stimmen** sind für Änderungen am gemeinsamen Zustand nötig. Bei Ausfall des Raums bilden die beiden Cloud-Mitglieder die Mehrheit. Patroni vergibt die Primary-Rolle auf Basis des Quorums und des Synchronisationszustands. [etcd FAQ zur Mehrheit](https://etcd.io/docs/v3.6/faq/), [Patroni, Replication modes](https://patroni.readthedocs.io/en/latest/replication_modes.html).

Ein verpflichtender Watchdog ist für jede Primary-Rolle vorgesehen. Der lokale Hardware-Watchdog muss den alten Primary bei Verlust der Führungsberechtigung vor deren Ablauf zurücksetzen. Der Reset stoppt auch den lokalen Anwendungsstack auf demselben physischen Host. Nach einem Neustart benötigt der Knoten erneut die Führungsberechtigung, um zu schreiben. Die Wirkung auf Hardware und Cloud-VMs ist im Ausfalltest nachzuweisen. Bei einem ungeplanten Wechsel vom Cloud-Primary mit unbestätigter Demotion verlangt die Prüfung vor der Promotion das bestätigte Abschalten der alten Datenbank-VM über die Provider-Steuerung. Bei fehlender Mehrheit oder unklarer Absicherung bleibt die automatische Schreibfreigabe gesperrt. [Patroni, Watchdog-Unterstützung](https://patroni.readthedocs.io/en/latest/watchdog.html), [Patroni, Prüfung vor Promotion](https://patroni.readthedocs.io/en/latest/yaml_configuration.html).

Rolle 2 implementiert auf jedem Anwendungsserver den systemd-Dienst **`logitrack-aktivierung.service`**. Er steuert ERP, Portal und Hintergrundjobs als eine Gruppe. Vor der Freigabe prüft er den Primary am eigenen Betriebsort über den internen Patroni-Endpunkt `/primary`, eine betriebsbereite synchrone Replik und die Absicherung des alten Anwendungsservers. Für einen alten Cloud-Stack mit unbestätigter Abschaltung muss zusätzlich zur Datenbank-VM auch die getrennte Anwendungs-VM über die Provider-Steuerung nachweislich abgeschaltet werden. Bei einem geplanten Wechsel bestätigt der Agent das ordnungsgemäße Stoppen des alten Stacks. [Patroni, REST-Statusprüfung](https://patroni.readthedocs.io/en/latest/rest_api.html).

Der Aktivierungsdienst belegt anschließend den Schlüssel `/logitrack/apps/active` atomar in etcd, sofern er frei ist, und bindet ihn an eine zeitlich befristete Lease. Nur der Inhaber darf die Anwendungsgruppe starten und sie nach einer erfolgreichen Bereitschaftsprobe für die Proxys freigeben. Der Dienst erneuert die Lease nur bei weiterhin gültiger Primary-Rolle und bestätigter Schreibbereitschaft. Bei Verlust der Freigabe stoppt er die Anwendungsgruppe einschließlich der Job-Annahme. Die Proxys entfernen das alte Ziel und trennen seine bestehenden Verbindungen beim Wechsel. Automatische Wiederholungen von Jobs mit externen Wirkungen setzen voraus, dass das Zielsystem Doppelverarbeitung anhand derselben Vorgangs-ID verhindert. Unklare Vorgänge bleiben bis zur fachlichen Klärung pausiert. [etcd, atomare Transaktionen und Leases](https://etcd.io/docs/v3.6/learning/api/).

| Planzeit ab Ausfallbeginn | Schritte für den Ausfall des lokalen Serverraums |
| --- | --- |
| **0–3 Min.** | Funktionsausfall erkennen und melden, lokalen Anwendungszugriff sperren, Mehrheit der Cloud-Mitglieder und Ablauf der alten Führungsberechtigung absichern. |
| **3–8 Min.** | Geeigneten Cloud-Standby zum Primary machen und die zweite Cloud-Datenbank als synchrone Replik verbinden. |
| **8–17 Min.** | Alten Anwendungsstack absichern, exklusive Freigabe in etcd belegen und die Cloud-Anwendungsgruppe am Primary-Standort starten. Proxys schalten den ERP- und Portalverkehr nach erfolgreicher Bereitschaftsprüfung um. |
| **17–23 Min.** | Testauftrag, Lagerbuchung und Portalfunktion prüfen. Erreichbarkeit für die verbleibenden Arbeitsplätze und von außen bestätigen. |
| **23–30 Min.** | Reserve für Wiederanläufe oder Wiederholungen der Prüfungen. |

Die Tabelle beschreibt **23 Minuten Planzeit plus 7 Minuten Reserve**. Beim Failback bleibt die Cloud bis zur Freigabe führend. Der lokale Datenbankknoten wird aus dem Cloud-Primary als Replik wieder eingebunden. Erst nach gültiger Replikation und Fachprüfung folgt ein geplanter Rollenwechsel mit anschließendem Rückschalten der Proxys. Ein zurückkehrender Host startet nie eigenständig als Primary.

### 5.4 Geschäftsdaten und Betriebszustand außerhalb von PostgreSQL

Welche Geschäftsdaten ERP und Portal außerhalb der Datenbank speichern, ist offen. Für die Planung gilt PostgreSQL als führende Datenhaltung. Die folgenden Daten und Abhängigkeiten sind mit Fachbereich und Hersteller abzugleichen.

| Zu prüfen | Zustand am Ausweichort |
| --- | --- |
| Uploads, Auftragsanhänge, Versanddokumente sowie persistente Import- und Exportdateien | Geschäftskritische Dateien nach Möglichkeit in PostgreSQL führen. Bei externer Ablage muss die passende Dateiversion am Ausweichort verfügbar sein, bevor der zugehörige DB-Verweis bestätigt wird. Konsistenz und RPO werden mit Testbuchungen samt Datei geprüft. Zusätzlichen Speicherbedarf separat kalkulieren. |
| Persistente Schnittstellenwarteschlangen, offene Lieferaufträge an Drittsysteme und Job-Status | Geschäftlich relevante Zustände und Vorgangs-IDs in PostgreSQL oder in einer konsistent eingebundenen, replizierten Ablage halten. Beim Wiederanlauf ausstehende und bereits erfolgte externe Aktionen abgleichen. |
| Anwendungsversionen, Konfigurationen, Zertifikate und Geheimnisse | Versionsgleiche Installation und sichere Bereitstellung vor dem Ausfall vorsehen. Anmeldedienst, Lizenzprüfung und benötigte Schnittstellen müssen auch für die Notfallzugänge erreichbar sein. |
| Sitzungen und Caches | Wiederanmeldung oder Neuerstellung erlauben, soweit dadurch bestätigte Geschäftsdaten erhalten bleiben und der fachliche Abnahmetest gelingt. |

### 5.5 Prüfungen für Architektur-Review und Abnahme

| Szenario | Erwartung und Nachweis |
| --- | --- |
| Netzteil- oder Hostausfall bei laufender Auftragsbearbeitung | Ab Ausfallbeginn die Zeit bis zur erfolgreich abgeschlossenen ERP-Buchung, Lagerbuchung und nutzbaren Portalfunktion messen. Zielwert RTO ≤ 30 Minuten. Zeitgestempelte Testvorgänge inklusive Dateien und relevanter Schnittstellendaten mit dem wiederhergestellten Stand vergleichen. Zielwert RPO ≤ 15 Minuten. |
| Totalausfall des Serverraums am Samstagabend | Lokale Anwendungs-, DB- und Verwaltungsverbindungen zum Raum gleichzeitig trennen. Zwei-Stimmen-Mehrheit in der Cloud, App-Freigabe und Umschaltung der regulären Zugänge prüfen. ERP aus den verbleibenden Arbeitsbereichen und vom unabhängigen Notfallarbeitsplatz testen. Portal von außen prüfen. RTO und RPO wie beim Hostausfall getrennt messen. |
| Ausfall eines Load-Balancers oder eines Cloud-Standorts | Portal-LB und ERP-LB einzeln außer Betrieb simulieren. Danach je einen gesamten Cloud-Standort bei intaktem lokalen Standort simulieren. Erreichbarkeit über die angekündigte Notfalladresse, Anmeldung, Fachfunktion und Zeit einschließlich Bekanntgabe des Links messen. Bei einem reinen Load-Balancer-Ausfall bleibt die Datenbankrolle bestehen. |
| Verlust eines VPN-Gateways oder WAN-Pfads und vollständige WAN-Partition | Gateway und Uplink getrennt ausfallen lassen. BGP-Rückzug, Ersatzpfad in beide Richtungen, Sitzungsneuaufbau und fortgesetzte Replikation prüfen. Bei vollständiger Partition nachweisen, dass nur die Seite mit gültiger Freigabe schreibt und Jobs übernimmt. Den mobilen ERP-Zugang separat praktisch prüfen. |
| Verlust der alten App-Freigabe während eines laufenden Jobs | Alte Verbindungen sperren und den Neustart eines Jobs ohne doppelte Außenwirkung prüfen. Ist die Absicherung des alten Stacks nicht nachweisbar, bleibt die neue Gruppe gesperrt und die Rufbereitschaft erhält einen Alarm. |
| Logischer Datenverlust, Ransomware oder Ausfall der gesamten Cloud-Umgebung | Isolierten Restore aus unveränderlichem Backup mit Basis-Backup und WAL durchführen. Wiederherstellungsdauer und jüngsten sauberen Stand für diese Restore-Szenarien separat messen. |
| Spitzenlast und Wiederanlauf aus der Cloud | ERP-Buchungszeiten unter synchroner Replikation und Volllast messen. Kapazität einer Cloud-App und eines Cloud-Primary, Ausfallschutz der Zugänge sowie belastbare Angebote innerhalb beider Budgets belegen. |

## 6. Übergabe an das Team

| Rolle | Architekturvorgaben für die weitere Ausarbeitung |
| --- | --- |
| Rolle 2 | PostgreSQL und Patroni mit drei Datenknoten, Fencing und die exklusive Freigabe über den Aktivierungsdienst umsetzen. Datenkonsistenz, laufende Jobs und offene Verbindungen beim Rollenwechsel prüfen. |
| Rolle 3 | VPN-Routing mit BGP/BFD, VPN-Profile, Firewall-Freigaben und Erreichbarkeit der Notfalladressen konkretisieren. Isolierte Backups, AVV und Monitoring einschließlich externer Prüfung und Alarmierung umsetzen. |
| Rolle 4 | Planpreise, Standby-Lizenzrechte und den unabhängigen Notfallzugang in der TCO prüfen. Migrationsplan, fachliche Freigabe, Bekanntgabe der Notfalladressen und kontrollierten Failback im Notfallhandbuch vorsehen. |

Für das **Architektur-Review an Tag 5 um 14:00 Uhr** stehen die Matrix, das PNG und die Prüfszenarien aus Abschnitt 5.5 zur Verfügung. Die fachliche Gegenprüfung von AP 1 und AP 2 erfolgt durch ein anderes Teammitglied im Pull Request.

**Beitrag von Rolle 1 zur Abschlusspräsentation (ca. 3:45 Min.)**

| Redezeit | Inhalt |
| --- | --- |
| 0:50 Min. | Ein einzelner Server trägt ERP, PostgreSQL und Portal. Der Hardwareausfall dauerte 14 Stunden. Daraus folgen die Ziele für Wiederanlauf und Datenverlust. |
| 1:20 Min. | Die beiden Alternativen mit ihrer wichtigsten Abhängigkeit erklären. Die Entscheidung anhand von 79 zu 72 Punkten und den Bedingungen für Budget und WAN begründen. |
| 1:35 Min. | Am PNG den normalen Nutzerpfad, die Rollenwahl nach Verlust des Serverraums und die Notadressen bei Ausfall eines Load-Balancers erläutern. Den Nachweis der Zeitziele an Rolle 2 übergeben. |
