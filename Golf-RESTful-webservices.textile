|\4. *RESTful Web Services* |\2. *Parameters* |\2. *JSON examples* |
| Nr. | HTTP method | URI | Explanation | Type | Name | Request | Response |
|/4. 1 |/4. GET |/4. http://www.golf.is/rest/golferSearch |/4. Get member | Query | personalID |/4. "Curl":https://raw.githubusercontent.com/idega/idega-scripts/master/curl/golf.is/getMember.sh |/4. |
| Query | firstName |
| Query | middleName |
| Query | lastName |
| 2 | GET | http://www.golf.is/rest/leaderboard | Get leaderboard of tournament | Query | tournamentID | "Curl":https://raw.githubusercontent.com/idega/idega-scripts/master/curl/golf.is/getLeaderboard.sh | |
|/2. 3 |/2. GET |/2. http://www.golf.is/rest/teeTimeBooking |/2. Method for retrieving info about available times | Query | courseID |/2. "Curl":https://raw.githubusercontent.com/idega/idega-scripts/master/curl/golf.is/getTeeTimeBookings.sh |/2. |
| Query | date |
|/9. 4 |/9. POST |/9. http://www.golf.is/rest/teeTimeBooking |/9. Method for registering to a tee time | Form | apiKey |/9. |/9. |
| Form | courseID |
| Form | groupNumber |
| Form | date |
| Form | personalID |
| Form | name |
| Form | club |
| Form | handicap |
| Form | gender |
|/4. 5 |/4. GET |/4. http://www.golf.is/rest/teeTimeGolfers |/4. Method for retrieving info about golfers registered to a tee time | Query | courseID |/4. "Curl":https://raw.githubusercontent.com/idega/idega-scripts/master/curl/golf.is/getTeeTimeGolfers.sh |/4. |
| Query | date |
| Query | time |
| Query | count |
|/4. 6 |/4. GET |/4. http://www.golf.is/rest/teeTimeInfo |/4. Method for retrieving info about golfer registered for specified day and his game partners | Query | courseID |/4. "Curl":https://raw.githubusercontent.com/idega/idega-scripts/master/curl/golf.is/getTeeTimeInfo.sh |/4. |
| Query | date |
| Query | clubID |
| Query | personalID |
|/5. 7 |/5. GET |/5. http://www.golf.is/rest/teeTimes |/5. Method for retrieving info about all tee times for given date | Query | courseID |/5. "Curl":https://raw.githubusercontent.com/idega/idega-scripts/master/curl/golf.is/getTeeTimes.sh |/5. |
| Query | date |
| Query | clubID |
| Query | personalID |
| Query | count |
|/3. 8 |/3. GET |/3. http://www.golf.is/rest/tournamentList |/3. Method for retrieving info about all tournaments | Query | fromDate |/3. "Curl":https://raw.githubusercontent.com/idega/idega-scripts/master/curl/golf.is/getTournamentList.sh |/3. |
| Query | toDate |
| Query | clubID |
| 9 | GET | http://www.golf.is/rest/tournamentTourList | Method for retrieving info about existing tournament tours | | | "Curl":https://raw.githubusercontent.com/idega/idega-scripts/master/curl/golf.is/getTournamentTourList.sh | |
| 10 | GET | http://www.golf.is/rest/areas | Method for retrieving info about areas | | | "Curl":https://raw.githubusercontent.com/idega/idega-scripts/master/curl/golf.is/getAreas.sh | |
| 11 | GET | http://www.golf.is/rest/areas | Method for retrieving info about specified area by id | Path | area | | |
| 12 | GET | http://www.golf.is/rest/clubs | Method for retrieving info about registered clubs | | | "Curl":https://raw.githubusercontent.com/idega/idega-scripts/master/curl/golf.is/getClubs.sh | |
| 13 | GET | http://www.golf.is/rest/clubs | Method for retrieving info about specified club by abbreviation | Path | abbreviation | "Curl":https://raw.githubusercontent.com/idega/idega-scripts/master/curl/golf.is/getClubsByAbbreviation.sh | |
|/4. 14 |/4. GET |/4. http://www.golf.is/rest/clubNews |/4. Method for retrieving articles/news about club | Path | club |/4. |/4. |
| Query | count |
| Query | locale |
| Query | useCDATA |
|/5. 15 |/5. GET |/5. http://www.golf.is/rest/clubNews |/5. Method for retrieving articles/news about club | Path | club |/5. |/5. |
| Path | category |
| Query | count |
| Query | locale |
| Query | useCDATA |