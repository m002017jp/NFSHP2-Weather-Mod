# NFSHP2 Weather Mod

**Night, thunderstorms, blizzards, sandstorms and fog — by day or in the dark** in *Need for Speed: Hot Pursuit 2* (PC). Pick the weather before every Quick Race, or as the host of a multiplayer race.

> **Early access (v0.9.6.1):** not bug free — feedback and bug reports are welcome.

[English](#english) ・ [日本語](#日本語) ・ [繁體中文](#繁體中文)

![Thunderstorm: falling rain, drops on the screen and a wet road that mirrors the tail lights](images/thunderstorm.jpg)

| | |
|---|---|
| <img src="images/night-thunderstorm.jpg" alt="Night Thunderstorm: the headlights light the falling rain on a dark coast road" width="420"><br>Night Thunderstorm | <img src="images/night-blizzard.jpg" alt="Night Blizzard: snow flakes shine in the headlights beside a snowy rock face" width="420"><br>Night Blizzard |
| <img src="images/night-fog.jpg" alt="Night Fog: the headlights glow in thick fog on a city road" width="420"><br>Night Fog | <img src="images/night-sandstorm.jpg" alt="Night Sandstorm: tan dust and flying sand in the headlights" width="420"><br>Night Sandstorm |
| <img src="images/night.jpg" alt="Night: headlights of six cars light up a dark road" width="420"><br>Night | <img src="images/blizzard.jpg" alt="Blizzard: snow-covered road and falling snow at a bridge" width="420"><br>Blizzard |
| <img src="images/sandstorm.jpg" alt="Sandstorm: cars driving into tan dust" width="420"><br>Sandstorm | <img src="images/fog.jpg" alt="Fog: cars and headlights fade into thick gray fog" width="420"><br>Fog |

![Track Select screen with the Weather row below Laps](images/track-select.png)<br>
*The Weather row in Track Select, below Laps*

## ⬇️ [Download the latest release](https://github.com/m002017jp/NFSHP2-Weather-Mod/releases/latest)

Pick **ONE** of three packages. They contain the same `weather.dll`; only the mod host differs. Do not mix their files.

| Package | Mod host | For |
|---|---|---|
| **Standard** | `d3d8.dll`, Windows' own Direct3D 8 | most players |
| **DXVK** | `d3d8.dll` + DXVK 3.1.1 (Vulkan, included) | PCs that need DXVK to run the game. Needs Vulkan 1.3. Does not work with an ASI loader installed as `dinput.dll` |
| **ASI** | `scripts\NFSHP2-host.asi` for the Ultimate ASI Loader | players who use ASI mods (hp2wsfix, HD Reflections) or keep DXVK / d3d8to9 in the `d3d8.dll` slot |

Also using the **[Car Slots mod](https://github.com/m002017jp/NFSHP2-CarSlots-Mod)**? Take the package with the same name: either mod host runs both mods. Copy the Weather package last: it has mod host 0.9.5.0, the current versions of Car Slots, [Track Slots](https://github.com/m002017jp/NFSHP2-TrackSlots-Mod), PS2 Physics and PS2 AI still have 0.9.4.0. If you install one of them later, copy the Weather mod host again.
Not sure which package a file is from? Right-click the mod host (`d3d8.dll` or `NFSHP2-host.asi`) → Properties → Details → Product version.

---

## English

### What it does
Adds a **Weather** row to **Quick Race → Track Select**, below Laps (Single Race, Lap Knockout, Tournament, Be the Cop and Free Run), with ten choices. In Tournament every race of the series can have its own weather.

| Weather | |
|---|---|
| Default | the original game, untouched |
| Night | a dark night: headlights, tail lights and police lights really light up the road and the scenery; two-lamp headlights (a long beam and a short, wide near beam); cars cast shadows in each other's headlights; glowing lamps, a dark cold sky, a glowing HUD |
| Thunderstorm | a dim, foggy day with rain, lightning and thunder, rain sheets blowing past, splashes, spray from the wheels, wet roads with reflections, and less grip |
| Blizzard | a whiteout: snow-covered track, falling snow and squalls, white fog, howling wind, snow spray, slippery roads |
| Sandstorm | a dim tan day, gusting sand and dust clouds, sand blowing across the road, wind sound, sand-covered paved roads with less grip |
| Fog | a still gray day with thick fog, drifting fog banks and light beams from every headlight, tail light and police light |
| **Night Thunderstorm, Night Blizzard, Night Fog, Night Sandstorm** | the same weathers in the dark: the lamps of the cars light the rain, the snow, the fog and the sand |

- **The world has lights of its own at night** (on the original game's tracks): the street lamps that stand beside the roads, the overhead route signs, tunnel lamps, lit windows and wall lamps on the buildings, and soft lights on landmarks, palms, cabins and boats. One tower and the cable-stayed bridge in the Tropics slowly change color. Each group can be switched off.
- **Lightning bolts** in the sky and heavy, echoing thunder in a thunderstorm.
- **Reflective road studs** on the painted lane lines at night, amber on yellow lines and white on white ones. They have no light of their own: they shine only where your headlights hit them and send the light back to you. The mod finds the lines in the track files, so most converted tracks have them too.
- **Road signs** reflect your headlights at night (on the original game's tracks).
- Rain drops and snow flakes land on the screen; both can be switched off.
- Under a roof (tunnels, bridges) no rain, snow or sand falls.
- In a thunderstorm, blizzard or sandstorm every car, AI included, has less grip; how much less depends on the surface (paved road, cobbles and metal, gravel, dirt, grass…). Rivals and police take bends slower and brake earlier to match.
- **Multiplayer:** the host picks the weather in Configure Server (Weather row), and every player races in it with the host's road grip settings. Every player needs this mod, 0.9.4.0 or newer. Your own ini is not changed: your settings come back when you leave.
- **Dedicated server** (`nfshp2.exe -server`): with 0.9.4.1 or newer installed on the server, type `/server weather snow` in its window (`/server weather` lists the names; `/reset` starts the race again with the new weather, otherwise it comes with the next race). `ServerWeather` in the ini is the weather it starts with. Tested on Windows only.
- No game file is changed: everything happens in memory, at the Direct3D 8 layer, while the game runs.

### Requirements
- *Need for Speed: Hot Pursuit 2*, PC, **`nfshp2.exe` v2.42 No-CD fixed ONLY** (the regular exe, no LAA patch needed). On any other version the mod stays off.
- Running many or large mods together? [NFSHP2 LAA Patcher](https://github.com/m002017jp/NFSHP2-LAA-Patcher) gives the game 4 GB instead of 2 GB; this mod also runs on the patched exe.
- Windows 10 / 11.
- The weathers draw a lot more than the original game, so the frame rate is lower.
- Some AMD Radeon drivers have trouble with DirectX 8 games; the mod cannot fix that.

### Install
1. Close the game and open the folder with `nfshp2.exe`.
2. **Standard / DXVK:** rename another wrapper's `d3d8.dll` (dgVoodoo, DXVK…) to `d3d8.dll.bak` — the Car Slots, Kintoun or Weather 0.9.0.0 `d3d8.dll` can simply be replaced. Copy `d3d8.dll` and the `Mod` folder from the zip.
   **ASI:** delete a `d3d8.dll` that is a mod host (Weather / Car Slots Standard or DXVK, Weather v0.9.0.0, Kintoun); keep one from hp2wsfix, DXVK or dgVoodoo. Copy `scripts` and `Mod`. No ASI loader yet? Also copy `ASI Loader\dinput.dll` next to `nfshp2.exe`.
3. Start the game: Quick Race → pick a weather in the Weather row of Track Select, below Laps → start the race. If there is no such row, the mod is not loaded.

**Updating from any earlier version:** replace all files with the ones in the zip (from 0.9.0.0 to the ASI package, also delete the old `d3d8.dll`). You can keep your own `NFSHP2-weather.ini`: settings it does not have use their defaults.

The full guide (uninstalling, the ChainD3D8 setting for other wrappers, every file in the zip) is `readme.txt` in each zip.

### Settings — `Mod\weather\NFSHP2-weather.ini`
Every setting is explained in English, Japanese and Chinese. You can edit the file while the game is running; changes apply in about 2 seconds. Keep it saved as UTF-8 (Notepad does this by default).

| Setting | Default | |
|---|---|---|
| `Weather` | auto | auto = follow the menu; `night`, `storm`, `snow`, `sand`, `fog`, `nightstorm`, `nightsnow`, `nightfog` or `nightsand` forces that weather everywhere |
| `ServerWeather` | default | the weather a dedicated server starts with, same names as `Weather` |
| `LensDrops` / `LensSnow` | 1 / 1 | 0 = no rain drops / no snow flakes on the screen |
| `RoadStuds` | 1.0 | brightness of the reflective road studs, 0 = none |
| `RoadStudAngle` / `RoadStudSpacing` | 2.0 / 24 | a larger angle makes the studs easier to see; meters between two studs (from the next race) |
| `SignReflect` | 1.5 | how strongly road signs shine at night, 0 = off |
| `NightLights` | 1 | 0 = all lights of the scenery off, as in a power cut: only the cars light the road. The next three rows are its parts |
| `StreetLights` / `SignLights` / `TunnelLights` | 1.0 | brightness of the street lamps, the overhead route signs and the tunnel lamps at night, 0 = off |
| `WindowLights` / `WindowsLit` / `FacadeLights` | 1.0 / 0.35 / 1.0 | lit windows, the share of rooms that are lit, and the lamps that shine up the walls |
| `LandmarkLights` / `LightShow` / `ObstructionLights` | 1.0 / 1 / 1.0 | lights on landmarks, plants, cabins and boats; 1 = the color change; red warning lights on tall roofs |
| `LightningBolts` | 1.0 | lightning bolts in the sky, 0 = off |
| `ThunderSound` / `ThunderBass` | 1.0 / 1.0 | volume of the thunder and how deep it is |
| `MaxCars` / `MaxLights` | 16 / 48 | how many cars near you light up the road; 24 / 64 suits the Car Slots mod and costs frame rate |
| `HeadlightNear` | 1 | 0 = no near beam (long beam only) |
| `ShadowDarkness` | 0.4 | how dark the shadows of the long beam and the other lights are |
| `HeadlightNearShadowDarkness` | 0.4 | how dark the near beam's shadows are |
| `RainDrops` / `SnowGrains` / `SandGrains` | 2400 / 2500 / 3600 | lower them if Thunderstorm, Blizzard or Sandstorm gets slow |
| `WetGrip*` / `SnowGrip*` / `SandGrip*` | see the ini | road grip in Thunderstorm / Blizzard / Sandstorm, one "static, sliding" pair per surface group (`Paved`, `Hard`, `Gravel`, `Dirt`, `Grass`, `Wet`, `Ice`); 1.00 = the original grip. In multiplayer the host's values are used |
| `SlipperySlowdown` | 1.0 | how much rivals and police slow down for bends on a slippery road: 0.5 = half, 0 = they drive as on a dry road |
| `Enabled` | 1 | 0 = the mod off |

### Known issues
- Early access: some objects may be lit or unlit when they should not be, some may flicker, and some effects may look odd on some tracks.
- The Weather row is in Quick Race and in the multiplayer Configure Server only. Championship and Hot Pursuit events keep the original weather. Outside Tournament it is one setting for all kinds of Quick Race.
- Road studs need painted lane lines: a road without them has none, and on a few converted tracks the mod does not find the lines. Now and then a curb or a guard rail is taken for a line. The street lamps, windows, landmark and other night lights work, and road signs shine, only on the original game's tracks with the original textures.
- With the game's anti-aliasing on, the rain drops on the screen are off.
- Thunderstorm and Blizzard cost the most frame rate: lower `RainDrops` / `SnowGrains` / `SandGrains`.
- In Fog the shadow under each car is not fogged.
- Very large hp2wsfix `[MEMORY]` values leave too little memory for the mod; `memRender=512`, `memCars=128` (instead of 768 and 512) were reported to work. With `Log=1` the log shows how much address space is left after each race has loaded.
- DXVK package: in windowed mode Alt-Tab once paused the game for about 2 s. With an ASI loader installed as `dinput.dll` (for example for HD Reflections) the game closes ("Failed to get D3D9 Bridge"): use the ASI package and put DXVK's `d3d8.dll` and `d3d9.dll` in the game folder instead.
- Kintoun mod: use the Standard package and one mod at a time (with both on, the cars stay cars).
- hp2wsfix itself is untested by me (the ASI loader and its d3d8to9 are tested).
- Multiplayer: lightning and gusts are not shared, each PC has its own. A player without this mod, or with a version before 0.9.4.0, may not get the same weather or grip as the others.

### Bug reports
Open an [Issue](https://github.com/m002017jp/NFSHP2-Weather-Mod/issues): say which package, which weather and which track, with a screenshot if it is a visual problem.
Nothing is written to your disk while you play. If the game **crashed with an error window**, the log has been saved: attach `Mod\NFSHP2-mods.log` (ASI: `scripts\NFSHP2-mods.log`; if the game folder is not writable, `%TEMP%\NFSHP2-mods.log`). For **anything else**, set `Log=1` in `Mod\NFSHP2-host.ini`, start the game, make it happen again and attach the log; set it back to 0 afterwards.

---

## 日本語

*Need for Speed: Hot Pursuit 2*（PC 版）に **夜・雷雨・吹雪・砂嵐・霧**、そして**夜の雷雨・吹雪・霧・砂嵐**を加える MOD です。クイックレースのたびに、またはマルチプレイのホストとして天気を選べます。**早期アクセス版です。** 感想・不具合報告を歓迎します。

- **Quick Race → Track Select**（Laps の下）に「Weather」の行が増え、Default / Night / Thunderstorm / Blizzard / Sandstorm / Fog / Night Thunderstorm / Night Blizzard / Night Fog / Night Sandstorm から選べます。Tournament ではレースごとに選べます。
- Night：ヘッドライト・テールライト・警光灯が路面や景色を本当に照らし（ヘッドライトは遠距離ライトと短く幅の広い近距離ライトの 2 灯式）、車は他の車のヘッドライトで影を落とします。
- 夜は**車線の道路鋲（反射式）と道路標識**がヘッドライトを反射します。道路鋲は自分では光らず、ライトが当たって光が返ってくるときだけ光ります。変換コースの多くでも使えます（標識は元のゲームのコースのみ）。
- **夜の街の明かり**（元のゲームのコースのみ）**：** 道路脇にもともとある街路灯、門型の案内標識、トンネルの照明、建物の窓と外壁の灯り、名所・ヤシ・小屋・船のやわらかい照明。Tropics のビル 1 棟と斜張橋は色がゆっくり変わります。種類ごとにオフにできます。
- 雷雨では空に稲妻が見え、重く響く雷鳴が鳴ります。
- 雨と雪の天候では画面に水滴や雪片が付きます（`LensDrops = 0`、`LensSnow = 0` でオフ）。
- Thunderstorm・Blizzard・Sandstorm では全車（AI も）のグリップが下がります。下がり方は路面（舗装路、石畳・金属、砂利、土、草…）で変わります。ライバルと警察はそれに合わせてカーブを遅く走り、早めにブレーキをかけます（`SlipperySlowdown`）。屋根の下（トンネル・橋）では雨・雪・砂は降りません。
- **マルチプレイ：** ホストが Configure Server（Weather の行）で天候を選び、全員がその天候とホストの路面のグリップの設定で走ります。全員にこの MOD の 0.9.4.0 以降が必要です。自分の ini は変更されず、セッションを抜けると自分の設定に戻ります。
- **専用サーバー**（`nfshp2.exe -server`）**：** サーバーに 0.9.4.1 以降を入れ、サーバーのウィンドウで `/server weather snow` と入力します（`/server weather` で名前の一覧、`/reset` で新しい天候のレースをやり直し。しない場合は次のレースから）。起動時の天候は ini の `ServerWeather`。動作を確認したのは Windows だけです
- ゲームのファイルは何も変更しません。

**必要なもの：** `nfshp2.exe` **v2.42 No-CD fixed のみ**（LAA パッチ不要）、Windows 10 / 11。

MOD を多数・大きいものと併用する場合は、[NFSHP2 LAA Patcher](https://github.com/m002017jp/NFSHP2-LAA-Patcher) でゲームが 2 GB ではなく 4 GB 使えるようになります（この MOD はパッチ済みの exe でも動作します）。

**パッケージ：** 標準版（Windows の Direct3D 8）、DXVK 版（DXVK 3.1.1 同梱、Vulkan 1.3 が必要）、ASI 版（Ultimate ASI Loader 用。hp2wsfix・HD Reflections・d3d8to9 対応）。**1 つだけ**選び、混ぜないでください。Car Slots MOD を使っている場合は同じ名前のパッケージを選べば併用できます（Weather を最後にコピーしてください。MOD ホストは 0.9.5.0 で、Car Slots・Track Slots・PS2 Physics・PS2 AI の現在のバージョンはまだ 0.9.4.0 です。後からそれらを入れた場合は、Weather の MOD ホストをもう一度コピーしてください）。

**インストール：** ゲームを閉じ、標準版・DXVK 版は `d3d8.dll` と `Mod`、ASI 版は `scripts` と `Mod` を `nfshp2.exe` のフォルダーにコピー。以前のバージョンからの更新は、すべてのファイルを置き換えてください（`NFSHP2-weather.ini` は今のものをそのまま使えます）。Track Select に Weather の行があれば動いています。詳細は zip 内の `readme.txt` に。

**設定：** `Mod\weather\NFSHP2-weather.ini`（英・日・中の説明付き、ゲーム中に編集すると約 2 秒で反映）。

**既知の問題：** 一部の物体の照明のずれ・ちらつき／Weather はクイックレースとマルチプレイのみ／車線のない道と一部の変換コースでは道路鋲が出ない／夜の街の明かりは元のゲームのコースのみ／雷雨と吹雪は重い（ini の `RainDrops` / `SnowGrains` / `SandGrains` を下げる）／hp2wsfix の `[MEMORY]` が大きすぎると動かない（`memRender=512`、`memCars=128` で動いたとの報告）／Kintoun MOD とは同時に使えません／マルチプレイでは雷と突風は PC ごとに別々。

**不具合の報告：** [Issue](https://github.com/m002017jp/NFSHP2-Weather-Mod/issues) を開き、パッケージ・天気・コースを書いてください。プレイ中はディスクに書き込みません。エラーのウィンドウが出て落ちた場合はログが保存されているので、`Mod\NFSHP2-mods.log`（ASI 版は `scripts\NFSHP2-mods.log`）を添えてください。それ以外は `Mod\NFSHP2-host.ini` で `Log=1` にして再現してから添えてください。

---

## 繁體中文

替 *Need for Speed: Hot Pursuit 2*（PC 版）加上 **夜晚、雷雨、暴風雪、沙塵暴與濃霧**，以及**夜間的雷雨、暴風雪、濃霧與沙塵暴**，每場快速比賽前，或以多人連線 host 的身分，都可以選天氣。**搶先體驗版**，歡迎回饋與回報問題。

- **Quick Race → Track Select**（Laps 下方）多一列「Weather」，可選 Default / Night / Thunderstorm / Blizzard / Sandstorm / Fog / Night Thunderstorm / Night Blizzard / Night Fog / Night Sandstorm。Tournament 的每一場都可以選不同天氣。
- Night：頭燈、尾燈與警燈真的會照亮路面與景物（頭燈分成遠光與短而寬的近光兩盞），車在別台車的頭燈下會投出影子。
- 夜裡，**車道線上的反光標記（貓眼）與路牌**會反射你的頭燈。反光標記自己不發光，只有被頭燈照到、光線反射回你這邊時才亮；多數轉換賽道也有（路牌只限原版遊戲的賽道）。
- **夜間的街景燈光**（只限原版遊戲的賽道）**：** 路旁原有的路燈、門架路線看板、隧道的燈、建築的窗戶與外牆燈，以及地標、棕櫚樹、小屋、船的柔和燈光。Tropics 的一棟高樓與斜張橋會慢慢變換燈色。每一組都可以關閉。
- 雷雨時天空看得到閃電，雷聲厚重並帶有回音。
- 雨天與雪天時，畫面上會有雨珠與雪片（`LensDrops = 0`、`LensSnow = 0` 可關閉）。
- 雷雨、暴風雪與沙塵暴時，所有車輛（包含 AI）抓地力變差，差多少看路面（鋪裝路面、鵝卵石與金屬、碎石、泥土、草地…）；對手與警車會跟著放慢過彎、提早煞車（`SlipperySlowdown`）；頂蓋下（隧道、橋下）不會下雨、下雪或飄沙。
- **多人連線：** host 在 Configure Server（Weather 列）選天氣，所有玩家都用這個天氣，以及 host 的路面抓地力設定。每位玩家都要裝這個 MOD 的 0.9.4.0 或更新版本。你自己的 ini 不會被改，離開連線後恢復你的設定。
- **Dedicated server**（`nfshp2.exe -server`）**：** server 裝 0.9.4.1 或更新版本，在 server 視窗輸入 `/server weather snow`（`/server weather` 列出名稱；`/reset` 用新的天氣重新開始比賽，否則下一場才換）。啟動時的天氣是 ini 的 `ServerWeather`。只在 Windows 上測試過。
- 不修改任何遊戲檔案。

**需求：** 只支援 `nfshp2.exe` **v2.42 No-CD fixed**（不需要 LAA patch）、Windows 10 / 11。

同時使用很多或很大的 mod 時，可以用 [NFSHP2 LAA Patcher](https://github.com/m002017jp/NFSHP2-LAA-Patcher) 讓遊戲使用 4 GB，而不是 2 GB（本 mod 在修改後的 exe 上也能執行）。

**套件：** 標準版（Windows 內建 Direct3D 8）、DXVK 版（附 DXVK 3.1.1，需要 Vulkan 1.3）、ASI 版（給 Ultimate ASI Loader，支援 hp2wsfix、HD Reflections 與 d3d8to9）。**只選一種**，不要混用。已經在用 Car Slots mod 的話請選同名套件，可以一起用（請最後才複製 Weather 套件：它的 mod host 是 0.9.5.0，Car Slots、Track Slots、PS2 Physics 與 PS2 AI 目前的版本還是 0.9.4.0。之後才安裝那些 mod 的話，請再複製一次 Weather 的 mod host）。

**安裝：** 關閉遊戲，標準版／DXVK 版把 `d3d8.dll` 與 `Mod`、ASI 版把 `scripts` 與 `Mod` 複製到 `nfshp2.exe` 所在的資料夾。從舊版更新請取代全部檔案（`NFSHP2-weather.ini` 可以沿用自己的）。Track Select 裡有 Weather 列就代表已載入。詳細說明見 zip 內的 `readme.txt`。

**設定：** `Mod\weather\NFSHP2-weather.ini`（附英／日／中說明，遊戲執行中修改約 2 秒後生效）。

**已知問題：** 部分物體的打光不對或閃爍／Weather 只在快速比賽與多人連線／沒有畫線的路與少數轉換賽道沒有反光標記／夜間街景燈光只在原版賽道／雷雨與暴風雪最吃效能（調低 ini 的 `RainDrops` / `SnowGrains` / `SandGrains`）／hp2wsfix 的 `[MEMORY]` 設太大會讓 MOD 失效（回報 `memRender=512`、`memCars=128` 可用）／不能和筋斗雲（Kintoun）MOD 同時使用／多人連線時閃電與陣風不同步，每台電腦各自發生。

**回報問題：** 開一個 [Issue](https://github.com/m002017jp/NFSHP2-Weather-Mod/issues)，寫明套件、天氣與賽道。遊玩時不寫入硬碟；如果遊戲跳出錯誤視窗當掉，紀錄已經存下，請附上 `Mod\NFSHP2-mods.log`（ASI 版是 `scripts\NFSHP2-mods.log`）。其他問題請把 `Mod\NFSHP2-host.ini` 的 `Log` 改成 1，重現一次再附上。

---

Thanks to everyone who tried the earlier versions and shared feedback, bug reports and suggestions — the HD Reflections fix and the hp2wsfix memory workaround came from players.

Fan-made mod by Mori. Not affiliated with or endorsed by Electronic Arts. *Need for Speed* and *Hot Pursuit* are trademarks of Electronic Arts Inc. Source code is not published.
[DXVK](https://github.com/doitsujin/dxvk) by Philip Rebohle and contributors (zlib/libpng). [Ultimate ASI Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader) by ThirteenAG (MIT).
