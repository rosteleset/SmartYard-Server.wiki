Q: What to do if FRS and RBT are located on different servers?

A: Suppose RBT can reach FRS at **192.168.0.2** host. In this case you have to replace **localhost** with **192.168.0.2** in the FRS configuration file located in the /opt/frs directory:
```
;Частичный URL для скриншотов со слэшем на конце
http_server_screenshot_url=http://192.168.0.2:9051/static/screenshots/

;Частичный URL для скриншотов событий (вызов API метода bestQuality) со слэшем на конце
http_server_events_url=http://192.168.0.2:9051/static/events/
```
