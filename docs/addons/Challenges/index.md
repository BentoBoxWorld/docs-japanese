# Challenges

**Challenges** はプレイヤーが**様々なカスタマイズ可能なチャレンジを完了して報酬を受け取れる**ようにします！

作成・メンテナンス: [BONNe](https://github.com/BONNe)

{{ addon_description("Challenges") }}

## インストール

1. アドオンの jar を BentoBox プラグインの addons フォルダに配置します。
2. サーバーを再起動します。
3. 下の[はじめに](#getting-started)に従ってチャレンジを読み込みます。アドオンには有効なチャレンジが含まれていません。

## はじめに { #getting-started }

インストール直後は**チャレンジもレベルもありません**。管理者が追加するまで、`/[player_command] challenges` を実行したプレイヤーには、このワールドではチャレンジがまだ設定されていないと表示されるだけです。チャレンジはゲームモードごとに保存されるため、運用しているゲームモードごとに次の手順を繰り返してください。

1. 管理者としてサーバーに参加し、`/[admin_command] challenges` を実行します（例：BSkyBlock なら `/bsbadmin challenges`、AcidIsland なら `/acid challenges`）。そのゲームモードの管理者 GUI が開きます。
2. チャレンジのセットを読み込みます。ほとんどのサーバーでは、ゲームモードごとに既製のチャレンジパックがある [Web ライブラリ](#web-library)を使うのがおすすめです。
3. プレイヤーとして `/[player_command] challenges`（例：`/island challenges`）で結果を確認します。
4. 必要に応じて、管理者 GUI の **Edit Challenge** と **Edit Level** で調整します。

ゲームモードにチャレンジを入れる方法は 4 つあります：

| 方法 | 管理者 GUI のボタン | 使う場面 |
| --- | --- | --- |
| [Web ライブラリ](#web-library) | **Library** | 既製で最新のパックを使いたいとき。**おすすめ。** |
| 同梱のデフォルト | **Import Database** で `default` を選択 | サーバーが GitHub に接続できないとき。`default.json` は初回起動時に `addons/Challenges/` に保存されます。 |
| [テンプレートファイル](#template) | **Import Template** | チャレンジを YAML で書いてまとめてインポートしたいとき。 |
| 手作業 | **Add Challenge** / **Add Level** | 一から独自に作りたいとき。 |

!!! warning
    **Library**、**Import Database**、**Import Template** はいずれも、ゲームモードに既にあるチャレンジとレベルを置き換えます。プレイヤーの進行状況は保持されます。バックアップが必要な場合は、先に **Export Challenges** を使ってください。

## Web ライブラリ { #web-library }

Web ライブラリは、アドオンが [BentoBoxWorld/weblink](https://github.com/BentoBoxWorld/weblink/tree/master/challenges) リポジトリからダウンロードする、公開のチャレンジパック集です。チャレンジ一式を揃える最も簡単な方法で、新しいパックや更新されたパックもここで公開されます。

### パックのインストール

1. `/[admin_command] challenges` を実行して管理者 GUI を開きます。
2. **Library** ボタン（右下のクモの巣アイコン）をクリックします。バリアに「Library download requested...」と表示されている場合は、一覧をまだダウンロード中です。数秒待つと自動的に切り替わります。
3. パックを選びます。項目にカーソルを合わせると、作者、説明、対象のゲームモード、言語が表示されます。
4. 確認を求められたら確定します。サーバーによって、ダイアログが表示されるか、チャットで `confirm` と入力します。パックがダウンロードされ、管理者 GUI を開いたゲームモードにインポートされます。

一覧は言語で絞り込まれています。最初は Minecraft クライアントの言語、その言語のパックがなければ英語で表示されます。ほかの言語のパックを見るには、ライブラリ上部の **Language** ボタンをクリックします。その隣のクモの巣ボタン **Download Libraries** を押すと、待たずに一覧を再取得して新しいパックを確認できます。

!!! warning "パックをインストールすると現在のチャレンジが置き換えられます"
    v1.9.0 以降、パックをインストールすると、ゲームモードに既にあるチャレンジとレベルをすべて削除してからパックを読み込みます。これは **Import Database** や **Import Template** と同じ動作です。プレイヤーの進行状況は保持されます。古いチャレンジはダウンロードを正常に読み込めた後でのみ削除されるため、ダウンロードに失敗した場合はそのまま残ります。独自のチャレンジを作っている場合は、先に **Export Challenges** をクリックしてコピーを残してください。

    以前のバージョンでは、既にチャレンジがあるゲームモードへのインストールは拒否されていました（「Challenges already exist in your world. Cannot proceed!」）。その場合は、先に **Challenge Wipe**（TNT アイコン）をクリックしてください。Challenge Wipe はチャレンジとレベルのみを削除します。このボタンを右クリックすると **Complete Wipe** に切り替わり、すべてのプレイヤーの進行状況も削除されます。

### 利用できるパック

| パック | 対象 | 言語 |
| --- | --- | --- |
| Skyblock | BSkyBlock | en, de, es, fr, ru, zh-CN |
| AcidIsland | AcidIsland | en, de, es, fr, ru, zh-CN |
| Poseidon | Poseidon | en, de, es, fr, ru, zh-CN |
| Gusher Challenges | Gusher | en |
| default | BSkyBlock | en, ru, zh-CN |
| ASkyBlock | BSkyBlock | en, de, zh-CN |

**Skyblock** はスカイブロック系ゲームモード向けの現行パックで、バニラ 1.21 以降を対象としています。**default** はアドオンの jar に同梱されているものと同じセットで、**ASkyBlock** は旧 ASkyBlock プラグインのチャレンジセットです。一覧は随時変わるため、常にゲーム内のライブラリが正式な情報です。

「対象」はおすすめであり、制限ではありません。どのパックもどのゲームモードにもインストールでき、チャレンジはそのゲームモードの下に保存されます。

### ライブラリが使えない場合

- BentoBox が GitHub への接続を許可されていない場合、Library ボタンはストラクチャーヴォイドのアイコンになり、何もしません。BentoBox の `config.yml` で `web.github.download-data: true` を設定して再起動してください。
- サーバーから GitHub に接続できない場合は、**Import Database** で `default` を選んで同梱のチャレンジを読み込んでください。[weblink リポジトリ](https://github.com/BentoBoxWorld/weblink/tree/master/challenges/library)からパックの `.json` ファイルをダウンロードして `addons/Challenges/` に置き、**Import Database** で読み込むこともできます。このフォルダに `.json` ファイルが 1 つしかない場合、Import Database は一覧を飛ばしてすぐに確認を求めます。

### 自作パックの共有

管理者 GUI で **Export Challenges** をクリックすると、ゲームモードのチャレンジとレベルが `addons/Challenges/` に `.json` ファイルとして保存されます。このファイルは別のサーバーで **Import Database** を使って読み込めるほか、[weblink リポジトリ](https://github.com/BentoBoxWorld/weblink)にプルリクエストとして送ればライブラリに追加してもらえます。

## 設定

### config.yml

設定ファイルにはアドオンのメイン機能が含まれています。

最新の config.yml は[こちら](https://github.com/BentoBoxWorld/Challenges/blob/develop/src/main/resources/config.yml)で確認できます。

??? note "gui-settings.undeployed-view-mode"
    未配備のチャレンジをプレイヤー GUI にどう表示するかを指定します。

    - `VISIBLE` — 未配備のチャレンジを常に表示します。
    - `HIDDEN` — 未配備のチャレンジを一切表示しません。
    - `TOGGLEABLE` — プレイヤー GUI にボタンが追加され、各プレイヤーが自分の画面で未配備のチャレンジを表示するか隠すかを切り替えられます。デフォルトは表示なので、初期状態は `VISIBLE` と同じです。これから追加されるチャレンジで期待を高めつつ、プレイヤーが自分の画面を整理できるようにしたい場合に便利です。

    デフォルト: `VISIBLE`

??? note "gui-settings.open-anywhere"
    プレイヤーが自分の島にいなくてもチャレンジ GUI を開けるようにします。ワールド保護が有効な場合、チャレンジの達成自体には引き続き島にいることが必要です。

    デフォルト: `false`

??? note "gui-settings.description-color"
    チャレンジ自身の説明テキストの各行に適用されるデフォルトの色です。これにより、すべてのチャレンジに同じ色コードを手で付ける必要がなくなります。MiniMessage タグを使用し、16進数表記（例: `<white>`、`<#55FFFF>`、`<color:#55FFFF>`）にも対応します。従来の `&` コードも引き続き使用できます。デフォルトの色を設定しない場合は空のままにしてください。説明テキスト内に直接書かれた色は、この設定より優先されます。チャレンジごとのロケール上書きには影響しません。

    デフォルト: `''`

??? note "gui-settings.reward-text-color"
    チャレンジ自身の報酬テキストの各行に適用されるデフォルトの色です。初回報酬のテキストと繰り返し報酬のテキストの両方が対象です。書式は `description-color` と同じです。デフォルトの色を設定しない場合は空のままにしてください。

    デフォルト: `''`

??? note "include-undeployed"
    未配備のチャレンジをレベルの達成状況に含めるかどうかを指定します。無効にすると配備済みのチャレンジのみが数えられるため、未配備のチャレンジがレベルの達成を妨げることはなくなります。

    デフォルト: `true`

### テンプレート { #template }

チャレンジアドオンにはチャレンジをデータベースにインポートするために使用できるテンプレートファイルが含まれています。このファイルはゲーム内 GUI を使用したくない方のための一括チャレンジ追加に便利です。ただし、テンプレートファイルでは全機能が利用できるわけではなく、一部のアイテム/オプションは GUI からのみ追加できます。
テンプレートファイルはいくつでも用意できます。管理者 GUI でどれをインポートするか選択できます。
テンプレートファイルの例: [template.yml](https://github.com/BentoBoxWorld/Challenges/blob/develop/src/main/resources/template.yml)

!!! tip "ヒント"
    テンプレートファイルにはチャレンジとレベルの両方が含まれている必要があります。どちらかがないと機能しません。

??? question "チャレンジタイプとは何ですか？"
    チャレンジアドオンには 4 つの異なるチャレンジタイプがあります。各タイプはチャレンジを完了とマークするために異なる条件をテストします。これらのタイプは次のとおりです:
    
    - インベントリチャレンジ（`INVENTORY_TYPE`）- プレイヤーインベントリのアイテムが必要なチャレンジ。
    - 島チャレンジ（`ISLAND_TYPE`）- プレイヤーの島上のブロックまたはエンティティが必要なチャレンジ。
    - その他チャレンジ（`OTHER_TYPE`）- プレイヤーの XP、お金、または島レベルが必要なチャレンジ。
    - 統計チャレンジ（`STATISTIC_TYPE`）- プレイヤーの統計から特定の値が必要なチャレンジ。

??? question "チームチャレンジとは何ですか？"
    任意のチャレンジを追加で**チームチャレンジ**としてマークできます — チームを持つ島のみ利用可能なチャレンジです。チームチャレンジは、完了前にチームの設定可能なパーセンテージがオンラインになることを要求でき、2つの協力モードをサポートします:

    - **集約（「プールされた献金」）** — 必要なアイテムまたは統計はオンラインメンバー全体で合算されます。アイテムが消費されるとき、費用は貢献者全体に公正に分配されます: 誰もが等しく負担し、不足している人は持っているものを出し、残りが差をカバーします。
    - **メンバー毎（「ロールコール饗宴」）** — 出席しているすべてのメンバーが独自のシェアを提供する必要があり、誰もただ乗りできません；設定された金額はチーム合計で、オンラインメンバー全体に分配されます。

    報酬はすべてのオンラインメンバーに付与され、完了とクールダウンはチーム全体で共有され、チーム統計チャレンジは*チームに所属している間に*得られた進行のみカウントします。チームチャレンジはソロプレイヤーに対してグレーアウト表示でリクルート促進として表示したり、完全に非表示にしたりできます。5つのリファレンスチャレンジ — **All Hands on Deck**、**Pooled Tribute**、**Synchronized Build**、**Combined Effort** and **Roll Call Feast** — はバンドルされた`default.json`に付属し、管理チャレンジエディターはこれらのすべてのオプションのトグルを公開します。

??? question "報酬をレアにしたり、運任せにしたりできますか？"
    できます。各チャレンジに、達成時に実際に報酬を与えるかどうかを決める確率（パーセント）を設定できます。設定は管理者エディターでチャレンジごとに行います。これにより、報酬が保証されない「運試し」のチャレンジを作れます — 繰り返し可能なチャレンジや、収集品を狙うような遊び方に向いています。

??? question "チャレンジを達成すると島のレベルを上げられますか？"
    できます。チャレンジやレベルの達成時に [Level アドオン](/en/latest/addons/Level/)を通じて島のレベルポイントを直接与えられます。これにより、チャレンジがアイテム・お金・経験値を配るだけでなく、島の成長そのものに結びつきます。設定は管理者エディターで、他の報酬タイプと並べて行えます。

??? question "特定のバイオームにいることをチャレンジの条件にできますか？"
    島チャレンジであればできます。島チャレンジに**必要バイオーム**オプションがあります。プレイヤーは選択されたバイオームのいずれかに立っていないとそのチャレンジを達成できません。バイオームは管理者 GUI のページ送り式バイオームセレクターから選びます — 左クリックで追加、右クリックで消去します。バイオームはキーで保存されるため、Minecraft のバージョンが変わってもデータは壊れにくく、認識できないバイオームは単に一致しないだけとなります。

??? question "必要/報酬アイテムにエンチャントを指定できますか？"
    残念ながら Spigot には汎用的なアイテム解析の仕組みがありません。そのためプラグイン作者は独自のものを作成する必要があります。チャレンジアドオンは BentoBox の [アイテムパーサー](/en/latest/BentoBox/ItemParser/)を使用します。それでサポートされていない機能は使用できません。ただし、ゲーム内の管理者 GUI を使用すれば、制限なくあらゆるアイテムを設定できます。

??? question "統計チャレンジタイプに設定できる値はどこで確認できますか？"
    統計タイプはここで確認できます: [Statistic](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Statistic.html)。
    
    一部の情報は fandom サイトで確認できます: [minecraft.fandom](https://minecraft.fandom.com/wiki/Statistics)
    
    ただし、指定できる内容を全て確認できる場所はありません。統計チャレンジの作成にはゲーム内の管理者 GUI を使用することをお勧めします。より多くのオプションがあり、どのフィールドに何を入力できるかを検出できます。

### カスタマイズ可能な GUI

このアドオンは BentoBox のカスタマイズ可能な GUI テンプレートを使用しています。カスタマイズをできる限りシンプルにしようとしましたが、一部の機能については説明が必要です。
BentoBox カスタム GUI の詳細はこちらを参照してください: [カスタム GUI](/en/latest/Tutorials/generic/Customizable-GUI/)

??? question "GUI をカスタマイズするにはどうすればいいですか？"
    アドオンは `/plugins/bentobox/addons/challenges` の下に `panels` というディレクトリを作成します。
    
    現在カスタマイズできる GUI は 3 つです:

    - メインチャレンジパネル: `main_panel` - プレイヤーがチャレンジの一覧を見ることができるパネル。
    - 複数完了パネル: `multiple_panel` - プレイヤーがチャレンジを完了する回数を指定できるパネル。
    - ゲームモード選択パネル: `gamemode_panel` - 設定で `commands.global-command` が有効で複数のゲームモードがインストールされている場合に開くパネル。

    各 GUI にはそれぞれに固有の機能があります。

??? question "`PREVIOUS`|`NEXT` ボタンタイプとは何ですか？"
    このボタンは main_panel と gamemode_panel で利用できます。
    PREVIOUS と NEXT ボタンタイプは、GUI のスペースより多くのチャレンジがある場合に自動ページングを作成できます。
    これらのタイプには data の下に追加パラメーターがあります:
    - `target` - main_panel では `LEVEL` または `CHALLENGE`、gamemode_panel では `GAMEMODE` を切り替えるかどうかを示します。
    - `indexing` - ボタンにページ番号を表示するかどうかを示します。

    例: 
    ```yaml
        icon: tipped_arrow[potion_contents={custom_color:11546150}]
        title: challenges.gui.buttons.previous.name
        description: challenges.gui.buttons.previous.description
        data:
          type: PREVIOUS
          target: CHALLENGE
          indexing: true
        action:
          left:
            tooltip: challenges.gui.tips.click-to-previous
    ```

??? question "`CHALLENGE` ボタンタイプとは何ですか？"
    このボタンは main_panel で利用できます。
    CHALLENGE ボタンはチャレンジの動的エントリを作成します。チャレンジが存在する場合のみボタンが表示されます。例えば 3 つのチャレンジしかないのに GUI に 7 つのスペースを定義した場合、3 つのスペースのみ埋まります。残りのスペースは空になります。

    デフォルトではチャレンジは順序番号でソートされますが、data の下の `id` パラメーターで特定のレベルを特定のスロットに指定することもできます。
    
    ```yaml
      data:
        type: CHALLENGE
        id: example_challenge
    ```

    タイトル、説明、アイコンを指定するとデータベースデータに基づく動的生成が上書きされます。デフォルトではこれらの値はデータベースエントリから生成されます。
    このボタンは 3 つの異なるアクションタイプをサポートします:

    - COMPLETE - チャレンジを 1 回完了します。
    - COMPLETE_MAX - チャレンジを可能な限り多く完了します。
    - MULTIPLE_PANEL - 何回完了するか選択できる複数完了パネルを開きます。

    例: 
    ```yaml
      data:
        type: CHALLENGE
      actions:
        left:
          type: COMPLETE
          tooltip: challenges.gui.tips.click-to-complete
        right:
          type: MULTIPLE_PANEL
          tooltip: challenges.gui.tips.right-click-multiple-open
        shift_left:
          type: COMPLETE_MAX
          tooltip: challenges.gui.tips.shift-left-click-to-complete-all
    ```


??? question "`LEVEL` ボタンタイプとは何ですか？"
    このボタンは main_panel で利用できます。
    LEVEL ボタンはチャレンジレベルの動的エントリを作成します。レベルが存在する場合のみボタンが表示されます。例えば 3 つのレベルしかないのに GUI に 7 つのスペースを定義した場合、3 つのスペースのみ埋まります。残りのスペースは空になります。

    デフォルトではレベルは進行順にソートされますが、data の下の `id` パラメーターで特定のレベルを特定のスロットに指定することもできます。
    
    ```yaml
      data:
        type: LEVEL
        id: example_level
    ```

    タイトル、説明、アイコンを指定するとデータベースデータに基づく動的生成が上書きされます。デフォルトではこれらの値はデータベースエントリから生成されます。
    
    例: 
    ```yaml
      data:
        type: LEVEL
      actions:
        left:
          tooltip: challenges.gui.tips.click-to-select
    ```
    
??? question "`UNASSIGNED_CHALLENGES` ボタンタイプとは何ですか？"
    このボタンは main_panel で利用できます。
    UNASSIGNED_CHALLENGES ボタンはフリーチャレンジ用のボタンを選択できます。
    追加機能や動的生成はありません。

??? question "`GAMEMODE` ボタンタイプとは何ですか？"
    このボタンは gamemode_panel で利用できます。
    Challenges がインストールされている各ゲームモードアドオンのボタンを生成します。

??? question "`INCREASE`|`REDUCE` ボタンタイプとは何ですか？"
    このボタンは multiple_panel で利用できます。
    これらのタイプはチャレンジ完了回数を増加/減少させます。

    `data` の下に `value: <number>` を指定することで、異なるカスタム増減数を設定できます。

??? question "`ACCEPT` ボタンタイプとは何ですか？"
    このボタンは multiple_panel で利用できます。
    このタイプは入力数を受け入れてチャレンジをその回数完了させます。

    アクションの下に `type: ACCEPT` を指定するとチャレンジを完了します。 
    アクションの下に `type: INPUT` を指定するとプレイヤーに数値を入力させます。v1.9.0 以降は、サーバーが対応していればテキストボックス付きのダイアログで、対応していなければチャットで入力します。

## コマンド

!!! tip "ヒント"
    `[player_command]` と `[admin_command]` は実行中のゲームモードによって異なるコマンドです。
    ゲームモードの `config.yml` ファイルにはこれらの値を変更するオプションがあります。
    例えば BSkyBlock では、デフォルトの `[player_command]` は `island`、デフォルトの `[admin_command]` は `bsbadmin` です。

=== "プレイヤーコマンド"
    - `/challenges`: プレイヤーチャレンジ GUI にアクセスします。現在のワールドのチャレンジまたはチャレンジが有効なワールドの一覧が表示されます。設定で有効にする必要があります。
    - `/[player_command] challenges [challenge] [number]`: BSkyBlock プレイヤーチャレンジ GUI にアクセスします。チャレンジ名が指定された場合、そのチャレンジを 1 回完了します。数値が指定された場合、チャレンジを 0〜指定回数完了します。

=== "管理者コマンド"
    - `/challengesadmin`: 管理者チャレンジ GUI にアクセスします。チャレンジが有効なワールドの一覧が表示されます。設定で有効にする必要があります。
    - `/[admin_command] challenges`: BSkyBlock 管理者チャレンジ GUI にアクセスします。
    - `/[admin_command] challenges reload [hard]`: チャレンジアドオンの設定をリロードできます。このメソッドはキャッシュデータもクリアします。`hard` パラメーターを指定するとデータベース接続をリセットできます。

## 権限

!!! tip "ヒント"
    `[gamemode]` は実行中のゲームモードによって異なるプレフィックスです。
    プレフィックスはゲームモード名の小文字です。例えば BSkyBlock を使用している場合、プレフィックスは `bskyblock` です。
    同様に AcidIsland を使用している場合、プレフィックスは `acidisland` です。

=== "プレイヤー権限"
    - `[gamemode].challenges` - (デフォルト: `true`) - プレイヤーが '/[player_command] challenges' コマンドを使用できます。
    - `[gamemode].challenges.multiple` - (デフォルト: `true`) - プレイヤーが一度に複数回チャレンジを完了できます。
    - `[gamemode].challenges.complete` - (デフォルト: `false`) - プレイヤーが '/[player_command] challenges complete <challenge> <number>' コマンドを使用できます。
    - `addon.challenges` - (デフォルト: `true`) - 設定で有効な場合 '/challenges' コマンドへのアクセスを許可します。
    - `[gamemode].command.challengeexempt` - (デフォルト: `false`) - プレイヤーへの報酬コマンド実行をブロックできます。

=== "管理者権限"
    - `[gamemode].admin.challenges` - (デフォルト: `op`) - プレイヤーが '/[admin_command] challenges' コマンドを使用できます。
    - `[gamemode].admin.challenges.complete` - (デフォルト: `op`) - プレイヤーが '/[admin_command] challenges complete' コマンドを使用できます。
    - `[gamemode].admin.challenges.reset` - (デフォルト: `op`) - プレイヤーが '/[admin_command] challenges reset' コマンドを使用できます。
    - `addon.admin.challenges` - (デフォルト: `op`) - 設定で有効な場合 '/challengesadmin' コマンドへのアクセスを許可します。

??? question "何か不足していますか？"
    このアドオンの [addon.yml](https://github.com/BentoBoxWorld/Challenges/blob/develop/src/main/resources/addon.yml) ファイルで権限の完全なリストを確認できます。  
    以下のリストに不足しているものがあれば、お知らせください！


## プレースホルダー

{{ placeholders_source(source="Challenges") }}

`top_completed` プレースホルダーは、そのゲームモードで完了した異なるチャレンジの数で順位を付けます。`store-island-data: true` の場合は島を所有者の名前で、そうでない場合はプレイヤーを順位付けします。ランキングは 5 分ごとに再構築されます。空いている順位は名前が空欄、カウントが `0` になります。

## よくある質問

??? question "機能 X を追加してもらえますか？"
    [こちら](https://github.com/BentoBoxWorld/Challenges/issues)のリストに追加してください。

??? question "新しいチャレンジを追加するにはどうすればいいですか？"
    公式な方法は管理者 GUI またはテンプレートファイルでチャレンジを追加することです。
    テンプレートファイルは管理者 GUI の適切なアイコン（「テンプレートのインポート」）を使用した後にのみインポートされます。GUI でどのテンプレートをゲームモードにインポートするか選択できます。 
    
    ただし、エクスポートされたデータベースファイルを編集するオプションもあります。`/[admin_command] challenges` から「データベースのエクスポート」ボタンをクリックしてファイルにエクスポートできます。

??? question "島ごとにチャレンジを有効にできますか？すべての島メンバーが同じチャレンジを持つように。"
    はい、アドオンの設定ファイルで設定できます: `store-island-data: true`

??? question "プレイヤーごとにチャレンジを有効にできますか？"
    はい、アドオンの設定ファイルで設定できます: `store-island-data: false`

??? question "報酬コマンドが機能しません。なぜですか？"
    最も可能性が高い原因は、定義が正しくないことです。コマンドの前に `/` 記号は不要です。
    
    プレイヤーの視点からコマンドを実行したい場合は、コマンド呼び出しの前に `[SELF]` を追加する必要があります。例: `[SELF] kill` はプレイヤーが `/kill` コマンドを呼び出す結果になります。

    権限が原因である場合もあります。`[gamemode].command.challengeexempt` はプレイヤーがコマンドを実行するのを防ぎます。プレイヤーがこの権限を持っていないか確認してください。

??? question "報酬コマンドにプレースホルダーを追加するにはどうすればいいですか？"
    現在、アドオンは報酬コマンドにプレースホルダーをサポートしていません。必要な場合は GitHub でリクエストできます。
    
    現在報酬コマンドでサポートされている唯一のプレースホルダーは `[player]` で、チャレンジを完了したプレイヤーの名前を返します。

??? question "チャレンジの説明の要素の順序が気に入りません。変更できますか？"
    はい、要素の順序はアドオンのロケールファイルで定義されています。

    [チャレンジの説明](https://github.com/BentoBoxWorld/Challenges/blob/develop/src/main/resources/locales/en-US.yml#L852-L994)
    [レベルの説明](https://github.com/BentoBoxWorld/Challenges/blob/develop/src/main/resources/locales/en-US.yml#L995-L1042)

    lore の部分を切り替えたり削除したりすると、表示される要素の順序が変わります。

    ```yaml
        lore: |-
            [description]
            [status]
            [cooldown]
            [requirements]
            [rewards]
    ```

    これらの各部分は以下のタグによって生成されており、それらも変更できます。例えば [status] 部分は次から生成されます:

    ```yaml
    status:
        # Status message for completed unrepeatable challenge
        completed: "&2&l Completed"
        # Status message that contains number of completions for unlimited repeatable challenge
        completed-times: "&2 Completed &7&l [number] &r&2 time(-s)"
        # Status message that contains number of completions from max available for repeatable challenge
        completed-times-of: "&2 Completed &7&l [number] &r&2 out of &7&l [max] &r&2 times"
        # Status message that indicates that max completion count reached for repeatable challenge
        completed-times-reached: "&2&l Completed all &7 [max] &2 times"
    ```

## 変更履歴

!!! warning "v1.9.0 の新機能 — BentoBox 3.25.0 と Java 25 が必要"
    **リリース日:** 2026-12-17

    互換性: BentoBox 3.25.0 · Minecraft 1.21.5 – 26.4 · Java 25。

    - 🏆 **トップ完了数プレースホルダー。** `[gamemode]_challenges_top_completed_name_<1-10>` と `[gamemode]_challenges_top_completed_count_<1-10>` で、異なるチャレンジを最も多く完了したプレイヤーのランキングを表示できます。
    - 💬 **入力に BentoBox のプロンプトを使用。** Challenges がプレイヤーや管理者に何かを入力させる場面（数値、名前、ID、確認）では、サーバーが対応していればテキストボックス付きのダイアログを表示し、対応していなければチャットで尋ねるようになりました。すべてチャットのままにするには、**BentoBox の** `config.yml` で `island.dialogs.prompts: false` を設定してください。
    - 📚 🔺 **Web ライブラリのインストールで既存のチャレンジが置き換えられるように。** パックをインストールすると、確認メッセージのとおり、ゲームモードのチャレンジとレベルを削除してからパックを読み込むようになりました。以前はチャレンジが 1 つでもあるとインストールが拒否されていました。プレイヤーの進行状況は保持されます。
    - 🌐 フランス語翻訳が全面的に見直され、更新されました。
    - 🔧 Minecraft 26.2、26.3、26.4 向けに公開されました。`plugin.yml` が BentoBox に依存するようになったため、jar を誤って `/plugins` に置いた場合でも、BentoBox が `plugins/BentoBox/addons` に移動できます。

    🔺 **先に BentoBox を 3.25.0 に更新し、Java 25 で実行してください。** このビルドは古いバージョンでは読み込まれません。

    🔡 **ロケールに関する注意。** キャンセル・完了・確認の語と「数値ではありません」のエラーは、BentoBox のロケール（`prompts.*`）から取得されるようになりました。Challenges の `conversations` セクションにある次のキーは使われなくなりました: `confirm-string`、`deny-string`、`exit-string`、`cancel-string`、`numeric-only`、`not-valid-value`、`prefix`。未使用の `challenges.errors.exist-challenges-or-levels` キーは削除されました。`fr.yml` をカスタマイズしている場合は、新しく同梱されたファイルと比較してください。

    [Release v1.9.0](https://github.com/BentoBoxWorld/Challenges/releases/tag/1.9.0)

??? note "v1.8.1 の新機能"
    **リリース日:** 2026 年 9 月 5 日

    バグ修正と翻訳リリースです。互換性: BentoBox 3.14.0 · Minecraft 1.21.x · Java 21。設定キーの追加または名前変更はありません。

    - 🐛 **金床で作られた魔法の本がインベントリチャレンジにカウントされるようになりました。** 金床を通したアイテム（例えば、魔法の本 2 つを高レベルに合成）は `repair_cost` コンポーネントを持ちますが、厳密なアイテム比較はそれを異なるアイテムとして扱うため、そのようなチャレンジは「メタデータを無視」でのみ達成できました。この場合は *どの* 魔法の本でも受け入れられてしまいました。修復コストは必要なアイテムのマッチング時に無視されるようになりました。魔法効果、レベル、名前、lore およびその他すべてのアイテムデータは引き続き比較されます。
    - 🔡 **繁体字中国語（`zh-TW`）** 翻訳が改善され、v1.8.0 文字列のカバレッジが完全になりました。カスタマイズされた `zh-TW.yml` を実行している場合は、削除（またはマージ）して改善を取り込んでください。他の言語は影響を受けません。

    [Release v1.8.1](https://github.com/BentoBoxWorld/Challenges/releases/tag/1.8.1)

??? warning "v1.8.0 の新機能 — 切り替え式の未配備チャレンジにはパネルの更新が必要"
    **リリース日:** 2026-07-26

    互換性: BentoBox 3.14.0 · Minecraft 1.21.x · Java 21。

    - ✨ **任意の報酬確率。** 各チャレンジで、実際に報酬を与えるかどうかを決める確率（パーセント）を設定できるようになりました。これにより報酬をレアにしたり、運任せにしたりできます。設定は管理者エディターでチャレンジごとに行います。
    - 💎 **島のレベル報酬。** チャレンジやレベルの達成時に、Level アドオンを通じて島のレベルを直接上げられるようになりました。チャレンジがアイテム・お金・経験値を配るだけでなく、島の成長に結びつきます。
    - 🔡 **島チャレンジのバイオーム条件。** 島チャレンジで、選択したバイオームのいずれかにプレイヤーが立っていることを条件にできます。バイオームは管理者 GUI に新設されたページ送り式セレクターから選びます。バイオームはキーで保存されるため、認識できないバイオームは単に一致しないだけとなります。
    - 🔡 ⚙️ 🔺 **切り替え式の未配備チャレンジ。** `undeployed-view-mode: TOGGLEABLE` はこれまで何も行わず、`VISIBLE` と同じ動作でした。今回完全に実装され、プレイヤーは自分の画面で未配備のチャレンジを表示するか隠すかを切り替えるボタンを利用できます。デフォルトは表示です。
    - ⚙️ **デフォルトのテキスト色。** `gui-settings.description-color` と `gui-settings.reward-text-color` の2つの設定が追加され、チャレンジの説明テキストと報酬テキストの各行にデフォルトの MiniMessage 色を適用できます。すべてのチャレンジに手で色を付ける必要はありません。テキスト内に直接書かれた色は、引き続きデフォルトより優先されます。
    - 📊 **達成率のプレースホルダー。** スコアボードや Tab リストなど、プレースホルダーを使う表示向けに `[gamemode]_challenges_completed_percent` と `[gamemode]_challenges_latest_level_completed_percent` が追加されました。
    - 🔡 ⚙️ **島の外で GUI を開く。** 新しい `gui-settings.open-anywhere` オプションにより、プレイヤーは自分の島に立っていなくてもチャレンジ GUI を開けます。ワールド保護が有効な場合、達成自体には引き続き島にいることが必要です。
    - 🐛 ロックされたレベルが、ステータスは「ロック中」のままなのに「おめでとうございます…」という解除メッセージを表示してしまう問題を修正しました。
    - 🐛 プレイヤー GUI がチャレンジごとの `removeWhenCompleted` フラグを尊重するようになり、このフラグが付いた一度きりのチャレンジは達成後に意図どおり消えるようになりました。
    - 🐛 管理者モードでプレイヤーのチャレンジを達成させたときにレベル達成チェックが実行されるようになり、管理者による達成もレベルの完了に正しく数えられます。
    - 🐛 「メタデータを無視」を有効にした場合、ポーションの要件がポーションを空白のアイテムとして扱うのではなく、基本ポーションタイプを比較するようになりました。
    - 🔡 確認プロンプトが `confirm` / `cancel` と入力するようプレイヤーに案内するようになり、インポート・リセット・消去時の確認で迷うことがなくなりました。
    - ⚙️ `include-undeployed` 設定が `config.yml` に同梱され、説明も記載されるようになりました。

    🔺 **切り替え式の未配備チャレンジにはパネルの更新が必要です。** 新しい表示／非表示ボタンはプレイヤーパネルのテンプレート（`panels/main_panel.yml`）にあります。すでにこのファイルを持っているサーバーでは、ファイルを削除して再生成させるか、`TOGGLE_UNDEPLOYED` ボタンを手動で追加するまでボタンは表示されません。新規インストールでは自動的に追加されます。`VISIBLE` と `HIDDEN` モードに変更はありません。

    ⚙️ **新しい設定キー** `gui-settings.open-anywhere`、`gui-settings.description-color`、`gui-settings.reward-text-color`、およびトップレベルの `include-undeployed` は、安全なデフォルト値とともに `config.yml` へ自動的に追加されます — 動作は変わりません。

    🔡 **ロケールに関する注意。** いくつかのロケールキーが追加されました（報酬確率、バイオームセレクター、切り替えボタン、確認の案内など）。カスタム翻訳を保守している場合は、新しい文字列が表示されるよう再生成またはマージしてください。

    [Release v1.8.0](https://github.com/BentoBoxWorld/Challenges/releases/tag/1.8.0)

??? note "v1.7.0 の新機能"
    **リリース日:** 2026-07-01

    - 🔡 **チームチャレンジ** — 島チームのために設計された全く新しいクラスのチャレンジです。チームチャレンジはチームを持つプレイヤーにのみ表示され、チームの一部がオンラインになることを要求でき、リソースをプールするか各メンバーが寄付することを要求できます。5つの既成利用例がバンドルされたチャレンジセットに付属しています。詳細は上記の*「チームチャレンジとは何ですか？」*FAQ をご覧ください。
    - **より明確なインポートエラー。** チャレンジのインポート中の失敗は、コンソールログに静かに書き込まれる代わりに、詳細とともにインポートを実行している管理者に報告されるようになりました。
    - 🔡 **すべての翻訳が更新されました** — すべてのロケールファイルが、新しいチームチャレンジ文字列を含む英語ソースと同期されました。カスタム翻訳を保持する場合は、`en-US.yml`に対して再確認してください。複数の新しいキーが追加されました（チームチャレンジボタン、エラーとロア）。

    既存のチャレンジは影響を受けません — すべてのチーム動作はオプトイン式でデフォルトはオフです。BentoBox 3.14.0+ が必要です。

    [Release v1.7.0](https://github.com/BentoBoxWorld/Challenges/releases/tag/1.7.0)

??? warning "v1.6.0 の新機能 — ロケールの再生成が必要"
    **リリース日:** 2026-04-13

    - 🔡 **全ロケールファイルを MiniMessage に移行しました。** 全てのロケールファイルがレガシーの `&` カラーコードから MiniMessage タグに変換されました。`BentoBox/locales/Challenges/` を削除してサーバーを再起動し、更新されたファイルを再生成してください。
    - 新しいチャレンジメニュー設定（@stuffyerface 提供）。
    - ウェブライブラリパネルの改善: 言語フィルターの追加、説明の折り返し表示、カタログダウンロード中のローディングインジケーター表示、不正なカタログエントリの適切な処理。
    - チャレンジとレベルの lore の報酬テキストに折り返しを適用してよりきれいに表示。
    - **新しいダウンロード可能なチャレンジライブラリ**がゲーム内のウェブライブラリから利用可能:
        - **Skyblock** — 複数の進行パスを持つモダンなスカイブロックチャレンジ（EN、ZH-CN、DE、ES、RU、FR）
        - **AcidIsland** — Shipwrecked から Admiral までの海洋チャレンジ進行（EN、ZH-CN、DE、ES、RU、FR）
        - **Poseidon** — Poseidon ゲームモードのデフォルトチャレンジ（EN、ZH-CN、DE、ES、RU、FR）
    - BentoBox API 3.12.0+ が必要です。

    [Release v1.6.0](https://github.com/BentoBoxWorld/Challenges/releases/tag/1.6.0)

??? note "v1.6.1 の新機能"
    **リリース日：** 2026-05-26

    - 🐛 **確認会話が中断時に NPE を起こさないようになりました。** Web ライブラリと管理 GUI のワイプ/削除プロンプトは、確認会話が回答ではなく中断された場合（例：`confirm` と入力する前にライブラリ項目を複数回クリックした場合や、プロンプトがタイムアウトした場合）にコンソールへ `NullPointerException` をあふれさせることがありました。中断は無操作として静かに扱われるようになりました。

    ドロップイン置き換え — 設定やロケールの変更は不要です。

    [Release v1.6.1](https://github.com/BentoBoxWorld/Challenges/releases/tag/1.6.1)

## 翻訳

!!! info "チャレンジの翻訳について"
    翻訳にはチャレンジ自体は含まれません。
    各チャレンジにはエンドユーザーの設定プロセスをできる限りシンプルにするために、ローカライズされない独自の「表示名」と「説明」があります。  
    ただし、GitHub の[オンラインチャレンジライブラリ](https://github.com/BentoBoxWorld/weblink/tree/master/challenges/library)で様々なチャレンジの翻訳を見つけたり提供したりできます。

    ロケール[ファイル](https://github.com/BentoBoxWorld/Challenges/blob/develop/src/main/resources/locales/en-US.yml#L1248-L1270)を通じて一部を翻訳するオプションもあります。

{{ translations("Challenges") }}

## API

他のプラグインが Challenges アドオンのデータに直接アクセスできます。ただし、アドオンリクエストは依然として多くの依存関係を使用したくないプラグインには良い解決策です。

### Maven 依存関係

Challenges は他のプラグイン向け API を提供しています。これはバージョン 1.1.0 以降に対応しています。

!!! note "注意"
    Maven POM.xml に Challenges 依存関係を追加してください:

    ```xml
        <repositories>
            <repository>
                <id>codemc-repo</id>
                <url>https://repo.codemc.io/repository/bentoboxworld/</url>
            </repository>
        </repositories>
        
        <dependencies>
            <dependency>
                <groupId>world.bentobox</groupId>
                <artifactId>challenges</artifactId>
                <version>1.1.0</version>
                <scope>provided</scope>
            </dependency>
        </dependencies>
    ```

最新の Challenges バージョンを使用してください。

Challenges の JavaDocs は[こちら](https://ci.codemc.io/job/BentoBoxWorld/job/Challenges/ws/target/apidocs/index.html)で確認できます。

### イベント

プラグインはこのアドオンのイベントを直接リッスンできます。

=== "ChallengeCompletedEvent"
    !!! summary "説明"
        プレイヤーがチャレンジを完了したときにトリガーされるイベントです。

        このイベントは情報提供のみです。キャンセルできません。

        クラスへのリンク: [ChallengeCompletedEvent](https://github.com/BentoBoxWorld/Challenges/blob/develop/src/main/java/world/bentobox/challenges/events/ChallengeCompletedEvent.java)


    !!! question "変数"
        - `String challengeId` - 完了したチャレンジの ID。
        - `UUID user` - チャレンジを完了したプレイヤーの ID。
        - `Boolean admin` - チャレンジが管理者によって完了されたかどうかを示します。
        - `Integer completionCount` - チャレンジ完了回数。
        
    !!! example "コード例"
        ```java
        @EventHandler(priority = EventPriority.MONITOR)
        public void onLevelCompletion(ChallengeCompletedEvent event) {
            UUID user = event.getPlayerUUID();
            String challenge = event.getChallengeID();
            boolean isAdmin = event.isAdmin();
            int count = event.getCompletionCount();
        }
        ``` 

=== "LevelCompletedEvent"
    !!! summary "説明"
        プレイヤーがレベルを完了したときにトリガーされるイベントです。

        このイベントは情報提供のみです。キャンセルできません。

        クラスへのリンク: [LevelCompletedEvent](https://github.com/BentoBoxWorld/Challenges/blob/develop/src/main/java/world/bentobox/challenges/events/LevelCompletedEvent.java)


    !!! question "変数"
        - `String levelId` - 完了したレベルの ID。
        - `UUID user` - レベルを完了したプレイヤーの ID。
        - `Boolean admin` - レベルが管理者によって完了されたかどうかを示します。
        
    !!! example "コード例"
        ```java
        @EventHandler(priority = EventPriority.MONITOR)
        public void onLevelCompletion(LevelCompletedEvent event) {
            UUID user = event.getPlayerUUID();
            String levelId = event.getLevelID();
            boolean isAdmin = event.isAdmin();
        }
        ``` 

=== "ChallengeResetAllEvent"
    !!! summary "説明"
        プレイヤーの全チャレンジがリセットされたときにトリガーされるイベントです。チャレンジレベルデータも含まれます。

        このイベントは情報提供のみです。キャンセルできません。

        クラスへのリンク: [ChallengeResetAllEvent](https://github.com/BentoBoxWorld/Challenges/blob/develop/src/main/java/world/bentobox/challenges/events/ChallengeResetAllEvent.java)

    !!! question "変数"
        - `String worldName` - チャレンジがリセットされたワールドの名前。
        - `UUID playerUUID` - ターゲットプレイヤーの ID。
        - `Boolean admin` - リセットが管理者によって行われたかどうかを示します。
        - `String reason` - リセットの理由が含まれます。

    !!! warning "定数値"
        - `reason` - プレイヤーによる場合は "ISLAND_RESET"、管理者による場合は "RESET_ALL" に設定されます。

    !!! example "コード例"
        ```java
        @EventHandler(priority = EventPriority.MONITOR)
        public void onLevelCompletion(ChallengeResetAllEvent event) {
            UUID user = event.getPlayerUUID();
            String worldName = event.getWorldName();
            boolean isAdmin = event.isAdmin();
            String reason = event.getReason();
        }
        ``` 

=== "ChallengeResetEvent"
    !!! summary "説明"
        チャレンジが管理者によってリセットされたときにトリガーされるイベントです。

        このイベントは情報提供のみです。キャンセルできません。

        クラスへのリンク: [ChallengeResetEvent](https://github.com/BentoBoxWorld/Challenges/blob/develop/src/main/java/world/bentobox/challenges/events/ChallengeResetEvent.java)

    !!! question "変数"
        - `String challengeID` - リセットされたチャレンジの ID。
        - `UUID playerUUID` - ターゲットプレイヤーの ID。
        - `Boolean admin` - チャレンジが管理者によってリセットされたかどうかを示します。
        - `String reason` - リセットの理由が含まれます。

    !!! warning "定数値"
        - `admin` - true に設定されます。非管理者による単一チャレンジのリセットはまだ実装されていません。
        - `reason` - "RESET" に設定されます。

    !!! example "コード例"
        ```java
        @EventHandler(priority = EventPriority.MONITOR)
        public void onLevelCompletion(ChallengeResetEvent event) {
            UUID user = event.getPlayerUUID();
            String challengeId = event.getChallengeID();
            boolean isAdmin = event.isAdmin();
            String reason = event.getReason();
        }
        ```

### アドオンリクエストハンドラー

アドオンは Pladdon として読み込まれるため、プラグインはアドオンの API を直接使用できます。リクエストハンドラーはオプションですが、依存関係を追加したくないプラグイン用に残されています。

アドオンリクエストハンドラーの詳細は[こちら](/en/latest/BentoBox/Request-Handler-API---How-plugins-can-get-data-from-addons/)をご覧ください。

=== "challenge-list"
    !!! summary "説明"
        指定されたワールドで定義されている全チャレンジの uniqueId のリストを返します。

    !!! question "入力"
        - `world-name`: String - ワールドの名前。

    !!! success "出力"
        出力は指定されたワールドで定義されたチャレンジの uniqueId のリストを含む `List<String>` です。

    !!! failure "失敗"
        `world-name` が提供されていないか、`world-name` が存在しないかゲームモードワールドでない場合、このハンドラーは空のリストを返します。

    !!! example "コード例"
        ```java
        public List<String> getChallenges(String worldName) {
            return (List<String>) new AddonRequestBuilder()
                .addon("Challenges")
                .label("challenge-list")
                .addMetaData("world-name", worldName)
                .request();
        }
        ```

=== "challenge-data"
    !!! summary "説明"
        リクエストされたチャレンジに関する全情報を含む `Map<String, Object>` を返します。

    !!! question "入力"
        - `challenge-name`: String - リクエストされたチャレンジの一意の ID。

    !!! success "出力"
        出力は以下のキーを持つ `Map<String, Object>` です:

        - `uniqueId`: String - リクエストされたチャレンジの一意の ID。
        - `name`: String - チャレンジの表示名。
        - `icon`: ItemStack - GUI でチャレンジを表すアイテム。
        - `levelId`: String - リクエストされたチャレンジが割り当てられているレベルの uniqueId。
        - `order`: Integer - 指定されたチャレンジの順序番号。
        - `deployed`: Boolean - チャレンジがデプロイされている場合は `true`、そうでない場合は `false`。
        - `description`: List&lt;String&gt; - チャレンジの説明。
        - `type`: String - リクエストされたチャレンジタイプの名前。
        - `repeatable`: Boolean - チャレンジが繰り返し可能な場合は `true`、そうでない場合は `false`。
        - `maxTimes`: Integer - リクエストされたチャレンジの最大完了回数。

    !!! failure "失敗"
        `challengeId` が提供されていないか、`challengeId` がデータベースで見つからない場合、このハンドラーは空のマップを返します。

    !!! example "コード例"
        ```java
        public Map<String, Object> getChallengeDataMap(String challengeId) {
            return (Map<String, Object>) new AddonRequestBuilder()
                .addon("Challenges")
                .label("challenge-data")
                .addMetaData("challenge-name", challengeId)
                .request();
        }
        ```

=== "level-list"
    !!! summary "説明"
        指定されたワールドで定義されている全レベルの uniqueId のリストを返します。

    !!! question "入力"
        - `world-name`: String - ワールドの名前。

    !!! success "出力"
        出力は指定されたワールドで定義されたレベルの uniqueId のリストを含む `List<String>` です。

    !!! failure "失敗"
        `world-name` が提供されていないか、`world-name` が存在しないかゲームモードワールドでない場合、このハンドラーは空のリストを返します。

    !!! example "コード例"
        ```java
        public List<String> getChallengeLevels(String worldName) {
            return (List<String>) new AddonRequestBuilder()
                .addon("Challenges")
                .label("level-list")
                .addMetaData("world-name", worldName)
                .request();
        }
        ```

=== "level-data"
    !!! summary "説明"
        リクエストされたレベルに関する全情報を含む `Map<String, Object>` を返します。

    !!! question "入力"
        - `level-name`: String - リクエストされたレベルの一意の ID。

    !!! success "出力"
        出力は以下のキーを持つ `Map<String, Object>` です:

        - `uniqueId`: String - リクエストされたレベルの一意の ID。
        - `name`: String - レベルの表示名。
        - `icon`: ItemStack - GUI でレベルを表すアイテム。
        - `world`: String - レベルが機能するワールド名。
        - `order`: Integer - 指定されたレベルの順序番号。
        - `message`: String - 指定されたレベルのアンロックメッセージ。
        - `waiveramount`: Integer - アンロック前に未完了のままにできるチャレンジ数。
        - `challenges`: List&lt;String&gt; - 割り当てられたチャレンジの ID のリスト。

    !!! failure "失敗"
        `levelId` が提供されていないか、`levelId` がデータベースで見つからない場合、このハンドラーは空のマップを返します。

    !!! example "コード例"
        ```java
        public Map<String, Object> getChallengeLevelData(String levelId) {
            return (Map<String, Object>) new AddonRequestBuilder()
                .addon("Challenges")
                .label("level-data")
                .addMetaData("level-name", levelId)
                .request();
        }
        ```

=== "completed-challenges"
    !!! summary "説明"
        指定されたワールドで定義され、指定されたプレイヤーによって完了された全チャレンジの uniqueId のリストを返します。

    !!! question "入力"
        - `player`: UUID - プレイヤーの UUID。
        - `world-name`: String - ワールドの名前。

    !!! success "出力"
        出力は指定されたワールドでプレイヤーによって完了されたチャレンジの uniqueId のセットを含む `Set<String>` です。

    !!! failure "失敗"
        `world-name` が提供されていないか、`world-name` が存在しないかゲームモードワールドでない場合、このハンドラーは空のセットを返します。
        `player` が提供されていないか、`player` が存在しない場合、このハンドラーは空のセットを返します。

    !!! example "コード例"
        ```java
        public List<String> getCompletedChallenges(UUID playerUUID, String worldName) {
            return (List<String>) new AddonRequestBuilder()
                .addon("Challenges")
                .label("completed-challenges")
                .addMetaData("player", playerUUID)
                .addMetaData("world-name", worldName)
                .request();
        }
        ```
