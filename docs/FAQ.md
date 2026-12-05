# FAQ

このFAQは、[BentoBox Discord](https://discord.bentobox.world)の`#support-en`チャンネルで質問が寄せられた頻度順に並んでいます。最もよくある質問がトップにあり、まれな質問やレガシーな問題は下部にまとめられています。

!!! info "診断チートシート — ヘルプを求める*前に*実行してください"
    - `/bentobox version` — BentoBoxおよびアドオンのバージョンとサーバービルドを表示します
    - `/[admin_command] why <player>` — プレイヤーの操作をブロックしているBentoBoxフラグ（もしあれば）を正確に説明します。「ブロック/設置/インタラクトができない」という報告をデバッグする最速の方法です
    - `/papi parse me <placeholder>` — PlaceholderAPIのプレースホルダーがサーバーで実際に解決されるか検証します

## 目次

- [インストールとバージョン](#インストールとバージョン)
- [ワールドと生成](#ワールドと生成)
- [モブ、スポーン、エンティティ](#モブスポーンエンティティ)
- [島：サイズ、保護、リセット](#島サイズ保護リセット)
- [チーム、コープ、ビジター](#チームコープビジター)
- [プレースホルダー](#プレースホルダー)
- [AOneBlock](#aoneblock)
- [Levelアドオン](#levelアドオン)
- [Challengesアドオン](#challengesアドオン)
- [データベースとストレージ](#データベースとストレージ)
- [カスタマイズ：ロケール、色、ブループリント](#カスタマイズロケール色ブループリント)
- [その他](#その他)
- [APIとアドオン開発](#apiとアドオン開発)
- [あまり一般的でない / レガシーな問題](#あまり一般的でないレガシーな問題)
- [ソース](#ソース)

## インストールとバージョン

### BentoBox、BSkyBlock、その他のアドオンをどうインストールしますか？

最も簡単な方法は、[https://download.bentobox.world](https://download.bentobox.world)からBentoBoxとアドオンの「パック」をダウンロードすることです。
他の方法については[このチュートリアル](BentoBox/Install-Bentobox.md)もご覧ください。
**コミュニティへようこそ！**

### Minecraftのバージョンに合うBentoBoxのバージョンはどれですか？

BentoBoxのメジャーバージョンはMinecraftのバージョンに対応しています：

- **BentoBox 3.x** — Minecraft **1.21.3以降**
- **BentoBox 2.7** — Minecraft **1.21.1**
- **BentoBox 2.6** — Minecraft **1.20.6**

サーバーのMinecraftバージョンをアップグレードするなら、BentoBox（及び対応するアドオン）も一緒にアップグレードしてください。逆も同じです。新しいBentoBoxを古いMinecraftで使うと起動に失敗し、古いBentoBoxを新しいMinecraftで使うと、パーティクルエラーが出たり、「コマンドの実行中に内部エラーが発生しました」とか、GUIがおかしくなったりします。旧バージョンは各プロジェクトのGitHubの*Releases*ページからリンクされています。

### BentoBoxのバージョンに合うアドオンのバージョンはどれですか？

リリースノートが同じBentoBoxのメジャーバージョンを対象としているアドオンを選んでください。一番簡単な方法は[https://download.bentobox.world](https://download.bentobox.world)から「パック」をダウンロードすることです。いつも互換性のあるセットが入っています。BentoBox 3.xとBentoBox 2.x用のアドオンを混ぜて使うと、プラグインが読み込まれない最大の原因になります。

### 島を作ろうとすると「コマンドの実行中に内部エラーが発生しました」と表示されます

ほとんどの場合、BentoBox/Minecraftバージョンの不一致です（上記参照）。`/bentobox version`を実行し、BentoBoxのメジャーバージョンがMinecraftバージョンと一致することを確認してください。一致している場合は、問題を報告する際にサーバーの完全なログ（チャットのエラーだけでなく）を共有してください。

## ワールドと生成

### BentoBoxワールドをサーバーのデフォルトワールドにするにはどうすればいいですか？

[BentoBoxワールドをサーバーのデフォルトワールドに設定する](BentoBox/Set-a-BentoBox-world-as-the-server-default-world.md)の手順を順番に実行してください。よく見落とされるのは、(1)`bukkit.yml`でワールドの正しいジェネレーターを設定すること、(2)`server.properties`の`level-name`をBentoBoxワールド名に設定することです。どちらかを省略するとスーパーフラットのチャンクが生成されます。詳しくはこのページ下部の[スーパーフラットのチャンクが生成されています](#スーパーフラットのチャンクが生成されています)をご覧ください。

### 同じサーバーで2つのゲームモード（例：BSkyBlockとBoxed）を実行できますか？

はい — 同じワールドに2つのゲームモードを実行することはできませんが、すべてのBentoBoxゲームモードアドオンはそれぞれ独自のワールドを作成・管理するため、複数のゲームモードアドオンを並べてインストールするだけで、複数のワールドセットが作成されます。プレイヤーは関連する`/island`（または`/box`、`/ob`など）コマンドでどれをプレイするか選べます。ゲームモードを削除するには、アドオンのjarを削除するだけです。ワールドフォルダの削除は任意です。

### BentoBoxを完全にリセット / すべての島を削除するにはどうすればいいですか？

サーバーを停止し、ゲームモードのワールドフォルダ（例：`bskyblock_world`、`bskyblock_world_nether`、`bskyblock_world_the_end`）を削除し、`plugins/BentoBox/database/Island/`と`plugins/BentoBox/database/Players/`の対応するファイル（またはSQLを使用している場合は対応する行）を削除してください。次回起動時にBentoBoxが新しくすべてを再生成します。

### 島の距離を変更するにはどうすればいいですか？

すべてのゲームモードには、プレイヤー島間の距離の設定があります。BSkyBlockでは`distance-between-islands`と呼ばれ、config.ymlファイルにあります：

```
# Radius of island in blocks. (So distance between islands is twice this)
  # It is the same for every dimension : Overworld, Nether and End.
  # This value cannot be changed mid-game and the plugin will not start if it is different.
  # /!\ BentoBox currently does not support changing this value mid-game. If you do need to change it, do a full reset of your databases and worlds.
  distance-between-islands: 400
```

BSkyBlockの場合、デフォルト値は400です。つまり、プレイヤーは互いに800ブロック離れてスタートします。また、プレイヤーの保護エリアは最大400まで拡大できます。

ほとんどの場合、デフォルト設定で十分です。ただし、プレイヤーをさらに離したい、または近くしたい管理者もいます。どちらの値を選んでも、ゲームが動き始めたら**この値は変更できません**。変更しようとすると、BentoBoxは起動を拒否し、以下のような警告をコンソールに表示します：

```
[14:08:20 ERROR]: [BentoBox] *****************CRITIAL ERROR!******************
[14:08:20 ERROR]: [BentoBox] Island distance mismatch!
World 'bskyblock_world' distance 800 != island range 400!
Island ID in database is BSkyBlock99ea1c15-f5f8-410a-9019-d6b843a5a254.
Island distance in config.yml cannot be changed mid-game! Fix config.yml or clean database.
[14:08:20 ERROR]: [BentoBox] Could not load islands! Disabling BentoBox...
[14:08:20 ERROR]: [BentoBox] *************************************************
```
これは保護機構です。値を変更したまま続行させてしまうと、島が重なり合う可能性があって、プレイヤーが大変困るからです。

**サーバーを始めたばかりです！この値を変更してデータベースをきれいにするにはどうすればいいですか？**

デフォルトのJSONデータベース（フラットファイル）を使用していると仮定します。以下の手順に従ってください：

1. サーバーを停止する
2. 島の距離のconfig.yml値を希望の値に変更する
3. 他のBentoBoxゲームが動いていない、またはすべてをリセットしたい場合は、`plugins/BentoBox/database`と`plugins/BentoBox/database_backup`フォルダを削除する
4. ゲームモードが作ったワールドを削除する。BSkyBlockの場合、デフォルトではサーバーフォルダ内の`bskyblock_world`、`bskyblock_world_nether`、`bskyblock_world_the_end`フォルダです
5. サーバーを再起動する

既に他のBentoBoxゲームモードが動いている場合は、少し複雑になります：
1. サーバーを停止する
2. 島の距離のconfig.yml値を希望の値に変更する
3. `plugins/BentoBox/database/Island`フォルダを開き、ゲームモード名で始まるすべてのファイルを削除する（例：`BSkyBlock99ea1c15-f5f8-410a-9019-d6b843a5a254.json`）
4. ゲームモードが作ったワールドを削除する。BSkyBlockの場合、デフォルトではサーバーフォルダ内の`bskyblock_world`、`bskyblock_world_nether`、`bskyblock_world_the_end`フォルダです
5. サーバーを再起動する

MySQLなどの他のデータベースを使用している場合も手順は同じですが、データベース、テーブル、またはエントリを削除するためにSQLコマンドを使用する必要があります。

### ネザーポータルを互いにリンクさせるにはどうすればいいですか？

BentoBoxはネザーポータルをきちんとリンクできます。ただしserver.propertiesの`allow-nether`が有効で、bukkit.ymlの`allow-end`が有効な場合だけです。

ネザーポータルのリンクを有効にするには、ゲームモードのconfigで`create-and-link-portals`オプションを見つけて`true`に設定してください。

適切なエンドの黒曜石プラットフォーム（バニラのエンドのような）を作成するには、`create-obsidian-platform`オプションを`true`に設定してください。

`create-obsidian-platform`が`false`の場合、BentoBoxはプレイヤーがエンドのどこに到着したかをチェックします。床がない場合は、最も近い安全なスポットに送信され、その後最も高いブロックに送信され、どちらもない場合は小さなポッドを構築するため、プレイヤーはボイドに落ちることはできません。

これらのオプションを有効にすると、バニラのMinecraftと同じように、無限の黒曜石生成をプレイヤーに利用されることに気をつけてください。

### Boxedでの構造物生成を無効にするにはどうすればいいですか？

Boxedの`config.yml`に`structures`リストがあります。そのリストからエントリを削除すると、新しく作成されるボックスエリアでその構造物が生成されなくなります。既存のボックスは影響を受けません。

### BentoBoxでMultiverseを使用できますか？

Multiverseはほぼ全てのゲームモードで動きますが、**BoxedとPoseidon**は除きます。これらは`bukkit.yml`で独自のワールドジェネレーターを指定する必要があります。Multiverseでこれらを使うと、ワールドが正しく生成されません。代わりにMyWorldsが使えます。

### 他のプラグインがスタートアップ時にBentoBoxワールドを見つけられないのはなぜですか？

BentoBoxは独自のゲームモードワールドを作成して読み込みます。Multiverseに登録するときは、Multiverseが先に読み込まないように`auto-load: false`にします。ところが、タイミングが問題です。BentoBoxは最初のサーバーティックでワールドを読み込み、**その時点ではすべてのプラグインの起動が終わっています**。ホログラム、NPC、ワープ、スタートアップ時に位置を読み込むプラグインなど、Multiverse起動時にワールドが存在してることを前提にしてるプラグインは、BentoBoxワールドを見つけられずに失敗するかもしれません。

そうなった場合は、各BentoBoxワールド（ネザーとエンドも含めて）の`auto-load`をオンにして、Multiverseに先読みさせてください。

```
/mv modify bskyblock_world set auto-load true
/mv modify bskyblock_world_nether set auto-load true
/mv modify bskyblock_world_the_end set auto-load true
```

自分のワールド名に置き換えてください。`plugins/Multiverse-Core/worlds.yml`に一覧があります。

BentoBoxはワールドを初回登録するときのみ`auto-load: false`に設定するため、この設定は再起動後も保持されます。

!!! warning "Boxed向けではありません"
    これをするのはBSkyBlock、AcidIsland、CaveBlock、AOneBlockなど、Multiverseが有効化される前にワールドジェネレーターが準備されているゲームモードのみにしてください。Boxedではしないでください。そのジェネレーターはBentoBoxが最初に作成する必要があるシードワールドに依存しているため、Multiverseで早期ロードされたBoxedワールドは正しく生成されません。

## モブ、スポーン、エンティティ

### 魚、イルカ、タコがy=-63の岩盤付近にしかスポーンしないのはなぜですか？

これは[Mojangのフラットワールドのバグ](https://github.com/BentoBoxWorld/BentoBox/issues/2593)で、Minecraft 1.21.2以降に影響します。水生モブはフラットワールドの底付近にしかスポーンしません。新しく作成されたBentoBoxワールドにはワークアラウンドが含まれています。既存のワールドはワールドのレベルデータのNBT手動編集が必要です。ゲーム内での修正方法はありません。

### 島にモブがまったくスポーンしないのはなぜですか？

`/op`を実行し、島に立ちながらサーバーコンソールを確認してください：

1. BentoBoxは、どのプラグインがスポーン をキャンセルしたか表示します。何も出ない場合は、Minecraftが最初からスポーンしようとしていません。`bukkit.yml`の`spawn-limits`と`gamerule`を確認し、ワールドプラグイン（Multiverse、MyWorlds など）と`/[admin_command]`の設定を確認してください。
2. ゲームモードの`config.yml`の`world.spawn-limits`セクションを確認してください。
3. 敵対モブに攻撃されないビジタープレイヤーの場合、*Visitor protection*フラグを確認してください。

## 島：サイズ、保護、リセット

### プレイヤーの島サイズを増やすにはどうすればいいですか？

各島には保護エリアがあります。保護エリアは島間の距離まで増やすことができます。3つのメカニズムがあり、いくつかのゲームモード（特にBoxed）では互いに排他的なため、1つを選ぶ必要があります：

- **パーミッション** — `[gamemode].island.range.<number>`（例：`bskyblock.island.range.150`）を付与します。パーミッションはプレイヤーがログインしたときだけチェックされるので、オーナーが再ログインしないと反映されません。島のオーナーが変わると、島の範囲は新しいオーナーのパーミッションに合わせて調整されるか、新しいオーナーにパーミッションがなければデフォルト範囲に戻ります。
- **管理者コマンド** — `/[admin_command] range set <player> <number>` — 即座に適用されます。
- **アドバンスメント（Boxedのみ、デフォルト）** — オーナーがアドバンスメントを解除するとボックスが成長します。Boxedでコマンドまたはパーミッションを使用するには、Boxedのconfigで`ignore-advancements: true`に設定してください。

保護範囲はゲームモードの`distance-between-islands`値を超えることはできません。保護範囲は島全体に適用されます。

### 再起動のたびにBoxedエリアがデフォルトに縮小してしまいます

これはアドバンスメントモードの動作です。起動時にBentoBoxはオーナーが解除したアドバンスメントの数からボックスサイズを再計算します。オーナーにアドバンスメントを追加するか、Boxedのconfigで`ignore-advancements: true`に設定し、コマンド/パーミッションを使用してください。

### 近隣の島をプレイヤーに見えなくするにはどうすればいいですか？

隣を隠す`distance-between-islands`の最小値は：

```
distance-between-islands ≥ max_protection_range + (server view-distance × 16) / 2
```

例えば、最大保護範囲50（100×100島）と11チャンクのビュー距離の場合：

```
distance-between-islands ≥ 50 + (11 × 16) / 2 = 138
```

`distance-between-islands`は完全リセットなしにゲーム中に変更することはできません（[島の距離を変更するにはどうすればいいですか？](#島の距離を変更するにはどうすればいいですか)参照）。

### 島のアップグレードを販売したり、プレイヤーがお金を払って島を拡張できるようにするには？

BentoBoxには組み込みのショップはありません。`#support-en`のピン留めメッセージに2つのコミュニティレシピが書いてあります：(1) Vault経済と[Upgradesアドオン](addons/Upgrades/index.md)を組み合わせる方法、(2) 購入時に`[gamemode].island.range.<number>`パーミッションをつける外部GUIショッププラグインを使う方法です。

### 島の境界は新しいサイズを表示しているのに、プレイヤーがそこに建てられないのはなぜですか？

見た目の境界線は保護範囲にあります。プレイヤーに大きな範囲のパーミッションを付与してもまだ再ログインしていなければ、境界線は前の半径のままです。再ログインしてもらうか、管理者rangeコマンド（即座に反映されます）で対応してください。

### 島を削除したのにブロックがまだ残っています — 「この島は削除対象としてマークされており、リージョンのクリーンアップを待っています」

これはバグじゃなくて、そういう仕様です。`/[admin_command] delete <player>`（と`/island reset`）は島をデータベースからすぐに削除するので、プレイヤーはすぐに新しい島を作れます。でも**ブロックはすぐに消えるんじゃなくて、次のハウスキーピング処理（デフォルトでは24時間ごと）で片付けられます**。それまでの間、そのエリアは「削除済み」の印がついて、*リージョンのクリーンアップを待っています*というメッセージが出ます。

片付けが遅れるのは、BentoBoxが下層のリージョンファイル自体を削除する必要があるからで、1つのリージョンには**複数の島**が詰まってることがあるんです。BentoBoxはリージョンの中に**生きてる島が1つもなくなった**時だけそのリージョンファイルを削除するので、削除された島と同じリージョンにまだ活動してる隣の島がある場合、その隣の島も片付けられるまでマップに残ります。

早く対処するには：

- **今すぐスイープを強制実行する：** `/bbox admin purge deleted` を実行します。リージョンファイルが空になったソフト削除済みの島をすべて回収します — 存続している島とリージョンを共有している島はスキップされます。
- **リージョンを共有していて、すぐに消したい場合：** **WorldEdit**（`//pos1`/`//pos2`/`//set air`）でブロックを手動で削除するか、チャンクを再生成してください。島はすでにデータベースから消えているため、これは純粋に見た目上のブロック除去です。
- **パージ後にサーバーを再起動**して、Paperのチャンクキャッシュがクリアされ、空のエリアが表示されなくなるようにしてください。

完全なライフサイクルについては、[島削除（管理者）](BentoBox/About/IslandManagement.md#deleting-islands)を参照してください。

## チーム、コープ、ビジター

### チーム、コープ、トラスト、ビジットの違いは何ですか？

- **ビジター** — 他人の島にテレポートまたは歩いてやってきたプレイヤー。デフォルトではほとんどのブロックのブレイク、設置、インタラクトができません。
- **コープ** — `/island coop <player>`で一時的に付与されるアップグレード。プレイヤーがログオフするまで持続します（設定可能）。コープランクは*設定 → 保護*で調整できます。
- **トラスト** — `/island trust <player>`で付与される永続的なアップグレード。ログアウトしても持続します。
- **チームメンバー** — `/island team invite <player>`で付与されます。招待されたプレイヤーは受け入れる必要があり、**その過程で自分の島を失います**。島のオーナーは1人だけです。チームメンバーはオーナーではありません。
- **オーナー昇格** — `/island team setowner <player>`でオーナーシップを移転します。

これらすべてについて、各保護アクションに必要なランクは、島の`設定`GUIの*保護フラグ*と*コマンドランク*タブで設定されています。

### 島を渡さずに誰かに建築を手伝ってもらうにはどうすればいいですか？

**トラスト**を使ってください。トラストはログアウトしても持ち続けて、島設定メニューでトラスト対象のプレイヤーに何ができるかを細かく指定できます。

## プレースホルダー

### チャット/タブ/スコアボードにBentoBoxのプレースホルダーを表示するには？

[PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)がインストールされていて、PlaceholderAPI対応のチャット/タブ/スコアボードプラグインが必要です。使えるプレースホルダーの全リストは[プレースホルダー](BentoBox/Placeholders.md)を見てください。プレースホルダーが動いてるか確認するには、これを実行してください：

```
/papi parse me %bentobox_island_name%
```

値が返ってきたら、プレースホルダーは正常です。問題はチャット/タブ/スコアボードプラグインの設定にあります。

### `%Level_<gamemode>_island_level%`が空で返ってくるのはなぜですか？

以下の3点を順番に確認してください：

1. Levelアドオンがインストールされ、そのゲームモードで有効になっている。
2. プレイヤーが少なくとも1回`/[player_command] level`を実行している。デフォルトではプレイヤーがコマンドを実行した時のみレベルが計算されます（ログイン時に計算するにはLevelアドオンのconfigで`calculate-level-on-login`を有効にしてください）。
3. そのプレイヤーが実行したときに`/papi parse me %Level_<gamemode>_island_level%`が数値を返す。はいの場合、問題はBentoBoxではなくチャット/タブプラグインにあります。

## AOneBlock

### フェーズにカスタムブロック（またはItemsAdder / Oraxenブロック）を追加するには？

`plugins/BentoBox/addons/AOneBlock/phases/`内の該当フェーズファイルを編集してください。フェーズファイルはレガシーショート構文または明示的な`block-data`構文を使用します。[AOneBlockフェーズ設定ファイル](gamemodes/AOneBlock/index.md#phase-config-files)の例を参照してください。ItemsAdder / Oraxenブロックには実際のブロック形式（アイテム形式ではなく）が必要で、フェーズエントリは基礎となる名前空間IDを持つ`block-data`を使用する必要があります。

### フェーズチェストのルートを編集するには？

チェストを置き、欲しいアイテムを入れてから、チェストを見て`/[admin_command] setchest`を実行してください。チェストの中身（およびコンテナNBT）がフェーズファイルに書き込まれます。

### プレイヤーが最初の参加時に島の代わりにワールドスポーンにスポーンします — どうすればいいですか？

AOneBlockの`config.yml`で、*最初のログイン時に島を作成*オプションを有効にしてください。これがないと、初めて参加するプレイヤーはサーバースポーンに移され、`/island create`を手動で実行する必要があります。

### 大型モブがスポーンするとマジックブロックが近くのブロックを破壊するのはなぜですか？

そういう仕様です。AOneBlockはスポーンするエンティティのバウンディングボックス内のブロックをクリアしるので、プレイヤーがマジックブロックを上から塞ぐことができません（そうしないとスポーンしたモブが即死しちゃいます）。AOneBlockのconfigで`mobs-clear-blocks: false`に設定すると無効にできますが、その分プレイヤーの悪用を許すことになります。

## Levelアドオン

### レベルがリアルタイムで更新されないのはなぜですか？

島レベルはプレイヤーが`/[player_command] level`を実行したときか、Levelアドオンのconfigで`calculate-level-on-login`を有効にしてるときはログイン時にだけ計算されます。リアルタイム更新はしません。ブロックが変わるたびに島全体を再計算するのは重すぎますから。

### カスタムOraxen / ItemsAdder / カスタムブロックがカウントされないのはなぜですか？

Levelアドオンは`blockconfig.yml`に書いてあるブロックだけをカウントします。アイテムアダープラグインのカスタムブロックは、スコア値を一緒に指定して明示的に追加する必要があります。エントリがなければ、基礎になるベースブロック の値を使い（それもなければ0）ます。

### BoxedでLevelアドオンを使うべきですか？

一般的にいいえ。Boxedのワールドは地形で事前に埋められているため、島の「レベル」はプレイヤーが建てたものではなく、下のチャンクに支配されてしまいます。プレイヤーの努力を実際に反映するボイド系ゲームモード（BSkyBlock、AOneBlock、AcidIsland）で使用してください。

## Challengesアドオン

### `/[admin_command] challenges`を実行したらメニューが空でした — デフォルトのチャレンジを取得するには？

メニューを開き、*ライブラリ*をクリックして、デフォルトのチャレンジセット（例：BSkyBlock用の「default」）を選び、チャットで`confirm`と入力して確認してください。デフォルトのチャレンジはアドオンに同梱されていますが、自動的には読み込まれません。ゲームモードごとに一度インポートする必要があります。

### 別のワールド/オーバーワールドからチャレンジを実行できますか？

いいえ。チャレンジは作成されたゲームモードのワールドにバインドされています。オーバーワールドでクエスト系のコンテンツが必要な場合は、別のクエストプラグインが必要です。

## データベースとストレージ

### どのバージョンのデータベースが必要ですか？

最小必要バージョン：

* **MySQL** 5.7以降
* **MariaDB** 10.2.3以降
* **MongoDB** 3.6以降
* **SQLite** 3.28以降
* **PostgreSQL** 常に最新版が推奨

### ワールドサイズが大きくなりすぎたらどうすればいいですか？

BentoBox のワールドフォルダが大きくなりすぎたら、**パージ**を実行してください。パージは基本機能で、BentoBox がリージョン（`.mca`）ファイルを直接削除するので、Regionerator みたいなサードパーティツールは要りません。

容量を食ってる主な理由は、(1) リセット後に残った古い島リージョン、(2) 二度と来ないプレイヤーが作ったチャンク。これを取り戻す方法は2つあります：

**自動ハウスキーピング（デフォルトで有効）。** 島がリセットされると *ソフト削除* され、スケジュールされたスイープがバックグラウンドでそのリージョンファイルを回収します。これは BentoBox の `config.yml` の `island.deletion.housekeeping` で制御します：

```yaml
island:
  deletion:
    housekeeping:
      deleted-sweep:        # 削除フラグが立てられた島（例：リセット）のリージョンを回収
        enabled: true       # デフォルトで有効
        interval-hours: 24
      age-sweep:            # リセットの有無に関わらず、長期間アクセスのないリージョンを回収
        enabled: false      # デフォルトで無効 — 最も積極的にサイズを抑えたい場合は有効化
        interval-days: 30
        min-age-days: 60
```

**手動パージ** — コンソールまたはゲーム内から必要に応じて実行します：

- `/[admin_command] purge deleted` — すでに削除フラグが立てられたすべての島（リセット、`/[admin_command] delete`）のリージョンファイルを即座に回収します。
- `/[admin_command] purge <days>` — オーナーが `<days>` 日間ログインしておらず、リージョンファイルがその日数以上経過している島のリージョンを回収します。
- `/[admin_command] purge unowned` — 所有者のいないすべての島を削除可能としてフラグを立て、次回のスイープで削除されるようにします。

注意事項：

- **大型のパージの後はサーバーを再起動してください。** ファイルはディスクからすぐ削除されますが、Paper は最近読んだチャンクをメモリにキャッシュしています。再起動するとキャッシュがクリアされて、容量が完全に空きます。
- パージ保護された島、スポーン島、あと（Level アドオン使用時）パージレベルを超える島は常にスキップされます。
- **必ず事前にワールドフォルダをバックアップしてください。**

### MariaDB vs MySQL — 違いはありますか？

はい。BentoBoxの`config.yml`で正しい`database`タイプを指定する必要があります。サーバーが MariaDB なら`MARIADB`を、MySQL なら`MYSQL`を選んでください。ワイヤプロトコルは似てますが、JDBC ドライバーと予約語が違うので、混ぜると起動時に接続エラーか実行エラーが出ます。

### JSONからMySQL/MariaDBへ移行するにはどうすればいいですか？

[データベース移行](BentoBox/Database-transition.md)を見てください。簡単に言うと：サーバーを停止して、`config.yml`でデータベースタイプを変えて、`database-transition`を有効にしてサーバーを起動します。BentoBox は起動時に全レコードを新しいデータベースにコピーしてから、`database-transition`を無効にして再起動します。

## カスタマイズ：ロケール、色、ブループリント

### 独自のカスタム島を作るにはどうすればいいですか？

これを**ブループリント**って言って、**独自のスキーマ形式**です。
[ブループリントページ](BentoBox/Blueprints.md)に、ブループリント を始めるのに必要な情報とカスタマイズのコツが書いてあります。
[このビデオ](https://youtu.be/4gvaG89uxAs)も参考になるかもしれません。ちょっと古いですが、数分で最初のブループリントが作れます。

### 島作成メニューをもっと大きく（5行または6行）することはできますか？

はい。島作成メニュー（とプレイヤーが島をリセットするときのメニューも）は、[カスタマイズできるGUI](Tutorials/generic/Bigger-Create-Island-Menu.md)で動く`island_creation_panel.yml`テンプレートです。メニューを高くしたいだけなら、6行（54スロット）パネルにして`force-shown: 6`を足します。*もっと島バンドルを一度に見たい*なら、新しい行に`blueprint_bundle_button`エントリを追加する必要があります。`force-shown`だけじゃ空の行を開くだけです。6行（54スロット）が Minecraft のチェストGUIの上限です。6行の例と置き方は[島作成メニューを大きくする](Tutorials/generic/Bigger-Create-Island-Menu.md)を見てください。

### 言語文字列/メッセージを変更するには？

ロケールファイルは`plugins/BentoBox/locales/`（BentoBox本体）と`plugins/BentoBox/addons/<AddonName>/locales/`（各アドオン）にあります。該当する`<lang>.yml`ファイルを編集してください。1つの言語だけ使うなら、BentoBoxの`config.yml`で`default-language`を設定して、プレイヤーが言語を切り替えるパーミッションを削除してください。

### `[BentoBox]`チャットプレフィックスを変更するには？

`plugins/BentoBox/locales/en-US.yml`（またはお使いのロケール）の`prefixes:`のエントリを見てください。各アドオンもロケールファイルに独自のプレフィックスを持つことがあります。

### メッセージで16進数（RGB）カラーを使用するには？

`&#RRGGBB`を使ってください。例えばオレンジなら`&#ff8800Hello`。これはBentoBoxがカラーコードを受け付ける全ての場所で動きます。外部チャットフォーマッターによっては独自の16進構文が必要かもしれません。BentoBoxはそれを制御できません。

### BentoBoxを自分の言語に翻訳するにはどこで協力できますか？

[https://download.bentobox.world/translate.html](https://download.bentobox.world/translate.html) — 翻訳はCrowdinを通じて行われ、リリースビルドに自動的に取り込まれます。

## その他

### Magic Cobblestone Generatorが何もしないのはなぜですか？

プレイヤーはまず`/[player_command] generator`でジェネレーターを**オンにして**、GUIから選ぶ必要があります。オンにしないで溶岩と水を置いても、バニラの丸石しか生まれません。

### プレイヤーが待たないように島を事前生成するには？

組み込みのプリジェネレーターはありませんが、`/[admin_command] register <fakeplayer>`をスクリプトで実行すれば事前に島を作れます。チャンクのプリジェネレーションには Chunky みたいなサーバーサイドツールを使ってください。

## APIとアドオン開発

### BentoBox用のアドオンを書き始めるにはどうすればいいですか？APIはありますか？

はい、APIがあります。
アドオンの書き方はプラグインの書き方と非常に似ていますが、チーム、保護、コマンド、パネル、ペーストなど多くのAPIが利用できます。

[このチュートリアル](Tutorials/api/Create-an-addon.md)に従って最初のアドオンを作成してください！

## あまり一般的でない / レガシーな問題

このセクションの質問は今ではあまり出てきませんが、まだこの問題に当たるサーバーのために回答を残しています。

### スーパーフラットのチャンクが生成されています

*関連する問題：*
[BentoBox#1212](https://github.com/BentoBoxWorld/BentoBox/issues/1232)、
[BSkyBlock#247](https://github.com/BentoBoxWorld/BSkyBlock/issues/247)。

![スーパーフラットワールド](https://static.planetminecraft.com/files/resource_media/screenshot/1215/2012-04-15_205556_2000620.jpg)
*スーパーフラットワールド。（クレジット：[1213videogamer on PlanetMinecraft](https://www.planetminecraft.com/member/1213videogamer/)）。*

ワールドにスーパーフラットのチャンクが生成されているのを確認したら、それはそのワールドのワールドジェネレーターが機能しなくなったためです。
これが発生する理由はいくつかあります。それらは発生頻度の順に並べられています。

**この状況が発生する前に作成したバックアップに戻すことを強くお勧めします**。
バックアップがない場合でも回復するための手順を提供していますが、**その効果を保証するものではありません**。さらに、これらのソリューションは**パフォーマンスやプレイヤーの島への影響を無視して、問題にできるだけ対処するように設計されています**。理解した上で使用してください。

手っ取り早い修正として、管理者設定コンソールにスーパーフラットチャンクを削除する設定があります。これは被害を修復するメインツールですが、根本的な原因を修正しない限り、ひどいラグを引き起こし、問題を適切に修正することはありません。

いずれにせよ、**ワールドへのさらなる被害を防ぐためにサーバーをすぐに停止してください**。

#### 原因

##### BentoBoxまたはゲームモードアドオンが動いていない

**なぜ？**

BentoBoxまたはゲームモードアドオンがサーバー上で有効になっていません。
サーバーや他のプラグインと互換性のないバージョンにBentoBoxまたはゲームモードアドオンを更新した場合に発生することがあります。

**解決策**

BentoBoxまたはゲームモードアドオンが有効でなくなった理由を調査してください。
起動時のエラーのためにログを確認してください。
どのプラグインが問題を引き起こしているかを見つけるために、プラグインを1つずつ追加しながらサーバーを起動してみてください。

##### `bukkit.yml`ファイルにこのワールドのジェネレーターが設定されていない

**なぜ？**

これはよくある状況です。
サーバーのデフォルトワールドをゲームモードアドオンのワールドに設定する際に、`bukkit.yml`ファイルでそのワールドの正しいジェネレーターを指定するのを忘れてしまいました。

**解決策**

[このチュートリアル](BentoBox/Set-a-BentoBox-world-as-the-server-default-world.md)の各ステップを丁寧に実行したか確認してください。

##### ゲームモードのconfigの`use-own-generator`オプションが`true`に設定されている

**なぜ？**

これはよくある間違いです。

ユーザーはこのオプションを「マジック」丸石ジェネレーターをアクティブ化するためのものと誤解する傾向があります（でも[それはアドオンです](addons/MagicCobblestoneGenerator/index.md)！）。
これは確かにこのオプションが設計されたものではなく、config ファイルでこのオプションを囲むコメントで明確に説明されています：

```yaml
# Use your own world generator for this world.
# In this case, the plugin will not generate anything.
# If used, you must specify the world name and generator in the bukkit.yml file.
# See https://bukkit.gamepedia.com/Bukkit.yml
use-own-generator: false
```

最終的には、`bukkit.yml`ファイルにワールド名とジェネレーターを指定するのを忘れた場合にも発生する可能性があります。

**解決策**

外部プラグインを使用してワールドを生成する予定がない場合は、このオプションを`false`に戻してください。

逆に、`bukkit.yml`ファイルにワールド名と対応するプラグイン名をジェネレーターとして指定していることを確認してください。

##### 別のプラグインがこのワールドのジェネレーターを制御しようとしている

**なぜ？**

非常にまれですが、まだ発生することがあります。

一部のプラグイン、特にワールド管理系（例：Multiverse）は、私たちのワールドのジェネレーターを上書きする可能性のある設定を持っていることがあります。

**解決策**

どのプラグインが問題を引き起こす可能性が最も高いかを見つけるために、すべてのプラグインを確認してください。
ワールドと連携するワールド管理プラグインやカスタムコードのプラグインを最初に調査してください。
開発者に問題を報告するか、関係する設定ファイルを修正してください。

##### BentoBoxまたはゲームモードアドオンにバグがある

**なぜ？**

*しまった！*

最近、これは非常にまれです。
しかし、それでも何らかの理由で発生することがあります。

**解決策**

これが実際にBentoBox関連のバグであることを確認してください：BentoBoxだけが残るまで、サーバーからプラグインを1つずつ削除してください。

問題が発生しなくなった場合は、別のプラグインが引き起こしていることを意味します。
その場合は、[このセクション](https://bentobox-world.readthedocs.io/en/latest/FAQ/#another-plugin-is-trying-to-control-the-generator-of-this-world)を参照してください。

問題がまだ発生している場合は、BentoBoxのバグです。
[バグトラッカーに報告してください](https://github.com/BentoBoxWorld/BentoBox/issues)。

#### スーパーフラットのチャンクを後でクリーンアップするには？

バックアップがある場合は、それを使ってサーバーのワールドとBentoBoxデータベースを以前の状態に戻してください。

バックアップがない場合は、サーバーにログインし、`/[admin-command] settings`コマンドを使って管理者設定パネルを開いてください。
「*Clean Super Flat*」フラグを見つけてオンに切り替えてください。
設定、ロケール、実行しているBentoBoxのバージョンによっては、名前、アイコン、説明が異なる場合があります。
でも、そのフラグを自分で見つけることができるはずです！

![画像](https://user-images.githubusercontent.com/20014332/77770414-8256c380-7045-11ea-8ab6-8efe31d6fb87.png)
*BSkyBlockの管理者設定パネルにあるClean Super Flatフラグ*。

このフラグは**ワールドのスーパーフラットチャンクを時間をかけてゆっくりと再生成します**。
チャンクがロードされた時に発生するため、該当チャンクにテレポートして再生成を強制するか、数日間フラグを有効のままにしておくことができます。
**いつかはフラグを無効にするのを忘れないように！**
かなりリソースを消費します...

### プレイヤーが島を作成するとサーバーがラグります！

島のペーストまたはチャンクの生成が主な原因です。

まず、ペースト速度がサーバーにとって速すぎる可能性があります。
それを下げてみてください。
BentoBoxの`config.yml`で次の設定を探してください。まず`paste-time-budget`を下げてください：

```yaml
# Number of blocks to paste per tick when pasting blueprints.
# Smaller values will help reduce noticeable lag but will make pasting take slightly longer.
# On the contrary, greater values will make pasting take less time, but this benefit is quickly severely impacted by the
# resulting amount of chunks that must be loaded to fulfill the process, which often causes the server to hang out.
paste-speed: 64
# ブループリントのペーストとコピーに使用できる1ティックあたりのミリ秒数。この時間を使い切るまで、
# ブロックはpaste-speed個ずつまとめてペーストされるため、サーバーに余裕があれば大きな島もずっと速くペーストされます。
# 1ティックは50ミリ秒です。島の作成でラグが発生する場合は値を下げてください。0にすると1ティックに1バッチだけペーストします（従来の動作）。
paste-time-budget: 10
```

タイミングを実行している場合、`BlueprintPaster`タスクは長い時間がかかっているが、ティック時間の低いパーセンテージを取っているのが理想的です。

島のペースト時にサーバーがまだ苦労している場合は、チャンクの生成に苦労していることを意味します。
これはプラグインとしてコントロールできることが少ないですが、いくつかの緩和策があります：

* ゲームモードのconfigファイルで「島間の距離」設定を小さくする。
値が小さいほど生成するチャンクが少なくなります。
これにはワールドとデータベースの完全なリセットが必要です。
* サーバーソフトウェアとしてPaperを使用する。
Paperは非同期のチャンク生成に対応しています。
* ワールドを事前生成する。
CaveBlockやSkyGridのようなジェネレーターがリソース集約型のゲームモードには特に有効です。

### 島に苗木を置けません！

*関連する問題：*
[BentoBox#277](https://github.com/BentoBoxWorld/BentoBox/issues/277)。

苗木を置けないというメッセージがプレイヤーに表示されない場合、BentoBoxはこの問題の原因では**ありません**。

サーバーで**GriefPrevention**を使用している場合、このプラグインに「スカイツリー」を設置するのを防ぐ[config オプション](https://github.com/TechFortress/GriefPrevention/wiki/Setup-and-Configuration#preventing-tree-grief)があります。

## ソース

上記のDiscordからの項目は、2025年1月から2026年4月の間の`#support-en`チャンネルから収集されました。サンプルスレッド（文脈のためにトピックごとに1つ）：

- バージョンと互換性 — [discordスレッド](https://discord.com/channels/272499714048524288/310623455462686720/1490517535152410745)
- ワールドと生成 — [discordスレッド](https://discord.com/channels/272499714048524288/310623455462686720/1488648048589672488)
- モブスポーン — [discordスレッド](https://discord.com/channels/272499714048524288/310623455462686720/1475550306799583316)
- パーミッションとランク — [discordスレッド](https://discord.com/channels/272499714048524288/310623455462686720/1480457734842220566)
- 島作成とリセット — [discordスレッド](https://discord.com/channels/272499714048524288/310623455462686720/1468577190126948455)
- 島サイズと保護 — [discordスレッド](https://discord.com/channels/272499714048524288/310623455462686720/1471174102957031506)
- チームとコープ — [discordスレッド](https://discord.com/channels/272499714048524288/310623455462686720/1467986323137757357)
- プレースホルダー — [discordスレッド](https://discord.com/channels/272499714048524288/310623455462686720/1465642012341698713)
- Levelアドオン — [discordスレッド](https://discord.com/channels/272499714048524288/310623455462686720/1459181292175360162)
- AOneBlock — [discordスレッド](https://discord.com/channels/272499714048524288/310623455462686720/1466486743287988346)
- Challenges — [discordスレッド](https://discord.com/channels/272499714048524288/310623455462686720/1426655803473133795)
- データベースとストレージ — [discordスレッド](https://discord.com/channels/272499714048524288/310623455462686720/1461304120668323910)
- ローカライゼーション — [discordスレッド](https://discord.com/channels/272499714048524288/310623455462686720/1482135823947272203)
- Borderアドオン — [discordスレッド](https://discord.com/channels/272499714048524288/310623455462686720/1462044129448951872)
- Bankアドオン — [discordスレッド](https://discord.com/channels/272499714048524288/310623455462686720/1440031441995169833)
- BSkyBlock — [discordスレッド](https://discord.com/channels/272499714048524288/310623455462686720/1486436566032318474)
- Boxed — [discordスレッド](https://discord.com/channels/272499714048524288/310623455462686720/1415368394374647948)
- エラーとクラッシュ — [discordスレッド](https://discord.com/channels/272499714048524288/310623455462686720/1441184039175327757)
