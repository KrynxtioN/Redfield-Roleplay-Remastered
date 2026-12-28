<a name="top"></a>

<div align="center">

# 🌴 Redfield Roleplay Remastered

**A roleplay gamemode for Multi Theft Auto: San Andreas**

[🎬 Watch gameplay](https://youtu.be/PZLQRtp3rf8)　·　[✨ Features](#gameplay)　·　[📸 Screenshots](#gallery)　·　[⚙️ Installation](#setup)

</div>

## 🌇 Welcome back to San Andreas

Your first paycheck might come from delivering pizzas. A few shifts later, you’re picking out a paint job for your first car and handing a friend the spare key.

Where the night takes you is up to you. Go on patrol, get a crew together for a bank job, or grab a fishing rod and head for the coast.

> 🐾 **One more thing.** If you’re heading into the woods, keep an eye out for Bigfoot.

---

<a name="gameplay"></a>

## ✨ Features

### 🏁 Make a name for yourself

Earn XP, level up, and work toward prestige. Complete quests, unlock achievements, and see how you rank on the leaderboards. Collectible cards and hidden objects give you a reason to explore beyond your usual route.

Your account saves your progress between sessions. Register once and sign in to pick up where you left off.

### 💼 Earn your first paycheck

Choose from **12 jobs**, check your earnings on payday, and trade with other players on the marketplace. Visit a bank or ATM to manage your money, or try your luck in the lottery.

| Field | Jobs |
| --- | --- |
| Transport and delivery | Bus driver, taxi driver, pilot, pizza delivery driver, postal worker |
| Sanitation and recycling | Garbage collector, ocean cleaner, scrapyard worker |
| Agriculture and forestry | Farmer, lumberjack |
| Exploration and sports | Cave explorer, boxer |

### 🚓 Pick a side

**On duty** · Clock in, check the police computer for wanted players, and store evidence. Officers also have access to player interactions, wanted cards, and blacklists.

**With your faction** · Manage members, buy vehicles for the crew, and stock up on materials. Leave your gang’s tag around town and fight for control in gang wars and factory wars.

**On the run** · Rob a bank, raid a warehouse, or steal a vehicle. Other targets include material supplies, cash transports, drug ships, and shipments of drugs, weapons, and black powder.

<details>
<summary><strong>🚗 Vehicles &amp; travel</strong></summary>

Pick a ride at the dealership, tune it, and choose a paint color. Share the keys with a friend, turn up the radio, and keep an eye on the custom speedometer.

Manage vehicles from your dashboard, park them in garages, or pick them up at the collection point. San Andreas also has vehicle licenses, fuel stations, toll roads, airports, caravans, and teleporters.

</details>

<details>
<summary><strong>🏠 Life in San Andreas</strong></summary>

Check into a hotel or buy a house and furnish it room by room. Adopt a pet, grow plants, join the garden club, or plan a wedding.

Meet friends at a bar, grab a bite at a restaurant, or stop by a Sprunk machine. Around town you’ll find supermarkets, a library, pet shops, Ammu-Nation, adult shops, and strip clubs.

</details>

<details>
<summary><strong>🏙️ Businesses &amp; public services</strong></summary>

Run a company, haul freight, or work as a mechanic. Learn to drive at the driving school, join the fire department or rescue team, or cover breaking stories as a reporter.

</details>

<details>
<summary><strong>🎒 Inventory &amp; combat</strong></summary>

Manage your inventory, craft items, and open weapon boxes. Get a weapon license, practice at the shooting range, or try different fighting styles. Combat uses custom hitboxes.

</details>

<details>
<summary><strong>🎣 Take the day off</strong></summary>

Go fishing, dive off the coast, hit the gym, or try parachuting. Hunt for flags or challenge a friend in the Desert Eagle Arena or the Shooter Arena.

Keep an eye out for the alligator. And if you’ve seen every corner of San Andreas, there’s always a flight to the moon. 🚀

</details>

<details>
<summary><strong>🌍 Player interactions &amp; world</strong></summary>

Show your ID, call a friend, check your mailbox, or bring a boombox to the party. Character animations give you more ways to interact with other players.

The game world includes construction sites, safe zones, and a weather system. The gamemode also handles hospital stays, character death, and AFK status.

</details>

<details>
<summary><strong>🖥️ Interface &amp; tutorial</strong></summary>

Start with the introductory tutorial, choose your language, and use the help menu or map legend to find your way around. A custom HUD, scoreboard, player name tags, notifications, and breaking news keep you up to date.

</details>

<details>
<summary><strong>🛡️ Server administration</strong></summary>

Use the admin panel and commands to manage players, run events, and publish news. Staff also have access to the prison system and Superman mode.

</details>

---

<a name="setup"></a>

## ⚙️ Installation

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

---

<a name="gallery"></a>

## 📸 Screenshots

[Watch the gameplay video on YouTube](https://youtu.be/PZLQRtp3rf8)

<p align="center">
  <img src="Screenshots/Screenshot_%201.png" width="48%" alt="Redfield Roleplay Remastered screenshot 1">
  <img src="Screenshots/Screenshot_%202.png" width="48%" alt="Redfield Roleplay Remastered screenshot 2">
  <img src="Screenshots/Screenshot_%203.png" width="48%" alt="Redfield Roleplay Remastered screenshot 3">
  <img src="Screenshots/Screenshot_%204.png" width="48%" alt="Redfield Roleplay Remastered screenshot 4">
  <img src="Screenshots/Screenshot_%205.png" width="48%" alt="Redfield Roleplay Remastered screenshot 5">
  <img src="Screenshots/Screenshot_%206.png" width="48%" alt="Redfield Roleplay Remastered screenshot 6">
</p>

<details>
<summary>📷 <strong>View 54 more screenshots</strong></summary>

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

---

## 📊 Project statistics

| Metric | Count |
| --- | ---: |
| Lua files | 293 |
| Other files | 325 |
| Functions | 1,734 |
| Lines | 29,357 |
| Characters | 1,250,938 |
| Comment lines | 1,548 |
| Comment characters | 38,228 |

<p align="center"><b>🌴 See you in San Andreas.</b></p>

[↑ Back to top](#top)
