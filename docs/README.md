# Documentation

_**Last Updated**: December 2, 2026_

## Introduction

_Sgt. Bot_ is a _Discord_ application that periodically sends event messages about video games.

For example, it can inform you:
- About free promotions for games on multiple platforms (_Steam_, _Epic Games_, _GOG_, _Amazon Luna_)
- When a game from your wishlist reaches a historic low price on _Steam_
- When any of your games got some add-ons or achievements/trophies added/removed (_Steam_, _PlayStation_)
- When a new drops campaign on _Twitch_ or a new quest on _Discord_ is available

…and more!

It can be fully customized using commands to only receive messages about desired events, games and players.

Some examples of messages:

![Example 1](images/example1.png)
![Example 2](images/example2.png)
![Example 3](images/example3.png)
![Example 4](images/example4.png)

## Getting Started

- First, you need to add _Sgt. Bot_ to your _Discord_ server. You can invite him by clicking
  [here](https://discord.com/oauth2/authorize?client_id=1123539193503694898).
- Then to start receiving event messages, you have to subscribe to a channel. This can be done using the following
  command in the desired channel:
	- `/channel-subscribe`

That is all! Next time _Sgt. Bot_ will send event messages, you will receive default ones in that channel.

If you want to better configure _Sgt. Bot_, you can see some _[examples](#examples)_ below.

If you have an issue, please check the _[troubleshooting](#troubleshooting)_ section of this page or join our
[_Discord_ Support Server](https://discord.gg/gFUm33Mh9d).

## Events

Here is a list of all available events that can be enabled/disabled per subscribed channel:

| Name                                 | Description                                                                                                    | Enabled by Default | Related Games                                             |
|--------------------------------------|----------------------------------------------------------------------------------------------------------------|--------------------|-----------------------------------------------------------|
| `ApplicationAnnouncements`           | Send messages about new announcements from _Sgt. Bot_.                                                         | Yes                | None                                                      |
| `SteamAnnouncements`                 | Send messages about new announcements from _Steam Blog_, _Steam Store_, _SteamVR_ and _Steam Deck_ on _Steam_. | No                 | None                                                      |
| `SteamGamesFreePromotions`           | Send messages about games being temporary free to keep forever on _Steam_.                                     | Yes                | Any                                                       |
| `SteamGamesHistoricalLowPrices`      | Send messages about games having new historical low prices on _Steam_.                                         | Yes                | Only _Steam_ games wanted by registered players           |
| `SteamGamesAnnouncements`            | Send messages about games having new announcements on _Steam_.                                                 | No                 | Only _Steam_ games owned and wanted by registered players |
| `SteamGamesAddOns`                   | Send messages about games having added or removed add-ons on _Steam_.                                          | Yes                | Only _Steam_ games owned and wanted by registered players |
| `SteamGamesAchievements`             | Send messages about games having added or removed achievements on _Steam_.                                     | Yes                | Only _Steam_ games owned and wanted by registered players |
| `SteamPlayersGamesCompletions`       | Send messages about players having completed games by earning all their achievements on _Steam_.               | Yes                | Only _Steam_ games owned by registered players            |
| `PlayStationGamesTrophies`           | Send messages about games or groups having added or removed trophies on _PlayStation_.                         | Yes                | Only _PlayStation_ games owned by registered players     |
| `PlayStationPlayersGamesCompletions` | Send messages about players having completed games or groups by earning all their trophies on _PlayStation_.   | Yes                | Only _PlayStation_ games owned by registered players     |
| `EpicGamesGamesFreePromotions`       | Send messages about games being temporary free to keep forever on _Epic Games_.                                | Yes                | Any                                                       |
| `GogGamesFreePromotions`             | Send messages about games being temporary free to keep forever on _GOG_.                                       | Yes                | Any                                                       |
| `AmazonLunaGamesFreePromotions`      | Send messages about games being temporary free to keep forever on _Amazon Luna_.                               | No                 | Any                                                       |
| `TwitchDropsAndRewardsCampaigns`     | Send messages about new drops and rewards campaigns on _Twitch_.                                               | Yes                | Any/None                                                  |
| `DiscordQuests`                      | Send messages about new quests on _Discord_.                                                                   | Yes                | Any/None                                                  |

## Games

Some events are associated with a game, for these you can include/exclude games in a subscribed channel. By default,
every game is included.

When a specific game is included/excluded, most of the time this applies for every source (e.g. _Steam_, _Twitch_…).
However, sometimes _Sgt. Bot_ is not able to unify the same game across multiple sources. In that case, when
including/excluding the game, it may appear multiple times and eventually with the source in parentheses.

Example:
- `Payday 2` (every source but _Twitch_)
- `PAYDAY 2 (Twitch)`: (only the _Twitch_ source)

## Players

A player is a _Discord_ member of your server.

Some events are based on players such as `SteamPlayersGamesCompletions`, or on their games such as
`SteamGamesAnnouncements`. In order for them to work on your server, you need to register at least one player.

### Steam

_Steam_ events require players to have their _Steam_ identifier registered.

Information about how to get a _Steam_ identifier for a player can be found
[here](https://help.steampowered.com/faqs/view/2816-BE67-5B69-0FEC). You can also register a player using its _Steam_
profile slug.

Note that for _Sgt. Bot_ to access players games, this may require the player _Steam_ privacy to be stated as public,
see [here](https://help.steampowered.com/faqs/view/588C-C67D-0251-C276).

### PlayStation

_PlayStation_ events require players to have their _PlayStation_ identifier registered.

Information about how to get a _PlayStation_ identifier for a player can be found
[here](https://reddit.com/r/remoteplay/s/vyiUewbheB). You can also register a player using its _PlayStation_ username.

Note that for _Sgt. Bot_ to access players games, this may require the player _PlayStation_ privacy to be stated as
public, see [here](https://playstation.com/support/account/privacy-settings).

## Commands

When you invite _Sgt. Bot_, it creates those commands on your server:

| Name                     | Description                                                | Parameters                                                               | Scope   | Default Permission |
|--------------------------|------------------------------------------------------------|--------------------------------------------------------------------------|---------|--------------------|
| `/channels`              | Display subscribed channels.                               |                                                                          | Server  | Member             |
| `/channel-subscribe`     | Subscribe the current channel.                             |                                                                          | Channel | Administrator      |
| `/channel-unsubscribe`   | Unsubscribe the current channel.                           |                                                                          | Channel | Administrator      |
| `/channel-events`        | Display enabled or disabled events in the current channel. |                                                                          | Channel | Member             |
| `/channel-event-enable`  | Enable an event (or all events) in the current channel.    | `event`                                                                  | Channel | Administrator      |
| `/channel-event-disable` | Disable an event (or all events) in the current channel.   | `event`                                                                  | Channel | Administrator      |
| `/channel-games`         | Display included or excluded games in the current channel. |                                                                          | Channel | Member             |
| `/channel-game-include`  | Include a game (or all games) in the current channel.      | `game`                                                                   | Channel | Administrator      |
| `/channel-game-exclude`  | Exclude a game (or all games) in the current channel.      | `game`                                                                   | Channel | Administrator      |
| `/players`               | Display registered players.                                |                                                                          | Server  | Member             |
| `/player-register`       | Register a player.                                         | `player`, (`steam-id-or-profile-slug`), (`play-station-id-or-user-name`) | Server  | Administrator      |
| `/player-unregister`     | Unregister a player.                                       | `player`                                                                 | Server  | Administrator      |

## Examples

### How to configure _Sgt. Bot_ to only receive messages about historical low prices for games I want on _Steam_?

- First, subscribe to the channel where you want to receive event messages:
	- `/channel-subscribe`

- Suppose your _Discord_ user is `Gabe Newell#1234` and your _Steam_ identifier is `76561197960287930`, then register
  you as a player so that _Sgt. Bot_ will be able to track games you want:
	- `/player-register player:@Gabe Newell#1234 steam-id-or-profile-slug:76561197960287930`

- Because you do not want to receive messages about every event, disable them all before enabling only the event you are
  interested in:
	- `/channel-event-disable event:(all)`
	- `/channel-event-enable event:SteamGamesHistoricalLowPrices`

Done! You will now save some money by only buying _Steam_ games at the best prices!

### How to configure _Sgt. Bot_ to only receive messages about drops for the _PAYDAY 2_ game on _Twitch_?

- First, subscribe to the channel where you want to receive event messages:
	- `/channel-subscribe`

- To include only the _PAYDAY 2_ game, you need to exclude them all and then include only the desired game:
	- `/channel-game-exclude game:(all)`
	- `/channel-game-include game:Payday 2`

- Because you do not want to receive messages about every event, disable them all before enabling only the event you are
  interested in:
	- `/channel-event-disable event:(all)`
	- `/channel-event-enable event:TwitchDropsAndRewardsCampaigns`

Done, you will not forget anymore to watch _Twitch_ streams to get some cool masks to flex with in your favorite game!

## Troubleshooting

### I have subscribed a channel to _Sgt. Bot_, but I do not receive any message

- Ensure that at least one event is enabled and that games are included correctly:
	- `/channel-events`
	- `/channel-games`

- Check that _Sgt. Bot_ has enough permissions, at least:
	- `View Channel`
	- `Send Messages`/`Send Messages in Threads`
	- `Embed Links`

After that, if you still do not receive any event message from _Sgt. Bot_, that may be because none has been sent since.
Eventually, in that case, you will have to wait.

### I have subscribed a channel to _Sgt. Bot_, but I receive messages about events I am not interested in

While subscribing a channel to _Sgt. Bot_, some events are enabled by default. Enabling new events does not disable
default ones. To only receive messages from events you are interested in, you should first disable them all.

- This can be achieved with this command:
	- `/channel-event-disable event:(all)`

- Then, you have to enable events you want one by one, for example with both `TwitchDropsAndRewardsCampaigns` and
  `DiscordQuests` events:
	- `/channel-event-enable event:TwitchDropsAndRewardsCampaigns`
	- `/channel-event-enable event:DiscordQuests`

- Finally, feel free to use the following command to check which events are enabled or not:
	- `/channel-events`

### I am trying to include a game, but I cannot find it

- First, ensure that keywords you are using are not partial words. This is what the internal search engine is expecting
  to work properly. For example, you will not find the `Payday 2` game by using the `pay` keyword, but rather using
  `payday`.

- You may still not find your game at this point. _Sgt. Bot_ only know about games from past events and _Steam_
  owned/wanted ones from registered players. In that case, please reach us on the
  [#game-requests](https://discord.com/channels/1279769520885469239/1321856933480894554) channel of our
  [_Discord_ Support Server](https://discord.gg/gFUm33Mh9d).

Extra tip: If the missing game is a _Steam_ game, you can add it to the _Steam_ wishlist of a registered player, and
then wait for _Sgt. Bot_ to process event messages later.

### I cannot find a _Discord_ quest from a message sent by _Sgt. Bot_

Some _Discord_ quests are not available to everyone, so you may not be eligible for this one.

## Credits

- _Sgt. Bot_ is powered by _[JDA](https://jda.wiki)_
- Games are unified across several sources thanks to _[IGDB](https://igdb.com)_
- _Steam_ historical low prices are provided by _[IsThereAnyDeal](https://isthereanydeal.com)_

## Links

- [_Terms of Service_](TERMS.md)
- [_Privacy Policy_](PRIVACY.md)
- [_Discord_ Support Server](https://discord.gg/gFUm33Mh9d)