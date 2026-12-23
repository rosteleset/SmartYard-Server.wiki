# List of compatible devices
> [!WARNING]
> Compatibility is not guaranteed for unlisted models, even if they come from the same vendor or use a compatible API.

> [!IMPORTANT]
> The recommended versions listed here may not be the latest releases. If you test newer firmware, please share your results so we can update our recommendations.

## Outdoor intercoms
<a name="multisubscriber"></a>

### Multi-subscriber intercoms
| Vendor     | Model                                                                              | Recommended firmware                          | Notes |
|------------|------------------------------------------------------------------------------------|--------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Beward     | DKS                                                                                | Any stable release                                       | Beward sometimes releases new models with similar features and APIs. Test each new model before deploying it. |
| Qtech      | [QDB-27C-H](https://www.qtech.ru/catalog/ip_doorphone/intercom_panels/qdb_27c_h)   | 227.221.3.89 | Discontinued |
| Intersvyaz | [ISCOM X1 rev.2 (Sokol)](https://doc.is74.ru/books/umnyi-domofon-sokol-rev-2)      | [2.2.5.15.7](https://doc.is74.ru/books/umnyi-domofon-sokol-rev-2/page/cto-novogo-firmware) |                                                                                                                                                                                               |
|            | [ISCOM X1 rev.5 (Sokol Plus)](https://doc.is74.ru/books/umnyi-domofon-sokol-plius) | [2.5.0.15.30](https://doc.is74.ru/books/umnyi-domofon-sokol-plius/page/cto-novogo-firmware) | |
| Sputnik    | [Cloud](https://sputnik.systems/)                                                  |                                                 | Sputnik Cloud does not provide motion detection or snapshots. [FRS](https://github.com/rosteleset/frs) requires both, and the [mobile app](https://github.com/rosteleset/SmartYard-Android) uses snapshots for incoming calls. During a call, video is available only through WebRTC from a media server. RBT connects through the [Asgard API](https://studio.apollographql.com/public/Asgard-API/variant/current/home). |
| Rubetek    | [RV-3434](https://support.rubetek.com/ru/access-control-system/docs/RV-3434/)      | 2026.07.207655182 (HTTP)<br>[2026.07.207659377 (HTTPS)](https://support.rubetek.com/ru/access-control-system/firmwares/) | We recommend the HTTP build. You can request it from the vendor. |
|            | [RV-3437](https://support.rubetek.com/ru/access-control-system/docs/mnogoabonentskaya-vyzyvnaya-panel/) | 2026.09.210465341 (HTTP) <br> Not specified (HTTPS) | We recommend the HTTP build. You can request it from the vendor. |
| Ufanet     | [SECRET TOP T3 API](https://help-domovoy.tilda.ws/secrettop_ver_t3_api)<br>[SECRET TOP T4 API](https://help-domovoy.tilda.ws/secrettop_ver_t4_api)            | [2.6.02.18](https://secretapi.ufanet.ru/ru/projtopt4r) (T4R, T4K) <br> [2.6.03.11](https://secretapi.ufanet.ru/ru/projtopt3t4p) (T3, T4P) |  |
| Bas-IP     | [AA-07FB](https://www.bas-ip.ru/catalog/panels/aa-07fb-silver) | [3.26.4](https://cdn.bas-ip.com/firmware/manual/multiapartment-panels/) | For motion detection, connect an external sensor to the door sensor (DS) pins. <br> This model does not support coordinate-matrix systems. Use the [AA-07FBV](https://www.bas-ip.ru/catalog/panels/aa-07fbv) instead. <br> Follow the [setup instructions](https://github.com/rosteleset/SmartYard-Server/wiki/RBT#bas-ip). |
|            | [AA-07BD](https://bas-ip.ru/catalog/panels/aa-07bd-silver)     | [3.13.2](https://cdn.bas-ip.com/firmware/manual/multiapartment-panels/)  | This model does not support syslog. The mobile app's event log shows only door openings initiated from the app. This model also does not support [FALPRS](https://github.com/rosteleset/falprs). <br> Follow the [setup instructions](https://github.com/rosteleset/SmartYard-Server/wiki/RBT#bas-ip). |
|            | [AA-12FB](https://bas-ip.ru/catalog/panels/aa-12fbi-silver)    | [4.0.0](https://cdn.bas-ip.com/firmware/manual/multiapartment-panels/) | For motion detection, connect an external sensor to the door sensor (DS) pins. <br> Follow the [setup instructions](https://github.com/rosteleset/SmartYard-Server/wiki/RBT#bas-ip). |
|            | [AA-14FB](https://bas-ip.ru/catalog/panels/aa-14fbis-silver)   | [4.0.0](https://cdn.bas-ip.com/firmware/manual/multiapartment-panels/)  | For motion detection, connect an external sensor to the door sensor (DS) pins. <br> Follow the [setup instructions](https://github.com/rosteleset/SmartYard-Server/wiki/RBT#bas-ip). |
| Akuvox     | [S532](https://knowledge.akuvox.com/docs/akuvox-s532-door-phone-administrator-guide) | [532.30.10.278](https://knowledge.akuvox.com/v1/docs/s532-firmware) | On the RBT server, [redirect incoming UDP syslog traffic](https://github.com/rosteleset/SmartYard-Server/blob/main/install/11.event.md#akuvox-omny) from port 514 to the event service port (45455 by default). |
| OMNY       | [VDP-10L](https://shop.nag.ru/catalog/33911.ip-domofoniya/33912.vyzyvnye-paneli-domofonov/86843.omny-vdp-10l) | [532.143.110.31](https://data.nag.wiki/OMNY/Firmware/Intercom/VDP-10L/) | On the RBT server, [redirect incoming UDP syslog traffic](https://github.com/rosteleset/SmartYard-Server/blob/main/install/11.event.md#akuvox-omny) from port 514 to the event service port (45455 by default). |
|            | [VDP-10M](https://shop.nag.ru/product/86842.omny-vdp-10m) | [320.143.10.233](https://data.nag.wiki/OMNY/Firmware/Intercom/VDP-10M/) | |

<a name="single-subscriber"></a>

### Single-subscriber intercoms
| Vendor | Model                                                                                                           | Recommended firmware                           | Notes |
|--------|-----------------------------------------------------------------------------------------------------------------|------------------------------------------|------|
| Beward | DS                                                                                                              | Any stable release                               | Beward sometimes releases new models with similar features and APIs. Test each new model before deploying it. |
| Akuvox | [E12S / E12W](https://knowledge.akuvox.com/docs/akuvox-e12-series-door-phone-administrator-guide) | [12.30.2.102 (v1.0)](https://knowledge.akuvox.com/docs/e12-firmware)<br>[312.30.10.9 (v2.0)](https://knowledge.akuvox.com/docs/e12-v20-firmware) | We recommend the v2.0 hardware for better audio and video quality and more stable operation. |
|        | [R20A](https://knowledge.akuvox.com/docs/r20-door-phone-admin-guide) | [320.30.11.53 (v5.0)](https://knowledge.akuvox.com/docs/sv823320-version) | Only v5.0 has been tested.<br>Follow the [setup instructions](https://github.com/rosteleset/SmartYard-Server/wiki/RBT#akuvox-r20a). |
| Ufanet | [SECRET MINI M2](https://help-domovoy.tilda.ws/sm2_1) | [2.6.03.11](https://secretapi.ufanet.ru/ru/projmini) | See the [setup and operation guide](https://github.com/rosteleset/SmartYard-Server/wiki/RBT#ufanet-secret-mini). |
|        | [SECRET SOLO](https://help-domovoy.tilda.ws/sm_solo) | 2.6.02.12 | See the [setup and operation guide](https://github.com/rosteleset/SmartYard-Server/wiki/RBT#ufanet-secret-solo). |
| OMNY   | [VDP-10S](https://shop.nag.ru/product/86844.omny-vdp-10s) | [312.143.10.121](https://data.nag.wiki/OMNY/Firmware/Intercom/VDP-10S/) | |

<a name="controllers-relays"></a>

## Controllers and relays
| Vendor     | Model                                                                              | Recommended firmware                                   | Notes |
|------------|------------------------------------------------------------------------------------|--------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Silines    | [RODOS](https://silines.ru/ethernet/internet-relay/)                               | Any stable release                                       | We tested RODOS-8 and RODOS-9. Other models in the product line are expected to work but have not been tested. |
| Ufanet     | [SECRET MOLE](https://help-domovoy.tilda.ws/secret_mole) | 1.0.5.0 | |
| Bas-IP     | [CR-02BD](https://bas-ip.ru/catalog/access-control/cr-02bd-black) | [3.13.4](https://cdn.bas-ip.com/firmware/manual/access-controllers/) | This model does not support syslog. The mobile app's event log shows only door openings initiated from the app. <br> Follow the [setup instructions](https://github.com/rosteleset/SmartYard-Server/wiki/RBT#bas-ip). |
| Rubetek    | [RACS-1101](https://support.rubetek.com/ru/access-control-system/docs/RACS-1101/)  | [r2025-08#1](https://support.rubetek.com/ru/access-control-system/firmwares/) | |

<a name="client-intercoms"></a>

## Indoor SIP monitors
| Vendor | Model | Notes                                                                                                                                                                                     |
|--------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------|
| Akuvox | [C313S](https://akuvox-rus.ru/produkty/ip-domofony/ip-domofony-klassa-standart/akuvox-c313s)<br>[C315S](https://akuvox-rus.ru/produkty/ip-domofony/ip-domofony-klassa-standart/akuvox-c315s) ||
| Beward | [SM700](https://www.beward.ru/katalog/ip-videodomofony/ustrojstva/sm700/)<br>[SM700W](https://www.beward.ru/katalog/ip-videodomofony/ustrojstva/sm700w/)                                     ||
| Bas-IP | [AZ-07L](https://www.bas-ip.ru/catalog/intercoms/az-07l-white-black/) | Install the Teledom app on the indoor monitor. |

## Cameras
|Vendor|Model|Recommended firmware|
|-|-|-|
|Brovotech|[IPC-MG7-5x60](https://www.brovotech.com/products/8mp-5mp-4mp-2mp-fixed-bullet-eizsense-network-camera)<br/>[IPC-MG7-3x60](https://www.brovotech.com/products/8mp-5mp-2mp-fixed-bullet-value-ir-network-camera)|Any stable release|
|iPera|[iFLOW F-IC-2146CM](https://iflow-tech.ru/products/videocamery/ip-cameri-lite-eco-value/f-ic-2146cm-2-8mm/?sphrase_id=24497)|Any stable release|
|OMNY|[BASE ViBe8EZ-WDS 27135](https://shop.nag.ru/catalog/16713.ip-videonablyudenie/40177.ip-videokamery/89626.omny-vibe8ez-wds-c-27135)|IPCAM_V4.06.62.251024|
|Rubetek|[RVX-4114](https://rubetek.com/market/video/kamera-s-mashinnym-zreniem-kupolnaya-s-fiksirovannym-obektivom-rvx-4114-3-6/)|2026.7v5|

# Smart configurator
> [!WARNING]
> RBT may overwrite manual changes to settings it manages.

RBT automatically configures supported devices in two stages: initial setup and configuration sync.

<a name="initial-configuring"></a>

### Initial setup
Initial setup runs automatically when you add a new device. Leave the factory-default password in place so RBT can connect to the device.

During initial setup, RBT applies the following settings:
* The password specified in the device settings in RBT.
* Recommended audio and video stream settings.
* Concierge number (9999).
* SOS number (112).
* Call timeout (45 s).
* Talk timeout (90 s).
* Unlock duration (5 s).
* Additional one-time settings, depending on the device model.

Regular sync does not reapply settings that are managed only during initial setup.

> [!TIP]
> To repeat initial setup for an existing intercom, first reset it to factory defaults. Then run initial setup from the entrance menu, or set **Initial setup** to **Yes** in the intercom settings and save.

<a name="regular-configuring"></a>

### Configuration sync
RBT reads the following settings from its database and server configuration:
* For outdoor intercoms:
    * DTMF code for the main lock (**DTMF door opening code** in the intercom settings).
    * Event server (`syslog_servers` in the server's `config.json`).
    * SIP account (`backends.sip` in the server's `config.json` and **Server** in the intercom settings).
    * Whether to keep the locks unlocked (**Locks are open** in the intercom settings).
    * Apartment settings and entrance assignments.
    * RFID key cards (superkeys, subscriber keys, flat keys, entrance keys, house keys, company keys).
    * Gate settings (for shared entrances).
    * Global CMS levels (**Levels** in the entrance settings).
    * CMS model (**CMS** in the entrance settings).
    * CMS matrix (CMS settings).
    * NTP server (`ntp_servers` in the server's `config.json`) and time zone (city, then region, then `Europe/Moscow`).
    * Display text (**Display** in the intercom settings, or **Caller ID** in the entrance settings if **Display** is blank).
* For cameras:
    * Event server (`syslog_servers` in the server's `config.json`).
    * Motion detection settings (**Detection** in the camera settings).
    * NTP server (`ntp_servers` in the server's `config.json`) and time zone (**Secondary → Timezone** in the camera settings, or `Europe/Moscow` if unset).
    * On-screen display (OSD) text (**Primary → Name** in the camera settings).

Changes to devices, entrances, apartments, or RFID keys queue reconfiguration tasks for the affected devices. The configurator compares the desired settings with the settings on each device and updates only what differs.

To reconfigure a device manually, run:
```bash
php server/cli.php --autoconfigure-device=<domophone|camera> --id=<device ID> [--first-time]
```

> [!WARNING]
> Editing the server's `config.json` does not queue a sync. Run the configurator manually, or choose **Configure intercom** from the menu of an entrance linked to that intercom.

> [!NOTE]
> RBT does not manage settings such as picture adjustments, audio levels, or audio samples. You can change these directly on the device.

<a name="custom-class"></a>

# Custom device drivers
To override a device driver, create a `custom` subdirectory next to the original driver file and add a class with the same name. The loader checks `custom` before loading the built-in driver. The repository ignores these directories. This example overrides the audio encoding settings:

```php
<?php

// /opt/rbt/server/hw/ip/domophone/is/custom/iscomx1plus.php

namespace hw\ip\domophone\is\custom;

class iscomx1plus extends \hw\ip\domophone\is\iscomx1plus
{

    public function configureEncoding(): void
    {
        $this->apiCall('/camera/audio', 'PUT', [
            'aac_enable' => false,
            'format' => 'PCMA',
        ]);
    }
}
```

# Requirements for device integration

For full integration, both IP cameras and outdoor intercoms must expose an API, send events to a remote server in real time, stream video over RTSP, and provide a current snapshot on request. Syslog is preferred, but other mechanisms, such as HTTP, are also supported. [FALPRS](https://github.com/rosteleset/falprs) uses snapshots for face and license plate recognition.

### Common API requirements

* Change the default administrator password.
* Configure the event server address and port.
* Configure the NTP server.

### Additional requirements for outdoor intercoms

* Trigger relays on request to unlock a door from the [mobile app](https://github.com/rosteleset/SmartYard-Android) or after recognition by [FALPRS](https://github.com/rosteleset/falprs).
* Configure the SIP account and, optionally, the STUN server.
* Configure DTMF codes that trigger relays during a SIP call.
* Set the text shown on the display.
* Enable free passage mode to keep the locks unlocked.
* Configure prefix dialing (gate mode). If the intercom serves multiple buildings with overlapping apartment numbers, it must support a dialing prefix or a separator (`#` or `*`) between the building and apartment numbers.
* Read and update the RFID key list.
* Read and update apartment settings. A typical record contains the apartment number, a SIP number to dial, and a personal access code. RBT supports **only five-digit access codes**. The device may expose these settings separately instead of storing them in one apartment record.

### Analog handset support

For intercoms that can call analog handsets, the API must also support:

* Selecting the coordinate-matrix switch model.
* Assigning an analog number to each apartment. A matrix can use the tens and units digits as row and column coordinates. Alternatively, the apartment settings or dial plan can store the switch port number to which the handset is connected.

The API may also expose line-state thresholds and remote diagnostics. Thresholds can be specified in volts or in device-specific units. Diagnostics can report measured voltages, the detected state (on-hook, off-hook, or door release button pressed), or both.

### Required messages for the event service
| Event type                                              | Examples of messages from real devices                                                                                                                                                                                             |
|---------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Motion started or a face was detected                   | `EVENT: Detected motion in 0 areas. Min area size = 0, max area size = 249344`<br>`SS_MAINAPI_ReportAlarmHappen(0, 2)`<br>`EVENT:600:The face was detected and sent to the server`                                                 |
| Motion stopped (optional)                               | `SS_MAINAPI_ReportAlarmFinish(0, 2)`                                                                                                                                                                                               |
| Door opened via API                                     | `Opening main door by API command`<br>`Opening second door by API command`<br>`Main door opening by API command`<br>`EVENT:108:1:Open door by API`                                                                                 |
| Door opened using an RFID key                           | `Opening door by RFID 0000003375A686, apartment 0`<br>`EVENT:101:803512EA6C2D04::Open Door By Card, RFID Key:803512EA6C2D04, Apartment No`<br>`EVENT:100:197DF8B2:Access allowed by public RFID`                                   |
| Door opened using a personal access code                | `Opening door by code 77777, apartment 12`<br>`EVENT:400:42999:11:Open Door By Code, Code:42999, Apartment No 11`<br>`EVENT:400:13736:2:Access allowed by apartment code`                                                          |
| Door opened using a DTMF code                           | `Open main door by DTMF`<br>`EVENT:106:1:1:Open Door By DTMF, DTMF Symbol 1 ,Apartment No 1`<br>`EVENT:106:1:46:Open door by DTMF`<br>`Open door by VoIP: end-to-end id: 662874536a4e2259690304, alias: 46, relay: 1`              |
| Door opened using an analog handset                     | `Opening door by CMS handset for apartment 12`<br>`Open door by AT: end-to-end id: 8776607cc48b1279369351, alias: 39, relay: 1`                                                                                                    |
| Door opened using a button (signal on a discrete input) | `Main door button press`<br>`104:Main door opened by button press`<br>`EVENT:102:INPUTA:Exit button pressed,INPUTA`<br>`Open door by exit button: relay: 1`<br>`Open door by exit button: relay: 2`                                |
| Call started                                            | `Calling to 12 flat...`<br>`Calling to 1 house 12 flat...`<br>`Start - general: end-to-end id: 8776607cc48b1279369351, alias: 39`                                                                                                  |
| SIP call started                                        | `Calling sip:12@192.168.13.60:5060 through account`<br>`000:[77692] Calling sip:1000134903@192.168.13.60:5060 through account 0(0)...`<br>`Start - VoIP: end-to-end id: 8776607cc48b1279369351, alias: 39, number: 1000050452`     |
| Analog call started                                     | `CMS handset call started for apartment 12`<br>`Start - AT: end-to-end id: 8776607cc48b1279369351, alias: 39, number: 39`                                                                                                          |
| SIP call answered                                       | `701:[13331] SIP talk started for apartment 36`<br>`Baresip event CALL_ESTABLISHED`<br>`Start VoIP call: end-to-end id: 662874536a4e2259690304, alias: 46`                                                                         |
| Analog call answered                                    | `702:[77692] CMS handset talk started for apartment 6`<br>`EVENT:702:Analog handset was picked up`<br>`Start AT call: end-to-end id: 8776607cc48b1279369351, alias: 39`                                                            |
| SIP call ended                                          | `SIP call done for apartment 12, handset is down`<br>`Ending VoIP by reason "14: Call ended, receiver initiative": end-to-end id: 662874536a4e2259690304, alias: 46`                                                               |
| Analog call ended                                       | `CMS handset call done for apartment 12, handset is down`<br>`Ending AT call by reason "14: Call ended, receiver initiative": end-to-end id: 8776607cc48b1279369351, alias: 39`                                                    |
| All calls ended                                         | `000:[77692] All calls are done for apartment 6`<br>`EVENT:000:Finished Call'`<br>`General ending call: end-to-end id: 8776607cc48b1279369351, alias: 39, full duration: 8 s, first call duration: 0 s, second call duration: 4 s` |
