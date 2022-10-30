# Spicetify Marketplace

<p>
  <a href="https://github.com/spicetify/spicetify-marketplace/releases/latest">
    <img src="https://img.shields.io/github/v/release/spicetify/spicetify-marketplace?include_prereleases">
  </a>
  <a href="https://github.com/spicetify/spicetify-marketplace/issues?q=is%3Aissue+is%3Aclosed">
    <img src="https://img.shields.io/github/issues-closed/spicetify/spicetify-marketplace">
  </a>
  <a href="https://github.com/spicetify/spicetify-marketplace/commits/main">
    <img src="https://img.shields.io/github/commit-activity/m/spicetify/spicetify-marketplace">
  </a>
</p>

Customize your Spotify client directly from within [Spicetify](https://github.com/spicetify/spicetify-cli)!  

Marketplace allows you to **browse, download, and install** extensions, themes, and CSS snippets with ease. You can also browse custom apps, but will need to do some manual installation to get them working.

Made with [Spicetify Creator](https://github.com/spicetify/spicetify-creator)

Navigate the wiki using the sidebar on the right to get started!

## How it works
[//]: # "TODO: Re-write this entire section, since it will change a lot once we switch to the mono-manifest system"
Though the app is, and will, become more advanced and complex, this serves as a summary to help you understand how Marketplace functions in a nutshell. More details are provided in other sections of the wiki.
1. `componentDidMount` triggers `newRequest`, which triggers `loadAmount()`
2. `loadAmount` calls `loadPage` in a loop until it has the requested amount of cards or runs out of results
3. `loadPage` calls `getRepos(page)` to get the next page of extensions. It queries the GitHub API for any repos with the "spicetify-extensions" topic. We'll likely add our own tag in the future, like "spicetify-marketplace".
4. Then it loops through all the results and runs `getTaggedRepos()`, which fetches a `manifest.json` file from the repo's root folder. If it finds one, we generate a card based on the info.
* If the active tab is "Installed", `loadPage` calls `getLocalStorageDataFromKey(LOCALSTORAGE_KEYS.installedSnippets)` to get the extensions from the localstorage and generate the cards from there.
* If the active tab is "Snippets", `loadPage` calls `fetchCssSnippets()` and generates cards from the most recent `snippets.json` on GitHub.

## Back up Marketplace

### Exporting Marketplace
This stores data such as installed themes, extensions, and snippets(custom snippets are included.)

```
- Go into the Marketplace settings menu
- Scroll down to Backup/Restore and click it
- Click Export Marketplace
- Your data is now copied to your computer, create a text file on your computer and paste in the information
```
### Importing Marketplace
This will overwrite any other marketplace settings that share the same local storage keys

```
- Go into the Marketplace settings menu
- Scroll down to Backup/Restore and click it
```
**THEN**
```
- Paste your data into the provided text area
- Click Import Marketplace
```
**OR**
```
- Click Import From File
- Select txt file with your marketplace information stored
```

## Disclaimer
All creations are made by the community, they are **not** maintained nor validated by Spicetify. They might contain unwanted code. Be careful of what you install, review the code before use if possible. We hold no responsibility for these extensions or anything installed via this custom app. If you find any malicious extension, please [submit an issue](https://github.com/spicetify/spicetify-marketplace/issues/new?template=malicious-extension-report.md) so we would exclude it from Marketplace.

## Note
This project is a work-in-progress and is not finished, polished, or guaranteed to work. Undesirable behaviors are expected.