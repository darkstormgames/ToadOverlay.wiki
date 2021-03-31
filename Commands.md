# Commands
All commands of this bot are split in three categories:
* User commands (These are for everything that happens on your discord server)
* DM commands (These are for managing your overlay (e.g.: changing the appearance or deleting all your data))
* Toad commands (These are not executable by the user itself. They are just reading data from whatever Toad sends)

For more information (like alternative short commands) on commands, visit the corresponding wiki page.

## Full list of commands
### User commands
| Command | Parameter type | Description |
| --- | --- | --- |
| `_setup` | NONE | Sets up a new overlay for the user in the channel the command has been executed in |
| `_reset` | NONE | Resets scores to zero for all overlays in the channel the command has been executed in |
| `_delete` | NONE/User-Mention | Deletes the overlay in the channel the command has been executed in for the executing user or the mentioned user (You need to have the KICK MEMBERS permission to delete the overlay of others) |
| `_home` | URL/NUMBER | Reads all neccessary data from the MKC registry and assigns it to the home team for the channel this command has been executed in |
| `_guest` | URL/NUMBER | Reads all neccessary data from the MKC registry and assigns it to the guest team for the channel this command has been executed in |
| `_setlogo-home` | IMAGE/URL/EMPTY | Upload an image with the command as text, or use an URL to your logo. Leaving any sort of parameter empty just removes the image URL |
| `_setlogo-guest` | IMAGE/URL/EMPTY | Upload an image with the command as text, or use an URL to your logo. Leaving any sort of parameter empty just removes the image URL |
| `_setname-home` | TEXT | Just pass the name of the team as text |
| `_setname-guest` | TEXT | Just pass the name of the team as text |
| `_settag-home` | TEXT | Just pass the tag used as text |
| `_settag-guest` | TEXT | Just pass the tag used as text |
| `_tracktable` | MK8D-TRACK-ABBREVIATION | This is an alternative to the TrackTable Bot, because it can not be invited to servers anymore until it gets verified |
| `_friendcode` | User-Mention/FC/Search-String | One command to manage them all! Check out the documentation on this command to learn more on how to use the friendcode management |
| `_schedulewar` | NONE/NUMBERS/TIMES | An easy way through reactions to gather players for wars on your server |
| `_lineup` | NONE(/NUMBER/TIME) | IN DEVELOPMENT!! - This command will be used later on as a way to automatically output lineups for your matches and ping scheduled players as a reminder for the corresponding war |


### DM commands
| Command | Parameter type | Description |
| --- | --- | --- |
| `help` | NONE | Sends the user a DM on some basics how to use the bot |
| `sethtml` | [HTML-body] | Sets the html body of the overlay to the content in between the [] |
| `setstyle` | [CSS-styles] | Sets the css styles of the overlay to the content in between the [] |
| `setimage` | [URL] | Sets the background image of the overlay to the image of the URL in between the [] |

### Toad commands
| Command | Parameter type | Description |
| --- | --- | --- |
| startwar | NONE | Sets the scores of the overlay back to zero when a new war has been started |
| updatescore | EMBED | Updates the total scores after each action of the user that affects the scores of the data Toad handles |