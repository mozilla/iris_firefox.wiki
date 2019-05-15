## Release
All releases including regularly scheduled releases, point-releases, and chemspills must be tested.
### Locales
The following locales are considered tier-1 and should be tested on all releases:
* ```ar, de, en-US, es-ES, fr, ja, ja-JP-mac, ko, pl, pt-PT, ru, tr, vi, zh-CN```

### Update Channels
There are three update channels used to verify release build updates.
* **Pre-Staging**: ```release-localtest```
* **Staging**: ```release-cdntest```
* **Production**: ```release```

### Versions
* ```<= 55.*``` ⭢ ```56.0``` ⭢ ```latest``` on Windows
* ```<= 55.*``` ⭢ ```57.0.4``` ⭢ ```latest``` on Mac OS and Linux
* ```>= 56.*``` ⭢ ```latest``` on all platforms

### Tests
* **Manual**: verifies a manual check for updates works
* **Background**: verifies an automated update in the background works, requires modified user.js file

### Platforms
| Operating System      | Architecture | Build |
|-----------------------|--------------|-------|
| Windows 10            | 64-bit       | 64-bit| 
| Windows 7             | 64-bit       | 32-bit|
| Mac OS 10.13          | 64-bit       | 64-bit|
| Ubuntu LTS            | 64-bit       | 64-bit|
| Windows XP/Vista¹     | 32-bit       | 32-bit|

¹ *Windows XP & Vista are still utilized for ESR52*

### Reporting
Once update tests are completed a sign-off email is sent to the release sign-off team using one of these [templates](https://wiki.mozilla.org/QA/Ondemand_Update_Tests#Reporting).

For more information on the update testing sign-off workflow please see the [Build Updates Sign-off Flows](https://docs.google.com/document/d/1t1ttKtQWYveFv1tdNTrkonL4tr3wa67GiCUOw7Q5iks/edit) document.

### Whats New Page
Any given release may receive a Whats New Page as defined in a release-specific bugzilla report and must be tested for the following conditions. Builds/locales not specified must also be tested to ensure the What's New Page does not appear.

| Firefox Account | Build | Sync'd Mobile Device | Send-to Widget Support¹ | What's New Page² |
|-----------------|-------|----------------------|------------------------|-----------------|
| Signed Out | en-US | n/a | n/a | [Pocket signup page](https://user-images.githubusercontent.com/205591/44817612-dadc8b00-ab9a-11e8-9256-80174a3c640c.png) |
| Signed Out | localized | n/a | n/a | [Firefox Account signup page](https://user-images.githubusercontent.com/205591/44820933-fe5a0280-aba7-11e8-9bf5-e766df722c42.png) |
| Signed In | all | ✘ | ✘ | [QR code page](https://user-images.githubusercontent.com/205591/44810489-af4fa580-ab86-11e8-9ff5-bb7454231323.png) |
| Signed In | all | ✘ | ✔ | [Send To widget page](https://user-images.githubusercontent.com/205591/44810476-a232b680-ab86-11e8-82d3-05b059780332.png) |
| Signed In | all | ✔ | ✘ | [QR code page](https://user-images.githubusercontent.com/205591/44810489-af4fa580-ab86-11e8-9ff5-bb7454231323.png) |
| Signed In | all | ✔ | ✔ | [Send To widget page](https://user-images.githubusercontent.com/205591/44810476-a232b680-ab86-11e8-82d3-05b059780332.png) |

¹ *Send-to Widget support varies release to release as defined in [bedrock/settings/base.py](https://github.com/mozilla/bedrock/blob/master/bedrock/settings/base.py#L1214)*<br>
² *What's New Page support varies release to release as defined in a release-specific bug*

## Enterprise Support Release
All ESR releases including regularly scheduled releases, point-releases, and chemspills must be tested.

### Locales
```ar, de, en-US, es-ES, fr, ja, ja-JP-mac, ko, pl, pt-PT, ru, tr, vi, zh-CN```

### Update Channels
* **Pre-Staging**: ```esr-localtest```
* **Staging**: ```esr-cdntest```
* **Production**: ```esr```

### Watershed Versions
A *watershed* defines an intermediate version that earlier versions of Firefox must update to before receiving the latest update. For ESR, the following represents the conditions that must be tested.
* **Windows XP/Vista**: Firefox ESR 45.* or earlier update to ```ESR 52``` and display a [KB article](https://support.mozilla.org/en-US/kb/end-support-windows-xp-and-vista) explaining end-of-life.
* **Windows 10**: Firefox ESR 45.* or earlier should update to ```ESR 52``` before updating to latest
* **Windows 7**: Firefox ESR 45.* or earlier watershed to ```ESR 52``` before updating to latest
* **Mac OS**: Firefox ESR 45.* or earlier watershed to ```ESR 52``` before updating to latest
* **Linux**: Firefox ESR 45.* or earlier watershed to ```ESR 52``` before updating to latest

### Tests
* **Manual**: verifies a manual check for updates works
* **Background**: verifies an automated update in the background works, requires modified user.js file

### Platforms
| Operating System      | Architecture | Build |
|-----------------------|--------------|-------|
| Windows 10            | 64-bit       | 64-bit| 
| Windows 7             | 64-bit       | 32-bit|
| Mac OS 10.13          | 64-bit       | 64-bit|
| Ubuntu LTS            | 64-bit       | 64-bit|
| Windows XP/Vista¹     | 32-bit       | 32-bit|

¹ *Windows XP & Vista are still utilized for ESR52*

### Reporting
Once update tests are completed a sign-off email is sent to the release sign-off team using one of these [templates](https://wiki.mozilla.org/QA/Ondemand_Update_Tests#Reporting).

For more information on the update testing sign-off workflow please see the [Build Updates Sign-off Flows](https://docs.google.com/document/d/1t1ttKtQWYveFv1tdNTrkonL4tr3wa67GiCUOw7Q5iks/edit) document.

## Beta
### Versions
* ```<= 56.0b2``` ⭢ ```56.0b3``` ⭢ ```latest``` on all platforms
* ```>= 56.0b3``` ⭢ ```latest``` on all platforms

### Locales
* ```ar, de, en-US, es-ES, fr, ja, ja-JP-mac, ko, pl, pt-PT, ru, tr, vi, zh-CN``` are Tier 1 and required to be tested

### Update Channels
* ```beta-cdntest``` is used for testing staged updates
* ```beta``` is used for testing in production updates

## Developer Edition
### Versions
* ```<= 56.0b2``` ⭢ ```56.0b3``` ⭢ ```latest``` on all platforms
* ```>= 56.0b3``` ⭢ ```latest``` on all platforms

### Locales
* Tier 1: ```ar, de, en-US, es-ES, fr, ja, ja-JP-mac, ko, pl, pt-PT, ru, tr, vi, zh-CN```

### Update Channels
There are two update channels used to verify Developer Edition build updates.
* Staging: ```aurora-cdntest```
* Production: ```aurora```

### Tests
* **Manual**: verifies a manual check for updates works
* **Background**: verifies an automated update in the background works, requires modified user.js file

### Platforms
| Operating System      | Architecture | Build |
|-----------------------|--------------|-------|
| Windows 10            | 64-bit       | 64-bit| 
| Windows 7             | 64-bit       | 32-bit|
| Mac OS 10.13          | 64-bit       | 64-bit|
| Ubuntu LTS            | 64-bit       | 64-bit|
| Windows XP/Vista¹     | 32-bit       | 32-bit|

¹ *Windows XP & Vista are still utilized for ESR52*

### Reporting
Once update tests are completed a sign-off email is sent to the release sign-off team using one of these [templates](https://wiki.mozilla.org/QA/Ondemand_Update_Tests#Reporting).

For more information on the update testing sign-off workflow please see the [Build Updates Sign-off Flows](https://docs.google.com/document/d/1t1ttKtQWYveFv1tdNTrkonL4tr3wa67GiCUOw7Q5iks/edit) document.

## Nightly
Updates for Nightly are not currently tested on a regular basis.