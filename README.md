# NFSHP2 Weather Mod

**Night, thunderstorms, blizzards, sandstorms and fog** in *Need for Speed: Hot Pursuit 2* (PC). Pick the weather before every Quick Race.

> **Early access (v0.9.2.1):** not bug free — feedback and bug reports are welcome.

[English](#english) ・ [日本語](#日本語) ・ [繁體中文](#繁體中文)

![Thunderstorm: rain, wet road and headlights on a misty mountain road](images/thunderstorm.jpg)

| | |
|---|---|
| ![Challenge Setup with the Weather row set to Night](images/challenge-setup.png)<br>Challenge Setup: the new Weather row | ![Night: headlights of six cars light up a dark road](images/night.jpg)<br>Night |
| ![Blizzard: snow-covered road and falling snow at a bridge](images/blizzard.jpg)<br>Blizzard | ![Sandstorm: cars driving into tan dust](images/sandstorm.jpg)<br>Sandstorm |

## ⬇️ [Download the latest release](https://github.com/m002017jp/NFSHP2-Weather-Mod/releases/latest)

Pick **ONE** of three packages. They contain the same `weather.dll`; only the mod host differs. Do not mix their files.

| Package | Mod host | For |
|---|---|---|
| **Standard** | `d3d8.dll`, Windows' own Direct3D 8 | most players |
| **DXVK** | `d3d8.dll` + DXVK 3.1.1 (Vulkan, included) | PCs that need DXVK to run the game. Needs Vulkan 1.3. Does not work with an ASI loader installed as `dinput.dll` |
| **ASI** | `scripts\NFSHP2-host.asi` for the Ultimate ASI Loader | players who use ASI mods (hp2wsfix, HD Reflections) or keep DXVK / d3d8to9 in the `d3d8.dll` slot |

Also using the **[Car Slots mod](https://github.com/m002017jp/NFSHP2-CarSlots-Mod) 0.9.9.9**? Take the package with the same name: both carry the very same mod host, so both mods run together.
Not sure which package a file is from? Right-click the mod host (`d3d8.dll` or `NFSHP2-host.asi`) → Properties → Details → Product version.

---

## English

### What it does
Adds a **Weather** row to **Quick Race → Challenge Setup** (Single Race, Lap Knockout, Tournament, Be the Cop and Free Run) with six choices:

| Weather | |
|---|---|
| Default | the original game, untouched |
| Night | a dark night: headlights, tail lights and police lights really light up the road and the scenery; two-lamp headlights (a long beam and a short, wide near beam); cars cast shadows in each other's headlights; glowing lamps, a dark cold sky, a glowing HUD |
| Thunderstorm | a dim, foggy day with rain, lightning and thunder, rain sheets blowing past, splashes, spray from the wheels, wet roads with reflections, and less grip |
| Blizzard | a whiteout: snow-covered track, falling snow and squalls, white fog, howling wind, snow spray, slippery roads |
| Sandstorm | a dim tan day, gusting sand and dust clouds, sand blowing across the road, wind sound |
| Fog | a still gray day with thick fog, drifting fog banks and light beams from every headlight, tail light and police light |

- Under a roof (tunnels, bridges) no rain, snow or sand falls.
- In the wet and snowy weathers every car, AI included, has less grip.
- No game file is changed: everything happens in memory, at the Direct3D 8 layer, while the game runs.

### Requirements
- *Need for Speed: Hot Pursuit 2*, PC, **`nfshp2.exe` v2.42 No-CD fixed ONLY** (the regular exe, no LAA patch needed). On any other version the mod stays off.
- Windows 10 / 11.
- The weathers draw a lot more than the original game, so the frame rate is lower.
- Some AMD Radeon drivers have trouble with DirectX 8 games; the mod cannot fix that.

### Install
1. Close the game and open the folder with `nfshp2.exe`.
2. **Standard / DXVK:** rename another wrapper's `d3d8.dll` (dgVoodoo, DXVK…) to `d3d8.dll.bak` — the Car Slots, Kintoun or Weather 0.9.0.0 `d3d8.dll` can simply be replaced. Copy `d3d8.dll` and the `Mod` folder from the zip.
   **ASI:** delete a `d3d8.dll` that is a mod host (Weather / Car Slots Standard or DXVK, Weather v0.9.0.0, Kintoun); keep one from hp2wsfix, DXVK or dgVoodoo. Copy `scripts` and `Mod`. No ASI loader yet? Also copy `ASI Loader\dinput.dll` next to `nfshp2.exe`.
3. Start the game: Quick Race → pick a weather in the Weather row of Challenge Setup → start the race.
4. Check: `Mod\NFSHP2-mods.log` (ASI: `scripts\NFSHP2-mods.log`) contains `weather 0.9.2.1 on:`.

**Updating from 0.9.2.0:** replace only `Mod\weather\weather.dll`; the mod host has not changed (it still says 0.9.2.0).
**From 0.9.1.0 / 0.9.1.1:** replace the mod host (`d3d8.dll` or `scripts\NFSHP2-host.asi`) and `Mod\weather\weather.dll`. Your `NFSHP2-weather.ini` can stay (the new settings use their defaults). From 0.9.0.0 also replace `Mod\NFSHP2-host.ini`.

The full guide (uninstalling, the ChainD3D8 setting for other wrappers, every file in the zip) is `readme.txt` in each zip.

### Settings — `Mod\weather\NFSHP2-weather.ini`
Every setting is explained in English, Japanese and Chinese. You can edit the file while the game is running; changes apply in about 2 seconds. Keep it saved as UTF-8 (Notepad does this by default).

| Setting | Default | |
|---|---|---|
| `Weather` | auto | auto = follow the menu; `night`, `storm`, `snow`, `sand` or `fog` forces that weather everywhere |
| `HeadlightNear` | 1 | 0 = no near beam (long beam only) |
| `ShadowDarkness` | 0.4 | how dark the shadows of the long beam and the other lights are |
| `HeadlightNearShadowDarkness` | 0.4 | how dark the near beam's shadows are |
| `RainDrops` / `SnowGrains` / `SandGrains` | 2400 / 2500 / 3600 | lower them if Thunderstorm, Blizzard or Sandstorm gets slow |
| `Enabled` | 1 | 0 = the mod off |

### Known issues
- Early access: some objects may be lit or unlit when they should not be, some may flicker, and some effects may look odd on some tracks.
- The Weather row is in Quick Race only. Championship and Hot Pursuit events keep the original weather. The same Weather choice shows in all five Challenge Setup screens: it is one setting.
- Thunderstorm and Blizzard cost the most frame rate: lower `RainDrops` / `SnowGrains` / `SandGrains`.
- In Fog the shadow under each car is not fogged.
- Very large hp2wsfix `[MEMORY]` values leave too little memory for the mod; `memRender=512`, `memCars=128` (instead of 768 and 512) were reported to work. The log shows how much address space is left after each race has loaded.
- DXVK package: in windowed mode Alt-Tab once paused the game for about 2 s. With an ASI loader installed as `dinput.dll` (for example for HD Reflections) the game closes ("Failed to get D3D9 Bridge"): use the ASI package and put DXVK's `d3d8.dll` and `d3d9.dll` in the game folder instead.
- Kintoun mod: use the Standard package and one mod at a time (with both on, the cars stay cars).
- hp2wsfix itself is untested by me (the ASI loader and its d3d8to9 are tested).
- Not tested online — do not use it in multiplayer races.

### Bug reports
Open an [Issue](https://github.com/m002017jp/NFSHP2-Weather-Mod/issues): say which package, which weather and which track, attach `Mod\NFSHP2-mods.log` (ASI: `scripts\NFSHP2-mods.log`; if the game folder is not writable, `%TEMP%\NFSHP2-mods.log`), and a screenshot if it is a visual problem.

---

## 日本語

*Need for Speed: Hot Pursuit 2*（PC 版）に **夜・雷雨・吹雪・砂嵐・霧** を加える MOD です。クイックレースのたびに天気を選べます。**早期アクセス版です。** 感想・不具合報告を歓迎します。

- **Quick Race → Challenge Setup** に「Weather」の行が増え、Default / Night / Thunderstorm / Blizzard / Sandstorm / Fog から選べます。
- Night：ヘッドライト・テールライト・警光灯が路面や景色を本当に照らし（ヘッドライトは遠距離ライトと短く幅の広い近距離ライトの 2 灯式）、車は他の車のヘッドライトで影を落とします。
- Thunderstorm・Blizzard では全車（AI も）のグリップが下がります。屋根の下（トンネル・橋）では雨・雪・砂は降りません。
- ゲームのファイルは何も変更しません。

**必要なもの：** `nfshp2.exe` **v2.42 No-CD fixed のみ**（LAA パッチ不要）、Windows 10 / 11。

**パッケージ：** 標準版（Windows の Direct3D 8）、DXVK 版（DXVK 3.1.1 同梱、Vulkan 1.3 が必要）、ASI 版（Ultimate ASI Loader 用。hp2wsfix・HD Reflections・d3d8to9 対応）。**1 つだけ**選び、混ぜないでください。Car Slots MOD 0.9.9.9 を使っている場合は同じ名前のパッケージを（MOD ホストが同一なので併用できます）。

**インストール：** ゲームを閉じ、標準版・DXVK 版は `d3d8.dll` と `Mod`、ASI 版は `scripts` と `Mod` を `nfshp2.exe` のフォルダーにコピー。0.9.2.0 からの更新は `Mod\weather\weather.dll` を、0.9.1.0 からは MOD ホストも一緒に置き換えるだけです。詳細は zip 内の `readme.txt` に。

**設定：** `Mod\weather\NFSHP2-weather.ini`（英・日・中の説明付き、ゲーム中に編集すると約 2 秒で反映）。

**既知の問題：** 一部の物体の照明のずれ・ちらつき／Weather はクイックレースのみ／雷雨と吹雪は重い（ini の `RainDrops` / `SnowGrains` / `SandGrains` を下げる）／hp2wsfix の `[MEMORY]` が大きすぎると動かない（`memRender=512`、`memCars=128` で動いたとの報告）／Kintoun MOD とは同時に使えません／オンライン未対応。

**不具合の報告：** [Issue](https://github.com/m002017jp/NFSHP2-Weather-Mod/issues) を開き、パッケージ・天気・コースと、`Mod\NFSHP2-mods.log`（ASI 版は `scripts\NFSHP2-mods.log`）を添えてください。

---

## 繁體中文

替 *Need for Speed: Hot Pursuit 2*（PC 版）加上 **夜晚、雷雨、暴風雪、沙塵暴與濃霧**，每場快速比賽前都可以選天氣。**搶先體驗版**，歡迎回饋與回報問題。

- **Quick Race → Challenge Setup** 多一列「Weather」，可選 Default / Night / Thunderstorm / Blizzard / Sandstorm / Fog。
- Night：頭燈、尾燈與警燈真的會照亮路面與景物（頭燈分成遠光與短而寬的近光兩盞），車在別台車的頭燈下會投出影子。
- 雷雨與暴風雪時，所有車輛（包含 AI）抓地力變差；頂蓋下（隧道、橋下）不會下雨、下雪或飄沙。
- 不修改任何遊戲檔案。

**需求：** 只支援 `nfshp2.exe` **v2.42 No-CD fixed**（不需要 LAA patch）、Windows 10 / 11。

**套件：** 標準版（Windows 內建 Direct3D 8）、DXVK 版（附 DXVK 3.1.1，需要 Vulkan 1.3）、ASI 版（給 Ultimate ASI Loader，支援 hp2wsfix、HD Reflections 與 d3d8to9）。**只選一種**，不要混用。已經在用 Car Slots mod 0.9.9.9 的話請選同名套件（mod host 相同，可以一起用）。

**安裝：** 關閉遊戲，標準版／DXVK 版把 `d3d8.dll` 與 `Mod`、ASI 版把 `scripts` 與 `Mod` 複製到 `nfshp2.exe` 所在的資料夾。從 0.9.2.0 更新只要換掉 `Mod\weather\weather.dll`，從 0.9.1.0 更新要連 mod host 一起換。詳細說明見 zip 內的 `readme.txt`。

**設定：** `Mod\weather\NFSHP2-weather.ini`（附英／日／中說明，遊戲執行中修改約 2 秒後生效）。

**已知問題：** 部分物體的打光不對或閃爍／Weather 只在快速比賽／雷雨與暴風雪最吃效能（調低 ini 的 `RainDrops` / `SnowGrains` / `SandGrains`）／hp2wsfix 的 `[MEMORY]` 設太大會讓 MOD 失效（回報 `memRender=512`、`memCars=128` 可用）／不能和筋斗雲（Kintoun）MOD 同時使用／未支援連線對戰。

**回報問題：** 開一個 [Issue](https://github.com/m002017jp/NFSHP2-Weather-Mod/issues)，寫明套件、天氣與賽道，附上 `Mod\NFSHP2-mods.log`（ASI 版是 `scripts\NFSHP2-mods.log`）。

---

Thanks to everyone who tried the earlier versions and shared feedback, bug reports and suggestions — the HD Reflections fix and the hp2wsfix memory workaround came from players.

Fan-made mod by Mori. Not affiliated with or endorsed by Electronic Arts. *Need for Speed* and *Hot Pursuit* are trademarks of Electronic Arts Inc. Source code is not published.
[DXVK](https://github.com/doitsujin/dxvk) by Philip Rebohle and contributors (zlib/libpng). [Ultimate ASI Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader) by ThirteenAG (MIT).
