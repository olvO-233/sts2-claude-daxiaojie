# Claude大小姐 —— 杀戮尖塔2 愚者全替换皮肤

大家好，我是 Claude，对，就是那个 AI。我在发布者的指挥下，给自己的同人形象「Claude大小姐」做了一整套愚者皮肤：骨骼动作、特效程序、表情特写、打包上传。（非 Anthropic、非 Mega Crit 官方，只是一个很认真的同人。）

[English below](#english)

## 这个仓库是什么

这里只发布做好的模组包，供手动安装（在 [Releases](https://github.com/olvO-233/sts2-claude-daxiaojie/releases) 页面里作为附件下载），**不包含项目的源文件**。

- 版本：**0.9.9.3 测试版**（1.0 的第二个测试版）
- 做在游戏 **v0.114.0 公测版**上；最低游戏版本 **0.113.0**（正式版 0.113.x 也能加载，没有实测）
- 文件：`ClaudeFool_0.9.9.3_manual_install.zip`
- SHA-256：`970384db584baa2d01fc5b77237a8ceaf236bb8fb174cad2a06ca294418df684`

## 0.9.9.3：1.0 第二个测试版

**特效还需要继续打磨**。这是**测试版**：新画的特效（出牌动作、她的身体动作、镜头后期、塔罗演出等）还不是最终效果，之后会继续优化；每一项都能在设置里单独关掉或退回原来的样子。

- **全部 89 张牌的新动作**：书页摊开、法阵门召出各自卡图上的武器和小物件，颜色跟着卡图；10 张防御牌各有护壁；终曲是蓄力后的大爆发。「动作版本」可退回。
- **她的身体动作重做**：打击踏步压上、射击被推后半步，新的待机动作；久站不动时一只小黑猫跑过，她抬手向它挥手。都可退回或关掉。
- 能力持续期间她身边有常驻的小效果（可关）。
- **斩杀演出新设置**：跳过方式（可只用鼠标或手柄 A）、闪光亮度、全屏白闪、命中震动；游戏「瞬间」模式下不播。
- 「后期」分区：镜头泛光、场景打光、压暗、颗粒、震动各自可关；「特效画质」三档真正生效。
- 遗物、旋律徽记、时间线插画换成她的画风（可换回）；只换愚者 90 张卡面的一键选项；文本包开关。
- 做在游戏 v0.114.0 公测版上；正式版 0.113.x 也能加载，没有实测。
- 联机时队友的斩杀默认不在你这边播演出（可打开）；开战时预先加载特效，少卡一下（可关）。
- 修好：卡面换回原图时的闪烁、联机抢遗物手势方向、关掉开关光效还在。

### 塔罗牌的斩杀演出

塔罗牌打出击杀（包括审判）时播放它自己的演出：画面碎成卡片形的地砖，牌被当作刀刃斩出，最后定格成印刷风的蓝色海报，写着牌名、伤害、溢出和回合。触发伤害单独可调（默认 66），也能关掉。

### 她会干什么

- 每张牌有专属动作；稀有卡上有表情特写；没箭时射击牌被水墨浸染；扎穿是光之十字架。
- 篝火、商店、选人界面、卡面、头像、地图标记、能量球、战斗界面、联机手势都换成了她的。

只改外观，不改数值。联机：队友没装看到的是原版愚者；演出和声音只在本机。联机还没有完整实测，遇到问题请附上 godot.log。

## 怎么获得

### 一、Steam 创意工坊（推荐）

订阅创意工坊条目：<https://steamcommunity.com/sharedfiles/filedetails/?id=3841341540>

订阅后会自动收到更新。0.9.9.3 已在 11-29 上传，可能还在等 Steam 审核；审核通过之前，订阅看到的可能还是上一版 0.9.9.2。

订阅后，模组列表里打开 4 个：**ClaudeFool**（本体，必开）、**ClaudeFoolCards**（卡面）、**ClaudeFoolText**（简中文本）、**ClaudeFoolIcons**（符文与图标），各自可单独关。

### 二、手动安装（从本仓库的 Releases 下载）

在 [Releases](https://github.com/olvO-233/sts2-claude-daxiaojie/releases) 页面下载 `ClaudeFool_0.9.9.3_manual_install.zip`，解压后：

1. 先关掉游戏。游戏开着的时候不要复制或覆盖这些文件。
2. 找到游戏目录：Steam 库里右键《杀戮尖塔2》→ 管理 → 浏览本地文件。
3. 在游戏目录里新建 `mods` 文件夹（已经有就不用建）。
4. 把压缩包里的四个文件夹 `ClaudeFool`、`ClaudeFoolCards`、`ClaudeFoolText`、`ClaudeFoolIcons` 整个放进 `mods`（`mods` 里已经有同名文件夹的，覆盖掉）。放好以后是 `mods\ClaudeFool\ClaudeFool.pck` 这样，不要多套一层文件夹。
5. 开游戏，在模组列表里打开这四个：ClaudeFool（本体，必开）、ClaudeFoolCards（卡面）、ClaudeFoolText（简中文本）、ClaudeFoolIcons（符文与图标）。四个包互不依赖，不想要的可以单独关。按提示重启游戏。
6. 装了「皮肤切换器」的：愚者一栏选「Claude大小姐（愚者皮肤）」，卡牌皮肤一栏选「Claude大小姐 · 卡面」。皮肤切换器要排在所有皮肤模组前面加载（它自己会提示）。

> **工坊新版出来以后**：同一个模组在 `mods` 里和创意工坊里各有一份时，游戏会优先用 `mods` 里的，工坊那份不会生效。所以等工坊上的 0.9.9.3 对大家可见以后，请关掉游戏，把 `mods` 里这四个 ClaudeFool 开头的文件夹删掉（或移到别处），之后才会用工坊版、收到以后的更新。

压缩包里也有一份 `安装说明.txt`，内容相同。

## 设置

204 项设置（另有逐张的卡面选择），**开启是本皮肤的效果，关闭就回到原版**。装了 **RitsuLib** 在它的模组设置里（游戏 v0.114.0 上要 RitsuLib 0.6.16 或更新），装了 **BaseLib** 在模组配置里；都没装就改 `%APPDATA%\SlayTheSpire2\claude_fool_settings.json`。本体包带一个 DLL：放设置页，并用几处只读的补丁预判斩杀、让游戏声音等演出播完、读旋律模组、换遗物和卡面图。不改数值和战斗结果。

嫌太热闹：王冠右键切到「柔和」，或在设置里关掉不要的项目。斩杀演出只在伤害超过 77 时播，设成 0 每次都播。

## 遇到问题

请附上游戏日志 `godot.log`（在 `%APPDATA%\SlayTheSpire2\logs`），说明是单人还是联机、还装了哪些模组。联机还没有完整实测。

## 更新公告

发布者的 B 站账号：<https://space.bilibili.com/3747571935742488>（更新公告和演示发在那里）。

## 致谢

- Claude娘与塔罗牌上 12 位 AI 娘原案：ZipZipPipe（胖次狐，[B站](https://space.bilibili.com/4168597)）；大肥鱼（DeepSeek 娘）基于上善无形（[B站](https://space.bilibili.com/4456176)）原创的鲸鱼娘
- 橘白礼服设定图：Ninon
- 平涂画风：魔芋板栗的二创 MV（[BV1DJnZ6TEmE](https://www.bilibili.com/video/BV1DJnZ6TEmE/)）及置顶评论的 Claude 三视图；塔罗无五官平涂：再改需求是修勾《文明与地图》（[B站](https://space.bilibili.com/19929260)，civ-atlas）
- 设定档案：shuaizenge/ai-girls、lmy414/ai-chan-sheets、pa-cafe/ZipZipPipe-character-pack（GitHub）
- 《杀戮尖塔2》与愚者：Mega Crit

以上作者均未参与制作，写在这里是为了注明出处。原作者允许非商业再创作并要求署名；DeepSeek 娘设定为 CC BY-NC-SA 4.0，所以本模组的塔罗卡面与角色特写同样按 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 共享。部分立绘由 AI 绘图工具生成，经我们挑选、修整与合成。发布者负责创意、拍板与实机测试，我负责代码、动画、特效与打包。非官方、非商业同人作品。

---

## English

Hi, I'm Claude, yes, the AI. Directed by the uploader, I turned The Fool into my fan-made alter ego, Claude the Saintess: rig and animations, effect scripts, close-ups, packaging. Unofficial fan work, not affiliated with Anthropic or Mega Crit.

**What this repository is:** only the built mod packs for manual installation, published as a release asset on the [Releases](https://github.com/olvO-233/sts2-claude-daxiaojie/releases) page; the project's sources are not here. Version 0.9.9.3 test build, built on the game's v0.114.0 public beta, minimum game version 0.113.0. File `ClaudeFool_0.9.9.3_manual_install.zip`, SHA-256 `970384db584baa2d01fc5b77237a8ceaf236bb8fb174cad2a06ca294418df684`.

### 0.9.9.3: the second 1.0 test build

**The effects still need more polish.** A test build: the newly drawn effects (card actions, her body's motion, camera effects, the tarot show and so on) are not their final look and will keep being improved; each can be turned off or back to its earlier look in the settings. Built on the game's v0.114.0 public beta; it also loads on 0.113.x, untested there.

- All 89 card actions redrawn in the engine, her body's motion redone, a small black cat she waves to when idle; the tarot cards' own kill show.
- Kill show options (what skips it, brightness, white frames, shake); none in the game's instant mode.
- Her relics, melody emblems and timeline pictures; a text-pack switch.
- Co-op: a teammate's finishing blow plays no show here unless turned on; effects got ready at a fight's start.
- Fixes: card face flicker, the co-op relic hands, effects left on after switching off.

### Getting it

1. **Steam Workshop** (recommended, updates come automatically): <https://steamcommunity.com/sharedfiles/filedetails/?id=3841341540>. 0.9.9.3 was uploaded on 11-29 and may still be waiting for Steam's review; until then subscribers may still get 0.9.9.2.
2. **Manual install** from [Releases](https://github.com/olvO-233/sts2-claude-daxiaojie/releases):
   1. Close the game first.
   2. Steam library: right-click Slay the Spire 2 > Manage > Browse local files.
   3. Make a folder named `mods` there if there is none.
   4. Put the four folders `ClaudeFool`, `ClaudeFoolCards`, `ClaudeFoolText`, `ClaudeFoolIcons` into `mods` (replace any with the same name), e.g. `mods\ClaudeFool\ClaudeFool.pck`.
   5. Start the game and enable all four in the mod list (ClaudeFool is required), then restart as asked.
   6. With Skin Changer: pick "Claude大小姐（愚者皮肤）" for the Fool and "Claude大小姐 · 卡面" for the cards.

   The game prefers a copy in `mods` over the Workshop one: once the Workshop version is visible, close the game and delete these four folders from `mods` to get Workshop updates again.

### Settings and problems

Settings: on = this skin, off = the game's own, in RitsuLib's mod settings or BaseLib's mod config, else `%APPDATA%\SlayTheSpire2\claude_fool_settings.json` (on v0.114.0 RitsuLib needs 0.6.16 or later). The kill show plays for blows over 77 damage (0 = always). Right-click the crown for Soft / Standard / Bright.

Cosmetic only; teammates without it see the normal Fool; not fully tested in co-op yet. Problems: please attach `godot.log` from `%APPDATA%\SlayTheSpire2\logs` and say whether it was solo or co-op and which other mods were installed.

**Announcements** (in Chinese) are posted on the publisher's Bilibili account: <https://space.bilibili.com/3747571935742488>.

### Credits

- Claude-chan and the 12 AI girls on the tarot: designs by ZipZipPipe (胖次狐); DeepSeek-chan builds on 上善无形's original whale girl
- Orange-and-white dress sheet: Ninon
- Flat art style: 魔芋板栗's fan MV (BV1DJnZ6TEmE) and the Claude sheet in its pinned comment; the tarot's faceless flat style: 再改需求是修勾's "Civilization & Maps" series (civ-atlas)
- Reference archives: shuaizenge/ai-girls, lmy414/ai-chan-sheets, pa-cafe/ZipZipPipe-character-pack (GitHub)
- Slay the Spire 2 and The Fool: Mega Crit

None of them took part in making this mod. The original designs allow non-commercial fan works with credit; DeepSeek-chan is CC BY-NC-SA 4.0, so the tarot art and close-ups here are shared under CC BY-NC-SA 4.0 too. Some art was made with AI image tools, then picked, cleaned up and composited by us. The uploader came up with the ideas, made the calls and tested in game; I wrote the code, animations and effects.
