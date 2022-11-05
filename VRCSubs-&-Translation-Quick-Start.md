# Setting up VRCSubs
1. Install Python from: https://www.python.org/downloads/ and **be sure to check "Add python.exe to PATH"**

![](https://cyberk.it/FkpJieiq)

2. Download the repository as a zip from https://github.com/cyberkitsune/vrc-osc-scripts

![](https://cyberk.it/xbzZcYMo)

3. Extract the zip file and put the vrc-osc-scripts-main folder somewhere

![](https://cyberk.it/tdPIQnJz)

4. **If you have VR:** Start SteamVR, connect your VR headset

![](https://cyberk.it/WIJisvdX)

5. Double click on `RunVRCSubs.bat`

![](https://assets.cyberkitsune.net/share/explorer_3X4UN3vfyu.png)

6. If you see `"Starting audio collection!"` it is working!

![](https://cyberk.it/CIDGVXBx)

7. In VRChat, make sure OSC is enabled in the action wheel.

![](https://cyberk.it/UFPaeWZU)

# Changing Language and using Translation
## Input Language
To change the language **you speak**, open the `Config.yml` file for VRCSubs in Notepad

![](https://cyberk.it/zmvPKNcc)

Change the line that says `CapturedLanguage: "en-US"` to your language of choice as described in http://www.lingoes.net/en/translator/langcode.htm

![](https://cyberk.it/PDXPjUvL) -> ![](https://cyberk.it/qKHvBMmG)

Example languages:
* `en-US` - English (USA)
* `es-MX` - Spanish (Mexico)
* `ja-JP` - Japanese
* `ko-KR` - Korean
* `zh-CN` - Chinese (Mandarin)
* `yue-HK` - Chinese (Cantonese) 

Afterwards, restart VRCSubs (Close it and rerun the `.bat` file)
## Translation
To enable machine translation of speech, open the `Config.yml` file for VRCSubs in Notepad.

![](https://cyberk.it/zmvPKNcc)

Change `EnableTranslation: false` to `EnableTranslation: true`, and set the language to translate to in `TranslateTo` -- `TranslateTo` uses language codes as described above.

![](https://cyberk.it/BBPWTgep) -> ![](https://cyberk.it/uvAYUfeS)

Afterwards, Restart VRCSubs (Close it and rerun the `.bat` file)

