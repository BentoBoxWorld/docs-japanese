# 管理ツール { #admin-tools }

BentoBoxは島を調査したり、何がブロックされてるのか調べたり、サーバーを管理するゲーム内ツールがあるので、データファイルを手作業で編集する必要がほぼありません。このページは最もよく使うツールを説明します。全コマンドは[コマンドリファレンス](../Commands.md)にあります。

!!! info "このページのコマンド"
    ゲームモード管理者コマンドは`/bsbadmin`（BSkyBlock）で表示されます。自分のゲームモードの管理者コマンドを使ってください。例えば`/oba`（AOneBlock）、`/acid`（AcidIsland）、`/cbadmin`（CaveBlock）。デフォルトではオペレーターだけです。スタッフに与える場合は[パーミッションと VIP パーク](../Permissions-Guide.md#staff-permissions)を参照。

## 島を調べる { #look-up-an-island }

| 目的 | コマンド |
|---|---|
| プレイヤーの島についてすべてを見る：所有者、チーム、範囲、ホーム、リセット、デス、バン | `/bsbadmin info <player>` |
| 立っている島を見る | `/bsbadmin info` |
| プレイヤーが持つ複数の島のうち1つを見る | `/bsbadmin info <player> <island name>` |
| プレイヤーの島に移動（またはそのネザー/エンド島） | `/bsbadmin tp <player>`、`tpnether`、`tpend` |
| プレイヤーを別のプレイヤーの島に送る | `/bsbadmin tpuser <player> <island owner>` |
| プレイヤーの島内での役職を見る | `/bsbadmin getrank <player>` |
| ゲーム内で島の保護エリアを表示 | `/bsbadmin range display` |

## 何かがブロックされた理由を見つける { #find-out-why-something-is-blocked }

プレイヤーが何かができないと言ったとき（またはできるはずがないことができるとき）は、**why**ツールをオンにします：

```
/bsbadmin why <player>
```

その後、プレイヤーに再度試してもらってください。コンソールにそのプレイヤーの全ての保護チェックがログされます：何を試した、どこで、許可されたか、どのフラグかランクが決めたか。同じコマンドをもう一度実行してオフにします。プレイヤーはオンラインじゃないとダメです。

たいていの場合は、想定と違うランクに設定されたフラグか、プレイヤーが誰かの島にいるのが原因です。[保護、フラグとランク](../Island-Protection,-Flags-&-Ranks.md)を参照。

## 通常のプレイヤーとして行動する { #act-as-a-normal-player }

バイパスパーミッションを持つオペレーターとモデレーターは島保護を無視するので、テストが混乱します。**`/bsbadmin switch`**でバイパスをオフにして、通常プレイヤーのように保護されます。もう一度実行してオンに戻します。オペレーターステータス自体は影響を受けません。[保護をバイパスする](../Island-Protection,-Flags-&-Ranks.md#bypass-the-protection)を参照。

## 島を修正する { #fix-an-island }

| 目的 | コマンド | 詳細 |
|---|---|---|
| プレイヤーの島上での役職を変更 | `/bsbadmin setrank <player> <rank>` | [チームとランク](Teams.md) |
| チームメンバーの追加または削除、所有者の変更 | `/bsbadmin team add`、`team kick`、`team setowner` | [チームとランク](Teams.md#common-admin-tasks) |
| 島の設定を変更 | `/bsbadmin settings <player>` | [保護、フラグとランク](../Island-Protection,-Flags-&-Ranks.md) |
| 島を大きくまたは小さくする | `/bsbadmin range set <player> <range>` | [島](IslandManagement.md#island-size-protection-range) |
| プレイヤーのホームをリセットするか、ホームを削除 | `/bsbadmin resethome <player>`、`deletehomes <player>` | [島](IslandManagement.md#homes) |
| 島の名前をクリア | その上に立ち、`/bsbadmin resetname` | [島](IslandManagement.md#island-names) |
| プレイヤーにリセットを戻す | `/bsbadmin resets reset <player>` | [島](IslandManagement.md#resetting-islands) |
| 島の削除、削除解除、または再割り当て | `/bsbadmin delete`、`undelete`、`register` | [島](IslandManagement.md#deleting-islands) |
| 島の保護エリアの中心を移動 | その場所に立ち、`/bsbadmin setprotectionlocation` | |
| すべての島の設定を設定ファイルのデフォルトにリセット | `/bsbadmin resetflags` | |
| 島をゲームモードのスポーンにする | その上に立ち、`/bsbadmin setspawn` | |

## ワールド設定 { #world-settings }

**`/bsbadmin settings`** はゲームモードのワールドの管理者設定メニューを開きます：ワールド設定（クリーパーダメージやビジター持ち込み可能など）、島外の保護ルール、新しい島のデフォルト、そしてプレイヤーが見ることができる島設定。[管理者設定パネル](../Island-Protection,-Flags-&-Ranks.md#admin-settings-panel)を参照してください。

## BentoBox の管理 { #managing-bentobox }

| コマンド | 機能 |
|---|---|
| `/bentobox version` | BentoBox、ゲームモード、アドオンのバージョン、サーバーバージョン、データベース。**ヘルプを求める際またはバグを報告する際にこれを含めてください。** |
| `/bentobox manage` | 管理パネル：ゲームモード、アドオン、フック（BentoBoxが連携する他のプラグイン）のタブ、プラスアドオンカタログ |
| `/bentobox catalog` | ダウンロード可能なゲームモードとアドオンを閲覧 |
| `/bentobox reload` | BentoBoxとアドオンの設定、言語ファイル、メニューテンプレートをリロード |
| `/bsbadmin reload` | 1つのゲームモードの設定をリロード |
| `/bentobox perms` | すべてのコマンドパーミッションとそのデフォルトを出力（コンソール） |
| `/bentobox locale` | 言語ファイルで翻訳が不足していないか確認 |
| `/bentobox placeholders` | プレースホルダーを閲覧したり、オンやオフに設定したり。[プレースホルダー](../Placeholders.md)を参照 |

ワールド生成や`distance-between-islands`のような一部の設定は完全な再起動後にのみ効果があります。

## データベース { #database }

BentoBoxは島とプレイヤーをBentoBoxの`config.yml`で指定したデータベースに保存します。デフォルトはBentoBoxフォルダ内の**JSON**ファイルで、セットアップは要りません。大きいサーバーか複数サーバーがデータを共有する場合は、**MySQL**（5.7以上）、**MariaDB**（10.2.3以上）、**PostgreSQL**（9.4以上）、**SQLite**（3.28以上）、**MongoDB**（3.6以上）が使えます。

データを失わずにデータベースタイプを変更するには、[データベースの変更](../Database-transition.md)を参照してください。常にバックアップを取ってください。

## 関連項目も参照 { #see-also }

- [コマンドリファレンス](../Commands.md)
- [パーミッションと VIP パーク](../Permissions-Guide.md)
- [BentoBox リリースノート](../Release-Notes.md)
