`DROP TABLE IF EXISTS Game CASCADE;
DROP TABLE IF EXISTS Player CASCADE;
DROP TABLE IF EXISTS TargetMatches CASCADE;

CREATE TABLE Game (
	gameID SERIAL PRIMARY KEY,
	gameName varchar(50),
	inPlay boolean,
	startDate date
);

CREATE TABLE Player (
	playerID SERIAL PRIMARY KEY,
	firstName varchar(50),
	lastName varchar(50),
	residence varchar(50),
	major varchar(50),
	latitude float,
	longitude float,
	locUpdateTime timestamp,
	gameID integer REFERENCES Game(gameID),
	alive boolean
);

CREATE TABLE TargetMatches (
	matchID SERIAL PRIMARY KEY,
	gameID integer REFERENCES Game(gameID),
	playerID integer REFERENCES Player(playerID),
	targetID integer REFERENCES Player(playerID),
	targetStartTime timestamp,
	targetTimeoutTime timestamp
);`