# 島 { #islands }

すべてのBentoBoxゲームモードは、**島**を中心に構成されています。1人のプレイヤーまたはチームに属する、ワールドの保護されたエリアです。（CaveBlockやBoxedなどのゲームモードでは、「島」は洞窟またはボックスですが、仕組みは同じです。）このページでは、島の作成、サイズ変更、リセット、削除、ホーム機能の動作、古い島のクリーンアップについて説明します。

!!! info "このページのコマンド"
    コマンドはBSkyBlock（`/island`、`/bsbadmin`）用に表示されています。他のゲームモードは独自のコマンド名を使用します。例えばAOneBlockでは`/ob`です。権限はゲームモードのプレフィックスで始まります。例えば`bskyblock.`または`aoneblock.`です。プレイヤーが見るもの情報については、[プレイヤーガイド](../Player-Guide.md)を送ってください。

## オープン前：ワールドを計画する { #before-you-open-plan-the-world }

ゲームモードの`config.yml`内の2つの設定は、**島が存在した後は変更できません**。後で変更するとワールドとデータベースをワイプする必要があるため、プレイヤーが参加する前に決定してください。

```yaml
world:
  # 各島のスペースの半径（ブロック単位）
  # 島の中心は2倍の距離だけ離れているため、400は中心を800ブロック離します
  distance-between-islands: 400
  # その空間のうち、所有者が最初に保護できる量（半径）
  # 後から島ごと、distance-between-islandsまで増やせます
  protection-range: 50
```

- `distance-between-islands`は、島が成長できる**最大**の大きさです。VIPに付与したり、アップグレードとして販売する可能性がある最大サイズに設定してください。
- `protection-range`は、島が**開始**する場所です。プレイヤーが建築できて保護できるエリアです。

その他の設定を確認してください：`island-height`（スターター島のYレベル）、`max-islands`（ワールド内の島数を上限設定、`0` = 上限なし）、`start-x`/`start-z`（同様に後で変更できません）。

## 島作成 { #creating-islands }

新しいプレイヤーが`/island`を実行します。BentoBoxは：

1. 複数のスターター島がある場合は、**島作成**メニューを表示します（ない場合はこれをスキップします）。
2. 次の空いているスポットを見つけ、スターター島をペーストして、プレイヤーをそこにテレポートします。

何が起こるかを変更できます。

| 設定（ゲームモード`config.yml`） | デフォルト | 効果 |
|---|---|---|
| `new-player-action` | `create` | 島のないプレイヤーに対して`/island`が実行すること |
| `default-action` | `go` | 島のあるプレイヤーに対して`/island`が実行すること |
| `create-island-on-first-login.enable` | `false` | 新しいプレイヤーが参加するとき、自動的に島を作成する |
| `teleport-player-to-island-when-created` | `true` | プレイヤーの島が準備完了したときにテレポート |

**スターター島の選択。** 島作成メニューの各選択肢はブループリントバンドルです。VIP島などの一部のプレイヤーのみが利用できるようにするには、`/bsbadmin blueprint`で権限が必要になるよう設定してから、`bskyblock.island.create.<bundle-name>`を付与します。[スターター島（ブループリント）](../Blueprints.md)を参照してください。

## 島サイズ（保護範囲） { #island-size-protection-range }

保護範囲は、島の中心の周りの半径で、所有者が制御します。プレイヤーは`/island info`で確認できます。管理者は`/bsbadmin range display`でゲーム内に表示できます。

一部のプレイヤーにより大きな島を付与するには：

| 方法 | コマンドまたは権限 |
|---|---|
| ランクまたはVIPによって自動的に | 所有者に`bskyblock.island.range.<number>`を付与します。島が作成されたときと所有者がログインしたときにチェックされます |
| 1つの島、手動で | `/bsbadmin range set <player> <range>`、または`range add`/`range remove`で変更できます |
| デフォルトに戻す | `/bsbadmin range reset <player>` |

範囲は`distance-between-islands`を超えることはできません。[Upgrades](../../addons/Upgrades/index.md)などのアドオンも範囲をボーナスとして追加できます。アドオンボーナスを削除するには`/bsbadmin range removebonus <player>`を使用してください。

## ホーム { #homes }

プレイヤーは`/island`または`/island go`で島にテレポートし、`/island sethome`でホームを移動します。

デフォルトでは、各島は1つのホームを持ちます。複数の名前付きホームを許可するには：

```yaml
island:
  max-homes: 1    # ゲームモード config.yml
```

またはプレイヤー所有者に`bskyblock.island.maxhomes.<number>`を付与します。プレイヤーは`/island sethome <name>`、`/island go <name>`、`/island homes`を使用します。管理者は1つの島に対して`/bsbadmin maxhomes <player> <number>`で変更できます。

`/island go <name>`は、大文字小文字が違っていても、または名前の最初の部分のみを入力しても、ホームを見つけます。Minecraft 26以降では、複数のホームを持つプレイヤーが`/island go`を入力すると、1つを選ぶポップアップが表示されます（BentoBoxの`config.yml`の`island.dialogs.go-picker`）。

**ネザーとエンドのホーム**（ゲームモードにネザーおよびエンドの島ワールドがある場合）は`island.sethome.nether.allow`と`island.sethome.the-end.allow`で制御されます。

| 管理者タスク | コマンド |
|---|---|
| プレイヤーのホームをデフォルトの場所に戻す | `/bsbadmin resethome <player>` |
| プレイヤーの名前付きホームをすべて削除 | `/bsbadmin deletehomes <player>` |
| プレイヤーの島にアクセス | `/bsbadmin tp <player>` |

## 島名 { #island-names }

プレイヤーは`/island setname <name>`で島に名前を付け、`/island resetname`で削除できます。名前はリーダーボード、ワープ、プレースホルダーに表示されます。

**BentoBox**の`config.yml`でルールを設定します。

```yaml
island:
  name:
    min-length: 4
    max-length: 20
    uniqueness: false   # true = ゲームモード内で2つの島が同じ名前を共有できない
```

プレイヤーが名前に色を使用するには、`bskyblock.island.name.format`が必要です。管理者は島に立って`/bsbadmin resetname`を実行すれば、不快な名前をクリアできます。

## 島のリセット { #resetting-islands }

`/island reset`はプレイヤーに新しい島を与えます。**古い島は削除されます。** リセットできるのは所有者のみです。チームメンバーはすべて島から削除されます。

ゲームモードの`config.yml`で制御します。

```yaml
island:
  reset:
    reset-limit: -1   # -1 = 無制限、0 = リセットなし、2 = 2回のリセット（合計3つの島）
```

BentoBoxの`config.yml`内：

```yaml
island:
  cooldown:
    time:
      reset: 300        # プレイヤーがリセット間で待つ必要がある秒数
  confirmation:
    commands:
      reset: true       # プレイヤーはリセット前に確認する必要があります
```

新しい島から消される（インベントリ、エンダーチェスト、お金、XP）ものは、[チームとランク](Teams.md#what-happens-to-items-and-money-when-players-join-or-leave)で説明されている`on-join`オプションによって設定されます。

プレイヤーに追加のリセットを与えるには、彼らのリセットカウンターを変更します。

| コマンド | 効果 |
|---|---|
| `/bsbadmin resets reset <player>` | 0リセット使用済みに戻す |
| `/bsbadmin resets set <player> <number>` | 使用済みリセット数を設定 |
| `/bsbadmin resets add <player> <number>` | さらにリセットを使用済みとしてカウント |
| `/bsbadmin resets remove <player> <number>` | リセットを返す |

リセットを追加するための権限はありません。例えばランクアップまたはストアプラグインからこれらのコマンドを使用してください。

## 島削除 { #deleting-islands }

| 実行したいこと | コマンド |
|---|---|
| プレイヤーの島を削除 | `/bsbadmin delete <player>` |
| 立っている島を削除 | `/bsbadmin delete`（チームがまだある間は拒否されます） |
| クリーンアップ実行前に削除を取り消す | その島に立って`/bsbadmin undelete`を実行 |
| 削除されたまたは所有されていない島をプレイヤーに譲渡 | その島に立って`/bsbadmin register <player>`を実行 |
| 所有者を削除するがブロックは保持 | `/bsbadmin unregister <owner>` |

島を削除すると、所有者はすぐに削除されるため、プレイヤーは新しい島を作成できます。**ブロック**は後で、リージョンファイルがクリーンアップされるときに削除されます（以下を参照）。それまでの間、`undelete`または`register`で島を戻すことができます。

## 古い島のクリーンアップ { #cleaning-up-old-islands }

削除されたおよびリセットされた島、および戻ってこなかったプレイヤーの島は、ディスク容量を使用します。BentoBoxは、アクティブな島がなくなったら、ワールドの**リージョンファイル**（それぞれ512×512ブロック領域をカバー）を削除することで、島を削除します。

**自動クリーンアップ**はBentoBoxの`config.yml`で設定されます。

```yaml
island:
  deletion:
    housekeeping:
      deleted-sweep:
        enabled: true         # 削除およびリセットされた島をクリーンアップ
        interval-hours: 24
      age-sweep:
        enabled: false        # 誰も訪問していない島もクリーンアップ
        interval-days: 30
        min-age-days: 60
  purge-level: 10             # このレベル以上の島はパージしない（Levelが必要）
```

削除された島スイープは安全でデフォルトでオンです。年齢スイープはデフォルトではオフです。削除されなかった放棄された島を削除するためです。

**手動クリーンアップ：**

| コマンド | 内容 |
|---|---|
| `/bsbadmin purge <days>` | その日数間だれも触れていないリージョンファイル内の島を削除 |
| `/bsbadmin purge deleted` | 削除された島をスイープを待つ代わりに今クリーンアップ |
| `/bsbadmin purge unowned` | 所有者のいない島を削除可能としてマーク |
| `/bsbadmin purge protect` | 島に立ってこれを実行してすべてのパージから保護 |

パージはオンラインプレイヤーのいる島、スポーン島、保護された島、`purge-level`上の島をスキップします。

!!! warning "最初にバックアップ"
    パージはディスクからリージョンファイルを削除し、取り消せません。最初のパージ前にワールドフォルダーをバックアップしてください。アクティブな島と同じリージョンファイルを共有する島は、そのリージョンが空になるまで残ります。

## プレイヤーごとの複数島 { #multiple-islands-per-player }

プレイヤーがゲームモード内で複数の島を所有できるようにすることができます。

```yaml
island:
  concurrent-islands: 1          # BentoBox config.yml：すべてのゲームモードのデフォルト

world:
  concurrent-islands: 1          # ゲームモード config.yml：0 = BentoBoxの値を使用
  disallow-team-member-islands: true
```

またはプレイヤーに`bskyblock.island.number.<number>`を付与してください。プレイヤーが島を作成し、島間を切り替える方法については、[複数の島](../ConcurrentIslands.md)を参照してください。

## 島について調べる { #finding-out-about-an-island }

| コマンド | 表示内容 |
|---|---|
| `/island info` | 立っている島の所有者、チーム、サイズ、位置 |
| `/bsbadmin info [player]` | 完全な詳細：所有者、メンバー、範囲、ホーム、リセット、死亡など。名前なしは立っている島 |
| `/bsbadmin why <player>` | プレイヤーが何かできるまたはできない理由のログ。[管理者ツール](AdminTools.md)を参照 |

## トラブルシューティング { #troubleshooting }

**`distance-between-islands`を変更した後、サーバーが起動しません。**
島が存在した後は変更できません。古い値に戻してください。

**より大きな島またはより多くのホームのVIP権限が適用されませんでした。**
権限は島**所有者**に対してチェックされます。ログイン時に（範囲については作成時）。所有者にログアウトしてログインさせてください。

**プレイヤーにリセットが残っていません。**
`/bsbadmin resets reset <player>`。

**削除された島がまだここにあります。**
ブロックはリージョンファイルがクリーンアップされるとき、次の削除された島スイープ（デフォルト24時間）で、または`/bsbadmin purge deleted`を実行するとき削除されます。別のアクティブな島がリージョンファイルを共有する場合、ブロックは残ります。

**ディスク使用量が増え続けています。**
`deleted-sweep`が有効になっていることを確認し、`/bsbadmin purge <days>`を検討するか、放棄された島用の年齢スイープを検討してください。

## 関連ページ { #see-also }

- [プレイヤーガイド](../Player-Guide.md)：プレイヤーが使用するコマンド
- [チームとランク](Teams.md)
- [保護、フラグ、ランク](../Island-Protection,-Flags-&-Ranks.md)
- [スターター島（ブループリント）](../Blueprints.md)
- [複数の島](../ConcurrentIslands.md)
- [管理者ツール](AdminTools.md)
