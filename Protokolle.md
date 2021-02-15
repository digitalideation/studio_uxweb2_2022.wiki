# Unterschied http Protokoll und ws (websocket) Protokoll
Soll eine Website aufgerufen werden, muss der Client bei HTTP erst eine Anfrage an den Server senden. Erst dann kann dieser Antworten und die gewünschten Inhalte liefern. Für jede neue Datenlieferung muss eine neue Anfrage gestellt werden. Die Seite wird mit den neuen Daten vom Browser gerendert und angezeigt. Dieses Frage Antwort System macht das Laden von neuen Inhalten schwerfällig. <br/>
Im Gegensatz dazu wurde mit WebSocket wurde eine Möglichkeit des dynamischen Abrufens einer Webseite in Echtzeit geschaffen. Mit dem WebSocket-Protokoll reicht es bereits, wenn der Client die Verbindung zu einem Webserver öffnet. Nach der Anmeldung bleibt die Verbindung offen und der Server kann dem Client auch ohne vorherige Anfrage neue Informationen senden. 
## Weiterführend
* Schau das Tutorial zum http Protokoll: https://www.linkedin.com/learning/perl-cgi-programmierung/das-http-protokoll-und-die-ubertragungsmethoden-get-und-post
* Websocket: https://www.ionos.de/digitalguide/websites/web-entwicklung/was-ist-websocket/
* Seite für Informatiker in diesem Wiki: https://github.com/digitalideation/studio_webmobile2_2021/wiki/Protocols