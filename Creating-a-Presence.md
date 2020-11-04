# Creating a Presence

## Prerequisites
- [Node.JS](https://nodejs.org/)
- [Git](https://git-scm.com/downloads)
- [Yarn](https://yarnpkg.com/) ([install](https://yarnpkg.com/getting-started/install))
- [Latest TypeScript compiler](https://www.typescriptlang.org/#download-links) installed
- Basic knowledge of TypeScript

## Setup
1. Install [Git](https://git-scm.com/downloads)
2. Install [Node.JS](https://nodejs.org/)  
I recommend using [nvm](https://github.com/nvm-sh/nvm/blob/master/README.md) (or [nvm-windows](https://github.com/coreybutler/nvm-windows)) and running `nvm install --lts && nvm alias default node`.
3. Install [Yarn](https://yarnpkg.com/) and [TypeScript](https://www.typescriptlang.org/index.html#download-links)  
`npm i -g typescript yarn`
4. Go into a folder, open your terminal in that folder and type `git clone https://github.com/Steemcord/Presences`.
5. Go into the `Presences` folder, create a folder (name it whatever) and `cd Presences/FolderName`.
6. Create an `index.ts` file, and a `metadata.json` file
7. Turn on `Developer Mode` in the settings of Steemcord
8. Read further on what else you need to do

## Metadata
The `metadata.json` file is the data for the presence. If there are any problems, the client will give you a detailed error on the metadata.
```jsonc
{
  // optional[string] - Not required, but recommended so your IDE follows this schema
  "$schema": "https://snazzah.com/steemcord-schema/1.json",
  // required[number] - The app ID from the store URL (ex. https://store.steampowered.com/app/4000/Garrys_Mod/)
  "app_id": 4000,
  // required[string] - The name of the app
  "name": "Garry's Mod",
  // required[string] - The version of the presence, must be in SemVer
  "version": "1.0.0",
  // required - The author of the presence
  "author": {
    "name": "Username",         // required [string]
    "avatar": "URL",            // optional [string] A URL for your avatar
    "url": "URL",               // optional [string] A URL for your website
    "github": "GITHUB_USERNAME" // optional [string] The username to your GitHub account
  },
  // optional[array] - An array of contributors to the presence, follows the same structure as `author`
  "contributors": [],
  // optional[string] - An array of alternate names of the app
  "altnames": [],
  // optional[string] - The description of the app
  "description": "Garry's Mod is a physics sandbox. There aren't any predefined aims or goals. We give you the tools and leave you to play.",
  // optional[string] - The icon of the app, must be square, recommended to be a small file size.
  "icon": "https://example.com/icon.png",
  // optional[string] - The URL where Steemcord will look for the `index.ts` on.
  "script_url": "URL",
  // optional[string] - The URL where Steemcord will look for the `metadata.json` on.
  "update_url": "URL"
}
```

## Script `index.ts`
The `index.ts` is the code of the script, where it gets information from Steam's rich presence and translates it to Discord. All scripts are sandboxed and do not receive sensitive information.
```ts
const presence = new Presence({
  // The Client ID of the Discord Application (https://discordapp.com/developers/applications)
  clientID: '471773803689541644',
  // This is required in order to be used in Steemcord.
  module
});

/**
 * You can put anything between this space, like string maps, functions and what not.
 * You can use the global `STEEMCORD_VERSION` to get the version of Steemcord that the presence is running on.
 * 
 */

presence.on('richPresenceUpdate', async steamPresence => {
  /**
   * `richPresenceUpdate` is fired everytime the rich presence of a game has changed, which may be often or rare
   * depending on the game.
   * 
   * It's recommended for the script to have variables outside of this function
   * if you want to have some sort of "state" system.
   */

  /**
   * SteamPresence follows this format:
   * 
   * presenceArray: An array of objects that have a `key` key and `value` key.
   *   You can see what is shown in this array by looking into the Developer tab of Steemcord
   *   while a game is outputting rich presence.
   * presence: Same as `presenceArray`, but in object form for convenience.
   * presenceText: The text that is shown in Steam's rich presence. This is shown below your Steam username.
   */

  /**
   * PresenceData follows this format:
   * 
   * state: The lower text of the Discord presence.
   * details: The upper text of the Discord presence.
   * startTimestamp: The unix epoch timestamp that the presence will count up from.
   * endTimestamp: The unix epoch timestamp that the presence will count down to.
   * largeImageText: The tooltip text that shows when you hover over the large image.
   * largeImageKey: The large image's key to your application's art assets.
   * largeImageText: The tooltip text that shows when you hover over the large image.
   * smallImageKey: The small image's key to your application's art assets.
   * smallImageText: The tooltip text that shows when you hover over the small image.
   * partyCount: The number that is shown as "(# of partySize)" to the left of the `details` text.
   * partySize: The number that is shown as "(partyCount of #)" to the left of the `details` text.
   */
  const presenceData: PresenceData = {
    largeImageKey: 'logo',
    state: 'In the menus',
    startTimestamp: Date.now()
  };

  presence.setActivity(presenceData);

  // You can also do `presence.clearActivity()` to clear the presence from your Discord profile.
});
```

## Loading the presence
1. Go to the Developer tab and click `Load Presence`.
2. Go to the folder with the `index.ts` and `metadata.json` files.
3. Done! Any changes will be hot-reloaded and distributed in seconds!