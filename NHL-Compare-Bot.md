**The nhlcompare bot is currently not working. The NHL API has recently undergone a lot of changes and I haven't had the chance to update the bot yet**

For information specific to the NHL Comparison Bot. For generic bot info check out the home page

# Format

To start a comparison, make a comment on reddit or send a message to the bot in the following format:

**!nhlcompare \<Players To Compare> [Query Options]**

Query options are optional, without them the comparison will be over each player's regular season career

The bot will not automatically pick up edits to a comment, even ninja edits. You'll need to send it the linked message telling it to re run. Same with deletes.

You can only have one comparison per comment

It will NOT work with chats, just messages

# NHL Specific Query Options
These query options will only work with the NHL Compare Bot. Options that work with each bot can be found at the home page

Multiple query options can be used which will AND the options together

Type| Explanation | Examples
---|---|----
Time | Can have any comparison only include games based on time. Morning games are before noon, early afternoon games before 3, late afternoon games before 6, night games after 6. Times are in the time zone the game is played in | morning, early-afternoon, late-afternoon, night
Team Conference | Can have any comparison only include playing for a certain league| team-conference:Eastern, 2010-2014 team-conference:Western
Opponent Conference  | Can have any comparison only include playing against a certain conference | opponent-conference:Eastern, 2010-2014 opponent-conference:Western
Interconference/Intraconference	| Can have any comparison only include interconference or intraconference games	| Interconference, Intraconference
Team Division | Can have any comparison only include playing a certain division	| team-division:Metropolitan, 2010-2014 team-divsion:Atlantic
Opponent Division | Can have any comparison only include playing against a certain division | opponent-division:Metropolitan, 2010-2014 opponent-divsion:Atlantic
Interdivision/Intradivision | Can have any comparison only include interdivision or intradivision games	| Interdivision, Intradivision
Period | Splits based on period | first-period, overtime, period:2-3
Shootout/Penalty Shot | Shootout/Penalty Shot Stats | shootout, penalty-shot
Period Time/Time Remaining | Splits based on how much time has elapsed in the period, or how much time is remaining | period-time:1, period-time-remaining:2:30
Score | Splits based on the score/score margin/score difference at the time of the eventfrom the POV of the players team. Negatives in the score margin indicate the players team is losing. Score difference will be the absolute value of the score margin so don't use negative numbers with it | score:3-2, score-margin:-3-3, score-difference:3-MAX, tied-game, one-goal-game, two-goal-game
Strength | Splits based on player strength | 5v5, 5v3, 3v5, even-strength, power-play, short-handed, team-goalie-pulled, opponent-goalie-pulled
Unassisted | How many unassisted goals a player has | Unassisted
Event Time | Stats that occurred during a certain time frame. Will only work from 2010 on. Note this uses a different data source than everything else, numbers may be slightly different | event-time:(3PM-5PM ET), event-time:(10:30PM-11:00PM PT)
Local Event Time | Same as event time, but time will be in the time zone the game took place in | local-event-time:3PM-5PM, local-event-time:10:30PM-11:00PM
Team/Opponent Event Time | Same as event time, but time will be in the time zone of the player's team or opponent's home stadium | team-event-time:3PM-5PM, opponent-event-time:10:30PM-11:00PM
Event DateTime | Stats that occurred during a certain datetime frame. Keep in mind the separator for this is a '~' not a '-' | event-date-time:(12-01-2021 12AM\~12-31-2021 11:59:59PM ET), event-date-time:(01-30-2022 6:30PM\~02-15-2022 7:30PM ET)
Local Event DateTime | Stats that occurred during a certain datetime frame, in the time zone the game is in. Keep in mind the separator for this is a '~' not a '-' | local-event-date-time:(12-01-2021 12AM\~12-31-2021 11:59:59PM), local-event-date-time:(01-30-2022 6:30PM\~02-15-2022 7:30PM)
Team/Opponent Event DateTime | Stats that occurred during a certain datetime frame, in the time zone of the player's team or opponent's home stadium. Keep in mind the separator for this is a '~' not a '-' | team-event-date-time:(12-01-2021 12AM\~12-31-2021 11:59:59PM), opponent-event-date-time:(01-30-2022 6:30PM\~02-15-2022 7:30PM)
Event DateTime shortcuts | Shortcuts for various datetime ranges ranges | Last 72 hours, Last 30 exact-minutes, First 30 hours, Last 2 exact-weeks, Last 2 exact-years
Event Stat | Can see a players stats over their first/last X minutes, shots, etc. Note the restrictions noted below, TOI will only start working in 2007, shots in 2003, etc. Note this can be REALLY slow if you cover a lot of games and nhl.com is having a bad day | first 1000 minutes, last 100 shots, last 20 seconds, first 100 goals, first 200 points, last 10 assists
First/Last Minutes/Shots Shortcuts | Perform the comparison based on whichever player has the least amount of minutes or shots. Note the restrictions noted below, TOI will only start working in 2007, shots in 2003, etc. Note this can be REALLY slow if you cover a lot of games and nhl.com is having a bad day | first-shots, last-minutes
On Ice With/Against | Stats when a player is on ice with certain teammates or against certain opponents. Due to how the relative stats work this is more for comparing individual players, not lines. In this example the relative stats would be the numbers with both the player and malkin on-ice vs malkin on-ice without the player. Only includes games both the player and malkin played | on-ice-with:(malkin), on-ice-against:(malkin), on-ice-with:(malkin~crosby)
On Line With | Similar to On Ice With, but this is meant to compare lines instead of individual players. Individual numbers will be hidden. Also relative stats work differently, in this example they would be the numbers with both the player and malkin on-ice vs when both the player and malkin are not on the ice. Only includes games both the player and malkin played. This is what NST does in their line tool relative stats. This is a little different than the rest of the options so check out the example below | on-line-with:(malkin), on-line-with:(malkin~crosby), on-line-with
Assisted By/On | How often a player is assisted by another player(s), or how often they assist on another player | assisted-by:(mcdavid), assisted-on:(mcdavid~drai)
Assisted By/On | How often a player is assisted by another player(s), or how often they assist on another player | assisted-by:(mcdavid), assisted-on:(mcdavid~drai)
Points With | How often a player is involved on points with another player(s), either assists or goals | points-with:(mcdavid), points-with:(mcdavid~~drai)
Faceoff Against | Faceoff stats against a specific opponent(s) | faceoff-against:(crosby), faceoff-against:(crosby~malkin)
Shot On | Skater stats shooting against a specific goalie(s). Like all queries default will be regular season only | shot-on:(price), 2020 shot-on:(helle) including playoffs, shot-on:(lundqvist~tuukka rask)
Shot By | Goalie stats facing shots from a specific skater(s). Like all queries default will be regular season only | shot-by:(ovechkin), 2020 shot-by:(auston matthews) including playoffs, shot-by:(crosby~malkin)
Game Winning | Only game winning goals/assists/points | game-winning
National Game/USA National Game/CAN National Game | Stats in games broadcasted nationally, or only nationally in the United States/Cananda. By default I skip games nationally televised on NHL Network and ESPN+ since I don't think most people consider those "national broadcasts" | national-game, usa-national-game, can-national-game
TV Network | Stats in games broadcasted on certain TV networks. If you don't do exact it will bring back any networks that start with what you put (so ESPN would also bring back ESPN2 and ESPN+) | tv-network:ESPN, exact-tv-network:ESPN, tv-network:NBC~TNT
Winning/Losing/Playoff Opponents | Can only include games against teams that ended up having a winning record, losing record, or made the playoffs at the end of the season | winning-opponents, losing-opponents, 2010-2014 playoff-opponents
Team/Opponent Head Coach | Games played for or against a certain head coach(es) | team-head-coach:(bruce boudreau), opponent-head-coach:(laviolette), opponent-head-coach:(babcock~John Tortorella)
Opponent Standings/Goals/Goals Allowed Ranking | Can only include games against teams that had a top standings, goals, or goals allowed ranking at the end of the season. Can also be reversed to bring back the worst teams | opponent-standings-rank:10, opponent-goals-rank:5-10, opponent-goals-allowed-rank:5-15, opponent-standings-rank:10:reverse
Fight/Detailed Penalties | Can get information about fights or detailed penalties like game misconducts, stick infractions, delay of game, etc. Using this you can see how many Gordie Howe hat tricks a player has | stat:G stat:A stat:Fight, stick-infraction
Shot Type | Splits based on shot type | tip-in, deflection, wrist-shot, slap-shot, snap-shot, back-hand, wrap-around
Show stats | Along with the stats mentioned on the main page, there are some specific to the NHL | show-advanced, show-star, show-penalty

# Examples
Examples of stuff that only works with the MLB Compare Bot. Generic example can be found on the main page
Command | Explanation | Resulting Image
---|---|---
!nhlcompare \<McDavid, Matthews, Mackinnon>[2021 third-period one-goal-game] | Each players stats during the third period of 1 goal games | https://i.imgur.com/xxVIMRL.jpg
!nhlcompare \<Bergeron + Marchand + Pastrnak, Landeskog + MacKinnon + Rantanen>[2017-now on-line-with 5v5] | Each lines 5v5 stats on ice together | https://i.imgur.com/4ooGOhR.png
!nhlcompare \<Auston Matthews>[2021 playoffs O:MTL on-ice-against:(danault), 2021 playoffs O:MTL not on-ice-against:(danault)] | Matthews playoff stats against the Canadians, with Danault on the ice vs Danault off the ice | https://i.imgur.com/4ftCnxl.png
!nhlcompare \<Mcdavid, draisaitl>[assisted-on home] | How often Mcdavid and Drai have assisted on eachothers home goals | https://i.imgur.com/jRf19fZ.png
!nhlcompare \<Ovechkin>[shot-on:(Lundqvist) arena:(madison square garden)] | Ovi's stats shooting on Lundqvist at MSG | https://i.imgur.com/jhURNs5.png

# Live Stats
Stats brought back by the bot will update live before stats are posted to Hockey Reference/NHL.com. However this does not work with HRef specific stats (xGF, HD SV%, etc) that I can't calculate myself. If you see an asterisk next to these stats it means there was a game in the comparison that HRef doesn't have yet, so these stats are not updated live.

# Stat Coverage
90% of the data I pull back actually comes from nhl.com, not Hockey Reference. The only stats I use hockey reference for is xG/scoring chance data. Coverage for play by play data is much different than normal data and is described below

I calculate era adjusted stats using the [methodology](https://www.hockey-reference.com/about/adjusted_stats.html) Hockey Reference uses. Rarely I do end up off by one compared to their numbers, guessing it's a rounding issue.

They don't calculate adjusted stats on a game by game basis or in the playoffs, so I do take some liberties when calculating them myself. I do include the scoring era adjustment and the roster size adjustment, but I don't include the season length adjustment. I feel it doesn't make sense to include that unless you are covering full seasons.

For some of the Hockey Reference goalie stats (GSAA, GA-) often I will get different numbers than Hockey Reference. Half the time I have no idea what they are doing for stats like GSAA, often times the career number is nowhere near just adding up the individual season numbers. Typically these numbers end up matching up with sites like Natural Stat Trick, they always calculate GSAA by adding up the individual seasons

# Play by play data
Any queries that require going deeper than the game level (stats by period/score/time remaining/strength, on-ice stats, etc.) require pulling in play by play data. These are handled much differently than standard queries. Data is manually compiled from the NHL API HTML reports instead of pulled directly from the NHL stats page. Because of this there are a few things to keep an eye on

* Stats that require on-ice goal data will only start working in 2001 (+/-, GF/GA, 5v5 stats, etc.). The API does have this information starting in 1999, but in 1999 and 2000 there are a ton of games missing, so I start in 2001.
* Shot and faceoff related stats will only start working in 2003 (thus goalie stats are pretty much useless before then)
* Takeaways, giveaways, hits, and blocks will only start working in 2005
* The rest of the on-ice data will start working in 2007 (CF/CA, PDO, etc)
* TOI/Shift related data will only start working in 2007
* TOI data will often be slightly different than what you see on other sites like Natural Stat Trick, especially when it comes to TOI numbers based on strength. There are a few different potential sources for TOI data from the NHL API, and often times these sources will have "bad data". Each site seems to have their own way to try to fix the data up. I try my best here but NST definitely does it better. Usually this is only a couple minute differences, and out of all the sites my numbers usually end up being almost exactly the same as Evolving Hockey
* There will occasionally be games that are missing or broken in the API reports. If a game is missing, or just TOI data was missing, the bot will alert you how many games this happened to. Data from that game will be missing. If a game is super broken the stats for that game may end up being wrong. Much more common pre 2007
* Sometimes a game will be partially missing, meaning that we can get certain stats (goals, assists, etc) but not other stats (shots, faceoffs, etc). If this happens the stats we cannot get will show a *
* If a game is entirely missing from the NHL API we will get stats from HRef. Not all stats are avaiable from HRef, so when this happens you will see a * next to the stats we can't calculate.
* You can tell the bot to pull stats from HRef instead of the NHL API by adding "show-href". This may be useful because the HRef data is more reliable than the NHL API, especially from 2000-2006. However not all stats are available from HRef data. Only use this for queries that just involve Goals, Assists, or Points (Like Assisted On/By).
* Will be significantly slower than normal features
* You get more advanced stats with play by play data (Relative stats, more possession stats, etc). You can turn any query into a play by play query by adding "show-advanced"

# Relative stats
Every site does relative stats differently so numbers will often not match up to other places. The way I do them are:

* In general stats will be the player on ice vs off ice including all of the qualifiers in the query. If you do a players 5v5 stats in the third period with less than a minute to go of a tied game, it'll be numbers with him on the ice in that scenario vs off the ice in the same scenario.
* Stats will only be relative to games the player played in, games that a player didn't play in are skipped. Every site seems to do this one differently but I feel like this way makes the most sense (and it's much easier for me)
* TmTOI% refers to the percentage of the player's ice time vs the teams total ice time including all of the qualifiers in the query. For example if you query on 5v5 stats and this shows 30%, it means the player was on ice for 30% of his team's 5v5 ice time (only including games the player played in).