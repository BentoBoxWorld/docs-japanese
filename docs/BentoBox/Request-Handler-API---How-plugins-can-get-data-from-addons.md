# Request Handler API

**注意：** このAPIは非推奨です。ほとんどのアドオンがプラグインとしてロードされるようになったからです。参照用として残されています。

---

このAPIはプラグイン作者がアドオンからデータをリクエストできます。アドオン作者は公開するデータを選べます。Javaのセキュリティ機構により、プラグインはアドオン内のクラスに直接アクセスできません。

## Levelアドオンの例

Levelアドオンは2つのリクエストハンドラー[LevelRequestHandler](https://github.com/BentoBoxWorld/Level/blob/develop/src/main/java/world/bentobox/level/requests/LevelRequestHandler.java)と[TopTenRequestHandler](https://github.com/BentoBoxWorld/Level/blob/develop/src/main/java/world/bentobox/level/requests/TopTenRequestHandler.java)を公開しています。ここではプラグインがLevelRequestHandlerからプレイヤーのレベルを取得する例を示します。

### LevelRequestHandler

ラベル：`island-level`

入力マップ：

* `world-name` -> String
* `player` -> UUID

    !!! example "コード例"
        ```java
            /**
             * Returns the level of this player's island in the given world.
             * @param playerUUID UUID of the player, not null.
             * @param worldName Name of the world (Overworld) the island is in, not null.
             * @return the player's island level or {@code 0L} if the input was invalid or
             *         if this player does not have an island in this world.
             */
            public long getIslandLevel(UUID playerUUID, String worldName) {
                return (Long) new AddonRequestBuilder()
                    .addon("Level")
                    .label("island-level")
                    .addMetaData("world-name", worldName)
                    .addMetaData("player", playerUUID)
                    .request();
            }
        ```

アドオンが公開するデータは、アドオンのコードまたはドキュメントで確認できます。

# アドオンからデータを公開する
データを公開するには、[AddonRequestHandler](https://bentoboxworld.github.io/BentoBox/world/bentobox/bentobox/api/addons/request/AddonRequestHandler.html)を拡張するクラスを作ります。その後、アドオンにリクエストハンドラーを登録します。例：

```
        // Register request handlers
        registerRequestHandler(new LevelRequestHandler(this));
        registerRequestHandler(new TopTenRequestHandler(this));
```

ハンドラーはコンストラクターでラベルを定義します。例：

```
    public LevelRequestHandler(Level addon) {
        super("island-level"); // the label is "island-level"
        this.addon = addon;
    }
```

ラベルはアドオン内で一意である必要があります。

次に、マップをパラメーターとして受け取る`handle`メソッドをオーバーライドします。

```
    @Override
    public Object handle(Map<String, Object> map) {
```

マップの内容は自由に定義できますが、Objectはアドオン内だけの非公開クラスであってはいけません。すべてのプラグインがアクセスできるクラスだけ使えます。非公開クラスを使おうとすると例外が発生します。だから整数、long、BukkitのLocation、ワールドなどは大丈夫です。

プラグイン作者が使えるように、マップの内容をドキュメント化するのがいいです。

```
        /*
            What we need in the map:
            0. "world-name" -> String
            1. "player" -> UUID
            What we will return:
            - 0L if invalid input/player has no island
            - the island level otherwise (which may be 0)
         */
```

その後マップを処理して結果を返します。

```

        if (map == null || map.isEmpty()
                || map.get("world-name") == null || !(map.get("world-name") instanceof String)
                || map.get("player") == null || !(map.get("player") instanceof UUID)
                || Bukkit.getWorld((String) map.get("world-name")) == null) {
            return 0L;
        }

        return addon.getIslandLevel(Bukkit.getWorld((String) map.get("world-name")), (UUID) map.get("player"));
    }
```

`Object`を返すので、プラグイン作者が正しい型にキャストする必要があります。この例では`long`です。マップの形式エラーからアドオンを守るため、パラメーターチェックをしっかり行うのがいいです。
