# Welcome to the RANews wiki!

Any RANews contributor is welcome to create pages here.

Use this wiki to create drafts for your article or even just as a sandbox to practice markdown.

**Don't worry, you're not messing anything!** :wink:

~meleu


# Markdown Shorthand

RAnews has some custom syntax that can be used within markdown to make it easier to display games, sets, users, and systems. These produce inline HTML to format the the resultant text and images nicely within RANews. The sections below describe the available shorthands, including example syntax as well as the output when RANews is generated.

The general syntax for the shorthand is as follows:
```
{% KEYWORD PARAM_1, PARAM_2, ... %}
```

| Category     | Shorthand   | Description                                                                                                                                                                        | Syntax and Examples                                                                                                                                                                                                                                                                                                                                                                                          |
| :----------- | :---------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Users        | rauser      | Displays the username as a link to the user's page.                                                                                                                                | `{% rauser USERNAME %}`<br><br>`This is a link to the page for {% rauser MrOwnership %}.`<br>![image](https://github.com/user-attachments/assets/8e88b3ce-a481-4553-a303-5008dcdeebf5)                                                                                                                                                                                                                       |
|              | rauserpic   | Displays the username and avatar as a link to the user's page.                                                                                                                     | `{% rauserpic USERNAME %}`<br><br>`This is a link to the page for {% rauserpic MrOwnership %}.`<br>![image](https://github.com/user-attachments/assets/61b78f23-d867-4358-8e59-6fed7ddfaa69)                                                                                                                                                                                                                 |
| Games        | ragame      | Displays the game name as a link to the game's page.                                                                                                                               | `{% ragame GAME_ID, GAME_NAME %}`<br><br>`This is a link to the page for {% ragame 3780, Pokémon XD: Gale of Darkness %}.`<br>![image](https://github.com/user-attachments/assets/f63d624e-17ca-4117-a24a-2d0d024856a6)                                                                                                                                                                                      |
|              | ragamepic   | Displays the game name and icon as a link to the game's page. This will use the 96x96 icon size and is intended to be used by itself on a line or within a table.                  | `{% ragame GAME_ID, GAME_ICON_ID, GAME_NAME %}`<br><br>`\| {% ragamepic 3780, 068144, Pokémon XD: Gale of Darkness %} \|`<br>![image](https://github.com/user-attachments/assets/5e67723c-c0fa-497e-8ee0-43b692c75ea3)                                                                                                                                                                                       |
| Achievements | raach       | Displays the achievements name as a link to the achievement's page.                                                                                                                | `{% raach ACHIEVEMENT_ID, ACHIEVEMENT_NAME %}`<br><br>`This is a link to the page for {% raach 342, Giddy Up! %}.`<br>![image](https://github.com/user-attachments/assets/d981d574-ffe1-4738-8e10-75accc31a4ec)                                                                                                                                                                                              |
|              | raachpic    | Displays the achievements name and badge as a link to the achievement's page. This will use the 64x64 badge size and is intended to be used by itself on a line or within a table. | `{% raachpic ACHIEVEMENT_ID, ACHIEVEMENT_BADGE_ID, ACHIEVEMENT_NAME %}`<br><br>`\| {% raachpic 342, 46580, Giddy Up! %} \|`<br>![image](https://github.com/user-attachments/assets/2766fbb9-2b6b-48e1-b8bf-e46f11fc1584)                                                                                                                                                                                     |
| System       | rasystem    | Displays the system name as a link to the system's page.                                                                                                                           | `{% rasystem SYSTEM_SHORTNAME, [NAME_OVERRIDE] %}`<br>`{% rasystem SYSTEM_ID, [NAME_OVERRIDE] %}`<br><br>`This is a link to the page for {% rasystem 3do %} sets.`<br>`This is a link to the page for {% rasystem 43 %} sets.`<br>`This is a link to the page for {% rasystem 3do, 3DO %} sets.`<br>![image](https://github.com/user-attachments/assets/b8699307-d313-4909-b9f6-f2f396c2bfab)                |
|              | rasystempic | Displays the system name and icon as a link to the system's page.                                                                                                                  | `{% rasystempic SYSTEM_SHORTNAME, [NAME_OVERRIDE] %}`<br>`{% rasystempic SYSTEM_ID, [NAME_OVERRIDE] %}`<br><br>`This is a link to the page for {% rasystempic 3do %} sets.`<br>`This is a link to the page for {% rasystempic 43 %} sets.`<br>`This is a link to the page for {% rasystempic 3do, 3DO %} sets.`<br>![image](https://github.com/user-attachments/assets/1a035dad-6737-4e2f-826c-49068003f3d7) |

### System Info

The table below shows the `SYSTEM_ID` and `SYSTEM_SHORTNAME` that can be used in the shorthand syntax, as well as the default system name and icon that will be displayed.

| SYSTEM_ID | SYSTEM_SHORTNAME | Full System Name            | Icon                                                                                    |
| --------- | ---------------- | --------------------------- | --------------------------------------------------------------------------------------- |
| 0         | joy              |                             | ![joy](https://github.com/user-attachments/assets/9fa88c38-9ee1-4186-abfb-8d77680c89ba) |
| 43        | 3do              | 3DO Interactive Multiplayer | ![3do](https://static.retroachievements.org/assets/images/system/3do.png)               |
| 37        | cpc              | Amstrad CPC                 | ![cpc](https://static.retroachievements.org/assets/images/system/cpc.png)               |
| 38        | a2               | Apple II                    | ![a2](https://static.retroachievements.org/assets/images/system/a2.png)                 |
| 27        | arc              | Arcade                      | ![arc](https://static.retroachievements.org/assets/images/system/arc.png)               |
| 73        | a2001            | Arcadia 2001                | ![a2001](https://static.retroachievements.org/assets/images/system/a2001.png)           |
| 71        | ard              | Arduboy                     | ![ard](https://static.retroachievements.org/assets/images/system/ard.png)               |
| 25        | 2600             | Atari 2600                  | ![2600](https://static.retroachievements.org/assets/images/system/2600.png)             |
| 51        | 7800             | Atari 7800                  | ![7800](https://static.retroachievements.org/assets/images/system/7800.png)             |
| 17        | jag              | Atari Jaguar                | ![jag](https://static.retroachievements.org/assets/images/system/jag.png)               |
| 77        | jcd              | Atari Jaguar CD             | ![jcd](https://static.retroachievements.org/assets/images/system/jcd.png)               |
| 13        | lynx             | Atari Lynx                  | ![lynx](https://static.retroachievements.org/assets/images/system/lynx.png)             |
| 44        | cv               | ColecoVision                | ![cv](https://static.retroachievements.org/assets/images/system/cv.png)                 |
| 40        | dc               | Dreamcast                   | ![dc](https://static.retroachievements.org/assets/images/system/dc.png)                 |
| 75        | elek             | Elektor TV Games Computer   | ![elek](https://static.retroachievements.org/assets/images/system/elek.png)             |
| 57        | chf              | Fairchild Channel F         | ![chf](https://static.retroachievements.org/assets/images/system/chf.png)               |
| 4         | gb               | Game Boy                    | ![gb](https://static.retroachievements.org/assets/images/system/gb.png)                 |
| 5         | gba              | Game Boy Advance            | ![gba](https://static.retroachievements.org/assets/images/system/gba.png)               |
| 6         | gbc              | Game Boy Color              | ![gbc](https://static.retroachievements.org/assets/images/system/gbc.png)               |
| 15        | gg               | Game Gear                   | ![gg](https://static.retroachievements.org/assets/images/system/gg.png)                 |
| 16        | gc               | GameCube                    | ![gc](https://static.retroachievements.org/assets/images/system/gc.png)                 |
| 45        | intv             | Intellivision               | ![intv](https://static.retroachievements.org/assets/images/system/intv.png)             |
| 74        | vc4000           | Interton VC 4000            | ![vc4000](https://static.retroachievements.org/assets/images/system/vc4000.png)         |
| 23        | mo2              | Magnavox Odyssey 2          | ![mo2](https://static.retroachievements.org/assets/images/system/mo2.png)               |
| 11        | sms              | Master System               | ![sms](https://static.retroachievements.org/assets/images/system/sms.png)               |
| 1         | md               | Genesis/Mega Drive          | ![md](https://static.retroachievements.org/assets/images/system/md.png)                 |
| 69        | duck             | Mega Duck                   | ![duck](https://static.retroachievements.org/assets/images/system/duck.png)             |
| 29        | msx              | MSX                         | ![msx](https://static.retroachievements.org/assets/images/system/msx.png)               |
| 2         | n64              | Nintendo 64                 | ![n64](https://static.retroachievements.org/assets/images/system/n64.png)               |
| 56        | ngcd             | Neo Geo CD                  | ![ngcd](https://static.retroachievements.org/assets/images/system/ngcd.png)             |
| 14        | ngp              | Neo Geo Pocket              | ![ngp](https://static.retroachievements.org/assets/images/system/ngp.png)               |
| 7         | nes              | NES/Famicom                 | ![nes](https://static.retroachievements.org/assets/images/system/nes.png)               |
| 18        | ds               | Nintendo DS                 | ![ds](https://static.retroachievements.org/assets/images/system/ds.png)                 |
| 78        | dsi              | Nintendo DSi                | ![dsi](https://static.retroachievements.org/assets/images/system/dsi.png)               |
| 8         | pce              | PC Engine/TurboGrafx-16     | ![pce](https://static.retroachievements.org/assets/images/system/pce.png)               |
| 76        | pccd             | PC Engine CD/TurboGrafx-CD  | ![pccd](https://static.retroachievements.org/assets/images/system/pccd.png)             |
| 47        | 8088             | PC-8000/8800                | ![8088](https://static.retroachievements.org/assets/images/system/8088.png)             |
| 49        | pc-fx            | PC-FX                       | ![pc-fx](https://static.retroachievements.org/assets/images/system/pc-fx.png)           |
| 12        | ps1              | PlayStation                 | ![psx](https://static.retroachievements.org/assets/images/system/ps1.png)               |
| 21        | ps2              | PlayStation 2               | ![ps2](https://static.retroachievements.org/assets/images/system/ps2.png)               |
| 41        | psp              | PlayStation Portable        | ![psp](https://static.retroachievements.org/assets/images/system/psp.png)               |
| 24        | mini             | Pokémon Mini                | ![mini](https://static.retroachievements.org/assets/images/system/mini.png)             |
| 10        | 32x              | Sega 32X                    | ![32x](https://static.retroachievements.org/assets/images/system/32x.png)               |
| 37        | sat              | Sega Saturn                 | ![sat](https://static.retroachievements.org/assets/images/system/sat.png)               |
| 9         | scd              | Sega CD                     | ![scd](https://static.retroachievements.org/assets/images/system/scd.png)               |
| 33        | sg1k             | SG-1000                     | ![sg1k](https://static.retroachievements.org/assets/images/system/sg1k.png)             |
| 3         | snes             | SNES/Super Famicom          | ![snes](https://static.retroachievements.org/assets/images/system/snes.png)             |
| 80        | uze              | Uzebox                      | ![uze](https://static.retroachievements.org/assets/images/system/uze.png)               |
| 46        | vect             | Vectrex                     | ![vect](https://static.retroachievements.org/assets/images/system/vect.png)             |
| 28        | vb               | Virtual Boy                 | ![vb](https://static.retroachievements.org/assets/images/system/vb.png)                 |
| 72        | wasm4            | WASM-4                      | ![wasm4](https://static.retroachievements.org/assets/images/system/wasm4.png)           |
| 63        | wsv              | Watara Supervision          | ![wsv](https://static.retroachievements.org/assets/images/system/wsv.png)               |
| 53        | ws               | WonderSwan                  | ![ws](https://static.retroachievements.org/assets/images/system/ws.png)                 |