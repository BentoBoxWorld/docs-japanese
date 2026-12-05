# BentoBox ItemParser

configファイルではアイテムスタックを定義しにくいです。
アイテムごとにメタデータが異なる可能性があるためです。
だからBentoBoxはASkyBlock時代から受け継いだ独特のフォーマットを使っています。

## クイック例

### 汎用Minecraftアイテム変換

バニラの`/give`コマンドと同じ書き方ができます。アイテムコンポーネントも含められます。

    - minecraft:diamond_sword[lore=["A legendary weapon"]]
    - minecraft:stone
    - diamond_chestplate[enchantments={mending:1,protection:4,unbreaking:3}]

### 一般的な変換

デフォルトでは、すべてのアイテムは次のフォーマットで指定します：
    
    - [TYPE]<:QUANTITY>

数量はオプションです。指定する場合は`:`の後に続けます。

すべてのタイプは[Material](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html)で確認できます。

ただし、特別な指定ができるアイテムもあります。下記で説明します。

### ダメージ可能なアイテム

ダメージ可能なアイテムは次のフォーマットで指定します：

    - [TYPE]:<DAMAGE_AMOUNT>:<QUANTITY>

ダメージ量と数量はどちらもオプションです。

### ポーションと先端付き矢

ポーション、スプラッシュポーション、残留ポーション、先端付き矢は同じパターンです：

    - [TYPE]:<POTION_TYPE>:QUANTITY

[TYPE]はPOTION、SPLASH_POTION、LINGERING_POTION、TIPPED_ARROWのどれかです。
ポーションのタイプは[PotionTypes](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionType.html)で確認できます。

例：

    - POTION:STRENGTH:1 - 力I(拡張)ポーション1個
    - SPLASH_POTION:INSTANT_DAMAGE:2 - ダメージIIスプラッシュポーション2個
    - LINGERING_POTION:STRONG_LEAPING:1 - 跳躍IIの残留ポーション1個
    - TIPPED_ARROW:WEAKNESS:1 - 弱体化I先端付き矢1本

### バナー

バナーは次のスキームで指定できます：

    - [color]_BANNER:QUANTITY<:PatternType:DyeColor>

パターンは複数指定できます。順序は、パターン、染料の色の順で指定します。

パターンタイプは[PatternType](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/block/banner/PatternType.html)で確認できます。

染料の色は[DyeColor](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/DyeColor.html)で確認できます。


### プレイヤーヘッド

プレイヤーヘッドは次のスキームで指定できます：

 - PLAYER_HEAD:<Name|Trimmed UUID|UUID|Texture>:<QUANTITY>

PLAYER_HEAD - このアイテムがプレイヤーヘッドであることを示します。
次の部分で以下のいずれかを指定できます：

    - プレイヤー名
    - プレイヤートリムUUID（ハイフンなし）
    - プレイヤーUUID（ハイフン付き）
    - テクスチャのURL

最後にスタック内のプレイヤーヘッドの個数を指定します。
例：`PLAYER_HEAD:BONNe1704` - BONNe1704のスキンのヘッド1個。

### カスタムモデルデータ

カスタムモデルデータはどのアイテムにも追加できます。指定文字列のどこにでも追加でき、スキームは：

- `CMD-[number]`

例：

- IRON_INGOT:2:CMD-12345678 => 鉄のインゴット2個、カスタムモデルデータ`12345678`
- GOLD_INGOT:CMD-12345678 => 金のインゴット、カスタムモデルデータ`12345678`
- PLAYER_HEAD:BONNe1704:CMD-12345678 => BONNe1704のヘッド、カスタムモデルデータ`12345678`
