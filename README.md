# Redfield Roleplay Remastered

**A persistent roleplay gamemode for Multi Theft Auto: San Andreas (MTA:SA).**

Choose from 12 jobs, run a company, or join a faction competing for control of factories. Spend your earnings on a home, tune your vehicles, and trade with other players on the marketplace.

[Watch gameplay on YouTube](https://youtu.be/PZLQRtp3rf8) · [Installation](#installation) · [Features](#features) · [Screenshots](#screenshots) · [Project statistics](#project-statistics)

<p align="center">
  <img src="Screenshots/Screenshot_%201.png" width="48%" alt="Redfield Roleplay Remastered screenshot 1">
  <img src="Screenshots/Screenshot_%202.png" width="48%" alt="Redfield Roleplay Remastered screenshot 2">
</p>

## Installation

You’ll need an MTA:SA server, a MySQL database, and two MTA resources, `bone_attach` and `customblips`.

### 1. Install the resources

Clone or download the repository. Place the gamemode and both dependencies in your server’s `resources` directory.

```text
resources/
├── RedfieldRoleplayRemastered/
├── bone_attach/
└── customblips/
```

### 2. Configure MySQL

1. Create a MySQL database for the gamemode.
2. Import the included `redfieldroleplay.sql` file into that database.
3. Open `sMain.lua` and update the MySQL connection settings to match your database.

### 3. Start the server resources

Run these commands in the MTA server console in the order shown. Both dependencies must start before the gamemode.

```text
start bone_attach
start customblips
start RedfieldRoleplayRemastered
```

### 4. Verify the installation

Check the console for resource startup errors and MySQL connection failures. Join the server, register a test account, and reconnect to confirm that you can sign in and your progress persists.

## Features

### Jobs and the economy

Players can earn money through 12 jobs, manage their funds at banks and ATMs, and trade on the player marketplace. The economy also includes a payday screen and a lottery.

| Field | Jobs |
| --- | --- |
| Transport and delivery | Bus driver, taxi driver, pilot, pizza delivery driver, postal worker |
| Sanitation and recycling | Garbage collector, ocean cleaner, scrapyard worker |
| Agriculture and forestry | Farmer, lumberjack |
| Exploration and sports | Cave explorer, boxer |

### Gameplay and server systems

<details>
<summary><strong>Accounts and character progression</strong></summary>

- Account registration, login, and persistent player data
- Experience points, levels, and prestige
- Quests, achievements, collectible cards, and hidden objects
- Player statistics and leaderboards

</details>

<details>
<summary><strong>Factions, policing, and crime</strong></summary>

- Manage faction members, buy and manage vehicles, and store materials.
- Tag territory and compete in gang wars and factory wars.
- Go on police duty, use the police computer, and interact with players.
- Manage wanted status, wanted cards, blacklists, and evidence storage.
- Rob banks and warehouses, steal vehicles, and raid material supplies.
- Take part in missions involving cash transports, drug shipments by land and sea, weapons, and black powder.
- Hunt for flags.

</details>

<details>
<summary><strong>Vehicles, travel, and housing</strong></summary>

- Vehicle dealerships, licenses, a management panel, and shared keys
- Tuning, paint colors, a custom speedometer, and in-car radio
- Fuel stations, refueling, garages, and a vehicle collection point
- Airports, caravans, tolls, and teleporters
- Home ownership, property management, furniture, and hotels

</details>

<details>
<summary><strong>Businesses, public services, and social life</strong></summary>

- Company management, trucking services, mechanics, and driving school
- Fire department, rescue team, and reporters
- Restaurants, supermarkets, bars, and Sprunk vending machines
- Ammu-Nation, pet shops, adult shops, and strip clubs
- Library, garden club, and weddings

</details>

<details>
<summary><strong>Inventory, combat, and recreation</strong></summary>

- Inventory management, crafting, weapon boxes, pets, and planting
- Weapon licenses, fighting styles, and custom hitboxes
- Gym, shooting range, Desert Eagle Arena, and Shooter Arena
- Fishing, diving, parachuting, and flights to the moon
- Easter eggs featuring an alligator and Bigfoot

</details>

<details>
<summary><strong>Player interactions and the game world</strong></summary>

- Player identification, interactions, and character animations
- Mobile phones, mailboxes, and boomboxes
- Construction sites, safe zones, and weather
- Hospitals, character death, and AFK status

</details>

<details>
<summary><strong>Interface and onboarding</strong></summary>

- Custom HUD, scoreboard, and player name tags
- On-screen notifications and breaking news
- Introduction, tutorial, help menu, map icon legend, and language settings

</details>

<details>
<summary><strong>Server administration</strong></summary>

- Admin panel and commands
- Player, event, and news management
- Prison system and Superman mode

</details>

## Screenshots

[Watch the gameplay video on YouTube](https://youtu.be/PZLQRtp3rf8)

<p align="center">
  <img src="Screenshots/Screenshot_%203.png" width="48%" alt="Redfield Roleplay Remastered screenshot 3">
  <img src="Screenshots/Screenshot_%204.png" width="48%" alt="Redfield Roleplay Remastered screenshot 4">
  <img src="Screenshots/Screenshot_%205.png" width="48%" alt="Redfield Roleplay Remastered screenshot 5">
  <img src="Screenshots/Screenshot_%206.png" width="48%" alt="Redfield Roleplay Remastered screenshot 6">
</p>

<details>
<summary><strong>Screenshots 7–24</strong></summary>

<p align="center">
  <img src="Screenshots/Screenshot_%207.png" width="48%" alt="Redfield Roleplay Remastered screenshot 7">
  <img src="Screenshots/Screenshot_%208.png" width="48%" alt="Redfield Roleplay Remastered screenshot 8">
  <img src="Screenshots/Screenshot_%209.png" width="48%" alt="Redfield Roleplay Remastered screenshot 9">
  <img src="Screenshots/Screenshot_%2010.png" width="48%" alt="Redfield Roleplay Remastered screenshot 10">
  <img src="Screenshots/Screenshot_%2011.png" width="48%" alt="Redfield Roleplay Remastered screenshot 11">
  <img src="Screenshots/Screenshot_%2012.png" width="48%" alt="Redfield Roleplay Remastered screenshot 12">
  <img src="Screenshots/Screenshot_%2013.png" width="48%" alt="Redfield Roleplay Remastered screenshot 13">
  <img src="Screenshots/Screenshot_%2014.png" width="48%" alt="Redfield Roleplay Remastered screenshot 14">
  <img src="Screenshots/Screenshot_%2015.png" width="48%" alt="Redfield Roleplay Remastered screenshot 15">
  <img src="Screenshots/Screenshot_%2016.png" width="48%" alt="Redfield Roleplay Remastered screenshot 16">
  <img src="Screenshots/Screenshot_%2017.png" width="48%" alt="Redfield Roleplay Remastered screenshot 17">
  <img src="Screenshots/Screenshot_%2018.png" width="48%" alt="Redfield Roleplay Remastered screenshot 18">
  <img src="Screenshots/Screenshot_%2019.png" width="48%" alt="Redfield Roleplay Remastered screenshot 19">
  <img src="Screenshots/Screenshot_%2020.png" width="48%" alt="Redfield Roleplay Remastered screenshot 20">
  <img src="Screenshots/Screenshot_%2021.png" width="48%" alt="Redfield Roleplay Remastered screenshot 21">
  <img src="Screenshots/Screenshot_%2022.png" width="48%" alt="Redfield Roleplay Remastered screenshot 22">
  <img src="Screenshots/Screenshot_%2023.png" width="48%" alt="Redfield Roleplay Remastered screenshot 23">
  <img src="Screenshots/Screenshot_%2024.png" width="48%" alt="Redfield Roleplay Remastered screenshot 24">
</p>

</details>

<details>
<summary><strong>Screenshots 25–42</strong></summary>

<p align="center">
  <img src="Screenshots/Screenshot_%2025.png" width="48%" alt="Redfield Roleplay Remastered screenshot 25">
  <img src="Screenshots/Screenshot_%2026.png" width="48%" alt="Redfield Roleplay Remastered screenshot 26">
  <img src="Screenshots/Screenshot_%2027.png" width="48%" alt="Redfield Roleplay Remastered screenshot 27">
  <img src="Screenshots/Screenshot_%2028.png" width="48%" alt="Redfield Roleplay Remastered screenshot 28">
  <img src="Screenshots/Screenshot_%2029.png" width="48%" alt="Redfield Roleplay Remastered screenshot 29">
  <img src="Screenshots/Screenshot_%2030.png" width="48%" alt="Redfield Roleplay Remastered screenshot 30">
  <img src="Screenshots/Screenshot_%2031.png" width="48%" alt="Redfield Roleplay Remastered screenshot 31">
  <img src="Screenshots/Screenshot_%2032.png" width="48%" alt="Redfield Roleplay Remastered screenshot 32">
  <img src="Screenshots/Screenshot_%2033.png" width="48%" alt="Redfield Roleplay Remastered screenshot 33">
  <img src="Screenshots/Screenshot_%2034.png" width="48%" alt="Redfield Roleplay Remastered screenshot 34">
  <img src="Screenshots/Screenshot_%2035.png" width="48%" alt="Redfield Roleplay Remastered screenshot 35">
  <img src="Screenshots/Screenshot_%2036.png" width="48%" alt="Redfield Roleplay Remastered screenshot 36">
  <img src="Screenshots/Screenshot_%2037.png" width="48%" alt="Redfield Roleplay Remastered screenshot 37">
  <img src="Screenshots/Screenshot_%2038.png" width="48%" alt="Redfield Roleplay Remastered screenshot 38">
  <img src="Screenshots/Screenshot_%2039.png" width="48%" alt="Redfield Roleplay Remastered screenshot 39">
  <img src="Screenshots/Screenshot_%2040.png" width="48%" alt="Redfield Roleplay Remastered screenshot 40">
  <img src="Screenshots/Screenshot_%2041.png" width="48%" alt="Redfield Roleplay Remastered screenshot 41">
  <img src="Screenshots/Screenshot_%2042.png" width="48%" alt="Redfield Roleplay Remastered screenshot 42">
</p>

</details>

<details>
<summary><strong>Screenshots 43–60</strong></summary>

<p align="center">
  <img src="Screenshots/Screenshot_%2043.png" width="48%" alt="Redfield Roleplay Remastered screenshot 43">
  <img src="Screenshots/Screenshot_%2044.png" width="48%" alt="Redfield Roleplay Remastered screenshot 44">
  <img src="Screenshots/Screenshot_%2045.png" width="48%" alt="Redfield Roleplay Remastered screenshot 45">
  <img src="Screenshots/Screenshot_%2046.png" width="48%" alt="Redfield Roleplay Remastered screenshot 46">
  <img src="Screenshots/Screenshot_%2047.png" width="48%" alt="Redfield Roleplay Remastered screenshot 47">
  <img src="Screenshots/Screenshot_%2048.png" width="48%" alt="Redfield Roleplay Remastered screenshot 48">
  <img src="Screenshots/Screenshot_%2049.png" width="48%" alt="Redfield Roleplay Remastered screenshot 49">
  <img src="Screenshots/Screenshot_%2050.png" width="48%" alt="Redfield Roleplay Remastered screenshot 50">
  <img src="Screenshots/Screenshot_%2051.png" width="48%" alt="Redfield Roleplay Remastered screenshot 51">
  <img src="Screenshots/Screenshot_%2052.png" width="48%" alt="Redfield Roleplay Remastered screenshot 52">
  <img src="Screenshots/Screenshot_%2053.png" width="48%" alt="Redfield Roleplay Remastered screenshot 53">
  <img src="Screenshots/Screenshot_%2054.png" width="48%" alt="Redfield Roleplay Remastered screenshot 54">
  <img src="Screenshots/Screenshot_%2055.png" width="48%" alt="Redfield Roleplay Remastered screenshot 55">
  <img src="Screenshots/Screenshot_%2056.png" width="48%" alt="Redfield Roleplay Remastered screenshot 56">
  <img src="Screenshots/Screenshot_%2057.png" width="48%" alt="Redfield Roleplay Remastered screenshot 57">
  <img src="Screenshots/Screenshot_%2058.png" width="48%" alt="Redfield Roleplay Remastered screenshot 58">
  <img src="Screenshots/Screenshot_%2059.png" width="48%" alt="Redfield Roleplay Remastered screenshot 59">
  <img src="Screenshots/Screenshot_%2060.png" width="48%" alt="Redfield Roleplay Remastered screenshot 60">
</p>

</details>

## Project statistics

| Metric | Count |
| --- | ---: |
| Lua files | 293 |
| Other files | 325 |
| Functions | 1,734 |
| Lines | 29,357 |
| Characters | 1,250,938 |
| Comment lines | 1,548 |
| Comment characters | 38,228 |

[Back to top](#redfield-roleplay-remastered)
