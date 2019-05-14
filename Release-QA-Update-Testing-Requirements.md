### Builds
* **Release**: updates from ```60+``` to each ```release```, ```dot-release```, and ```chemspill```
* **ESR**: updates to each release, dot-release, and chemspill are tested
* **Beta**: updates to the 3rd through the final Beta build are tested (watershed to 56.0b3)
* **DevEdition**: updates to the 1st and 2nd Beta builds are tested (watershed to 56.0b3)
* **Nightly**: updates are not currently tested

For more information please see the [Build Updates Sign-off Flows](https://docs.google.com/document/d/1t1ttKtQWYveFv1tdNTrkonL4tr3wa67GiCUOw7Q5iks/edit) document.

### Channels
* **Release**: ```release-localtest, release-cdntest, release```
* **ESR**: ```esr-localtest, esr-cdntest, esr```
* **Beta**: ```beta-cdntest, beta```
* **DevEdition**: ```aurora-cdntest, aurora```

### Locales
All tier-1 locales are required as follows:
> ar, de, fr, en-US, es-ES, ja / ja-JP-mac, ko, pl, pt-PT, ru, tr, vi, zh-CN

All other locales are not required but would be desired as time/resourcing allows.

### Platforms
| Operating System      | CPU Architecture | Build Architecture |
|-----------------------|------------------|--------------------|
| Windows 10            | 64-bit           | 64-bit             | 
| Windows 7             | 64-bit           | 32-bit             |
| Mac OS 10.13          | 64-bit           | 64-bit             |
| Ubuntu LTS            | 64-bit           | 64-bit             |

*Windows XP & Vista are still utilized for ESR52*

### Watersheds
Some earlier Firefox builds have watershed updates, meaning that they update to an intermediate version before updating to the latest build. These intermediate or watershed versions are indicated below.

* **Release**: Windows watersheds at ```56.0```, Linux/MacOS watersheds at ```57.0.4```
* **Beta**: All platforms watershed at ```56.0b3```
* **DevEdition**: All platforms watershed at ```56.0b3```
* **ESR**: All platforms watershed at ```52.0esr``` and display a [KB article](https://support.mozilla.org/en-US/kb/end-support-windows-xp-and-vista) explaining EOL for Windows XP & Vista

### Reporting
Once update tests are completed a sign-off email is sent to the release sign-off team using one of these [templates](https://wiki.mozilla.org/QA/Ondemand_Update_Tests#Reporting).

### Test Types
* **Manual**: verifies a manual check for updates works
* **Background**: verifies an automated update in the background works, requires modifying user preferences

### Whats New Page
Updates on the Whats New Page (WNP) are run only on RC builds and Dot Releases. There usually is a bug specific for each version which specify the rules.

* **Locales**: tested to ensure they receive the WNP or not, depending on the specification
* **Conditions**:
  * en-US build, not signed in to Firefox Account - shows a page like [this](https://user-images.githubusercontent.com/205591/44817612-dadc8b00-ab9a-11e8-9256-80174a3c640c.png)