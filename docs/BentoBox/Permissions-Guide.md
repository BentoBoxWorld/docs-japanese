# パーミッションと VIP パーク { #permissions-vip-perks }

BentoBoxはあらゆるパーミッションプラグインで動作します（LuckPermsが最も一般的です）。このページでは、BentoBoxのパーミッション名のつけ方、プレイヤーのデフォルト権限、そしてランクやVIPに大きなチーム、大きな島、ホーム数などの特典を与える方法を説明しています。

!!! info "このページの例"
    例ではBSkyBlock（パーミッションは`bskyblock.`で始まります）とLuckPermsのコマンドを使っています。各ゲームモードには独自のプレフィックス（`aoneblock.`、`acidisland.`、`caveblock.`など）があるため、特典はゲームモードごとに付与してください。

## パーミッション名の付け方 { #how-the-permissions-are-named }

| パーミッション先頭 | 用途 | デフォルトで誰が持っているか |
|---|---|---|
| `bentobox.` | `/bentobox`コマンド | オペレーター（`bentobox.about`はみんな） |
| `<gamemode>.island.` | `bskyblock.island.team.invite`などのプレイヤーコマンド | 主にプレイヤー。[下記](#check-what-players-have-by-default)を参照 |
| `<gamemode>.admin.` | `bskyblock.admin.delete`などの管理者コマンド | オペレーター |
| `<gamemode>.mod.` | `bskyblock.mod.info`などのモデレーターコマンドと保護バイパス | オペレーター |
| `<gamemode>.settings.` | `/island settings`で島設定を変更 | プレイヤー |
| `<gamemode>.<thing>.<number>` | `bskyblock.team.maxsize.8`などの制限 | 誰も持っていません：設定値が使用されます |

アドオンは独自のパーミッションを追加します。それぞれの[アドオンのページ](../addons/Bank/index.md)にリストがあります。

### プレイヤーがデフォルトで持っているものを確認 { #check-what-players-have-by-default }

コンソールで**`/bentobox perms`** を実行してください。すべてのBentoBoxとゲームモードコマンドのパーミッションがそのデフォルト（`TRUE`=全員、`OP`=オペレーター、`FALSE`=誰も）と一緒に、パーミッションプラグインにそのまま貼り付けられる形で表示されます。

!!! warning "一部のプレイヤーコマンドはデフォルトでオペレーターのみ"
    BSkyBlockとAcidIslandでは、`island.deletehome`と`island.renamehome`はデフォルトでオペレーターのみです。AcidIslandでは`island.homes`もそうです。プレイヤーに複数のホームを与える場合は、これらも与えてください：

    ```
    /lp group default permission set bskyblock.island.homes true
    /lp group default permission set bskyblock.island.deletehome true
    /lp group default permission set bskyblock.island.renamehome true
    ```

## 数字が付いた特典 { #perks-with-a-number }

これらのパーミッションは数字で終わります。その数字がゲームモードの`config.yml`の設定値に置き換わります。

| 特典 | パーミッション | 設定デフォルト | 確認対象 |
|---|---|---|---|
| チームサイズ（所有者含む） | `bskyblock.team.maxsize.<n>` | `island.max-team-size` | 島所有者 |
| Coop プレイヤー | `bskyblock.coop.maxsize.<n>` | `island.max-coop-size` | 島所有者 |
| 信頼できるプレイヤー | `bskyblock.trust.maxsize.<n>` | `island.max-trusted-size` | 島所有者 |
| 島サイズ（保護範囲） | `bskyblock.island.range.<n>` | `world.protection-range` | 島所有者 |
| ホーム数 | `bskyblock.island.maxhomes.<n>` | `island.max-homes` | 島所有者 |
| 島数 | `bskyblock.island.number.<n>` | `world.concurrent-islands` | プレイヤー |
| バンできるプレイヤー | `bskyblock.ban.maxlimit.<n>` | `world.ban-limit`（`-1` = 制限なし） | プレイヤー |

数字の計算方法：

- **最も高い数字が使われます。** `team.maxsize.6`と`team.maxsize.10`の両方を持つプレイヤーは10が適用されます。複数のランクは重複せずに積み重なります。
- **その数字は設定値を上書きします。低い数字でも。** `team.maxsize.2`は、設定が4でもチームサイズを2にします。制限を上げる場合のみこれらのパーミッションを使ってください。
- **`.*`は無視されます。** `bskyblock.team.maxsize.*`を持つプレイヤー（ワイルドカードやオペレーター経由）は、設定値が使われます。無制限にしたい場合は、大きな数字を明示的に使ってください。
- **島特典は所有者に従います。** チームサイズ、範囲、ホームは島**所有者の**パーミッションから来ます。各メンバーのではなく。所有者がログインしたときに更新され、島作成時に範囲も設定されます。
- **島サイズは** `distance-between-islands`でキャップされます；それ以上を要求しても効果はありません。[島](About/IslandManagement.md#island-size-protection-range)を参照してください。

## その他の特典 { #other-perks }

| 特典 | パーミッション |
|---|---|
| 島作成メニューのVIPスターター島 | `bskyblock.island.create.<bundle-name>`。`/bsbadmin blueprint`でそのバンドルをパーミッション要件に設定した後。[島](About/IslandManagement.md#creating-islands)を参照 |
| 島名のカラーコード | `bskyblock.island.name.format` |
| コマンドクールダウンをスキップ（リセット、招待） | `bskyblock.mod.bypasscooldowns` |
| テレポートディレイをスキップ | `bskyblock.mod.bypassdelays` |
| 島からバンまたは追放されない | `bskyblock.admin.noban`、`bskyblock.admin.noexpel` |
| 特定の島設定を変更できない | `bskyblock.settings.<FLAG_ID>`を削除。[保護、フラグとランク](Island-Protection,-Flags-&-Ranks.md#settings-tab)を参照 |

**パーミッションではない**こと：追加島リセット（`/bsbadmin resets`を使用。[島](About/IslandManagement.md#resetting-islands)を参照）、および誰かの島に招待、キック、またはバンする権利（島所有者がランクで制御します。[チームとランク](About/Teams.md#letting-members-manage-the-team)を参照）。

## 例：VIP ランク { #example-a-vip-rank }

BSkyBlockのVIPグループ、チームサイズ8、より大きな島、3つのホーム、VIPスターター島：

```
/lp creategroup vip
/lp group vip permission set bskyblock.team.maxsize.8 true
/lp group vip permission set bskyblock.island.range.100 true
/lp group vip permission set bskyblock.island.maxhomes.3 true
/lp group vip permission set bskyblock.island.homes true
/lp group vip permission set bskyblock.island.deletehome true
/lp group vip permission set bskyblock.island.renamehome true
/lp group vip permission set bskyblock.island.create.vip true
/lp user <player> parent add vip
```

プレイヤーは**ログアウトして再度ログイン**する必要があります。そうすることで、すでに持っている島にチームサイズ、範囲、ホーム数が適用されます。

ゲーム内のお金でアップグレードをステップバイステップ（より大きな島、チームスロット増加、ホーム増加）を販売する場合は、[Upgrades](../addons/Upgrades/index.md)アドオンを参照してください。

## スタッフパーミッション { #staff-permissions }

| 役割 | 付与 |
|---|---|
| 1つのゲームモードの完全な管理者 | `bskyblock.admin.*`と`bskyblock.mod.*` |
| 見ることはできるが変更できない管理者 | `bskyblock.mod.info`、`bskyblock.admin.tp`、`bskyblock.mod.bypasslock`、`bskyblock.mod.bypassban` |
| 任意の場所で構築できる管理者 | `bskyblock.mod.bypassprotect`と`bskyblock.mod.switch`を追加（`/bsbadmin switch`でバイパスをオフにできます） |
| BentoBox 管理者（リロード、管理、移行） | `bentobox.admin`とそのサブパーミッション |

すべての保護バイパスパーミッションは[保護、フラグとランク](Island-Protection,-Flags-&-Ranks.md#bypass-the-protection)で説明されています。

## トラブルシューティング { #troubleshooting }

**特典が適用されません。**
島特典は所有者から来ており、ログイン時に更新されます。所有者にログアウトして再度ログインするよう指示してください。範囲については、`distance-between-islands`がその数字より低くないか確認してください。

**VIP が通常プレイヤーより小さいチームになった。**
別のグループの低い数字が設定値を置き換えました。それを削除してください；プレイヤーが持つ最高の数字が使用されます。

**プレイヤーがコマンドを実行できない。**
`/bentobox perms`を実行し、そのコマンドのデフォルトを確認してください。`OP`または`FALSE`の場合は、デフォルトグループにパーミッションを付与してください。

**特典が1つのゲームモードでは機能するが、別のモードでは機能しない。**
各ゲームモードには独自のプレフィックスがあります。`aoneblock.`、`acidisland.`などのパーミッションを再度与えてください。

## 関連項目を参照 { #see-also }

- [パーミッション参照](Permissions.md)：すべてのBentoBoxとゲームモードパーミッション
- [コマンド参照](Commands.md)
- [チームとランク](About/Teams.md)、[島](About/IslandManagement.md)、[保護、フラグとランク](Island-Protection,-Flags-&-Ranks.md)
