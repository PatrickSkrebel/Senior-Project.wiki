
# Senior Project Proposal
## Team Information
- Team Name

Goats
- Team Member's Name

Patrick
- Business Opportunity/Problem

## Opportunity:
We want to create sites that will display data statistics about NBA, NFL, MLB players and teams, offering users a centralized platform to engage and learn in-depth about their favorite sports teams or players. 
Problem:
Most sports fans have to jump around to different sports web sites to find their favorite teams and get stats on their favorite players. This offers a single website that you can switch between any of the sports that returns real-time data.
## Describe who your users will be:

Our users will be anyone who is mildly into sports and your sports nerds who like to know every statistic imaginable out there. This can also be used for fantasy sports players to help them draft teams and make selections. This can even be used past the fans, and even sports analysts and commentators can use our platform to prepare for games in a professional setting. 
## High-Level User Requirements:

Users can create accounts to follow their favorite teams/players to track them easily and manage their profiles. With real-time updates, we can send our users the latest information about the teams they follow or other significant events like trades. Users will be able to search for specific players, and teams and maybe have a community feed to talk with other fans of your sports team.
## Technology that will be used:

The front end is CSS, HTML
Backend React
Database Supabase.
## High Level Database Architecture:

Tables

Users:
UserID,
Username,
Email,
Password with encryption,
Favorite teams,

Team:
TeamId,
Team name,
League,
Roster,

Players:
PlayerId,
Name,
TeamId,
Position,
Statistics,

News:
ArticleId,
Title,
Content,
Source,
Timesstamp,

Events:
GameID,
Teams involved ,
Data and Time,
Score,
Status,

