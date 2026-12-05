# CauldronWitchery

**CauldronWitchery** で、水・溶岩・雪で満たされた大釜と魔法の杖を使ってあらゆるモブやアイテムを**召喚できるよ**。

作成・メンテナンス: [BONNe](https://github.com/BONNe)

{{ addon_description("CauldronWitchery", beta=True) }}

## インストール

1. アドオンの jar を BentoBox プラグインの addons フォルダに配置します。
2. サーバーを起動します。
3. 管理者コマンド（例: `/[admin_cmd] witchery`）を実行してアドオンを設定します。

## 設定

チャレンジやバイオーム、ジェネレーターと同じく、CauldronWitchery はすべてのデータをデータベースに保存します。設定ファイルにはアドオンの動作オプションが含まれ、魔法の杖やプレイヤーデータはデータベースに保存されます。

### config.yml

最新の config.yml は[こちら](https://github.com/BentoBoxWorld/CauldronWitchery/blob/develop/src/main/resources/config.yml)で確認できます。

### テンプレート

CauldronWitchery アドオンには、魔法の杖をデータベースにインポートするときに使えるテンプレートファイルが含まれています。ゲーム内 GUI を使いたくない人が一括でデータを追加するときに便利です。ただし、テンプレートファイルではすべての機能が使えるわけではなく、一部のアイテム/オプションは GUI からだけ追加できます。
テンプレートファイルはいくつでも用意できます。管理者 GUI でどれをインポートするか選択できます。
テンプレートファイルの例: [template.yml](https://github.com/BentoBoxWorld/CauldronWitchery/blob/develop/src/main/resources/template.yml)

!!! tip "ヒント"
    テンプレートファイルには `magic-sticks` が含まれている必要があります。

??? question "魔法の杖にエンチャントを指定できますか？"
    残念ながら Spigot には汎用的なアイテム解析の仕組みがありません。そのため各プラグイン作者が独自に作成する必要があります。CauldronWitchery は BentoBox の [アイテムパーサー](/en/latest/BentoBox/ItemParser/)を使っているので、そこでサポートされていない機能は使えません。

    ただしゲーム内の管理者 GUI なら、制限なくどんなアイテムでも設定できます。

??? question "追加したレシピが認識されません。理由は何でしょうか？"
    いくつかの理由が考えられます。明らかなエラーがあれば、ログファイルにエラーメッセージが出ているはずです。
    
    まず確認することは、すべてのレシピが `- ` で始まっていて、すべてのアイテム（材料、大釜、レベルなど）が左側に揃っているかです。
    
    もう一つの理由は、エンティティ、アイテム、またはブックが存在しないことです。入力が正しいか確認してください。

### ブック

ブックはプレイヤーがレシピを見つけるための手段です。すごくカスタマイズできますが、タイトル、著者、ページは文字数が限られていることに気をつけてください。ゲーム内で実際に本を書いて試してから、翻訳ファイルに入れることをお勧めします。

??? question "ブックに独自の翻訳を追加できますか？"
    はい、できます。[book_id]-[locale_code].yml を作成するか、既存のファイルを変更することで追加できます。 

??? question "自動レシピ生成を無効にできますか？"
    はい、ブックから `recipe` セクションを削除するだけです。

??? question "ブックを追加できますか？"
    はい、`books` ディレクトリに新しいファイルを作成するだけです。ファイル名は `[book_id]-[locale_code].yml` とし、`[book_id]:` で始まる必要があります。

## カスタマイズ可能な GUI

このアドオンは BentoBox のカスタマイズ可能な GUI テンプレートを使っています。カスタマイズはできるだけシンプルにしましたが、一部の機能は説明が必要です。
BentoBox カスタム GUI について詳しくはこちらを参照してください: [カスタム GUI](/en/latest/Tutorials/generic/Customizable-GUI/)

??? question "GUI をカスタマイズするにはどうすればいいですか？"
    アドオンは `/plugins/BentoBox/addons/CauldronWitchery` の下に `panels` というディレクトリを作成します。

    現在カスタマイズできる GUI は 2 つです:

    - 杖パネル: `stick_panel` - すべての魔法の杖が含まれ、ユーザーが購入または入手できるパネル。
    - レシピパネル: `recipe_panel` - 魔法の杖で使える全レシピが含まれるパネル。

    各 GUI にはそれぞれに固有の機能があります。

??? question "`PREVIOUS`|`NEXT` ボタンタイプとは何ですか？"
    PREVIOUS と NEXT ボタンタイプは、GUI のスペースより多くの杖やレシピがある場合に自動ページングを作成できます。
    これらのタイプには data の下に追加パラメーターがあります:
 
    - `indexing` - ボタンにページ番号を表示するかどうかを示します。

    例: 
    ```yaml
        icon: tipped_arrow[potion_contents={custom_color:11546150}]
        title: cauldron-witchery.gui.buttons.previous.name
        description: cauldron-witchery.gui.buttons.previous.description
        data:
          type: PREVIOUS
          indexing: true
        action:
          left:
            tooltip: cauldron-witchery.gui.tips.click-to-previous
    ```

??? question "`RETURN` ボタンタイプとは何ですか？"
    RETURN ボタンタイプは recipe_panel で利用できます。杖パネルに戻ることができます。

    例: 
    ```yaml
        icon: OAK_DOOR
        title: cauldron-witchery.gui.buttons.return.name
        description: cauldron-witchery.gui.buttons.return.description
        data:
          type: RETURN
        action:
          left:
            tooltip: cauldron-witchery.gui.tips.click-to-return
    ```

??? question "`STICK` ボタンタイプとは何ですか？"
    このボタンは stick_panel で使えます。
    STICK ボタンは魔法の杖の動的エントリを作成します。魔法の杖が存在する場合だけボタンが表示されます。例えば 3 本の魔法の杖しかないのに GUI に 7 つのスペースを定義した場合、3 つのスペースだけ埋まって、残りは空になります。

    デフォルトでは杖は順序番号でソートされますが、data の下の `id` パラメーターで特定の杖を特定のスロットに割り当てることもできます。
    
    ```yaml
      data:
        type: STICK
        id: example_stick
    ```

    タイトル、説明、アイコンを指定すると、データベースデータに基づく動的生成が上書きされます。デフォルトではこれらの値はデータベースエントリから生成されます。
    このボタンは 2 つの異なるアクションタイプに対応しています:

    - RECIPES - レシピ表示パネルを開きます。
    - PURCHASE - プレイヤーに魔法の杖を購入または配布します。

    例: 
    ```yaml
      data:
        type: STICK
      actions:
        left:
          type: RECIPES
          tooltip: cauldron-witchery.gui.tips.left-click-to-view
        right:
          type: PURCHASE
          tooltip: cauldron-witchery.gui.tips.right-click-to-buy
    ```


??? question "`RECIPE` ボタンタイプとは何ですか？"
    このボタンは recipe_panel で使えます。
    RECIPE ボタンはレシピの動的エントリを作成します。レシピが存在する場合だけボタンが表示されます。例えば 3 つのレシピしかないのに GUI にレベル用の 7 つのスペースを定義した場合、3 つのスペースだけ埋まって、残りは空になります。

    デフォルトではレシピは順序番号でソートされ、その後報酬アイテム名でソートされます。
    タイトル、説明、アイコンを指定すると、データベースデータに基づく動的生成が上書きされます。デフォルトではこれらの値はデータベースエントリから生成されます。
    
    例: 
    ```yaml
      data:
        type: RECIPE
    ```

## よくある質問

??? question "レシピはどのように機能しますか？"
    すべてのレシピには 3 つのものが必要です:
    
    - プレイヤーのメインハンドにある魔法の杖
    - プレイヤーのオフハンドにあるメイン材料
    - 追加材料

    追加材料は大釜に投入するか、インベントリに持つ必要があります。これはアドオンの設定オプション `mix-in-cauldron` に依存します。このオプションが無効な場合、アイテムはプレイヤーのインベントリにある必要があります。
    
    すべて揃っていればレシピが実行されます。

??? question "カスタムの魔法の杖アイテムを追加できますか？"
    はい、Spigot がサポートしている限りは可能です。ただしテンプレートファイルでは追加できず、管理者 GUI からだけカスタムアイテムを追加できます。

??? question "プレイヤーはどのようにして魔法の杖を入手できますか？"
    プレイヤーは `/[player_cmd] witchery` コマンドで魔法の杖を購入できます。 

    管理者は杖を配布する独自の方法を作成することもできます。杖を生成する管理者コマンドがあります:
   
    `/[admin_cmd] witchery get stick <stick_id>`

??? question "メイン材料と追加材料の違いは何ですか？"
    メイン材料は、プレイヤーがレシピのために最後に用意する必要があるアイテムです。常にプレイヤーのオフハンドに持つ必要があります。

    追加材料はプレイヤーのインベントリか大釜に入れる必要があるアイテムです（設定によります）。

??? question "溶岩大釜でアイテムが燃えず、消滅もしません。"
    アドオン設定で `mix-in-cauldron` オプションが有効な場合、溶岩大釜でアイテムは燃えず、消滅もしません。
    これはアドオンの動作に必要です。溶岩大釜が必要なレシピもあって、アイテムが燃えてしまうとそういったレシピが実行できなくなるからです。大釜内でのアイテム消滅も保護措置として無効化されています。 

??? question "島の誰でも魔法の杖を使えます。制限できますか？"
    はい、島保護フラグを使って、どのユーザーグループが杖を使えるか制限できます。
    CauldronWitchery は `CAULDRON_WITCHERY_ISLAND_PROTECTION` を追加して、島ビジターからオーナーまでトグルできます。

    メンバーグループ外のユーザーは島で魔法の杖を使えません。

??? question "機能 X を追加してもらえますか？"
    [こちら](https://github.com/BentoBoxWorld/CauldronWitchery/issues)のリストに追加してください。


## 翻訳

{{ translations("CauldronWitchery") }}
