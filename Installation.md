## Auto Install 
### Windows
Open Powershell and paste the following:

```powershell
Invoke-WebRequest -UseBasicParsing "https://raw.githubusercontent.com/spicetify/spicetify-marketplace/main/resources/install.ps1" | Invoke-Expression
```
### MacOS and Linux
Open a terminal and paste the following:

```shell
curl -fsSL https://raw.githubusercontent.com/spicetify/spicetify-marketplace/main/resources/install.sh | sh
```

## Manual Install (recommended)
You can either download the latest release from [here](https://github.com/spicetify/spicetify-marketplace/releases), or download the latest dev build from the [dist](https://github.com/spicetify/spicetify-marketplace/tree/dist) branch [here](https://github.com/spicetify/spicetify-marketplace/archive/refs/heads/dist.zip).
Extract the zip, and copy resulting folder into your [Spicetify](https://github.com/spicetify/spicetify-cli) custom apps directory as "marketplace":
| **Platform** | **Path**                                                                               |
|------------|------------------------------------------------------------------------------------------|
| **Linux**      | `~/.config/spicetify/CustomApps/` or `$XDG_CONFIG_HOME/.config/spicetify/CustomApps/`|
| **MacOS**      | `~/.config/spicetify/CustomApps/` or `$SPICETIFY_CONFIG/CustomApps/`                 |
| **Windows**    | `%userprofile%/.spicetify/CustomApps/`                                               |


At least one theme must be applied in order for Marketplace to install themes correctly, in case you haven't applied one you can use the `Marketplace` placeholder theme. Start by making a `Marketplace` folder in the `Themes` directory inside Spicetify config folder, download [this color scheme file](https://github.com/spicetify/spicetify-marketplace/blob/main/resources/color.ini) then run the following commands:
```
spicetify config inject_css 1
spicetify config replace_colors 1
spicetify config current_theme Marketplace
```

After putting the marketplace folder into the correct custom apps folder, run the following command to enable it:
```
spicetify config custom_apps marketplace
spicetify apply
```
Note: Using the `config` command to add the custom app will always append the file name to the existing custom apps list. It does not replace the whole key's value.

Or you can manually edit your `config-xpui.ini` file. Add your desired custom apps folder names in the `custom_apps` key, separated them by the | character.
Example:

```ini
[AdditionalOptions]
...
custom_apps = reddit | marketplace
```

Then run:

```
spicetify apply
```