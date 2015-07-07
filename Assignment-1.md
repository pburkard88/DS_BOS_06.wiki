##Lahman Baseball Dataset

Available here: [Lahman Baseball Dataset](http://seanlahman.com/files/database/lahman-csv_2014-02-14.zip)

Download and set up MySQL server Open-source SQL DB:

[MySQL Download](http://dev.mysql.com/downloads/mysql/)

[MySQL Installation](http://dev.mysql.com/doc/refman/5.6/en/installing.html)

Download and set up MySQL Workbench: 

[MySQL Workbench Download](http://dev.mysql.com/downloads/workbench/)

Use [this script](https://github.com/pburkard88/DS_BOS_06/blob/master/Lessons/Lesson02/BDB-sql-2009-11-25.sql.zip) in the manner described [here](http://sabernerd.blogspot.com/2010/10/setting-up-database.html) to load all of the [Lahman Baseball Dataset](http://seanlahman.com/files/database/lahman-csv_2014-02-14.zip) into a MySQL DB.

##Queries
Use the appropriate SQL queries to find answers to the following questions:

1. Find all of the Triple Crown (Award) winners ever in Major League Baseball, with their complete batting stats for the given year.  Order the results in descending order first by batting average, then by RBIs, and lastly by home runs.
2. Calculate the number of MVPs and Triple Crown winners by position ever in major league baseball.
3. Calculate the number of MVPs and Triple Crown winners by team ever in major league baseball.
4. Calculate the average batting average, RBIs, and home runs by position ever in major league baseball.  Only consider seasons where a player had at least 300 at-bats (AB).
5. Return all player info for all players that won an MVP and a Gold Glove during their careers, along with the number of times they won each.
6. Calculate the number of world series, division titles, and league championships for all teams.
7. Calculate the average salary (as a percentage of yearly average) of all MVPs ever in major league baseball.
8. Use the statistics available at [Baseball-Reference](http://www.baseball-reference.com/players/c/cabremi01.shtml) to add Miguel Cabrera's 2012 Triple Crown season to your Database.  Make sure to add the appropriate information to all relevant tables.

Try to solve as many of these problems as you can.  Some might be quite complex, feel free to stop if you feel that you have a good handle on SQL.

**Submit:**  
1. Your queries  
2. Your results (truncated is fine for large resultsets)  
3. A screenshot of your DB tables on either the command line or in MySQL Workbench


## Sample Solutions

1.

```sql
SELECT m.nameFirst, m.nameLast, a.awardID, a.yearID, b.*, b.H/b.AB as battingAvg
FROM AwardsPlayers a
INNER JOIN Master m ON a.playerID = m.playerID
INNER JOIN Batting b ON a.playerID = b.playerID AND a.yearID = b.yearID
WHERE a.awardID = 'Triple Crown'
ORDER BY battingAvg DESC, b.RBI DESC, b.HR DESC;
```

2.
```sql
SELECT COUNT(*) as numWinners, a.awardID, pp.primaryPosition
FROM AwardsPlayers a
INNER JOIN Master m ON a.playerID = m.playerID
INNER JOIN (
	SELECT f.playerID, f.yearID, CASE WHEN f.POS IN ('CF','LF','RF') THEN 'OF' ELSE f.POS END as primaryPosition
	FROM Fielding f
	INNER JOIN (
		SELECT playerID, yearID, MAX(G) as G
		FROM Fielding
		GROUP BY playerID, yearID)
	mf ON f.playerID = mf.playerID AND f.yearID = mf.yearID AND f.G = mf.G
	GROUP BY f.playerID, f.yearID, primaryPosition) pp
ON a.playerID = pp.playerID AND a.yearID = pp.yearID
WHERE a.awardID = 'Triple Crown' OR a.awardID = 'MVP'
GROUP BY a.awardID, pp.primaryPosition
ORDER BY a.awardID, numWinners DESC;
```

3.
* Assuming award-winning players stuck with one team that year (seems to be true)
* If not, could use same approach in 2 to come up with 'primary team'
```sql
SELECT COUNT(*) as numWinners, a.awardID, t.name
FROM AwardsPlayers a
INNER JOIN Master m ON a.playerID = m.playerID
INNER JOIN Batting b ON a.playerID = b.playerID AND a.yearID = b.yearID
INNER JOIN Teams t ON b.yearID = t.yearID AND b.teamID = t.teamID
WHERE a.awardID = 'Triple Crown' OR a.awardID = 'MVP'
GROUP BY a.awardID, t.name
ORDER BY a.awardID, numWinners DESC;
```

4.
```sql
SELECT AVG(b.H/b.AB) as avgAVG, AVG(b.RBI) as avgRBI, AVG(b.HR) as avgHR, CASE WHEN f.POS IN ('CF','LF','RF') THEN 'OF' ELSE f.POS END as position from Batting b
INNER JOIN Fielding f
ON b.playerID = f.playerID AND b.yearID = f.yearID
WHERE b.AB >= 300
GROUP BY position;
```