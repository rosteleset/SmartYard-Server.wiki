# FRS
### Q: What to do if you need to change the IP address of FRS?
* Stop FRS service if it is running.
* Update section frs->servers of the RBT server config in **/opt/rbt/server/config.json** file with new values.
* > **Important!**. In the **RBT database**, for all records in the **cameras** table, in the **frs** column, replace the old value (e.g. **http://127.0.0.1:9051**) with the new one (e.g. **http://127.0.0.10:9051**).
* Start FRS service.

### Q: What to do if FRS and RBT are located on different servers?
**A:** Suppose RBT has internal **192.168.0.1** host and can reach FRS at **192.168.0.2** host. In this case you have to replace **localhost** with **192.168.0.2** in the FRS configuration file located in the /opt/frs directory:
```
;Частичный URL для скриншотов со слэшем на конце
http_server_screenshot_url=http://192.168.0.2:9051/static/screenshots/

;Частичный URL для скриншотов событий (вызов API метода bestQuality) со слэшем на конце
http_server_events_url=http://192.168.0.2:9051/static/events/
```
Restart FRS.

In RBT server configuration file (config.json):
* inside "api"->"internal" replace 127.0.0.1 with **192.168.0.1**
* inside "frs" section replace 127.0.0.1 with **192.168.0.2**

In nginx configuration file add permission for FRS and RBT's internal address to access internal.php like this:
```
location = /internal.php {
                allow 127.0.0.1;
                allow 192.168.0.1;
                allow 192.168.0.2;
                deny all;
                root /opt/rbt/server;
                include snippets/fastcgi-php.conf;
                fastcgi_pass unix:/var/run/php/php-fpm.sock;
        }
```
Reload nginx config.

***

# FALPRS
### Q: How to migrate from deprecated FRS to FALPRS?
**A:** Please follow these steps:
* If you haven't built the FALPRS project yet, please do so using [these instructions](https://github.com/rosteleset/falprs?tab=readme-ov-file#build_and_setup_falprs).
* Use [these instructions](https://github.com/rosteleset/falprs?tab=readme-ov-file#frs_sync_data) for syncing data with the old FRS project.
* Stop FALPRS service if it is running.
* Update RBT server config in **/opt/rbt/server/config.json** file. In frs->servers section add **api** attribute with value **frs** and replace value of **url** attribute to like **http://127.0.0.1:9051/frs/api/**. For more information see instructions in 
 **/opt/rbt/server/config.sample.json5** file.
* > **Important!** In the **RBT database**, for all records in the **cameras** table, in the **frs** column, replace the old value (e.g. **http://127.0.0.1:9051**) with the new one (e.g. **http://127.0.0.1:9051/frs/api/**).
* Start FALPRS service.

### Q: What to do if you need to change the IP address of FALPRS?
* Stop FALPRS service if it is running.
* Update section frs->servers of the RBT server config in **/opt/rbt/server/config.json** file with new values.
* > **Important!** In the **RBT database**, for all records in the **cameras** table, in the **frs** column, replace the old value (e.g. **http://127.0.0.1:9051/frs/api/**) with the new one (e.g. **http://127.0.0.10:9051/frs/api/**).
* Start FALPRS service.

### Q: What to do if FALPRS and RBT are located on different servers?
**A:** Suppose RBT has internal **192.168.0.1** host and can reach FALPRS at **192.168.0.2** host. In this case you have to replace **localhost** with **192.168.0.2** in the FALPRS configuration YAML file located in the **/opt/falprs** directory:
```yaml
frs-workflow:
    config:
        screenshots-url-prefix: 'http://192.168.0.2:9051/frs/screenshots/'  # Web URL prefix for faces screenshots

lprs-workflow:
    config:
        screenshots-url-prefix: 'http://192.168.0.2:9051/lprs/'  # Web URL prefix for events' screenshots
```
Restart FALPRS.

In RBT server configuration file (config.json):
* inside "api"->"internal" replace 127.0.0.1 with **192.168.0.1**
* inside "frs" section replace 127.0.0.1 with **192.168.0.2**

In nginx configuration file add permission for FALPRS and RBT's internal address to access internal.php like this:
```
location = /internal.php {
                allow 127.0.0.1;
                allow 192.168.0.1;
                allow 192.168.0.2;
                deny all;
                root /opt/rbt/server;
                include snippets/fastcgi-php.conf;
                fastcgi_pass unix:/var/run/php/php-fpm.sock;
        }
```
Reload nginx config.

### Q: How to set up license plate recognition in RBT?
**A:** In RBT server configuration file (config.json) inside "frs"->"servers" section add new object and set attributes, for example:
```yaml
{
    "api": "lprs"
    "title": "LPRS server",
    "url": "http://127.0.0.1:9051/lprs/api/"
}
```
See the corresponding question/answer in the FALPRS section if you have RBT and FALPRS on different servers.

### Q: What kind of cameras does RBT support for license plate recognition?
**A:** You can find the list of supported cameras [here](https://github.com/rosteleset/SmartYard-Server/wiki/Devices#cameras).

### Q: How to set up a camera to recognize license plates?
**A:** Please follow the instructions below:
* Add a camera and set Model that RBT supports for license plate recognition, set Credentials, set Name. For the Recognition Server parameter, from the drop-down list, specify the one that contains "api"="lprs" in the RBT config. FRS mode has three options: Off, Recognition, Detection. Off means that recognition is disabled. Recognition means that only registered license plates can open the gate or barrier. Detection means that any recognized vehicle number can open a gate or barrier (for example, any vehicle is allowed to leave the territory).<br/>

![2025-03-18_13-11](https://github.com/user-attachments/assets/f241efbe-86ab-407c-af69-5a7ddf046465)

* Click the Add button. The new camera should appear in the list.
* Set the area in which license plates will be recognized. Find your camera in the list and click Change button. Choose Recognition tab and set an area. For example:<br/>

![image](https://github.com/user-attachments/assets/e0869e77-7c63-4667-9e41-3f84c8564757)

* Click the Change button.

### Q: How to add a license plate number to open a barrier or gate?
**A:** Go to the flat settings and select the Cars tab. Enter one license plate number on each line, using numbers and capital letters of the English alphabet without any punctuation marks or spaces. Currently, Russian registration plates of type 1 (ГОСТ Р 50577-93) and 1А (ГОСТ Р 50577-2018) are supported. Once you have finished entering, click the Change button. For example:<br/>

![image](https://github.com/user-attachments/assets/e0b18413-782c-428d-ab16-82cfe2c80022)

### Q: How to set up motion detection area for the face recognition system?
**A:** Find your intercom camera in the Cameras list and click Change button. Choose Detection tab and set the rectangular area at the bottom of the image. For example:<br/>

![image](https://github.com/user-attachments/assets/6a7b8916-89e9-455c-9a88-2c16e1764c18)

### Q: What settings should be specified for the camera to recognize special vehicles?
**A:** In Extended tab of the camera set:
```json
{
  "flag-process-special": true
}
```

### Q: The face recognition system does not work well on Rubetek intercoms. How can I fix this?

> [!IMPORTANT]
> Make sure your device is running firmware `2025.04.171131928` or later. This firmware version fixes the slow snapshots issue.
> In this case, no extra parameters are required for FRS and you can skip the next answer.

**A:** It is known that Rubetek takes a long time to give a snapshot and it has a small resolution. You need to specify the parameters for the face recognition system in the advanced settings of the intercom camera. Find your intercom camera in the Cameras list and click Change button. Choose Extended tab and set:
```json
{
  "blur": 100,
  "capture-timeout": 5,
  "delay-between-frames": 0.001
}
```
More information about video stream parameters can be found in the [API documentation](https://rosteleset.github.io/falprs/#/Host%20--%3E%20FRS/frs_addStream).

***

# Intercoms
## Add intercom
> [!IMPORTANT]  
> The intercom that you are adding to the system for the first time MUST be reset to factory settings!

Adding an intercom requires entering the device URL and a password. This password will be automatically set on the device, so the device **must be reset to factory settings** first. Some model-specific details are explained below the screenshot.

<img width="797" height="820" alt="add_intercom" src="https://github.com/user-attachments/assets/684302f6-6aef-4452-b27b-d2cef07744b3" />

#### Bas-IP
When adding a device, **always** use the `http://` prefix in the address.

The device password **must** meet the security requirements:
```
Password must contain at least 1 uppercase Latin letter, 1 lowercase Latin letter, 1 digit, 1 special(!;*()_-+.,$&"№%:|@^), between 8 and 32 long
```

Download the [BASIP UKEY app](https://basip.atlassian.net/wiki/spaces/BASIPUKEY/overview) to configure the internal RFID reader. Set the output interface to **Wiegand-58** and enable **Wiegand inversion**. After applying the settings, **disconnect from the reader**, otherwise it will not transmit the key to the intercom.

#### Akuvox R20A
Before adding the intercom, you need to login to the device's WEB interface using "admin" / "admin". The device will ask you to enter a new password (this cannot be skipped). Enter a password that meets the requirements and **remember it**. Then, go to the "Settings/HTTP API" tab and select **digest authorization mode**. After that, you can add the device **with the same password that you set using the device's WEB interface**.

#### Ufanet Secret Top
API listens on port 85, so your URL will be ```http://<ip_address>:85```

If you want to use a custom display image, you can put it in ```/opt/rbt/server/hw/ip/domophone/ufanet/assets/display_image.jpg``` and it will be applied during the first autoconfiguration. Make sure your image meets the [requirements](https://help-domovoy.tilda.ws/web_interface#:~:text=%D0%97%D0%B0%D0%B3%D1%80%D1%83%D0%B7%D0%BA%D0%B0%20%D0%B8%D0%B7%D0%BE%D0%B1%D1%80%D0%B0%D0%B6%D0%B5%D0%BD%D0%B8%D0%B9).

#### Ufanet Secret Mini
API listens on port 85, so your URL will be ```http://<ip_address>:85```

By default, when the call button is pressed on the intercom, the call is routed to the concierge (extension 9999). If you need the call to be directed to a specific apartment associated with the intercom, open the intercom settings in RBT, find the "Concierge" option, and set it to `Local/1000006237`, where `6237` is the apartment ID in RBT.

This option may be required when the intercom is installed for a single apartment or a private house and the call should be directed to a specific subscriber.

If the intercom is used as a SIP adapter for intercepting analog calls, you must configure the coordinate-matrix system type, its operating mode, and the apartment number range on the intercom yourself. The autoconfigurator will not change these settings.

#### Ufanet Secret Solo
API listens on port 85, so your URL will be ```http://<ip_address>:85```

By default, when the call button is pressed on the intercom, the call is routed to the concierge (extension 9999). If you need the call to be directed to a specific apartment associated with the intercom, open the intercom settings in RBT, find the "Concierge" option, and set it to `Local/1000006237`, where `6237` is the apartment ID in RBT.

This option may be required when the intercom is installed for a single apartment or a private house and the call should be directed to a specific subscriber.

#### Rubetek RV-3434
When using firmware **older than version 2024.08**, manual configuration of the discrete output logic is required (custom situation command -> Switch OFF). **Do this before adding intercom to RBT!**

If you want to use a custom image, a default image, or cyclic text, set them directly through the device's WEB interface. The autoconfigurator will skip these three display types, and your settings will remain unchanged.

#### Sputnik Cloud
* URL - Cloud API URL (https://api.sputnik.systems/query/). At the end of the line you must add the device serial number (motherboard ID).
* Credentials - your JWT token.

![sputnik_config](https://github.com/rosteleset/SmartYard-Server/assets/48365683/1df0f2c9-40e3-473b-81a0-d11de41591e3)

# IP cameras
## Add new IP camera
**Main tab**  
> 
![image](https://github.com/rosteleset/SmartYard-Server/assets/1862687/807d675a-41d0-4c1b-9ed6-857edbd9a96b)

For city cameras, the **Name** field has the format: camera name/installation address. In the mobile application, it is shown on two lines.

**Secondary tab**   
> Geo coordinates: Latitude,longitude for positioning on the map  
> Common:  enable camera in "City Cameras" on mobile app

![image](https://github.com/rosteleset/SmartYard-Server/assets/1862687/dc0958da-b16e-4be9-b2e8-d49694dbe6ca)

#### Akuvox
If you use an Akuvox intercom behind NAT (which we generally do not recommend), you must forward two external ports:

- The first external port to internal port **80** for API communication.
- The second external port to internal port **8080** for retrieving snapshots.

The URL will then look like this:
`http://1.2.3.4:46080/#camshotPort=46081`

## Custom token for camera
![image](https://github.com/user-attachments/assets/62e02a39-eda3-4961-bbe8-f3ec92e48fbf)


## Enable "City Cameras"
Edit server config:
server/config/config.json

```json
 "mobile": {
        --- 
        "city_cams": true,
        ---
    },
```
**Show "City Cameras" in mobile app**  
![299607277-534a4da1-b504-44ec-8285-4e295c508d9c](https://github.com/rosteleset/SmartYard-Server/assets/1862687/31fe804d-e8d4-497a-81b6-cbb4df803b4c)

**List of cameras on map**  
![299607792-6c2551a3-c0fe-48e9-8f06-b1c0238b2f92](https://github.com/rosteleset/SmartYard-Server/assets/1862687/2ca12fa1-8452-4617-bf40-e8d15409ce71)

**Live camera view with the ability to request recording**  
![299607844-535b5782-92c2-4f34-bd5b-568baa0eb9fb](https://github.com/rosteleset/SmartYard-Server/assets/1862687/b8dfc4a0-1c0b-4028-8d3f-92199bfc83cc)

## CCTV stub
* Modify server config /opt/rbt/server/config/config.json  
add stub url from your media server
```json
"dvr": {
            "backend": "internal",
            "servers": [...],
            "stub": {
                "payment_require_url": "https://video.server.hostname:8443/stub_payment_require",
                "service_url": "https://video.server.hostname:8443/stub_service",
                "fallback_url": "https://video.server.hostname:8443/fallback"
            }
}
```
- **flat is blocked - replace stream to stub "payment_require_url".**

![image](https://github.com/rosteleset/SmartYard-Server/assets/1862687/8fca137c-d940-4e7d-95df-918780a7ba70)

- **IP camera is disabled in the admin panel - replace stream to stub "service_url"** 

![image](https://github.com/rosteleset/SmartYard-Server/assets/1862687/fe647f1e-c998-4133-9559-f7cec0777934)

- **DVR stream is specified incorrectly - replace stream to stub "fallback_url". User made a mistake when adding the url or this field is empty.**

![image](https://github.com/rosteleset/SmartYard-Server/assets/1862687/2f240d7d-21fc-44f9-b493-fe10fa431c13)

# Server config
## DVR
use static token or secure_toekn
```
...
"dvr": {
            "backend": "internal",
            "servers": [
                {
                    "title": "First server",
                    "type": "flussonic",
                    "url": "https://video.server.hostname:8443",
                    "token": "EexioRahKua9ohKeboox5Se4Beenieca",
                    "secure_token": "ooTohshahphooj4equ2ahxo4ihohgien",
                    "hlsMode": "mpegts"
                }
            ],
            "stub": {
                "payment_require_url": "https://video.server.hostname:8443/stub_payment_require",
                "service_url": "https://video.server.hostname:8443/stub_service",
                "fallback_url": "https://video.server.hostname:8443/fail"
            }
        },
...
```
### Flussonic example
```
# Global settings:
http 8080;
https 8443;
nvidia_monitor false;
edit_auth username example_pass;
auth_backend rbt-auth {
  allow token EexioRahKua9ohKeboox5Se4Beenieca;
}

# DVRs:
dvr raid0 {
  root /mnt/raid0;
  raid 0;
  limits 95% 3h;
  metadata idx;
  disk disk0;
}

# Stream templates:
template t1 {
  prefix rbt-demo;
  on_play auth://rbt-auth;
  meta comment "Example stream template, storage 3h and auth";
  dvr @raid0 3h;
}

# Ingest streams:
stream rbt-demo-000001 {
  template t1;
  disabled false;
  input rtsp://admin:blabla@192.168.13.104/av0_0;
  title "Beward test camera";
  meta comment "Beward test camera";
  source_timeout 42;
}

```

### Flussonic example. Use secure token
```
# Global settings:
http 8080;
https 8443;
nvidia_monitor false;
edit_auth username example_pass;
auth_backend rbt-auth {
  allow token EexioRahKua9ohKeboox5Se4Beenieca;
  backend securetoken://ooTohshahphooj4equ2ahxo4ihohgien?no_check_ip=true;
}

on_play auth://main;

# DVRs:
dvr raid0 {
  root /mnt/raid0;
  raid 0;
  limits 95% 3h;
  metadata idx;
  disk disk0;
}

# Stream templates:
template t1 {
  prefix rbt-demo;
  on_play auth://rbt-auth;
  meta comment "Example stream template, storage 3h and auth";
  dvr @raid0 3h;
}

# Ingest streams:
stream rbt-demo-000001 {
  template t1;
  disabled false;
  input rtsp://admin:blabla@192.168.13.104/av0_0;
  title "Beward test camera";
  meta comment "Beward test camera";
  source_timeout 42;
}

```
# Flussonic stream transcoding example
<img width="944" height="320" alt="image" src="https://github.com/user-attachments/assets/3c35267b-b8b1-4cb9-9388-1e253839c878" />

input  
v1 h264 1280x720 (684kbps)  
a1 aac mono (27kbps)  

output  
a1 aac mono (27kbps)  
a2 pcmu mono (64kbps)  
v1 h264 1280x720 (689kbps)  

```
stream fs_example_transcoding_audio {
  input rtsp://admin:blabla@192.168.13.104/av0_0;
  dvr @DVR_5D 1d;
  transcoder vb=copy ab=copy acodec=aac atrack=1 ab=64k acodec=pcmu atrack=1;
}
```
### Forpost example

## Geocoder
* Get API key from https://dadata.ru

![image](https://github.com/rosteleset/SmartYard-Server/assets/1862687/5fd7d8c9-6054-416d-a020-f0e7aaffdb4c)


* Edit server config:

```json
...
        "geocoder": {
            "backend": "dadata",
            "token": "DADATA_API_KEY",
            "locations": [
                {"country_iso_code": "RU"},
                {"country_iso_code": "BY"},
                {"country_iso_code": "UZ"}
                ...
            ]
        },
...

```
![image](https://github.com/rosteleset/SmartYard-Server/assets/1862687/c27acb5e-98bc-4ed8-9446-f4222ffe3fe8)

# Support for Issues from Mobile App
This section describes what minimal changes need to be made to the server and client configuration in order for issues to work through the mobile application.
## Server Config
In **mobile** section add:
```json
"issues_version": "2"
```
In **backends** section add configuration parameters, replacing where required with your values (i.e **mqtt**, **tt_url** and later **tt_token**):
```json
    "tt": {
        "backend": "internal"
    },
    "files": {
        "backend": "mongo"
    },
    "cs": {
        "backend": "internal"
    },
    "mqtt": {
        "backend": "internal",
        "agent": "http://127.0.0.1:8082/broadcast",
        "ws": "wss://YOUR-RBT-SERVER/mqtt",
        "mqtt": "mqtt://127.0.0.1:1883",
        "username": "rbt",
        "password": "YOUR-MQTT-PASSWORD"
    },
    "groups": {
        "backend": "internal"
    },
    "issueAdapter": {
        "backend": "teledom",
        "tt_url": "https://example.com/frontend/tt",
        "tt_token": "<!-- your app_user token --!>",
        "anti_spam_interval": 86400,
        "requestCallback": {
            "project": "APP",
            "workflow": "Mobile",
            "subject": "Запрос обратного звонка",
            "catalog": "Обратный звонок",
            "assigned": "callcenter"
        },
        "requestFragment": {
            "project": "APP",
            "workflow": "Mobile",
            "subject": "Запрос видео фрагмента",
            "catalog": "Видео фрагмент",
            "assigned": "cctv-managers"
        },
        "removeAddress": {
            "project": "APP",
            "workflow": "Mobile",
            "subject": "Удаление адреса из приложения",
            "catalog": "Работа с адресами",
            "assigned": "callcenter"
        },
        "connectServicesNoCommon": {
            "project": "APP",
            "workflow": "Mobile",
            "subject": "Подключение услуг (нет общедомовых)",
            "catalog": "Услуги",
            "assigned": "callcenter"
        },
        "connectServicesHasCommon": {
            "project": "APP",
            "workflow": "Mobile",
            "subject": "Подключение услуг (есть общедомовые)",
            "catalog": "Услуги",
            "assigned": "callcenter"
        },
        "connectServicesNoNetwork": {
            "project": "APP",
            "workflow": "Mobile",
            "subject": "Подключение услуг (нет присутствия)",
            "catalog": "Услуги",
            "assigned": "callcenter"
        },
        "requestQRCodeOffice": {
            "project": "APP",
            "workflow": "Mobile",
            "subject": "QR-код",
            "catalog": "Услуги",
            "assigned": "office",
            "_cf_qr_delivery": "Самовывоз"
        },
        "requestQRCodeCourier": {
            "project": "APP",
            "workflow": "Mobile",
            "subject": "QR-код",
            "catalog": "Услуги",
            "assigned": "office",
            "_cf_qr_delivery": "Курьер"
        },
        "requestCredentials": {
            "project": "APP",
            "workflow": "Mobile",
            "subject": "Напоминание логина/пароля",
            "catalog": "Договор",
            "assigned": "callcenter"
        }
    }
```
## Client Config
In client config these modules should be included:
```json
"modules": [
        "mqtt",
        "tt",
        "cs",
        "map",
        "users",
        "groups",
        "permissions",
        "about",
        "geocoder",
        "addresses"
    ],
```
## Other steps
In command line run:
```bash
php /opt/rbt/server/cli.php --init-tt-mobile-template
```
In the web interface of RBT find persistent token of the **app_user** and set it's value as **tt_token** parameter in server config.

# Server config
# Client config
Example clent config

```json
{
    "defaultServer": "https://smart-yard-server.com/frontend",
    "defaultLanguage": "ru",
    "languages": {
        "ru": "Русский",
        "en": "English"
    },
    "modules": [
        "asterisk",
        "addresses",
        "about"
    ],
    "asterisk": {
        "ws": "wss://smart-yard-server.com/wss",
        "ice": [
            {
                "urls": [ "stun:stun.l.google.com:19302" ]
            }
        ],
        "sipDomain": "smart-yard-server.com:5066"
    },
    "map": {
        "tile": "https://tile.openstreetmap.org/{z}/{x}/{y}.png",
        "crs": "EPSG3857",
        "default": {
            "lat": 51.505,
            "lon": -0.09,
            "zoom": 13
        },
        "min": 4,
        "max": 18
    },
    "regExp": {
        "phone": "^(7 \\(\\d{3}\\) \\d{3}-\\d{2}-\\d{2}|7\\d{10})$",
        "rfid": "^[0-9A-F]{14}$" // RFID serial number regexp "00000000ABCDEF"
    },
    "defaultRoute": "#about",
    "logo": "rbt",
    "phonePattern": "7 (###) ###-##-##",
    "printServer": "https://smart-yard-server.com/print"
}

```
# Get started  
### 1. [Create intercom](https://github.com/rosteleset/SmartYard-Server/wiki/RBT#add-intercom)
### 2. [Create IP camera](https://github.com/rosteleset/SmartYard-Server/wiki/RBT#add-new-ip-camera)
### 3. Add address   

![image](https://github.com/rosteleset/SmartYard-Server/assets/1862687/761d22a2-16b3-4191-93fb-403689697ead)

### 4. Make entrances 
use previously created entities (intercom and camera)   
![image](https://github.com/rosteleset/SmartYard-Server/assets/1862687/8c20a552-ce0f-44b3-8cff-e50d17b3079f)

### 5. Add flats  
example 12 floors, 4 apartments per floor
![image](https://github.com/user-attachments/assets/ca816332-8810-4eff-8b0b-99c46e072bc9)



add single flat: 
set entrances for this flat  
![image](https://github.com/rosteleset/SmartYard-Server/assets/1862687/8fd4d2c6-a630-4f47-b30d-c624b3cd11fc)

### 6. Add mobile subscribers for flat   

![image](https://github.com/rosteleset/SmartYard-Server/assets/1862687/2a222f14-4f12-4f52-9baf-92382f6790c5)

![image](https://github.com/rosteleset/SmartYard-Server/assets/1862687/57c159f8-1b81-4b71-90e6-dc737615498d)


### 7. Add RFID keys   

![image](https://github.com/rosteleset/SmartYard-Server/assets/1862687/11983c3c-e66c-4b8f-b634-acbcf5cd6fa6)


## Chat
Example for https://talk-me.ru   
Edit server config:    
server/config/config.json
```
"mobile": {
        "web_server_base_path": "https://rbt.sesameware.com",
        "payments": true,
        "payments_url": "https://rbt.sesameware.com/example/domofon/index.html",
        "city_cams": true,
        "support_phone": "+7(1234)567890",
        "chat": true,
        "chat_url": "https://chat.integracio.ru/EXAMPLE_SECURE_TOKEN/rbt.sesameware.com/ru",
        "phonePattern": "7 (###) ###-##-##",
        "tt_project": "TDM",
        "tt_workflow": "mobile",
        "tt_user": "mobile",
        "time_zone": "Europe/Moscow",
        "guest_access": "turnOnOnly",
        "issues_version": "2"
    },
```

Example for talkMe https://talk-me.ru/

Edit server config:  
server/config/config.json
```
"mobile": {
        "web_server_base_path": "https://rbt.sesameware.com",
        "payments": true,
        "payments_url": "https://rbt.sesameware.com/example/domofon/index.html",
        "city_cams": true,
        "support_phone": "+7(1234)567890",
        "chat": true,
        "talk_me_id": "EXAMPLE_TALKME_CHAT_ID",
        "talk_me_domain": "rbt.sesameware.com",
        "talk_me_token": "EXAMPLE_TALKME_TOKEN",
        "phonePattern": "7 (###) ###-##-##",
        "tt_project": "TDM",
        "tt_workflow": "mobile",
        "tt_user": "mobile",
        "time_zone": "Europe/Moscow",
        "guest_access": "turnOnOnly",
        "issues_version": "2"
    },
```
## Disable personal flat code
edit flat, set "door opening code" to ``00000`` for hide this feature in mobile app

![image](https://github.com/user-attachments/assets/917452d1-ba06-4565-89b5-2adc49307afe)

# Import RFID keys from file
make csv file: UID, flat nuber
```csv
00000079EB8CB3,4004
00000079F087A3,4004
00000079D4C433,4004
00000079FECED3,4004
00000079E3EAC3,4004
0000007A0D4623,4004
00000079C24243,4004
00000079C0F723,4004
0000007A0EFDD3,4004
00000079FDEF23,4004
00000079EEDAC3,4004
00000079F1B103,4004
00000079FABAD3,4004
00000079CA27A3,4004

```

copy to /opt/rbr/server
import:
```shell
root@smartyard-demo:~# php /opt/rbt/server/cli.php households --rf-import=example.csv --house-id=3 --rf-first
00000079EB8CB3 added into flat 4004
00000079F087A3 added into flat 4004
00000079D4C433 added into flat 4004
00000079FECED3 added into flat 4004
00000079E3EAC3 added into flat 4004
0000007A0D4623 added into flat 4004
00000079C24243 added into flat 4004
00000079C0F723 added into flat 4004
0000007A0EFDD3 added into flat 4004
00000079FDEF23 added into flat 4004
00000079EEDAC3 added into flat 4004
00000079F1B103 added into flat 4004
00000079FABAD3 added into flat 4004
00000079CA27A3 added into flat 4004
14 key(s) imported

```






