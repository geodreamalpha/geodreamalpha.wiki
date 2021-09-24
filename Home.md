WELCOME TO THE 7 FOOT LEPRECHAUNS GITHUB WIKI

## Project Description

Our project is a throwback _real-time_ ~~turn-based~~ 3D RPG made with Unity coupled with a companion mobile app. The game will provide entertainment through an interesting world and challenging _enemies_ ~~bosses~~. The mobile app will connect to the desktop game to allow the player to level up a companion character on the go through simple minigames and walking challenges.

## Team Communication

Our team will communicate frequently using a work-focused Discord channel. Link to join: https://discord.gg/Q5m6SKwVbV

## Team members/roles: 

Project Manager - Aaron Schwartz ams1347@uncw.edu  
Lead Developer - Tyler Anderson tsa4992@uncw.edu  
Quality Assurance - Nick Preston nmp6021@uncw.edu  
Developer - Jake Aldridge jsa5664@uncw.edu  
Developer - Blake Ottinger bio8674@uncw.edu  

## Prototypes

For prototypes, see each of the linked pages in the sidebar. Each page (of pages 1-10) contains the appropriate prototype(s).

## Architecture

See [Page 11 - Architecture.](https://github.com/UNCW-CSC-450/software-engineering-team-project-7-foot-leprechauns/wiki/11-Architecture)

## Feature List

* The user can create an account on the desktop app [Nick Preston & Blake Ottinger]
* The user account keeps track of save game progress with a database [Nick Preston & Blake Ottinger]
* The user can log into their account and access pertinent account info on the desktop app [Nick Preston & Blake Ottinger]
* The desktop app will reflect stat increases from the mobile app (see below) [Nick Preston & Blake Ottinger]

* The user can move the character around the 3D world [Jake Aldridge]
* The system will create a randomly generated field ~~and dungeon~~ to encourage replayability [Tyler Anderson]
* The system will _procedurally spawn enemies_ ~~generate random turn-based encounters~~ [Tyler Anderson & Jake Aldridge]
* The system will provide combat gameplay mechanics to interact with _enemies in real time_ ~~random encounters~~ [Tyler Anderson & Jake Aldridge]
* ~~The user will be able to talk/interact with Non-Player Characters (NPCs) [Blake Ottinger]~~

* The user can log into their account and access pertinent account info on the mobile app [Aaron Schwartz]
* The user will be able to view stats of their companion character in the mobile app [Aaron Schwartz]
* The mobile app system will provide minigames to the user [Aaron Schwartz]
* The mobile app system will provide other kinds of challenges (i.e. "Walk one mile") to the user [Aaron Schwartz]
* The user will be able to increase stats of their companion character as rewards for completing above minigames/challenges [Aaron Schwartz]


## User Roles

* User/Player - The only user role of the apps. Players can log in and play the game created by developers. 

## Data Required

* We will need user's information to log in: email, password.
* We will need save data for the user: information regarding progress, stats, items, equipment, random world seed, etc.
* We will need Unity assets and 3D models for characters, world, etc.
* We will need data for NPCs: Lines of dialogue
* We will need data for enemies: stats, attacks


## Platform

Our project will incorporate both a desktop application (the main game) and a mobile app (the companion character app).


## Implementation Technologies

The desktop application will implement Unity and C# and will make use of free 3D model assets available online. The mobile app will be developed using Android Studio (which implements Java and XML). Additionally, we will handle user accounts and save data storage using Google Firebase.

