**(Not released yet!!!)**

The page describing changes in the release 1.0.

# Setting up the application layout and architecture basics

**Related issues:**
* [#1 Project structure](https://github.com/Artq99/artushima/issues/1)
* [#2 Flask app](https://github.com/Artq99/artushima/issues/2)

The project has been started as a runnable application based on the Flask
framework. The
[architectural layout](https://github.com/Artq99/artushima/wiki/Architecture) of
the application has been defined and implemented.

# Migration of the proof of concept

**Related issues:**
* [#5 Migrate the POC](https://github.com/Artq99/artushima/issues/5) - Epic
* [#10 Creation of the superuser](https://github.com/Artq99/artushima/issues/10)
* [#6 User authentication](https://github.com/Artq99/artushima/issues/6)
* [#7 Roles](https://github.com/Artq99/artushima/issues/7)
* [#8 User creation](https://github.com/Artq99/artushima/issues/8)
* [#9 GM's list of campaigns](https://github.com/Artq99/artushima/issues/9)

Some of the core functionalities of the application have been already
implemented in the proof of concept. The application should provide the same
functions.

Features included in this phase are:
* **Creating superuser** - on the startup, the application checks if the
superuser exists. If not, it is created.
* **User authentication** - the mechanism that allows the users to log in and
log out.
* **Roles validation** - users have different roles granting them access to
various features. This mechanism provides declaration and validation of user
roles.
* **User creation** - the feature allowing the administrators to create new
users.
* **Campaign list** - game masters can view a list of their campaigns

# Web-Application

**Related issues:**
* [#11 Web-App prototype](https://github.com/Artq99/artushima/issues/11)

The client of the application implemented in Angular 8.

# Creating campaigns

**Related issues:**
* [#21 Campaign Creator for the GMs](https://github.com/Artq99/artushima/issues/21)

The users with the game master privileges can start new campaigns.

# Story line of the campaigns

**Related issues:**
* [#22 Campaign page](https://github.com/Artq99/artushima/issues/22)
* [#23 Campaign timeline](https://github.com/Artq99/artushima/issues/23)

The campaign owners - the game masters - can add entries to the campaign log.

# Characters - 1st phase

**Related issues:**
* [#24 Character creator - phase 1](https://github.com/Artq99/artushima/issues/24)

The implementation of the character creation has been split into several phases. In the first phase only the very basics of this process should be implemented. Users will be able to create a character with a name -- no stats or details.

# Campaign invitations

**Related issues:**
* [#25 Campaign invitations](https://github.com/Artq99/artushima/issues/25)

Game masters can invite other users to participate in their campaigns. When a user receives an invitation, he/she responds with a proposed character that he/she would like to use in the campaign. The game master can accept the proposal and the user becomes a player of this campaign, or he/she can decline and the invitation gets back to the player. In such case a new character can be specified. The old character can also be selected, in case it has been corrected.

# Campaign views for the players

**Related issues:**
* [#26 Attended Campaigns](https://github.com/Artq99/artushima/issues/26)

The players can see the campaigns in which they have a character and read the
story line of a campaign.