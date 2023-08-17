All commands here assume the prefix is `?`
If something here is not correct or in general need help, feel free to message `Make#6000`.

## Addme

#### What it does
 - Adds you to the bot userbase. Also registers you as a verified user or a guest with server roles.

#### What it needs
 - A scoresaber userid in the form of a number or a url.

#### Example
 - `?addme 12345678912345697` or `?addme https://scoresaber.com/u/12345678912345697`

## Beatsavior **THIS COMMAND IS DEPRECATED**

#### What it does
 - Verifies you as a beatsavior user ( currently bugged and is not needed ).

#### What it needs
 - You need to be a registered user with the `?addme` command. 
 - You need to have your latest score on scoresaber be one of the scores on the beatsavior latest.
#### Example
 - `?beatsavior`

## Compare  **THIS COMMAND IS DEPRECATED**

#### What it does
 - Gives you a comparison of your and another players general stats such as pp, average acc and rank.

#### What it needs
 - You need to be a registered user with the `?addme` command. 
 - A comparison target with either a ping ( other user needs to be registered ) or a scoresaber id.

#### Example
 - `?compare @user` or `?compare 12345678912345697`

## Countryrank

#### What it does
 - Gives you a playlist of a specific players #x scores in the country.

#### What it needs
 - A user ID 
 - A rank

#### Example
 - `?countryrank 12345678912345697 2`

## Creatematch

#### What it does
 - Creates a "match" of pinged users for ease of muting with the `?mutematch` command.

#### What it needs
 - Atleast 1 user to be pinged for the creation of the match.
 - **Command user needs to have the Koordinaattori role.** 

#### Example
 - `?creatematch @user @user2 @user3`

## Createplaylist

#### What it does
 - Creates a playlist of provided bsr keys and title, image optional. 

#### What it needs
 - A playlist title and atleast 1 bsr key. 
 - Every new map needs to start on a new line.

#### Example
 - `?createplaylist playlistname`

`25f`

`1`

`6666`

`https://i.imgur.com/HPQDKCV.jpeg`

## Createroles

#### What it does
 - Creates the "Top" roles on the server.

#### What it needs
 - **Command user needs to be the server owner**.

#### Example
 - `?createroles`

## Deletematch

#### What it does
 - Deletes your currently coordinated match.

#### What it needs
 - You need to have an active match.
 - **Command user needs to have the Koordinaattori role to even create a match.** 

#### Example
 - `?deletematch`

## Deleteme

#### What it does
 - Deletes you from the bot user base, also removes your "Top" role.

#### What it needs
 - You need to be a registered bot user with the `?addme` command.

#### Example
 - `?deleteme`

## Emojiupload

#### What it does
 - Uploads a necessary emoji for embed sending.

#### What it needs
 - **Command user needs to be the server owner**.

#### Example
 - `?emojiupload`

## Fix

#### What it does
 - Does varios database fixes depending on whats needed.
#### What it needs
 - **Command user needs to be the server owner**.
#### Example
 - `?fix`

## Forcesaverdata

#### What it does
 - Forces the full [beatsaver data dump from github](https://github.com/andruzzzhka/BeatSaberScrappedData/blob/master/combinedScrappedData.zip) to be inserted into the local beatsaver database.

#### What it needs
 - **Command user needs to be the server owner**.
#### Example
 - `?forcesaverdata`

## Gains

#### What it does
 - First time running the command it downloads all the scores from the user and updates values such as pp, rank and countryrank into the database.
 - Second time running the command calculates your "gains", such as pp gained, rank gained/lost, how many maps you played and possible beatsavior data if it exists. 

#### What it needs
 - You need to be a registered bot user with the `?addme` command.
#### Example
 - `?gains`

## Getranked

#### What it does
 - Gets all the ranked maps from the scoresaber API, displays all new ranked maps in a neat format and updates local db pp values for new maps.
#### What it needs
 - **Command user needs to be the server owner**.
 - If no embed for each new map is wanted you can use the `nopost` argument after the value. Recommended for first time running the command.

#### Example
 - `?getranked` or `?getranked nopost`

## Guest

#### What it does
 - Assings the `guest` role to the user.

#### What it needs
 - The user needs to have the `landed` role.

#### Example
 - `?guest`

## Help

#### What it does
 - Sends the user a dm of all possible commands.

#### What it needs
 - User needs to be able to recieve direct messages.

#### Example
 - `?help`

## Hmd

#### What it does
 - Assings roles to the user of their chosen HMDs.

#### What it needs
 - The user needs to provide a choice of HMD(s) from the given list, can be seen by typing `?hmd help` or just `?hmd`

#### Example
 - `?hmd index` or `?hmd index vive` if multiple roles are needed at the same time.

## Improve

#### What it does
 - Gives you a list of maps you have a score of over or under a specified amount.

#### What it needs
 - An operator of `over` for scores over or `under` for scores under amount.
 - An amount of accuracy.
 - You need to have used the `?gains` command first.

#### Example
 - `?improve under 95` will give scores under 95%
 - while `?improve over 95` will give scores over 95%

## Leaderboard

#### What it does
 - Displays scores from the local db in a neat embed format.

#### What it needs
 - A bsr key and a difficulty
 - If no difficulty is provided the user will be prompted with available difficulties on that map.
 - or `old` as first argument to have scores from leaderboard id on scoresaber.

#### Example
 - `?leaderboard 25f expert+` or `?leaderboard old 370313`

## Me

#### What it does
 - Displays your scoresaber stats, such as rank, countryrank, pp, avg acc etc.

#### What it needs
 - You need to be a registered bot user with the `?addme` command.
#### Example
 - `?me`

## Mutematch

#### What it does
 - Mutes your currently koordinated match.

#### What it needs
 - You need to have an activate match through `?creatematch` command.
 - **Command user needs to have the Koordinaattori role to even create a match.** 

#### Example
 - `?mutematch`

## Playlist

#### What it does
 - Creates a playlist of choice *see examples below*
  - `Random` with an amount and optional filters in any order (NJS, NPS or song length).
  - `Rating` with an amount, over or under and rating (in %, true rating).
  - `Beatsage` all beatsage maps in the local database.
  - `Mapper` all maps by specific mapper(s) in the local database.
  - `Ranked` all ranked maps. Optionally with star ratings over or under a value.

#### What it needs
 - An argument what sort of playlist the user wants, *see above*. 

#### Examples
 - `?playlist ranked`
 - `?playlist ranked under 9` 
 - `?playlist mapper nailgunjesus joshabi`
 - `?playlist random 50 njs:under:14 nps:over:11 length:under:60(in seconds)` 
 - `?playlist rating 25 over 90(in %, true rating)`

## Playlistinfo

#### What it does
 - Displays info such as bsr keys, map name, mapper, artist etc. from the provided playlist.
 - If a difficulty is highlited, also displays the difficulty, NJS, NPS etc.

#### What it needs
 - The user needs to provide a playlist in the same command as an attachment.
 
#### Example
 - `?playlistinfo` + attachment

## Playlistupdate

#### What it does
 - Tries to update all the maps on the playlist to the newest version of that map, can also remove deleted maps from the playlist.

#### What it needs
 - The user needs to provide a playlist in the same command as an attachment.
 - Can provide `clean` as argument to remove deleted maps instead of just warning of them.

#### Example
 - `?playlistupdate` + attachment
 - `?playlistupdate clean` + attachment

## Randombsr

#### What it does
 - Sends a random bsr key to the chat with songname in a spoiler tag for extra spiciness.

#### What it needs
 - Nothing

#### Example
 - `?randombsr`

## Recentlist

#### What it does
 - Gives you a playlist of a players x amount of recently played maps.

#### What it needs
 - A player id.
 - An amount.

#### Example
 - `?recentlist 1235123142451 20`

## Roleme

#### What it does
 - Gives the user a "Top" role if the user has the correct country.

#### What it needs
 - You need to be in the correct country.
 - You need to be a registered bot user with the `?addme` command.

#### Example
 - `?roleme`

## Roll

#### What it does
 - Default functionality without argument, rolls a number between 0 and 100.
 - With argument, rolls a number between 0 and provided number as long as its finite.

#### What it needs
 - Nothing

#### Example
 - `?roll 200` or `?roll`

## Scorecheck

#### What it does
 - Shows score and possible beatsavior data of selected leaderboard.

#### What it needs
- A leaderboard id and a target user (if no target user, defaults to yourself)
- The targeted user needs to have set a song on that leaderboard

#### Example
- `?scorecheck 295833` or `?scorecheck 181568 76561198362923485`

## Snipelist

#### What it does
 - Gives the user a list of scores where they have a lower score than the targeted user.

#### What it needs
 - The user needs to have used the `?gains` and `?addme` commands.
 - A target in form of a ping `@user` or a scoresaber id.
 - Argument as ranked, unranked or none
 - Final argument can be given as `unplayed` which will give you maps you havnt played but the other player has

#### Example
 - `?snipelist user ranked` or `?snipelist 1235123142451` or `?snipelist 123123123123 ranked `

## Test

#### What it does
 - Send a test message to chat.

#### What it needs
 - Nothing

#### Example
 - `?test`

## Toggleupdates

#### What it does
 - Toggles role updates on or off depending on current state.

#### What it needs 
 - **Command user needs to be the server owner**.

#### Example
 - `?toggleupdates`

## Tourney

#### What it does
 - Gives you a role that can be pinged for future tournament notifications.

#### What it needs
 - Nothing
#### Example
 - `?tourney`

## Updateallroles

#### What it does
 - Updates all the "Top" roles on the server.
#### What it needs
 - **Command user needs to be the server owner**.
#### Example
 - `?updateallroles`