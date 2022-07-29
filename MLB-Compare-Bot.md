For information specific to the MLB Comparison Bot. For generic bot info check out the home page

# Format

To start a comparison, make a comment on reddit or send a message to the bot in the following format:

**!mlbcompare \<Players To Compare> [Query Options]**

Query options are optional, without them the comparison will be over each player's regular season career

The bot will not automatically pick up edits to a comment, even ninja edits. You'll need to send it the linked message telling it to re run. Same with deletes.

You can only have one comparison per comment

It will NOT work with chats, just messages

# MLB Specific Query Options
These query options will only work with the MLB Compare Bot. Options that work with each bot can be found at the home page

Multiple query options can be used which will AND the options together

Type| Explanation | Examples
---|---|----
Time | Can have any comparison only include day or night games. This uses whatever baseball reference indicates for each game, except for live games since baseball reference doesn't do those. For live games we use what mlb.com indicates instead. Keep this in mind as sometimes they will differ for the same game. Will be slow with playoff games | day, 2016 night
Team League | Can have any comparison only include playing for a certain league	| team-league:NL, 2010-2014 team-league:AL
Opponent League	| Can have any comparison only include playing against a certain league	| opponent-league:NL, 2010-2014 opponent-league:AL
Interleague/Intraleague	| Can have any comparison only include interleague or intraleague games	| Interleague, Intraleague
Team Division | Can have any comparison only include playing a certain division	| team-division:NL-East, 2010-2014 team-divsion:AL-West
Opponent Division | Can have any comparison only include playing against a certain division | opponent-division:NL-East, 2010-2014 opponent-divsion:AL-West
Interdivision/Intradivision | Can have any comparison only include interdivision or intradivision games	| Interdivision, Intradivision
Batting Against | Batter stats against a specific pitcher(s). Like all queries default will be regular season only | batting-against:(kershaw), 2021 batting-against:(gerrit cole~verlander) including playoffs
Pitching Against | Pitching stats against a specific batter. Like all queries default will be regular season only | pitching-against:(trout), 2021 pitching-against:(betts~juan soto) including playoffs
Batting/Pitching Against First/Last Name | Batting/Pitching stats facing players with a certain first/last name(s) | batting-against-first-name:(will), pitching-against-last-name:(smith~sanchez)
Facing | Shorthand for batting/pitching against. If the comparison is for batter stats, it'll be pitching against. Otherwise it'll be batting against | facing:(kershaw), 2021 facing:(betts) including playoffs, facing-first-name:(will~mike)
Event Stat | Can see a players stats over their first/last X plate appearances, at bats, innings pitched, etc. Note this can be REALLY slow if you cover a lot of games and mlb.com is having a bad day | first 1000 PA, last 10 AB, first 1000.2 IP, last 100 Pit, first 400 HR, first 1000 K, last 10 HR
First/Last Plate Appearances/At Bats/Innings Pitched/Pitches Shortcuts | Perform the comparison based on whichever player has the least amount of plate appearances, at bats, innings pitched, or pitches. Note this can be REALLY slow if you cover a lot of games and mlb.com is having a bad day | first-plate-appearances, last-at-bats, last-innings, first-pitches
Platoon | Platoon splits. Note there is a small chance this get messed up if a batter/pitcher is pulled mid at bat | facing-righty, facing-lefty, batting-righty, pitching-lefty
Position | Splits by position at the time of the at bat. Can use position abbreviation or number, and there are shortcuts for IF and OF. Similar to BRef in that we count PH/PR as separate positions, but we don't have the idea of a "as PH for DH" position. Pinch-hitting for the DH just counts as PH (which is what everyone besides BRef seems to do).<br/>With the new Ohtani rule I treat at bats as the P/DH under pitcher only. Every website seems to be doing this differently. This is what mlb.com does so it's all I can really do until they change it | position:2B, position:DH, position:P, position:2-5, position:OF, position:IF, position:C-2B-SS-CF, pinch-hitting
PH For Position | Stats when pinch hitting for a certain position. Mostly use this to get the BRef "as PH for DH" or "as DH" split, as this is the one position they do the seperate pinch hitting stuff with | ph-for-position:DH, position-or-ph-for-position:DH
Inning | Splits by inning | first-inning, ninth-inning, inning:7-9, extra-innings, last-inning
Bottom/Top Inning | Splits by bottom/top inning | top-inning, bottom-inning
Leading Off | Stats when leading off any inning, leading off the game (either top or bottom of the first), or leading off the whole game (top of first only) | leading-off-inning, leading-off-game, leading-off-whole-game
Out | Splits by number of outs | no-outs, two-outs, outs:1-2, last-out
Men On Base | Splits by men on base | bases-empty, men-on-base, bases-loaded, risp, man-on-third, men-on-base:2
Count | Splits related to the count. MLB.com will occasionally have different pitch data that BRef | count:1-2, after-count:1-2, swinging-on-count:3-0, strikes:2, balls:1, batter-ahead, pitcher-ahead, even-count, first-pitch, swung-at-first-pitch
Situation | Splits based on the game situation. For example walk-off tells you how many walk-off Hs/HRs/etc a player had, walk-off-opp tells you their stats in walk off opportunities.<br>Note that a home run that brings the score from 1-2 to 3-2 would be considered both a game tying and go ahead homer. To get events that only tied the game you can do "game-tying not go-ahead" | walk-off, walk-off-opp, go-ahead, go-ahead-opp, game-tying, game-tying-opp, tying-on-base, tying-on-second, go-ahead-on-third, go-ahead-at-bat, go-ahead-on-deck, go-ahead-or-tying-on-base, go-ahead-or-tying-at-bat, last-out
Score | Splits based on the score/score margin/score difference at the time of the event from the POV of the players team. Negatives in the score margin indicate the players team is losing. Score difference will be the absolute value of the score margin so don't use negative numbers with it | score:5-3, score-margin:-5-5, score-difference:5-MAX, tied-game, one-run-game, two-run-game
Ending Score | All the same options as score, but based on the score at the end of the event instead of the start | ending-score:5-3, ending-score-margin:-5-5, ending-score-difference:5-MAX
Time Through Lineup/Facing Opponent | Splits based on the number of times through a lineup, or number of times facing a specific opponent | time-through-lineup:2, time-facing-opponent:3-MAX
Facing Starter | Splits when facing a starter or reliever | facing-starter, 2021 not facing-starter
Pitch Count/Innings Pitched | Splits after throwing a certain number of pitches or innings | pitch-count:90, innings-pitched:7
At Bat Pitch Count | Splits on at bats that go a specific number of pitches | at-bat-pitch-count:3, at-bat-pitch-count:7-MAX
Batting In Front Of/Behind | Batting splits while appearing in the order in front of or behind a specific player(s) | batting-in-front:(trout), batting-behind:(trout~pujols)
Hit Location | Only include balls hit to a specific position | hit-location:LF, hit-location:SS
On Field With/Against | Stats when a player is on field with another player or against another player(s) | on-field-with:(SS=lindor), on-field-against:(trout~pujols)
Playing condition | Condition/weather related splits, based on the weather at game start | grass, artificial, rain, clear, temperature:90, wind:10-20 
Caught By | Pitcher splits based on the catcher | caught-by:(gary sanchez), caught-by:(higgy~austin romine)
Teammate On Base | Hitting stats with certain teammates on base | teammate-on-first:(trout), teammate-on-second:(trout), teammate-on-third:(trout), teammate-on-base:(trout)
Opponent On Base | Pitching stats with certain opponents on base | opponent-on-first:(trout), opponent-on-second:(trout), opponent-on-third:(trout), opponent-on-base:(trout)
Pitch Type | Splits based on pitch type | fastball, breaking, offspeed, four-seam, curveball, knuckle-ball
Statcast | Query options related to statcast data | pitch-speed:100, pitch-spin:min-2300, exit-velocity:100, hit-distance:400, launch-angle:10-15
Opponent Standings/Runs/Runs Allowed Ranking | Can only include games against teams that had a top standings, runs, or runs allowed ranking at the end of the season. Can also reverse the ranking to bring back the worst teams | opponent-standings-rank:10, opponent-runs-rank:5-15, opponent-runs-allowed-rank:3-5, opponent-standings-rank:10:reverse
Opponent AVG/OBP/SLG/OPS/wRC+/ERA- Ranking | The same ranking can be done for AVG, OBP, SLG, OPS, wRC+ or ERA-. The "+" in wRC+ must be escaped | opponent-avg-rank:10, opponent-wrc\\+-rank:3-5, opponent-era--rank:5:reverse
Save Situation | Only include games the player entered in a save situation or non save situation | save-situation, 2018 non-save-situation
Event Time | Stats that occurred during a certain time frame | event-time:(3PM-5PM ET), event-time:(10:30PM-11:00PM PT)
Local Event Time | Stats that occurred during a certain time frame, in the time zone the game is in | local-event-time:3PM-5PM, local-event-time:10:30PM-11:00PM
Team/Opponent Event Time | Stats that occurred during a certain time frame, in the time zone of the player's team or opponent's home stadium | team-event-time:3PM-5PM, opponent-event-time:10:30PM-11:00PM
Event DateTime | Stats that occurred during a certain datetime frame. Keep in mind the separator for this is a '~' not a '-' | event-date-time:(07-01-2021 12AM\~07-31-2021 11:59:59PM ET), event-date-time:(04-30-2022 6:30PM\~05-15-2022 7:30PM ET)
Local Event DateTime | Stats that occurred during a certain datetime frame, in the time zone the game is in. Keep in mind the separator for this is a '~' not a '-' | local-event-date-time:(07-01-2021 12AM\~07-31-2021 11:59:59PM), local-event-date-time:(04-30-2022 6:30PM\~05-15-2022 7:30PM)
Team/Opponent Event DateTime | Stats that occurred during a certain datetime frame, in the time zone of the player's team or opponent's home stadium. Keep in mind the separator for this is a '~' not a '-' | team-event-date-time:(07-01-2021 12AM\~07-31-2021 11:59:59PM), opponent-event-date-time:(04-30-2022 6:30PM\~05-15-2022 7:30PM)
Event DateTime shortcuts | Shortcuts for various datetime ranges ranges | Last 72 hours, Last 30 minutes, First 30 hours, Last 2 exact-weeks, Last 2 exact-years
Event Type | Only pick up events of a certain type, or more commonly using negation to exclude events of a certain type. Like a player's stats excluding strikeouts | not strikeout, insidetheparkhomerun, catcherinterf, batter-reached-base
Inherited | For pitchers you can choose to only include or exclude inherited runners. Typically this is only used to exclude | inherited, not inherited
National Game | Stats in games broadcasted nationally. By default I skip games nationally televised on MLB Network, ESPN+, Twitter, YouTube, Facebook, AppleTV, and Peacock since I don't think most people consider those "national broadcasts" | national-game
TV/Radio Network | Stats in games broadcasted on certain TV/Radio networks. If you don't do exact it will bring back any networks that start with what you put (so ESPN would also bring back ESPN2 and ESPN+) | tv-network:ESPN, exact-tv-network:ESPN, radio-network:WFAN, tv-network:YouTube-AppleTV
Day After Pitching/Hitting | Get batting stats the day after pitching, or pitching stats the day after hitting | day-after-pitching, 2021 day-after-hitting
Facing Stat | Splits facing batters/pitchers with a certain stat. Like stats against batters with an OPS over .800 or against pitcher with an ERA under 3 for that season. Defaults to only qualified players | facing-stat:OPS=0.800, facing-stat:ERA=min-3
Facing Stat Rank | Splits facing batters/pitchers ranked by a certain stat. Like stats against batters in the top 5 in OPS or against pitchers in the top 10 in ERA for that season. Can be reversed to bring back the worst in the ranking. Defaults to only qualified players | facing-stat-rank:OPS=5, facing-stat-rank:ERA=10, facing-stat-rank-reversed:OPS=5
Facing Stat Percent | Splits facing batters/pitchers ranked by a certain stat percent. Like stats against batters in the top 5% in OPS or against pitchers in the top 10% in ERA for that season. Can be reversed to bring back the worst in the ranking. Defaults to only qualified players | facing-stat-percent:OPS=5, facing-stat-percent:ERA=10, facing-stat-percent-reversed:OPS=5
Facing Former Teammate | Splits facing batters/pitchers the player was once a teammate with. To be considered a teammate there needs to be one game both players appeared in<br>Note this guy can be pretty slow | facing-former-teammate
Facing Pitcher/Position Player | Stats facing a pitcher or position player. For pitchers this is simple, it will be stats against the current opposing pitcher vs everyone else.<br>For batters it gets a little more complicated, it's stats against "actual pitchers" vs "position players". What I consider position players are any players whose position on MLB.com is not a pitcher. However I've added two exclusions to this, Ohtani and Rick Ankiel, who are considered pitchers even though their position on MLB.com is not a pitcher | facing-pitcher, facing-position-player
Facing Position | Pitching stats against whoever is currently playing that position for the opponent | facing-position:C, facing-position:DH, facing-position:OF
Inning Stat | Can see how many innings a player had a certain stat. This could be used to see how many immaculate innings a pitcher has thrown, or how often a batter has had multiple hits in the same inning | inning-stat:IP inning-stat:BF=9 innning-stat:K=3 inning-stat:Pit=9, inning-stat:H=2
Activated From IL | Stats on days the player is activated from the IL | activated-from-IL
Game/Season Position | Get full games/seasons a player played a certain position. Can specifically get the "primary" position, which for games is the first position they played and for seasons is the position they played the post. | game-position:2B, season-position:2-3, primary-game-position:OF, primary-season-position:IF
Hitting/Pitching | By default stats are brought up based on the position of the first dude, but you override this by putting "batting" or "pitching" anywhere in the query | batting, 2010 to 2019 pitching
Show stats | Along with the stats mentioned on the main page, there are some specific to the MLB | show-statcast, show-run-support

# Examples
Examples of stuff that only works with the MLB Compare Bot. Generic example can be found on the main page
Command | Explanation | Resulting Image
---|---|---
!mlbcompare \<Big Papi>[go-ahead-or-tying-on-base two-outs inning:7th-max playoffs] | Ortiz's stats with 2 outs and the go ahead or tying runner on base, from the 7th inning on, in the playoffs | https://i.imgur.com/kR3TCzA.png
!mlbcompare \<Machado, Tatis Jr>[T:SDP facing:(Bauer) with playoffs] | Machado and Tatis Jr's stats facing Bauer, only games they played for the Padres, regular season and playoffs | https://i.imgur.com/qxcJ91I.png
!mlbcompare \<Acuna Jr>[leading-off-game first-pitch] | Acuna's stats on the first pitch of the game (top or bottom of the 1st) | https://i.imgur.com/WFB8Qm0.png
!mlbcompare \<Gerrit Cole>[T:NYY caught-by:(gary sanchez) facing-stat:OPS=0.8, T:NYY not caught-by:(gary sanchez) facing-stat:OPS=0.8] | Cole's splits being caught by Gary vs not being caught by Gary, as a yankee, only when facing batters that finished the season with an OPS of 0.800+ | https://i.imgur.com/XUBQDIv.png
!mlbcompare \<soto, acuna jr, tatis jr>[2021 fastball pitch-speed:95] | Each player's stats against 95+ MPH fastballs in 2021 | https://i.imgur.com/jAW4sR7.png
!mlbcompare \<judge, stanton>[last 10 PA risp two-outs one-run-game] | Stats in their last 10 plate appearances with runners in scoring position and two-outs in a one run game | https://i.imgur.com/XFbGzfQ.png

# Live Stats
Stats brought back by the bot will update live before stats are posted to Baseball Reference. However this does not work with BRef specific stats (WAR, DRS, WPA, etc) that I can't calculate myself. If you see an asterisk next to these stats it means there was a game in the comparison that BRef doesn't have yet, so these stats are not updated live.

# Stat coverage
90% of the time stats are coming from Baseball Reference, in which case the stat coverage will match [theirs](https://www.baseball-reference.com/about/coverage.shtml). Some features require data from MLB.com, including any play by play data. Coverage for MLB.com features is much different and covered below

FanGraphs specific stats (Adjusted Stats, wRAA, BRuns, etc.) are calculated manually using the constants/park factors FanGraphs makes publicly available [here](https://www.fangraphs.com/guts.aspx). Since these values are rounded, it is possible for the calculations to be different than what FanGraphs calculates with the accurate values. This should only lead to +/-1 differences outside of comparisons over small ranges with huge values. The biggest issue comes from the rounded park factors, so this should only really happen with the park adjusted stats (BRuns, wRC+, ERA-). With these stats the differences occur fairly often.

Sometimes differences will occur because Baseball Reference has difference numbers than Fangraphs, especially with older data. I am using Baseball Reference numbers to calculate the Fangraphs stats so this will cause differences.

FIP- ends up wrong very often, I think Fangraphs may be using some sort of secret 5-year regressed FIP park factor not shown on the Guts page. This is why currently the bot does not show FIP-

I've been able to get Negro League stats into the bot since Baseball Reference has them, but since FanGraphs does not I can't get them into the FanGraphs stats. So if you query on Willie Mays the standard/BRef stats will cover his whole career, but something like wRC+ will exclude his Negro League career (and show an asterisk because of this)

With the Statcast stats for some reason the numbers that come back from the MLB API can be slightly different than what they appear on Baseball Savant (although early in the statcast era they can be really different). The bot will sometimes show different numbers than Baseball Savant because of this. My hunch is the MLB API shows the "original" data while Baseball Savant gets the updated data when there's a correction. Average hit distance is often very different than the number on Baseball Savant. As far as I can tell they sometimes include foul balls, which really brings down their number

# MLB.com data

Any queries that go deeper than the game level and require play by play data (stats by inning/outs/count/risp, batter vs pitcher stats, etc.) are handled much differently than standard features. These are pulled from the MLB API instead of Baseball Reference. Because of this there are a few things to keep an eye on:
* Play by play data only appears on MLB.com starting in 1950. If you use play by play queries no games pre 1950 will be returned. Before 1974 there will still be some games missing play by play data (the earlier the year the more games missing), these games will also be skipped. When a game is skipped the bot will alert you how many games were missing.
* Pitch data starts appearing around 1988, however until 2000 there are still games that are missing the data. Baseball Reference has the same issue but the missing games are often different, so before 2000 I'll often get different numbers than BRef. MLB.com definitely is missing more games than Bref
* For pitchers and runs scored, I count based on the state of the game at the time the run ends up scoring. Meaning if a batter gets on base on an 0-2 count, but ends up scoring on a 3-0 count, this will go against the pitchers 3-0 count stats. Baseball Reference appears to do this for some of their splits, but others they base it on the game state at the time the runner reached based. I will always based it on the state when the run scores, even for inherited runners. The inherited runner part can definitely get weird for some splits, for example if an inherited runner scores with two outs it goes against the pitcher's two out stats even though he wasn't pitching when the run scored. You can choose to ignore inherited runners per the option above
* Data will occasionally be different than what is on Baseball Reference. This is usually because I'm handling certain splits differently than BRef (mostly with pitchers), but occasionally MLB.com has slightly different data than BRef. I've seen them have different SB numbers a couple times
* Will be much slower than normal features
* A few non play by play features require MLB.com data (Stadium, Detailed Location, Playing Condition, Umpire, Head Coach, and Start Time). These will work pre 1950, however MLB.com only has data for AL/NL games. So these will not work for games played in any of the defunct major leagues. This really only affects the federal league that was only around two years (1914, 1915)