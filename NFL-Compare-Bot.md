For information specific to the NFL Comparison Bot. For generic bot info check out the home page

# Format

To start a comparison, make a comment on reddit or send a message to the bot in the following format:

**!nflcompare \<Players To Compare> [Query Options]**

Query options are optional, without them the comparison will be over each player's regular season career

The bot will not automatically pick up edits to a comment, even ninja edits. You'll need to send it the linked message telling it to re run. Same with deletes.

You can only have one comparison per comment

It will NOT work with chats, just messages

# NFL Specific Query Options
These query options will only work with the NFL Compare Bot. Options that work with each bot can be found at the home page

Multiple query options can be used which will AND the options together

Type| Explanation | Examples
---|---|----
Start Position | Stats in games started in a specific position | qb-start, wr-start, rb-start
Time | Can have any comparison only include games based on time. This uses the same start time definitions PFR uses (before 12PM ET for morning, 12-1:30PM ET for early-afternoon, 4-6PM ET for late-afternoon, after 7PM ET for night) | morning, early-afternoon, late-afternoon, night
National Game | Can only include "nationally televised" games. Similar to PFF this is more of an approximation since we don't check if a game was actually nationally televised. This will consider any games not on Sunday, any Sunday games not in early/afternoon, and any playoff games nationally televised | national-game, last 6 national-games
Week | Games during a certain week or week range | week:1, 2012 week:2-9, last 9 weeks, first 20 weeks
Team Conference | Can have any comparison only include playing for a certain league| team-conference:Eastern, 2010-2014 team-conference:Western
Opponent Conference  | Can have any comparison only include playing against a certain conference | opponent-conference:Eastern, 2010-2014 opponent-conference:Western
Interconference/Intraconference	| Can have any comparison only include interconference or intraconference games	| Interconference, Intraconference
Team Division | Can have any comparison only include playing a certain division	| team-division:Metropolitan, 2010-2014 team-divsion:Atlantic
Opponent Division | Can have any comparison only include playing against a certain division | opponent-division:Metropolitan, 2010-2014 opponent-divsion:Atlantic
Interdivision/Intradivision | Can have any comparison only include interdivision or intradivision games	| Interdivision, Intradivision
Playing condition | Condition/weather related splits, based on the weather at game start. PFR doesn't have weather information when a game is played indoors, and rarely won't have it for an outdoor game | outdoors, dome, grass, artificial, temperature:min-32, humidity:50-70, wind:10-20, wind-chill:min-32
Before/After Bye | Bring back stats for games that occurred before or after a players bye game | before-bye, after-bye
Game Before/After Bye | Bring back stats for the specific game that occurred right before or after a players bye game | game-before-bye, game-after-bye
Winning/Losing/Playoff Opponents | Can only include games against teams that ended up having a winning record, losing record, or made the playoffs at the end of the season | winning-opponents, losing-opponents, 2010-2014 playoff-opponents
Current Winning/Losing Opponents | Can only include games against teams that had a winning/losing record at the time of the game | current-winning-opponents, current-losing-opponents
Team/Opponent Head Coach | Games played for or against a certain head coach(s) | team-head-coach:(andy reid), opponent-head-coach:(belichick~dungy)
Opponent Points/Points Allowed Ranking | Can only include games against teams that had a top points/points allowed ranking at the end of the season. Can also be reversed to bring back the worst teams| opponent-points-rank:10, opponent-points-allowed-rank:3-5, opponent-points-rank:5:reverse
Opponent Yards/Yards Allowed Ranking | Can only include games against teams that had a top yards/yards allowed ranking at the end of the season. Can be reversed | opponent-yards-rank:10, opponent-yards-allowed-rank:3-5, opponent-yards-rank:5:reverse
Opponent Pass/Rush Ranking | The same ranking can be done specifically for rush tds/yards or pass tds/yards | opponent-pass-td-rank:10, opponent-rush-yards-allowed-rank:3-5, opponent-pass-yards-rank:5:reverse
Opponent Passer Rating/ANY/A Ranking | The same ranking can be done for passer rating or any/a | opponent-passer-rating-rank:10, opponent-any/a-allowed-rank:3-5, opponent-passer-rating-allowed-rank:5:reverse
Opponent Fantasy Position Ranking | Can only include games against teams that had a top fantasy points allowed ranking against a certain position (QB, RB, WR, TE). Can be reversed | opponent-fantasy-qb-rank:10, opponent-fantasy-rb-rank:3-5, opponent-fantasy-wr-rank:5:reverse
Rate Ranking | All the above ranking comparison can be done per play/att, instead of raw points/yards | opponent-points-rank:10:rate, team-pass-td-allowed-rank:3-5:rate
Injury Report | Only include games a player was listed as Probable, Questionable, Doubtful, or appeared on the injury report at all. Starts working in the 2009 season | Probable, Questionable, Injured
Favorite/Underdog | How a player does as a favorite/underdog | Favorite, Underdog
Spread | How a player does facing a certain spread (+ for underdog, - for favored) | spread:10-MAX, spread:MIN--7
Position | By default stats are brought up based on the position of the first dude, but you override this by putting the PFR position you want anywhere in the query | WR, 2010 to 2019 QB
Fantasy	| Fantasy stats are shown by default on some subs, but hidden by default on others. You can override this behavior with an option | fantasy, not fantasy

# Examples
Examples of stuff that only works with the NFL Compare Bot. Generic example can be found on the main page
Command | Explanation | Resulting Image
---|---|---
!nflcompare \<Kirk Cousins, Dak Prescott>[national-game current-winning-opponent] | Kirk's and Dak's stats in "nationally televised" games (see above for what we count for those games) against teams with a winning record going into the game | https://i.imgur.com/qulKL7H.png
!nflcompare \<Brady>[intradivision temperature:min-31] | Brady's stats in games below freezing against his own division | https://i.imgur.com/aj2cOue.png
!nflcompare \<Rodgers, Brees, Peyton Manning>[opponent-any/a-allowed-rank:5 underdog] | Stats against top 5 defenses by ANY/A at the end of the season, in games the players team was the underdog | https://i.imgur.com/cdIW000.png
!nflcompare \<Henry, Kamara, Dalvin Cook>[opponent-fantasy-rb-rank:10] | Stats vs top 10 fantasy defenses against RBs | https://i.imgur.com/Hvo0hAR.jpg

# Stat Coverage
All of the data for the bot comes from Pro Football Reference. Because of this stats will not update until they are posted to PRef, which is usually the morning after games.

Era adjusted passing stats are calculated using the [methodology](https://www.pro-football-reference.com/about/glossary.htm#yscm) Pro Football Reference uses. Sometimes my numbers do end up off by one from theirs, guessing it's a difference with rounding somewhere

# Fantasy Scoring
Event | Points
---|---
Passing TD | 4
All Purpose TD | 6
2PM | 2
25 Yards Passing | 1
10 Yards Scrimmage | 1
Int | -2
Fumble Lost | -2
