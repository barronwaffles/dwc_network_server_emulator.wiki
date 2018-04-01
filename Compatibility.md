**Other languages:** [[中文|Compatibility (中文)]]

There's a complete list of WFC compatible games (Wii, NDS/i) for English regions over at Nintendo:
http://www.nintendo.com/consumer/gameslist/en/games-wifi.jsp
  
In addition, Wikipedia contains an outdated list of WFC compatible games from different regions: http://en.wikipedia.org/wiki/List_of_Nintendo_DS_Wi-Fi_Connection_games  


Please note that any game that require additional game-specific servers will not work or will have missing/limited functionality including but not limited to things such as leaderboards or user-created content. Those are outside of the scope of this server but contributions to include support for those games are more than welcome. Such games will have a note down below.
  
The following games have been tested with varying results, generally using original/authentic hardware.

Working is defined as matchmaking and friend games being playable.   
  
### **Nintendo DS**  

| Game | Status | Notes|
| ------- | :----: | ----- |
| Advance Wars: Days of Ruin (U) | Working | |
| Age of Empires - Mythologies (U) | Working | |
| Arkanoid DS (U) | Working | |
| Big Bang Mini (U/E) | Not Working | Requires additional gamestats server to work. |
| Blue Dragon - Awakened Shadow (U) | Working | |
| Bomberman Land Touch! 2 (U) | Working | |
| Castlevania: Portrait of Ruin (E) | Working | |
| Club House Games (U) | Working | |
| Cookie & Cream (E) | Working | |
| Custom Robo Arena (U) | Working | Emulator has timing issues (0.9.9) and stops at searching. Real consoles work fine. |
| Dawn of Heroes (U) | Working | |
| Diddy Kong Racing DS (E,U) | Working | |
| Dragon Quest Monsters Joker 2 (U) | Working | Wifi Battles only, not the World Monster Championship. |
| Dramatic Dungeon - Sakura Taisen - Kimi Aru ga Tame (J) | Working | |
| Dungeon Explorer (E,U) | Working | |
| Elebits: The Adventures of Kai and Zero (U) | Working | |
| Final Fantasy Crystal Chronicles: Echoes of Time (U/E) | Working | | 
| Final Fantasy Fables: Chocobo Tales (U, E) | Working | |
| Fire Emblem: Shadow Dragon (U) | Working | |
| Fossil Fighters : Champions (U) | Working | Team Battles fail |
| Fullmetal Alchemist - Trading Card Game (U) | Working | |
| Gauntlet (E,U) | Working | |
| Jet Impulse (J) | Working | |
| Jump Ultimate Stars (J) | Working | |
| The Legend of Zelda: Phantom Hourglass (U, E) | Working | |
| Lost Magic (E,U) | Working | |
| Luminous Arc (E,U) | Working | |
| Mario & Sonic at the Olympic Winter Games | Partially Working | Rankings are not saved on server. |
| Mario Kart DS (U, E) | Working | Emulators do not work due to timing issues. Works fine with real console |
| Mario vs. Donkey Kong - Mini-Land Mayhem! (U) | Not Working | Uses unemulated server functions to share level editor stages.|
| Metroid Prime Hunters (U, E, J) | Working | |
| Monster Rancher DS (U) | Working | |
| Need for Speed: ProStreet (U) | Working | |
| Need for Speed: Undercover (U) | Working | |
| New International Track & Field (E,U) | Working | Community features are unavailable |
| Panzer Tactics DS (E) | Working | |
| Picross 3D (U) | Working | |
| Phantasy Star Zero (U,J) | Working | |
| Planet Puzzle League/Puzzle League DS (U, E) | Working | |
| Pokémon Black, White, Black 2, and White 2 | Partially working | Wi-Fi Club, GTS, Subway and battle videos work. Random Matchup players aren't being matchmade. Game Sync and Rating Battles are not implemented. See https://github.com/mm201/pkmnFoundations for the latest progress. |
| Pokémon Diamond & Pearl | Working | |
| Pokémon Mystery Dungeon Explorers of Time (U, E) | Partially working | Supports Wonder Mail, but Go Rescue and Trade Team needs gamestats server. |
| Pokémon Platinum, HeartGold & SoulSilver | Partially working | Wi-Fi Plaza and trainer rankings are not implemented. |
| Prey The Stars (U) | Working | |
| Puyo Puyo!! 20th Anniversary (J) | Working | |
| Puzzle Bobble Galaxy (E) | Working | |
| Ragnarok DS (U) | Working | |
| Race Driver - GRID (E) | Working | |
| River King: Mystic Valley (U) | Working | |
| Rune Factory 3 (J) | Not working | Keep 60000 even after rebuilding NWFC settings properly. It's a Wi-Fi score ranking service which requires players uploading scores to server. But it seems that the service doesn't exist on DWC at the moment. |
| Sid Meier's Civilization Revolution (U) | Working | |
| Sonic & Sega All-Stars Racing (U) | Working | |
| Sonic Colours (E) | Working | |
| Space Bust-A-Move (U) | Working | |
| Space Invaders Extreme 2 (U) | Working | |
| Star Fox Command (U) | Working | |
| Steal Princess (U) | Working | |
| Tetris DS (U) | Working | |
| Tenchu Dark Secret (U) | Working | |
| Tony Hawk's American Sk8land (U) | Not working | Community features require additional custom server |
| WarioWare D.I.Y (U) | Working | Can Retrieve games |
| Worms: Open Warfare 2 (U/E) | Working | |
| Yu-Gi-Oh! 5D's World Championship 2009 - Stardust Accelerator (E/U/J) | Working | |
| Yu-Gi-Oh! 5D's World Championship 2011 - Over the Nexus (E/U/J) | Not working | Requires additional gamestats server to work |


Note that *all* DS games (other than the Pokémon GTS) will give error 52200 when attempting to reconnect after exiting. See [#30](https://github.com/polaris-/dwc_network_server_emulator/issues/30).

Another note: All Disney DS games with the DGamer.com service got their online features removed (at least the ones through DGamer) in 2013 when Disney shut it down. (Ex. Alice in Wonderland, Club Penguin etc.)

### **Nintendo DSi**  

| Game | Status | Notes|
| ------- | :----: | ----- |
| Bomberman Blitz (U) | Working | Opening Ranking results in error 90040. |
| Uno (U) | Working | After games, winner attempts to contact ranking server and is disconnected with error 90040. |

### **Wii**  
| Game | Status | Notes |
| ------- | :----: | ----- |
| Battalion Wars 2 (E,U) | Working | | 
| Big Catch Bass Fishing 2 (E) | Working | |
| Bleach Versus Crusade (J) | Working | |
| Castlevania Judgment (E,U) | Working | |
| The Conduit (E) | Working | |
| The Conduit 2 (E,U) | Working | |
| Deca Sports 2 (E,U) | Working | |
| Deca Sports 3 (E,U) | Working | |
| Dragon Ball Z: Budokai Tenkaichi 3 (E) | Working | Very dependent on low latency between players |
| Eldar Saga (E) | Working | Seems to require low latency between players |
| Endless Ocean (E,U) | Working | |
| Endless Ocean 2: Adventures of the Deep (E,U) | Working | |
| Fortune Street (E,U) | Working | |
| Greg Hastings Paintball 2 (U) | Working | |
| GTI Club: Supermini Festa! (E,U) | Working | |
| The Last Story (U) | Partially Working | Fails to display Wi-Fi Rankings with 90040. Very dependent on low latency between players. Random Matchmaking is currently inconclusive as a full team of 6 Players is required. Friend Matchmaking fully works. Deathmatches are subject to De-Syncs at their conclusion (via Dolphin, need confirmation on actual Wii Consoles), however all gained rewards are consistent amongst all players.|
| Mario Kart Wii (E) | Working | |
| Mario Strikers Charged (U) | Not Working | Fails at "getting statistics" with 98020. |
| Octomania (U) | Working | |
| Naruto Shippūden: Gekitō Ninja Taisen! Special (J) | Partially Working |  Fails at "getting statistics" concluding Ranked Battles with 90040. (Still records BP Gained/Lost from Ranked Battles) Fails to display Wi-Fi Rankings with 90040. |
| Pokemon Battle Revolution (U) | Working | |
| Raving Rabbids: Travel in Time (U) | Not Working | Fails to connect with 24101. |
| Samurai Warriors 3 (E) | Working | |
| Super Smash Bros: Brawl (U) | Working | |
| Tatsunoko VS. Capcom: Ultimate All Stars (U) | Working | |
| Tetris Party Deluxe (E) | Working | |
| TrackMania: Build to Race (U) | Not Working | Fails to connect with 40255. |
| Winter Sports 3 (E,U) | Working | |
| Worms: Battle Islands (U) | Not Working | Fails to connect with 98020. |
| Yu-Gi-Oh 5d's - Duel Transer (U) | Working | |

### **WiiWare**  
| Game | Status | Notes |
| ------- | :----: | ----- |
| Bomberman Blast (U) | Partially Working | Fails to display Wi-Fi Rankings with 90040. Friend Room and Random Matchmaking works. |
| Chess Challenge! (U) | Not Working | Fails to connect with 90040. |
| Dr Mario Online Rx (U) | Partially Working | Fails to display Wi-Fi Rankings with 90040. Friend Room and Random Matchmaking works. |
| Excitebike: World Rally (U) / Excitebike: World Race (J) | Working | |
| Military Madness - Nectaris (E) | Working | |
| Onslaught (U) / MadSecta (J) | Partially Working | Fails to display Wi-Fi Rankings with 90040. Fails at "getting statistics" concluding Ranked Battles with 90040. |
| Overturn (U) | Not Working | Fails to connect with 90040. |
| Snowboard Riot (U) / Board Warriors (J) | Partially Working | Fails to display Wi-Fi Rankings with 90040. Friend Room and Random Matchmaking works. |
| Tetris Party (U) | Working | |
| Water Warfare (U) / Bang Bang Kids (J) | Partially Working | Fails to display Wi-Fi Rankings with 90040. Friend Room and Random Matchmaking works. |