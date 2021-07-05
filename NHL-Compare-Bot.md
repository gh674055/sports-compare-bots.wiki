For information specific to the NHL Comparison Bot. For generic bot info check out the [main page](https://github.com/gh674055/sports-compare-bots/wiki/Generic-Bot-Info)

# Format

To start a comparison, make a comment on reddit or send a message to the bot in the following format:

**!nhlcompare \<Players To Compare> [Query Options]**

# MLB Specific Query Options
These query options will only work with the MLB Compare Bot

Type| Explanation | Examples
---|---|----
Series Game | Only grab certain playoff series games | series-game:7, series-game:1-4
Elimination/Clinching/Winner Take All | Only grab elimination, clinching, or winner take all playoff games | elimination, clinching, winner-take-all, last 3 years elimination
Ahead/Behind/Even In Series | Only playoff games the player's team was ahead, behind, or even in the series | ahead-in-series, behind-in-series, last 3 years even-in-series
Arena/Stadium | Only include games played in a specific arena. | stadium:(fenway park), 2012 arena:(nassau coliseum), stadium:(gillette)
Time | Can have any comparison only include games based on time. Morning games are before noon eastern, early afternoon games before 3, late afternoon games before 6, night games after 6 | morning, early-afternoon, late-afternoon, night
Team Conference | Can have any comparison only include playing for a certain league| team-conference:Eastern, 2010-2014 team-conference:Western
Opponent Conference  | Can have any comparison only include playing against a certain conference | opponent-conference:Eastern, 2010-2014 opponent-conference:Western
Interconference/Intraconference	| Can have any comparison only include interconference or intraconference games	| Interconference, Intraconference
Team Division | Can have any comparison only include playing a certain division	| team-division:Metropolitan, 2010-2014 team-divsion:Atlantic
Opponent Division | Can have any comparison only include playing against a certain division | opponent-division:Metropolitan, 2010-2014 opponent-divsion:Atlantic
Interdivision/Intradivision | Can have any comparison only include interdivision or intradivision games	| Interdivision, Intradivision
Period | Splits based on period | first-period, overtime, period:2-3
Shootout/Penalty Shot | Shootout/Penalty Shot Stats | shootout, penalty-shot
Period Time/Time Remaining | Splits based on how much time has elapsed in the period, or how much time is remaining | period-time:1, period-time-remaining:2:30
Score | Splits based on the score/score margin at the time of the event	from the POV of the players team | score:3-2, score-margin:3-MAX, score-margin:-1-1
Strength | Splits based on player strength | 5v5, 5v3, 3v5, even-strength, power-play, short-handed, team-goalie-pulled, opponent-goalie-pulled
Unassisted | How many unassisted goals a player has | Unassisted
First/Last Minutes/Shots | Stats over a players first/last X minutes or shots | First 1000 minutes, last 100 shots
First/Last Minutes/Shots Shortcuts | Perform the comparison based on whichever player has the least amount of minutes or shots | first-shots, last-minutes
On Ice With/Against | Stats when a player is on ice with certain teammates or against certain opponents | on-ice-with:(malkin), on-ice-against:(malkin)
Assisted By/On | How often a player is assisted by another player, or how often they assist on another player | assisted-by:(mcdavid), assisted-on:(mcdavid)
Points With | How often a player is involved on points with another player, either assists or goals | points-with:(mcdavid)
Faceoff Against | Faceoff stats against a specific opponent | faceoff-against:(crosby)
Shot On | Skater stats shooting against a specific goalie | shot-on:(price), 2020 shot-on:(helle)
Winning/Losing/Playoff Opponents | Can only include games against teams that ended up having a winning record, losing record, or made the playoffs at the end of the season | winning-opponents, losing-opponents, 2010-2014 playoff-opponents
Opponent Standings/Goals/Goals Allowed Ranking | Can only include games against teams that had a top standings, goals, or goals allowed ranking at the end of the season. Can also be reversed to bring back the worst teams | opponent-standings-rank:10, opponent-goals-rank:5-10, opponent-goals-allowed-rank:5-15, opponent-standings-rank:10:reverse
Special Stats | Along with the special stats mentioned on the main page, there are some specific to the MLB | show-advaned, show-run-support

# Live Stats
Stats brought back by the bot will update live before stats are posted to Hockey Reference/NHL.com. However this does not work with HRef specific stats (xGF, HD SV%, etc) that I can't calculate myself. If you see an asterisk next to these stats it means there was a game in the comparison that HRef doesn't have yet, so these stats are not updated live.

# Stat Coverage
90% of the data I pull back actually comes from nhl.com, not Hockey Reference. The only stats I use hockey reference for is xG/scoring chance data. The fancy query options that require shift report data (On Ice With/Against, Strength, etc.) will only start working in 2010.