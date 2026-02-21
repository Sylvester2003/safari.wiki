# Felhasználói történetek

## Játékos

<details><summary>Új játék indítása</summary>

| 1   | ...⛵...  |                                                                    |
| --- | :-------: | :----------------------------------------------------------------- |
|     |   As a    | Játékos                                                            |
|     | I want to | Új játékot indítani                                                |
|     |           |                                                                    |
| 1   |   GIVEN   | Betöltött alkalmazás                                               |
|     |   WHEN    | Új játék gombra kattintás                                          |
|     |   THEN    | Megjelennek a kiválasztható nehézségi fokozatok                    |
| 2   |   GIVEN   | Az új játék kezdése képernyőn a nehézségi fokozatok                |
|     |   WHEN    | Könnyű nehézségi fokozat gombra kattintás                          |
|     |   THEN    | A játék könnyű nehézségi fokozattal elindul, betöltődik a játéktér |
| 3   |   GIVEN   | Az új játék kezdése képernyőn a nehézségi fokozatok                |
|     |   WHEN    | Normál nehézségi fokozat gombra kattintás                          |
|     |   THEN    | A játék normál nehézségi fokozattal elindul, betöltődik a játéktér |
| 4   |   GIVEN   | Az új játék kezdése képernyőn a nehézségi fokozatok                |
|     |   WHEN    | Nehéz nehézségi fokozat gombra kattintás                           |
|     |   THEN    | A játék nehéz nehézségi fokozattal elindul, betöltődik a játéktér  |

</details>

<details><summary>Safari kezelése</summary>

| 2   | ...⛵...  |                                                           |
| --- | :-------: | --------------------------------------------------------- |
|     |   As a    | Játékos                                                   |
|     | I want to | Vadőrt felvenni                                           |
|     |           |                                                           |
| 1   |   GIVEN   | Új vadőr felvétele gomb aktív                             |
|     |   WHEN    | A játéktéren szabad mezőre kattintás                      |
|     |   THEN    | Megjelenik a játéktéren egy új vadőr a kiválasztott mezőn |
| 2   |   GIVEN   | Új vadőr felvétele gomb aktív                             |
|     |   WHEN    | A játéktéren foglalt mezőre kattintás                     |
|     |   THEN    | A vadőr nem helyeződik le a kiválasztott mezőre           |

| 3   |  ...⛵...  |                                                                                        |
| --- | :-------: | -------------------------------------------------------------------------------------- |
|     |   As a    | Játékos                                                                                |
|     | I want to | Belépődíjat beállítani                                                                 |
|     |  So that  | Növelhessük vagy csökkenthessük a turistákból származó bevételt                        |
|     |           |                                                                                        |
| 1   |   GIVEN   | Belépődíj beállítása menüpont                                                          |
|     |   WHEN    | Természetes szám megadása díjként                                                      |
|     |   THEN    | Frissül a belépődíj és az újonnan érkező turisták a megadott árat fizetik a belépésért |
| 2   |   GIVEN   | Belépődíj beállítása menüpont                                                          |
|     |   WHEN    | Negatív szám megadása díjként                                                          |
|     |   THEN    | A játék nem fogadja el a negatív számot, ezt jelzi a játékosnak                        |

| 4   |  ...⛵...  |                                                   |
| --- | :-------: | ------------------------------------------------- |
|     |   As a    | Játékos                                           |
|     | I want to | Sebességfokozatot beállítani                      |
|     |  So that  | Lassítani vagy gyorsítani lehessen az idő múlását |
|     |           |                                                   |
| 1   |   GIVEN   | Sebességfokozat beállítása menüpont               |
|     |   WHEN    | Az "óra" sebességi fokozat kiválasztása           |
|     |   THEN    | A játékban időegység alatt 1 óra telik el         |
| 2   |   GIVEN   | Sebességfokozat beállítása menüpont               |
|     |   WHEN    | A "nap" sebességi fokozat kiválasztása            |
|     |   THEN    | A játékban időegység alatt 1 nap telik el         |
| 3   |   GIVEN   | Sebességfokozat beállítása menüpont               |
|     |   WHEN    | Az "hét" sebességi fokozat kiválasztása           |
|     |   THEN    | A játékban időegység alatt 1 hét telik el         |

| 5   | ...⛵...  |                                                                      |
| --- |:---------:| -------------------------------------------------------------------- |
|     |   As a    | Játékos                                                              |
|     | I want to | Szafarit kinyitni                                                    |
|     |  So that  | Lehessen a turistákat fogadni                                        |
|     |           |                                                                      |
| 1   |   GIVEN   | Szafari bezárt állapota                                              |
|     |   WHEN    | Szafari kinyitása gombra kattintás                                   |
|     |   THEN    | Kinyílik a szafari, érkeznek a turisták. Út kiépítése nem lehetséges |

| 6   | ...⛵...  |                                                                                                                 |
| --- |:---------:| --------------------------------------------------------------------------------------------------------------- |
|     |   As a    | Játékos                                                                                                         |
|     | I want to | Szafarit bezárni                                                                                                |
|     |  So that  | Lehessen utat építeni                                                                                           |
|     |           |                                                                                                                 |
| 1   |   GIVEN   | Szafari nyitott állapota                                                                                        |
|     |   WHEN    | Szafari bezárása gombra kattintás                                                                               |
|     |   THEN    | Bezáródik a szafari, újabb turisták nem érkeznek, a még bentlévők elhagyják a szafarit. Út kiépítése lehetséges |

</details>

<details><summary>Építkezés, lehelyezés</summary>

| 7   | ...⛵...  |                                                              |
| --- |:---------:| ------------------------------------------------------------ |
|     |   As a    | Játékos                                                      |
|     | I want to | Utat építeni                                                 |
|     |           |                                                              |
| 1   |   GIVEN   | Szafari bezárt állapota és az út építése tevékenység aktív   |
|     |   WHEN    | A játéktéren szabad mezőre kattintás                         |
|     |   THEN    | A kiválasztott mezőre út épül, az út ára levonódik a tőkéből |
| 2   |   GIVEN   | Szafari bezárt állapota és az út építése tevékenység aktív   |
|     |   WHEN    | A játéktéren foglalt mezőre kattintás                        |
|     |   THEN    | A kiválasztott mezőre nem épül út                            |

| 8   | ...⛵...  |                                                             |
| --- |:---------:| ----------------------------------------------------------- |
|     |   As a    | Játékos                                                     |
|     | I want to | Tavat építeni                                               |
|     |           |                                                             |
| 1   |   GIVEN   | Tó építése tevékenység aktív                                |
|     |   WHEN    | A játéktéren szabad mezőre kattintás                        |
|     |   THEN    | A kiválasztott mezőre tó épül, a tó ára levonódik a tőkéből |
| 2   |   GIVEN   | Tó építése tevékenység aktív                                |
|     |   WHEN    | A játéktéren foglalt mezőre kattintás                       |
|     |   THEN    | A kiválasztott mezőre nem épül tó                           |

| 9   | ...⛵...  |                                                                   |
| --- |:---------:| ----------------------------------------------------------------- |
|     |   As a    | Játékos                                                           |
|     | I want to | Folyót építeni                                                    |
|     |           |                                                                   |
| 1   |   GIVEN   | Folyó építése tevékenység aktív                                   |
|     |   WHEN    | A játéktéren szabad mezőre kattintás                              |
|     |   THEN    | A kiválasztott mezőre folyó épül, a folyó ára levonódik a tőkéből |
| 2   |   GIVEN   | Folyó építése tevékenység aktív                                   |
|     |   WHEN    | A játéktéren foglalt mezőre kattintás                             |
|     |   THEN    | A kiválasztott mezőre nem épül folyó                              |

| 10  | ...⛵...  |                                                                 |
| --- |:---------:| --------------------------------------------------------------- |
|     |   As a    | Játékos                                                         |
|     | I want to | Dombot építeni                                                  |
|     |           |                                                                 |
| 1   |   GIVEN   | Domb építése tevékenység aktív                                  |
|     |   WHEN    | A játéktéren szabad mezőre kattintás                            |
|     |   THEN    | A kiválasztott mezőre domb épül, a domb ára levonódik a tőkéből |
| 2   |   GIVEN   | Domb építése tevékenység aktív                                  |
|     |   WHEN    | A játéktéren foglalt mezőre kattintás                           |
|     |   THEN    | A kiválasztott mezőre nem épül domb                             |

| 11  | ...⛵...  |                                                                                            |
| --- |:---------:| ------------------------------------------------------------------------------------------ |
|     |   As a    | Játékos                                                                                    |
|     | I want to | Növényt lehelyezni                                                                         |
|     |           |                                                                                            |
| 1   |   GIVEN   | Növény lehelyezése tevékenység aktív valamely konkrét növénytípusra                        |
|     |   WHEN    | A játéktéren szabad mezőre kattintás                                                       |
|     |   THEN    | A kiválasztott növény lehelyeződik a kiválasztott mezőre, a növény ára levonódik a tőkéből |
| 2   |   GIVEN   | Növény lehelyezése tevékenység aktív valamely konkrét növénytípusra                        |
|     |   WHEN    | A játéktéren foglalt mezőre kattintás                                                      |
|     |   THEN    | A kiválasztott mezőre nem települ növény                                                   |

| 12  | ...⛵...  |                                                                                           |
| --- |:---------:| ----------------------------------------------------------------------------------------- |
|     |   As a    | Játékos                                                                                   |
|     | I want to | Állatot lehelyezni                                                                        |
|     |           |                                                                                           |
| 1   |   GIVEN   | Állat lehelyezése tevékenység aktív valamely konkrét fajra                                |
|     |   WHEN    | A játéktéren szabad mezőre kattintás                                                      |
|     |   THEN    | A kiválasztott állat lehelyeződik a kiválasztott mezőre, az állat ára levonódik a tőkéből |
| 2   |   GIVEN   | Állat lehelyezése tevékenység aktív valamely konkrét fajra                                |
|     |   WHEN    | A játéktéren foglalt mezőre kattintás                                                     |
|     |   THEN    | A kiválasztott mezőre nem helyeződik le állat                                             |

</details>

<details><summary>Vásárlás</summary>

| 13  |  ...⛵...  |                                                                                   |
| --- | :-------: | --------------------------------------------------------------------------------- |
|     |   As a    | Játékos                                                                           |
|     | I want to | Helymeghatározó chipet vásárolni                                                  |
|     |  So that  | Éjszaka is lehessen látni az állatokat                                            |
|     |           |                                                                                   |
| 1   |   GIVEN   | A játéktéren >0 állat és helymeghatározó chip vásárlása tevékenység aktív         |
|     |   WHEN    | A játéktéren valamely állatra kattintás, amin még nincs chip                      |
|     |   THEN    | A helymeghatározó chip felszerelésre kerül az állatra, az ára levonódik a tőkéből |
| 2   |   GIVEN   | A játéktéren >0 állat és helymeghatározó chip vásárlása tevékenység aktív         |
|     |   WHEN    | A játéktéren valamely állatra kattintás, amin már van chip                        |
|     |   THEN    | Újabb helymeghatározó chip nem kerül felszerelésre az állatra                     |
| 3   |   GIVEN   | Helymeghatározó chip vásárlása tevékenység aktív                                  |
|     |   WHEN    | A játéktéren valamely mezőre, objektumra kattintás                                |
|     |   THEN    | Nem történik chip felszerelése sehova, a tőke változatlan marad                   |

| 14  |  ...⛵...  |                                                                                                     |
| --- | :-------: | --------------------------------------------------------------------------------------------------- |
|     |   As a    | Játékos                                                                                             |
|     | I want to | Dzsippet vásárolni                                                                                  |
|     |  So that  | A turisták körbenézhessenek a szafariban                                                            |
|     |           |                                                                                                     |
| 1   |   GIVEN   | A játéktér                                                                                          |
|     |   WHEN    | Dzsipp vásárlása gombra kattintás                                                                   |
|     |   THEN    | A dzsipp ára levonódik a tőkéből, majd a turisták a szafari megítélése alapján érkeznek a szafariba |

</details>

<details><summary>Eladás</summary>

| 15  |  ...⛵...  |                                                                     |
| --- | :-------: | ------------------------------------------------------------------- |
|     |   As a    | Játékos                                                             |
|     | I want to | Állatot eladni                                                      |
|     |  So that  | Növelhessük a tőkét                                                 |
|     |           |                                                                     |
| 1   |   GIVEN   | A játéktéren >0 állat és állat eladása tevékenység aktív            |
|     |   WHEN    | A játéktéren egy tetszőleges állatra kattintás                      |
|     |   THEN    | Az állat eltűnik a játéktérről és az érte kapott árral megnő a tőke |

</details>

<details><summary>Vadászás</summary>

| 16  |  ...⛵...  |                                                                                       |
| --- | :-------: | ------------------------------------------------------------------------------------- |
|     |   As a    | Játékos                                                                               |
|     | I want to | Ragadozót lelőni                                                                      |
|     |  So that  | Növelhessük a tőkét                                                                   |
|     |           |                                                                                       |
| 1   |   GIVEN   | A játéktéren >0 vadőr                                                                 |
|     |   WHEN    | Egy vadőrre kattintás                                                                 |
|     |   THEN    | A vadőr kiválasztásra kerül                                                           |
| 2   |   GIVEN   | A játéktéren van kiválasztott vadőr és >0 ragadozó állat                              |
|     |   WHEN    | Egy ragadozó állatra kattintás                                                        |
|     |   THEN    | A ragadozó állat kiválasztásra kerül és a vadőr elindul az irányába                   |
| 3   |   GIVEN   | A játéktéren van kiválasztott vadőr és kiválasztott ragadozó állat                    |
|     |   WHEN    | A kiválasztott vadőr látóterébe kerül a kiválasztott ragadozó állat                   |
|     |   THEN    | A ragadozó állat lelövésre kerül, az állat eltűnik, az érte kapott árral megnő a tőke |
| 4   |   GIVEN   | A játéktéren van kiválasztott vadőr                                                   |
|     |   WHEN    | A kiválasztott vadőrre kattintás                                                      |
|     |   THEN    | A vadőr kiválasztása megszűnik                                                        |
| 5   |   GIVEN   | A játéktéren van kiválasztott vadőr                                                   |
|     |   WHEN    | A játéktéren valamely mezőre, objektumra kattintás                                    |
|     |   THEN    | A vadőr nem indul el a kiválasztott mező, objektum irányába                           |

| 17  |  ...⛵...  |                                                                 |
| --- | :-------: | --------------------------------------------------------------- |
|     |   As a    | Játékos                                                         |
|     | I want to | Orvvadászt lelőni                                               |
|     |  So that  | Növelhessük a tőkét                                             |
|     |           |                                                                 |
| 1   |   GIVEN   | A játéktéren >0 vadőr                                           |
|     |   WHEN    | Egy vadőrre kattintás                                           |
|     |   THEN    | A vadőr kiválasztásra kerül                                     |
| 2   |   GIVEN   | A játéktéren >0 orvvadász                                       |
|     |   WHEN    | Vadőr vagy turista kerül az orvvadász közelébe                  |
|     |   THEN    | Az orvvadász felfedésre kerül                                   |
| 3   |   GIVEN   | A játéktéren van kiválasztott vadőr és >0 felfedett orvvadász   |
|     |   WHEN    | Egy felfedett orvvadászra kattintás                             |
|     |   THEN    | Az orvvadász kiválasztásra kerül és a vadőr elindul az irányába |
| 4   |   GIVEN   | A játéktéren van kiválasztott vadőr és kiválasztott orvvadász   |
|     |   WHEN    | A kiválasztott vadőr látóterébe kerül a kiválasztott orvvadász  |
|     |   THEN    | A vadőr lő az orvvadász irányába                                |
| 5   |   GIVEN   | A vadőr lövése az orvvadász irányába                            |
|     |   WHEN    | Az orvvadászt elérte a lövedék                                  |
|     |   THEN    | Az orvvadász meghal, eltűnik, az érte kapott árral megnő a tőke |
| 6   |   GIVEN   | A játéktéren van kiválasztott vadőr                             |
|     |   WHEN    | A kiválasztott vadőrre kattintás                                |
|     |   THEN    | A vadőr kiválasztása megszűnik                                  |
| 7   |   GIVEN   | A játéktéren van kiválasztott vadőr                             |
|     |   WHEN    | A játéktéren valamely mezőre, objektumra kattintás              |
|     |   THEN    | A vadőr nem indul el a kiválasztott mező, objektum irányába     |

</details>

## Egyéb aktorok

<details><summary>Állat</summary>

| 18  |  ...⛵...  |                                                     |
| --- | :-------: | --------------------------------------------------- |
|     |   As a    | Növényevő állat                                     |
|     | I want to | Életben maradni                                     |
|     |           |                                                     |
| 1   |   GIVEN   | >0 növényevő állat a játéktéren                     |
|     |   WHEN    | Az állat megéhezik                                  |
|     |   THEN    | Elindul egy ismert területre, ahol növényt tud enni |
| 2   |   GIVEN   | >0 növényevő állat a játéktéren                     |
|     |   WHEN    | Az állat megszomjazik                               |
|     |   THEN    | Elindul egy ismert területre, ahol vizet tud inni   |

| 19  |  ...⛵...  |                                                               |
| --- | :-------: | ------------------------------------------------------------- |
|     |   As a    | Ragadozó állat                                                |
|     | I want to | Életben maradni                                               |
|     |           |                                                               |
| 1   |   GIVEN   | >0 ragadozó állat a játéktéren                                |
|     |   WHEN    | Az állat megéhezik                                            |
|     |   THEN    | Elindul egy ismert területre, ahol növényevő állatot tud enni |
| 2   |   GIVEN   | >0 ragadozó állat a játéktéren                                |
|     |   WHEN    | Az állat megszomjazik                                         |
|     |   THEN    | Elindul egy ismert területre, ahol vizet tud inni             |

| 20  |  ...⛵...  |                           |
| --- | :-------: | ------------------------- |
|     |   As a    | Állat                     |
|     | I want to | Heverészni                |
|     |           |                           |
| 1   |   GIVEN   | >0 állat a játéktéren     |
|     |   WHEN    | Jóllakott állapotba kerül |
|     |   THEN    | Órákig heverészik         |

| 21  |  ...⛵...  |                                                              |
| --- | :-------: | ------------------------------------------------------------ |
|     |   As a    | Állat                                                        |
|     | I want to | Vándorolni                                                   |
|     |           |                                                              |
| 1   |   GIVEN   | >0 jóllakott állat a játéktéren                              |
|     |   WHEN    | Befejezte a heverészést                                      |
|     |   THEN    | Elindul a játéktéren egy véletlenszerűen kiválasztott helyre |

| 22  |  ...⛵...  |                                             |
| --- | :-------: | ------------------------------------------- |
|     |   As a    | Állat                                       |
|     | I want to | Szaporodni                                  |
|     |           |                                             |
| 1   |   GIVEN   | >0 felnőtt egyedet tartalmazó állat csoport |
|     |   WHEN    | 2 felnőtt egyed közel kerül egymáshoz       |
|     |   THEN    | Egy újabb állat jelenik meg a játéktéren    |

</details>

<details><summary>Orvvadász</summary>

| 23  |  ...⛵...  |                                                       |
| --- | :-------: | ----------------------------------------------------- |
|     |   As a    | Orvvadász                                             |
|     | I want to | Állatot lelőni vagy foglyul ejteni                    |
|     |           |                                                       |
| 1   |   GIVEN   | >0 orvvadász a játéktéren                             |
|     |   WHEN    | A közelébe kerül egy állat                            |
|     |   THEN    | Vagy lelövi vagy foglyul ejti és kiviszi a szafariból |

| 24  |  ...⛵...  |                                                                                     |
| --- | :-------: | ----------------------------------------------------------------------------------- |
|     |   As a    | Orvvadász                                                                           |
|     | I want to | Vadőrt lelőni                                                                       |
|     |           |                                                                                     |
| 1   |   GIVEN   | >0 orvvadász, >0 vadőr a játéktéren és a vadőrnek van beállítva lelövendő orvvadász |
|     |   WHEN    | Az orvvadász közelébe kerül az őt üldöző vadőr                                      |
|     |   THEN    | Az orvvadász megkísérli lelőni a vadőrt                                             |

</details>

<details><summary>Vadőr</summary>

| 25  |  ...⛵...  |                                         |
| --- | :-------: | --------------------------------------- |
|     |   As a    | Vadőr                                   |
|     | I want to | Orvvadászt lelőni                       |
|     |           |                                         |
| 1   |   GIVEN   | >0 orvvadász és >0 vadőr a játéktéren   |
|     |   WHEN    | A vadőr közelébe kerül egy orvvadász    |
|     |   THEN    | A vadőr megkísérli lelőni az orvvadászt |

</details>

<details><summary>Turista</summary>

| 26  |  ...⛵...  |                                                                     |
| --- | :-------: | ------------------------------------------------------------------- |
|     |   As a    | Turista                                                             |
|     | I want to | Jól szórakozni a szafariban                                         |
|     |           |                                                                     |
| 1   |   GIVEN   | >0 dzsipp a szafariban és >0 várakozó turista                       |
|     |   WHEN    | Van 4 várakozó turista                                              |
|     |   THEN    | 4 turista elindul a dzsippel a szafariban egy tetszőleges útvonalon |
| 2   |   GIVEN   | Van turistacsoport a szafariban                                     |
|     |   WHEN    | A közelükbe kerül egy állat, amit még nem láttak útjuk során        |
|     |   THEN    | Elégedettek lesznek                                                 |

</details>