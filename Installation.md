[![](https://img.shields.io/badge/ToadOverlay-invite-success?logo=discord&colorB=7289DA)](https://discord.com/api/oauth2/authorize?client_id=710403066213433385&scope=bot)

### Setting up your first overlay

1. Make sure the bot has the same permissions on your server as the Toad bot.
2. Execute the command `_setup` in the channel, where you usually use your Toad bot.
3. Add a new browser source in OBS or Streamlabs and use the URL the bot has sent you per DMs.
  * Width: 1000
  * Height: ~120-150
  * Check the two boxes at the bottom of the page ("Shutdown source when not visible" and "Refresh browser when scene becomes active")
4. Use Toad bot as you are used to.

### Setting up the home and guest team
#### Set home team (for each channel separately)

1. Go to the [registry on mariokartcentral](https://www.mariokartcentral.com/mkc/registry/teams/category/150cc) and look for your own team.
2. Copy the URL to your team or note the id (the number at the end of the URL).
3. Go to the discord channel you have executed the `_setup` command in and use one of the following commands:
  * `_home mkc-url` (replace "mkc-url" with the copied URL) **Example:** `_home https://www.mariokartcentral.com/mkc/registry/teams/1064`
  * `_home mkc-id` (replace "mkc-id" with the noted id of your team) **Example:** `_home 1064`
4. Wait a few seconds, until the bot fetches all data from the profile.
  * If the bot hasn't updated anything in ~30 seconds, try it again, because the bot might have crashed...
  
#### Set guest team (for each channel separately)
1. Execute the same steps as you would for the home team, but replace `_home` with `_guest`.
2. The overlay should be updated after a few seconds.

### Just use Toad bot, as you're used to 