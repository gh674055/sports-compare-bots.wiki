For information specific to the NHL Comparison Bot. For generic bot info check out the home page

# Format

To start a comparison, make a comment on reddit or send a message to the bot in the following format:

**!nhlcompare \<Players To Compare> [Query Options]**

Query options are optional, without them the comparison will be over each player's regular season career

# NHL Specific Query Options
These query options will only work with the NHL Compare Bot. Options that work with each bot can be found at the home page

Type| Explanation | Examples
---|---|----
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
Special Stats | Along with the special stats mentioned on the main page, there are some specific to the MLB | show-advanced, show-star

# Examples
Examples of stuff that only works with the MLB Compare Bot. Generic example can be found on the main page
Command | Explanation | Resulting Image
---|---|---
!nhlcompare \<Crosby + Malkin + Letang, Toews + Kane + Keith>[2015-2017 on-ice-with overtime 3v3] | Each trios stats on ice together during 3v3 overtime from 2015-2017 | https://i.imgur.com/oBIDf0E.jpg
!nhlcompare \<Machado, Tatis Jr>[T:SDP batting-against:(Bauer)] | Machado and Tatis Jr's stats facing Bauer, only games they played for the Padres | https://i.imgur.com/8gP3Bhq.png
!nhlcompare \<Acuna Jr>[leading-off-game first-pitch] | Acuna's stats on the first pitch of the game | https://i.imgur.com/7SUTtFO.png
!nhlcompare \<Gerrit Cole>[T:NYY caught-by:(gary sanchez) opponent-wrc\\+-rank:10, T:NYY not caught-by:(gary sanchez) opponent-wrc\\+-rank:10] | Cole's splits being caught by Gary vs not being caught by Gary, only including games as a yankee against offenses that finished top 10 in wRC+| https://i.imgur.com/GgEyBkM.png
!nhlcompare <soto, acuna jr, tatis jr>[2021 fastball pitch-speed:95] | Each player's stats against 95+ MPH fastballs in 2021 | https://i.imgur.com/m0Ux1Wi.png

# Live Stats
Stats brought back by the bot will update live before stats are posted to Hockey Reference/NHL.com. However this does not work with HRef specific stats (xGF, HD SV%, etc) that I can't calculate myself. If you see an asterisk next to these stats it means there was a game in the comparison that HRef doesn't have yet, so these stats are not updated live.

# Stat Coverage
90% of the data I pull back actually comes from nhl.com, not Hockey Reference. The only stats I use hockey reference for is xG/scoring chance data. The fancy query options that require shift report data (On Ice With/Against, Strength, etc.) will only start working in 2010.

Hockey Reference doesn't calculate adjusted skater stats on a game by game basis or in the playoffs, so I do take some liberties when calculating them myself. I do include the scoring era adjustment and the roster size adjustment, but I don't include the season length adjustment. I feel it doesn't make sense to include that unless you are covering full seasons.

For some of the Hockey Reference goalie stats (GSAA, GA-, adjGAA) sometimes I will get different numbers than Hockey Reference. Half the time I have no idea what they are doing for stats like GSAA, often times the career number is nowhere near just adding up the individual season numbers. Typically these numbers end up matching up with sites like Natural Stat Trick, they always calculate GSAA by adding up the individual seasons

# Play by play data
Features that require play by play data (on-ice stats, stats by period/score/time remaining, etc.) are handled much differently than standard features. Data is manually compiled from the NHL API HTML reports instead of directly from the NHL. Because of this there are a few things to keep an eye on

* Play by play features will only start working in 1979
* Stats that require on-ice goal data will only start working in 2000 (+/-, GF/GA, etc.)
* Shot and faceoff related stats will only start working in 2003
* Takeaways, giveaways, hits, and blocks will only start working in 2005
* The rest of the on-ice data will start working in 2007 (CF/CA, PDO, etc)
* TOI/Shift related data will only start working in 2010
* TOI data will often be slightly different than what you see on other sites like Natural Stat Trick. Often times the HTML Shift reports will have "bad data", and each site seems to have their own way to try to fix the data up. I try my best here but NST definitely does it better. Usually this is only a couple second differences
* Will be significantly slower than normal features