# ControlPanel

**ControlPanel** は島でよく使うコマンドをGUIで実行できるアドオン。タイプ不要！管理者はYAMLファイルでパネルを自由にカスタマイズできるよ。複数クリック、カスタムアイコン、ライブプレースホルダーも対応。

作成・メンテナンス: [BONNe](https://github.com/BONNe)

{{ addon_description("ControlPanel") }}

## インストール

1. ControlPanel の jar を BentoBox プラグインの `addons` フォルダに入れます。
2. サーバーを再起動します。ControlPanel が `plugins/BentoBox/addons/ControlPanel/` に `controlPanelTemplate.yml` を作成します。
3. `controlPanelTemplate.yml` を編集してパネルを作ります（詳しくは[設定](#configuration)を参照してください）。
4. 管理者コマンドでパネルをインポートします:
```
/{admin} cp import
```

!!! tip "ヒント"
    `{admin}` をゲームモードの管理者コマンドに置き換えてください。例: BSkyBlock は `bsb`、AOneBlock は `oa`、AcidIsland は `acid`。

## コマンド

### プレイヤーコマンド

| コマンド | 説明 | 権限 |
|---|---|---|
| `/[label] controlpanel` | 割り当てられたコントロールパネルを開く | `[gamemode].controlpanel` |
| `/[label] cp` | 上記コマンドの短縮版 | `[gamemode].controlpanel` |

`[label]` をゲームモードのプレイヤーコマンドに置き換えてください。例: BSkyBlock は `island`、AOneBlock は `ob`。

表示されるパネルはプレイヤーの権限に応じて変わります。特定のパネル権限を持たないプレイヤーには `defaultPanel: true` が付いたパネルが表示されます。プレイヤーが `[gamemode].controlpanel.panel.<suffix>` 権限を持っている場合、そのパネルが表示されます。

### 管理者コマンド

| コマンド | 説明 | 権限 |
|---|---|---|
| `/{admin} cp import` | `controlPanelTemplate.yml` からパネルをインポート | `[gamemode].controlpanel.admin` |
| `/{admin} cp import <filename>` | カスタム YAML ファイルからインポート | `[gamemode].controlpanel.admin` |

ファイル名に `.yml` は不要です。自動的に追加されます。ファイルは `plugins/BentoBox/addons/ControlPanel/` に配置してください。

!!! warning "警告"
    ゲームモードのパネルが既に存在する場合、インポート時に置き換えの確認が出ます。

## 権限

| 権限 | デフォルト | 説明 |
|---|---|---|
| `[gamemode].controlpanel` | `true` | コントロールパネルを開く |
| `[gamemode].controlpanel.admin` | `op` | 管理者インポートコマンドを使用 |
| `[gamemode].controlpanel.panel.default` | `true` | デフォルトパネルにアクセス |
| `[gamemode].controlpanel.panel.<suffix>` | — | カスタムパネル（指定サフィックス）にアクセス |

`[gamemode]` をゲームモード名の小文字に置き換えてください。例: `bskyblock`、`acidisland`、`aoneblock`、`caveblock`、`skygrid`。

!!! note "注意"
    プレイヤーが複数のパネル権限を持っている場合、アクセス可能なもののうち `defaultPanel: true` が付いた最初のパネルが表示されます。ワイルドカード `*` 権限を持っている場合は、最初に定義されたデフォルトパネルが使用されます。

## 設定

ControlPanel は 2 つのファイルを使用します:

- `config.yml` — 一般的なアドオン設定
- `controlPanelTemplate.yml` — パネルとボタンの定義

どちらも `plugins/BentoBox/addons/ControlPanel/` に配置されています。

### config.yml

メイン設定ファイルには 1 つの設定があります:

??? note "disabled-gamemodes"
    ControlPanel が動作しない GameMode アドオン名のリスト。ControlPanel はこれらのゲームモードにフックしません。

    デフォルト: `[]`

    例:
    ```yaml
    disabled-gamemodes:
      - BSkyBlock
      - AcidIsland
    ```

??? note "template-file"
    パネルのテンプレートファイルです。パネルが最初に作成されるときに読み込まれ、`/{admin} bentobox reload` するたびに再読み込みされるため、編集してリロードすれば変更が反映されます。アドオンフォルダ（`plugins/BentoBox/addons/ControlPanel/`）に配置してください。リロード、管理者の `import` コマンド、初回作成のいずれもこの設定に従うため、独自のファイルを指定できます。

    デフォルト: `controlPanelTemplate.yml`

### controlPanelTemplate.yml

このファイルはすべてのコントロールパネルとボタンを定義します。編集後、`/{admin} bentobox reload` または `/{admin} cp import` で変更を読み込みます。

!!! warning "リロードで保存済みパネルが置き換えられます"
    パネルは BentoBox のデータベースに保存されています。リロードするたびに、各ゲームモードの保存済みパネルがすべて消去され、テンプレートから再インポートされます。テンプレートから削除したパネルも消え、データベースのみにあったものは失われます — 変更はすべてテンプレートファイルに保存してください。

#### パネル構造

```yaml
panel-list:
  <panel-key>:
    defaultPanel: true|false
    panelName: '<title>'
    permission: '<suffix>'
    buttons:
      <slot>:
        name: '<display name>'
        material: MATERIAL_NAME
        icon: 'namespace:item_id'
        itemsadder: 'namespace:item_id'
        description: |-
          line one
          line two
        command: '<left-click command>'
        right_click_command: '<right-click command>'
        shift_click_command: '<shift+left-click command>'
```

#### パネルフィールド

| フィールド | 型 | 説明 |
|---|---|---|
| `defaultPanel` | boolean | 特定のパネル権限を持たないプレイヤーに表示する場合は `true` |
| `panelName` | string | インベントリ GUI のタイトル。`&` カラーコード対応 |
| `permission` | string | `[gamemode].controlpanel.panel.<suffix>` に追加されるサフィックス。この権限を持つプレイヤーに表示 |

#### ボタンフィールド

| フィールド | 必須 | 説明 |
|---|---|---|
| `slot` | はい | スロット番号（0〜53）。`"0-8"` のように範囲指定で複数のスロットに同じボタンを配置可能 |
| `name` | はい | ボタンの表示名。`&` カラーコード対応 |
| `material` | いいえ | バニラの Minecraft マテリアル（例: `GRASS_BLOCK`）。フォールバックアイコン |
| `icon` | いいえ | BentoBox `ItemParser` 形式（例: `minecraft:diamond_block`）。`material` より優先 |
| `itemsadder` | いいえ | [ItemsAdder](https://github.com/LoneDev6/ItemsAdder) カスタムアイテム ID（例: `iasurvival:ruby`）。ItemsAdder が必要。未インストール時は paper にフォールバック |
| `description` | いいえ | ボタン下の説明行。`&` カラーコード、複数行（`|-`）、PlaceholderAPI `%placeholders%`、`[gamemode]` 置換対応 |
| `command` | いいえ | 左クリック時のコマンド（他のクリックタイプのフォールバックとしても動作） |
| `right_click_command` | いいえ | 右クリック・Shift+右クリック時のコマンド。省略時は `command` にフォールバック |
| `shift_click_command` | いいえ | Shift+左クリック時のコマンド。省略時は `command` にフォールバック |

!!! info "アイコンの優先順位"
    複数のアイコンフィールドが指定されている場合、優先順位は `itemsadder` > `icon` > `material` です。何も設定されていない場合のデフォルトは `PAPER` です。

#### クリックタイプ

各ボタンはクリック方法によって異なる動作をします:

| クリックアクション | 使用するコマンド |
|---|---|
| 左クリック | `command` |
| 右クリック | `right_click_command`（フォールバック: `command`） |
| Shift + 左クリック | `shift_click_command`（フォールバック: `command`） |
| Shift + 右クリック | `right_click_command`（フォールバック: `command`） |
| その他のクリック | `command` |

#### コマンドプレースホルダー

`command`、`right_click_command`、`shift_click_command` フィールドで使用可能:

| プレースホルダー | 置換される値 |
|---|---|
| `[label]` | ゲームモードのプレイヤーコマンド（例: `island`、`ob`） |
| `[player]` | クリックしたプレイヤーの名前 |
| `[server]` | サーバーコンソールとして実行 |

#### 説明プレースホルダー

`description` フィールドで使用可能:

| プレースホルダー | 置換される値 |
|---|---|
| `[gamemode]` | ゲームモード名の小文字（例: `bskyblock`、`aoneblock`） |
| `%placeholder%` | PlaceholderAPI プレースホルダー |

#### スロットレイアウト

GUI はチェストインベントリです。各行は 9 スロット（0〜8）で、最大 6 行の 54 スロット（0〜53）:

```
行 1:  0  1  2  3  4  5  6  7  8
行 2:  9 10 11 12 13 14 15 16 17
行 3: 18 19 20 21 22 23 24 25 26
行 4: 27 28 29 30 31 32 33 34 35
行 5: 36 37 38 39 40 41 42 43 44
行 6: 45 46 47 48 49 50 51 52 53
```

`"0-8"` のような引用符付き範囲を使うと、1 行全体に同じボタンを配置できます。装飾的なボーダーに便利です。

## 例: デフォルトパネルと VIP パネル

2 つのパネルの例です。全プレイヤー用のデフォルトパネルとドナー用の VIP パネル。スロット範囲、複数クリックアクション、コンソールコマンド、PlaceholderAPI プレースホルダー、ItemsAdder アイコンを使用しています。

```yaml
panel-list:

  # Default panel — shown to all players
  default:
    defaultPanel: true
    panelName: '&0&l Control Panel'
    permission: 'default'
    buttons:

      # Decorative top border using a slot range
      "0-8":
        name: ' '
        material: BLACK_STAINED_GLASS_PANE
        description: ''
        command: ''

      # Go to island with multiple click actions
      9:
        name: '&a&l Go to Island'
        icon: minecraft:grass_block
        description: |-
          &7 Left-click: teleport to your island
          &7 Right-click: go to nether
          &7 Shift-click: set home
          &7 Island level: &e%Level_[gamemode]_island_level%
        command: '[label] go'
        right_click_command: '[label] go nether'
        shift_click_command: '[label] sethome'

      10:
        name: '&e&l Set Home'
        icon: minecraft:white_bed
        description: |-
          &7 Set your island home
          &7 to your current location.
        command: '[label] sethome'

      11:
        name: '&b&l Team'
        icon: minecraft:player_head
        description: |-
          &7 View and manage
          &7 your island team.
        command: '[label] team'

      13:
        name: '&6&l Settings'
        icon: minecraft:anvil
        description: |-
          &7 Configure your island
          &7 protection settings.
        command: '[label] settings'

      # Console command — runs as server, not player
      17:
        name: '&c&l Report Bug'
        icon: minecraft:writable_book
        description: |-
          &7 Opens a support ticket.
        command: '[server] ticket create [player] bug-report'

  # VIP panel — players need bskyblock.controlpanel.panel.vip
  vip:
    defaultPanel: false
    panelName: '&d&l VIP Control Panel'
    permission: 'vip'
    buttons:

      "0-8":
        name: ' '
        material: PURPLE_STAINED_GLASS_PANE
        description: ''
        command: ''

      9:
        name: '&a&l Go to Island'
        icon: minecraft:grass_block
        description: |-
          &7 Teleport to your island.
        command: '[label] go'

      # VIP exclusive — grants a kit via console
      13:
        name: '&d&l VIP Kit'
        icon: minecraft:chest
        description: |-
          &d VIP exclusive!
          &7 Claim your weekly VIP kit.
        command: '[server] kit vipweekly [player]'

      # ItemsAdder custom icon example
      14:
        name: '&6&l VIP Perks'
        itemsadder: 'iasurvival:vip_star'
        description: |-
          &7 Browse all your VIP perks.
        command: 'vipperks'
```

## ヒント

??? tip "装飾的なボーダーの作成"
    スロット範囲とガラスパネルでパネルのボーダーを作成できます。`command: ''` と `name: ' '` を設定してボタンをクリック不可にします:
    ```yaml
    "0-8":
      name: ' '
      material: BLACK_STAINED_GLASS_PANE
      description: ''
      command: ''
    ```

??? tip "コンソールとしてコマンドを実行する"
    コマンドの前に `[server]` を付けるとサーバーコンソールで実行されます。プレイヤーが直接実行できない権限が必要なキット付与、経済コマンド、管理者アクションに便利です:
    ```yaml
    command: '[server] give [player] diamond 64'
    ```

??? tip "ランク別の複数パネルを使用する"
    デフォルト、VIP、スタッフなど異なるグループ用に別々のパネルを作成できます。`bskyblock.controlpanel.panel.vip` や `bskyblock.controlpanel.panel.staff` のような権限で割り当てます。各グループに合わせたパネルが表示されます。

??? tip "説明に PlaceholderAPI を使用する"
    ボタンの説明はパネルを開く度に PlaceholderAPI で処理されるため、常にライブデータが表示されます。プレースホルダー名に `[gamemode]` を使うと、同じテンプレートが複数のゲームモードで使えます:
    ```yaml
    description: |-
      &7 Level: &e%Level_[gamemode]_island_level%
      &7 Rank: &6%Level_[gamemode]_island_rank%
      &7 Balance: &a%vault_balance%
    ```

??? tip "変更後のリロード"
    `controlPanelTemplate.yml` を編集した後、`/{admin} bentobox reload` を実行します（テンプレートが再インポートされます）。または `/{admin} cp import` でインポートします。`config.yml` を変更した場合も `/{admin} bentobox reload` を使用してください。

## よくある質問

??? question "ControlPanel を変更するにはどうすればいいですか？"
    パネルはデータベースに保存されていますが、テンプレートファイルで編集します。`controlPanelTemplate.yml` を変更したら `/{admin} bentobox reload` または `/{admin} controlpanel import` を実行します。追加のテンプレートファイルを作成して名前でインポートもできます: `/{admin} controlpanel import myPanels`。または `template-file` 設定オプションで独自のファイルを指定できます。

??? question "ユーザーごとに異なるパネルを設定できますか？"
    はい。テンプレートファイルで複数のパネルを定義し、それぞれ異なる `permission` サフィックスを付けます。その後プレイヤーに対応する権限（例: `bskyblock.controlpanel.panel.vip`）を割り当てます。特定のパネル権限を持たないプレイヤーには `defaultPanel: true` が付いたパネルが表示されます。

??? question "どのアイコンタイプがサポートされていますか？"
    3 つのタイプが優先順位で処理されます: ItemsAdder カスタムアイテム（`itemsadder`）、BentoBox ItemParser 形式（`icon`）、バニラ Minecraft マテリアル（`material`）。何も指定されていない場合のデフォルトは paper です。

??? question "コンソールとしてコマンドを実行できますか？"
    はい。コマンドの前に `[server]` を付けるとコンソールで実行されます。`[player]` でクリックしたプレイヤーの名前を挿入できます。例: `[server] give [player] diamond 64`。

??? question "クリック方法によって異なる動作をするボタンを作れますか？"
    はい。各ボタンは最大 3 つのコマンドをサポート: 左クリック用の `command`、右クリック用の `right_click_command`、Shift+左クリック用の `shift_click_command`。設定されていない場合は `command` にフォールバックします。

??? question "機能 X を追加してもらえますか？"
    [こちら](https://github.com/BentoBoxWorld/ControlPanel/issues)のリストに追加してください。

## 変更履歴

!!! warning "v1.16.1 の新機能 — リロードで保存済みパネルが上書きされるようになりました"
    **リリース日:** 2026 年 9 月 2 日

    互換性: BentoBox 2.7.1 以降（3.7.4 で Minecraft 1.21.4 で確認）· Minecraft 1.21.4 – 26.2 · Java 21

    - 🔺 ⚙️ **`bbox reload` がテンプレートを再インポートするようになりました。** `controlPanelTemplate.yml` を編集してリロードしても何も起こりませんでした。パネルはデータベースに存在し、テンプレートは初期化に一度だけ使われたためです。リロードは各アクティブなゲームモードの保存済みパネルをすべて削除し、テンプレートから再インポートするようになったため、`cp import` なしにテンプレート編集が反映されるようになりました。テンプレートから削除されたパネルも消えるようになります。
    - ⚙️ **新しい `template-file` 設定オプション**（デフォルト `controlPanelTemplate.yml`）。リロード、初期化、管理コマンド `import` すべてがこれに従うため、独自のファイルを指定できます。
    - 🔺 **BentoBox の最小バージョンを 2.7.1 に引き下げました。** 1.16.0 は 3.10.0 の `api-version` を宣言していましたが、コードには必要ありませんでした。BentoBox 3.10+ が動作しないサーバー（特に Minecraft 1.21.4 で上限が BentoBox 3.7.4）では BentoBox が拒否（`INCOMPATIBLE`）していました。これらのサーバーは現在の ControlPanel が使えるようになりました。
    - 🔡 繁体字中国語（`zh-TW`）翻訳を更新しました。

    🔺 **リロードで保存済みパネルが上書きされます。** データベースのみのパネル変更（`controlPanelTemplate.yml` に含まれていないもの）に依存している場合は、アップデート前にテンプレートに入れてください。さもないと次のリロード時に失われます。新しい `template-file` キーは自動的に `config.yml` に追加されます。既存のインストールは何も変わらず動き続けます。

    [Release v1.16.1](https://github.com/BentoBoxWorld/ControlPanel/releases/tag/1.16.1)

## 翻訳

{{ translations("ControlPanel") }}
