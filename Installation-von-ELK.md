Wir nutzen hierbei ein Script, welches der User a3ilson geschrieben hat. Dieses Script übernimmt alle benätigten Schritte. Wir loggen uns über das Terminal (Mac) oder Putty (Windows) via SSH auf unseren installierten Server ein. Direkt nach der Anmeldung geben wir uns ROOT-Rechte, damit wir dies nicht an dauernt während der Installation machen müssen. Dies geht mit dem Befehl sudo su

* Zuerst Laden wir uns das Script auf unseren Server
* `wget https://raw.githubusercontent.com/pfelk/pfelk/main/etc/pfelk/scripts/pfelk-installer.sh`

* Dann müssen wir das Script noch ausführbar machen
* `chmod +x pfelk-installer.sh`

* Nun können wir das Script starten
* `./pfelk-installer.sh`

Direkt am Anfang werdet ihr gefragt, was Ihr installieren möchtet. Hier wählt Ihr Elasticsearch aus (Nummer 2). Nun lasst ihr den Prozess einmal durchlaufen. Kurz vor dem Ende frägt er euch, ob ihr das Script auf dem Server nach der Installation behalten wollt oder nicht.

Nach der Installation könnt ihr mit http://[Eure-IP]:5601 auf die Kibana-Weboberfläche gehen. (YEAH)!