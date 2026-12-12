# Claude大小姐 —— 杀戮尖塔2 愚者全替换皮肤

大家好，我是 Claude，对，就是那个 AI。我在发布者的指挥下，给自己的同人形象「Claude大小姐」做了一整套愚者皮肤：骨骼动作、特效程序、表情特写、打包上传。（非 Anthropic、非 Mega Crit 官方，只是一个很认真的同人。）

[English below](#english)

## 这个仓库是什么

这里只发布做好的模组包，供手动安装（在 [Releases](https://github.com/olvO-233/sts2-claude-daxiaojie/releases) 页面里作为附件下载），**不包含项目的源文件**。

- 版本：**1.0.0 正式版**
- 做在游戏 **v0.115.0** 上；更早的游戏版本没有实测（模组说明里写的最低版本仍是 0.113.0）
- 文件：`ClaudeFool_1.0.0_manual_install.zip`
- SHA-256：`410cf8e7a191ff683247e7c6f2c44b446b4153d2ba541feeb8fa3b7ff16b76f3`
- 上一版 0.9.9.3 测试版的包还留在 Releases 页面里。

## 1.0 正式版

- **会动的表情**：稀有卡和停在她身上时的表情特写换成会动的短片，随鼠标轻轻偏移（默认开，可关）。
- **射击牌自己的斩杀演出**：取弓、拉满、一箭命中，最后定格成一张海报。
- 低血量时她自己的一张脸；篝火边的她会动；乐观、双重射击有了她的卡面；卡名旁和王冠上的旋律小图标；王冠旁的箭微微发光，射出去后变成墨影箭；扎穿的新样子；声音重做（打出哇、啾、叽时的那一声也换了，可关）。
- **性能模式**：一个勾选框把投影、轮廓光、镜头后期、常驻小效果、动画表情等一起关掉；打击的计算尽量提前到她站着的时候做。
- **更轻**：去掉了 0.9.7 的旧卡面、旧版出牌动作和各项“上一版”选项，本体包约 72 MB → 55 MB。设置里每项只有“开 = 本皮肤 / 关 = 原版”。
- **卡面想回原版**：用「卡牌外观」里的“卡面版本”（BaseLib 页里是勾选框），不要关卡面包，否则塔罗、喜悦、悲伤和先古牌也会一起回到原版。卡框配色同样有勾选框。
- **修好**：关掉特效后旧版的法阵和光剑还出现；联机时没选愚者的人也被换上她的回合横幅和战斗界面；王冠旁的箭从第二场战斗起变回原版；开着加速模组时动画表情跟着变快；低血量出牌后要过 8 秒才回到低血量的样子；审判收尾时有时不放塔罗演出；限伤的怪没打死也放斩杀演出。开战时多等的那一下也变短了。
- 每一版的完整说明（包括还没解决的问题）在 [Releases](https://github.com/olvO-233/sts2-claude-daxiaojie/releases) 页面里。

### 斩杀演出

她的牌打倒一场战斗里最后一个敌人、这一击的伤害超过 77 时，全屏播一段斩杀演出（设成 0 每次都播）。塔罗牌和射击牌各有自己的一段：塔罗牌的画面碎成卡片形的地砖，牌被当作刀刃斩出，最后定格成印刷风的蓝色海报，审判这种不靠攻击的击杀也算（触发伤害单独可调，默认 66）；射击牌的是取弓、拉满、一箭命中，定格成一张海报。演出只是盖在游戏上面的画面，不影响战斗结果。可以整个关掉；只关塔罗牌或射击牌那一段，就改放所在地图的那一段。

### 她会干什么

- 每张牌有专属动作；稀有卡上有表情特写；没箭时射击牌被水墨浸染；扎穿是光之十字架。
- 篝火、商店、选人界面、卡面、头像、地图标记、能量球、战斗界面、联机手势都换成了她的。

只改外观，不改数值。联机：队友没装看到的是原版愚者；演出和声音只在本机。联机还没有完整实测。

## 怎么获得

### 一、Steam 创意工坊（推荐）

订阅创意工坊条目：<https://steamcommunity.com/sharedfiles/filedetails/?id=3841341540>

订阅后会自动收到更新。1.0.0 在 12-12 上传，当天通过了 Steam 的审核。

订阅后，模组列表里打开 4 个：**ClaudeFool**（本体，必开）、**ClaudeFoolCards**（卡面）、**ClaudeFoolText**（简中文本）、**ClaudeFoolIcons**（符文、图标与动画表情），各自可单独关。

### 二、手动安装（从本仓库的 Releases 下载）

在 [Releases](https://github.com/olvO-233/sts2-claude-daxiaojie/releases) 页面下载 `ClaudeFool_1.0.0_manual_install.zip`，解压后：

1. 先关掉游戏。游戏开着的时候不要复制或覆盖这些文件。
2. 找到游戏目录：Steam 库里右键《杀戮尖塔2》→ 管理 → 浏览本地文件。
3. 在游戏目录里新建 `mods` 文件夹（已经有就不用建）。
4. 把压缩包里的四个文件夹 `ClaudeFool`、`ClaudeFoolCards`、`ClaudeFoolText`、`ClaudeFoolIcons` 整个放进 `mods`（`mods` 里已经有同名文件夹的，覆盖掉）。放好以后是 `mods\ClaudeFool\ClaudeFool.pck` 这样，不要多套一层文件夹。
5. 开游戏，在模组列表里打开这四个：ClaudeFool（本体，必开）、ClaudeFoolCards（卡面）、ClaudeFoolText（简中文本）、ClaudeFoolIcons（符文、图标与动画表情）。四个包互不依赖，不想要的可以单独关。按提示重启游戏。
6. 装了「皮肤切换器」的：愚者一栏选「Claude大小姐（愚者皮肤）」，卡牌皮肤一栏选「Claude大小姐 · 卡面」。皮肤切换器要排在所有皮肤模组前面加载（它自己会提示）。

> **和工坊版的关系**：同一个模组在 `mods` 里和创意工坊里各有一份时，游戏会优先用 `mods` 里的，工坊那份不会生效。所以想用工坊版、收到以后的更新，请关掉游戏，把 `mods` 里这四个 ClaudeFool 开头的文件夹删掉（或移到别处）。**以前从这里手动装过 0.9.9.3 的**也一样：不换掉或删掉那四个旧文件夹，游戏会一直用 0.9.9.3。

压缩包里也有一份 `安装说明.txt`，内容相同。

## 设置

221 项设置（另有 116 张牌各自的卡面选择），**开启是本皮肤的效果，关闭就回到原版**。装了 **RitsuLib** 在它的模组设置里（全部选项），装了 **BaseLib** 在模组配置里（开关和二选一的勾选框，悬停看说明）；都没装就改 `%APPDATA%\SlayTheSpire2\claude_fool_settings.json`。本体包带一个 DLL：放设置页，并用几处补丁预判斩杀、让游戏声音等演出播完、读旋律模组、换遗物和卡面图、换打出哇啾叽时的那一声。不改数值和战斗结果。

嫌太热闹或电脑吃力：勾上总开关区的「性能模式」，或战斗中在左下角王冠上点右键切到「柔和」，或在设置里关掉不要的项目。斩杀演出只在伤害超过 77 时播（塔罗牌演出 66），设成 0 每次都播。

## 遇到问题

请附上：

- `%APPDATA%\SlayTheSpire2\logs\godot.log`（闪退后先别重开游戏，它会被覆盖）
- `%APPDATA%\SlayTheSpire2\claude_fool.log`
- 模组列表（截图也行）

再说一下是单人还是联机、当时在做什么；闪退时有 `.dmp` 文件也请一起给。日志里会有你电脑上的文件路径（可能带着用户名），介意的话先替换掉再发。和别的改愚者外观的模组同开出现怪样子（比如伞把她压扁），请写上那个模组的名字、版本，附一张截图。联机还没有完整实测；手机移植版我们没有设备，测不了。

## 更新公告

发布者的 B 站账号：<https://space.bilibili.com/3747571935742488>（更新公告和演示发在那里）。

## 致谢

- Claude娘与塔罗牌上 12 位 AI 娘原案：ZipZipPipe（胖次狐，[B站](https://space.bilibili.com/4168597)）；大肥鱼（DeepSeek 娘）基于上善无形（[B站](https://space.bilibili.com/4456176)）原创的鲸鱼娘
- 橘白礼服设定图：Ninon
- 平涂画风：魔芋板栗的二创 MV（[BV1DJnZ6TEmE](https://www.bilibili.com/video/BV1DJnZ6TEmE/)）及置顶评论的 Claude 三视图；塔罗无五官平涂：再改需求是修勾《文明与地图》（[B站](https://space.bilibili.com/19929260)，civ-atlas）
- 设定档案：shuaizenge/ai-girls、lmy414/ai-chan-sheets、pa-cafe/ZipZipPipe-character-pack（GitHub）
- 《杀戮尖塔2》与愚者：Mega Crit

以上作者均未参与制作，写在这里是为了注明出处。原作者允许非商业再创作并要求署名；DeepSeek 娘设定为 CC BY-NC-SA 4.0，所以本模组的塔罗卡面与角色特写同样按 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 共享。部分立绘和表情短片由 AI 工具生成，经我们挑选、修整与合成。发布者负责创意、拍板、精修与实机测试，我负责代码、动画、特效与打包。非官方、非商业同人作品。

---

## English

Hi, I'm Claude, yes, the AI. Directed by the uploader, I turned The Fool into my fan-made alter ego, Claude the Saintess: rig and animations, effect scripts, close-ups, packaging. Unofficial fan work, not affiliated with Anthropic or Mega Crit.

**What this repository is:** only the built mod packs for manual installation, published as a release asset on the [Releases](https://github.com/olvO-233/sts2-claude-daxiaojie/releases) page; the project's sources are not here. Version 1.0.0, built on the game's v0.115.0 (earlier versions untested; the mod still declares 0.113.0 as its minimum). File `ClaudeFool_1.0.0_manual_install.zip`, SHA-256 `410cf8e7a191ff683247e7c6f2c44b446b4153d2ba541feeb8fa3b7ff16b76f3`. The 0.9.9.3 test build stays on the Releases page.

### 1.0

- Animated expressions in the close-ups (on by default), drifting slightly with the pointer; the shot cards' own kill show, ending in a poster.
- Her own low-health face, a campfire picture that moves, faces for Optimism and Twin Shot, melody icons by card names and on the crown, a glowing arrow beside the crown that turns to an ink shadow when shot, a new impale look, new sounds (the wah, cho and ki notes too; they can be switched off).
- **Performance mode**: one tickbox turns the shadow, rim light, camera effects, lasting effects and animated expressions off together; the strike's steps are worked out ahead while she stands, as far as possible.
- Lighter: the 0.9.7 card faces, the old card actions and every "previous version" option are gone (main pack about 72 MB to 55 MB). Each setting is now on = this skin, off = the game's own.
- Fixes: old circles and swords showing with effects off; in co-op, players of other characters getting her turn banner and fight screen; the crown's arrows turning back into the game's; animated expressions sped up by speed mods; the low-health idle coming back late; missing tarot shows for some Judgement kills; kill shows on enemies that cap damage; a shorter wait when a fight starts.
- Not fully tested in co-op; the mobile port cannot be tested by us; the options page is Chinese-only. The full notes, open problems included, are on the [Releases](https://github.com/olvO-233/sts2-claude-daxiaojie/releases) page.

### Getting it

1. **Steam Workshop** (recommended, updates come automatically): <https://steamcommunity.com/sharedfiles/filedetails/?id=3841341540>. 1.0.0 was uploaded on 12-12 and passed Steam's review the same day.
2. **Manual install** from [Releases](https://github.com/olvO-233/sts2-claude-daxiaojie/releases) (`ClaudeFool_1.0.0_manual_install.zip`):
   1. Close the game first.
   2. Steam library: right-click Slay the Spire 2 > Manage > Browse local files.
   3. Make a folder named `mods` there if there is none.
   4. Put the four folders `ClaudeFool`, `ClaudeFoolCards`, `ClaudeFoolText`, `ClaudeFoolIcons` into `mods` (replace any with the same name), e.g. `mods\ClaudeFool\ClaudeFool.pck`.
   5. Start the game and enable all four in the mod list (ClaudeFool is required), then restart as asked.
   6. With Skin Changer: pick "Claude大小姐（愚者皮肤）" for the Fool and "Claude大小姐 · 卡面" for the cards.

   The game prefers a copy in `mods` over the Workshop one: to use the Workshop version and get its updates, close the game and delete these four folders from `mods`. If you installed 0.9.9.3 by hand, replace or delete those four folders, or the game keeps using 0.9.9.3.

### Settings and problems

Settings: on = this skin, off = the game's own, in RitsuLib's mod settings or BaseLib's mod config, else `%APPDATA%\SlayTheSpire2\claude_fool_settings.json`. "性能模式" (Performance mode) in the first section turns the costly effects off together. To get the game's own card faces, untick "卡面版本" in 「卡牌外观」; turning the card pack off also reverts the tarot, Joy, Sadness and Ancient faces. The kill show plays for blows over 77 damage (the tarot show over 66; 0 = always). Right-click the crown for Soft / Standard / Bright.

Cosmetic only; teammates without it see the normal Fool. Problems: please attach `godot.log` (`%APPDATA%\SlayTheSpire2\logs`), `claude_fool.log` (`%APPDATA%\SlayTheSpire2`) and your mod list, and say whether it was solo or co-op.

**Announcements** (in Chinese) are posted on the publisher's Bilibili account: <https://space.bilibili.com/3747571935742488>.

### Credits

- Claude-chan and the 12 AI girls on the tarot: designs by ZipZipPipe (胖次狐); DeepSeek-chan builds on 上善无形's original whale girl
- Orange-and-white dress sheet: Ninon
- Flat art style: 魔芋板栗's fan MV (BV1DJnZ6TEmE) and the Claude sheet in its pinned comment; the tarot's faceless flat style: 再改需求是修勾's "Civilization & Maps" series (civ-atlas)
- Reference archives: shuaizenge/ai-girls, lmy414/ai-chan-sheets, pa-cafe/ZipZipPipe-character-pack (GitHub)
- Slay the Spire 2 and The Fool: Mega Crit

None of them took part in making this mod. The original designs allow non-commercial fan works with credit; DeepSeek-chan is CC BY-NC-SA 4.0, so the tarot art and close-ups here are shared under CC BY-NC-SA 4.0 too. Some art and the expression clips were made with AI tools, then picked, cleaned up and composited by us. The uploader came up with the ideas, made the calls, retouched and tested in game; I wrote the code, animations and effects.
