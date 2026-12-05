# BentoBox Config API

これはYAMLファイル用のBukkit Config APIを強化したAPIです。BentoBox Config APIには以下の機能があります：

1. 設定ファイルを保存してもコメントが残ります
2. アドオン更新時に新しい設定オプションで設定ファイルを更新できます
3. configクラスが設定の取得と保存も行います

このAPIを使わずに、saveDefaultConfig()、getConfig()などの標準Bukkit APIメソッドを使うこともできます。

## はじめに — 例

新しいアドオン用のconfigファイルを作るとしましょう。多分こんな感じです：

```yaml
# This is my config.yml file
# It is for my addon

world:
  # This is the name of the world.
  name: My_world_name
  # Size - minimum is 10, max is 100
  size: 100
```

### ConfigObject
Config APIを使うには、`ConfigObject`を実装するクラスを作ります。

```java
public class Settings implements ConfigObject {

}
```

このconfigオブジェクトの保存先を指定します。アドオンのデータフォルダからの相対パスです。

```java
@StoreAt(filename="config.yml") // Explicitly call out what name this should have.
public class Settings implements ConfigObject {

}
```

### @ConfigEntry
次に、configに入れたいフィールドを追加します。`@ConfigEntry`アノテーションを使います。

```java
@StoreAt(filename="config.yml") // Explicitly call out what name this should have.
public class Settings implements ConfigObject {
    @ConfigEntry(path = "world.name")
    private String worldName = "My_world_name";

    @ConfigEntry(path = "world.size")
    private int worldSize = 100;
}
```

フィールドはデフォルト値が割り当てられていることに注意してください。

### ゲッターとセッター
次に、フィールドにアクセスするゲッターとセッターを追加します。名前は[JavaBeans命名規則](https://www.oreilly.com/library/view/javaserver-pages-3rd/0596005636/ch20s01s01.html)に従います。

```java
@StoreAt(filename="config.yml") // Explicitly call out what name this should have.
public class Settings implements ConfigObject {
    @ConfigEntry(path = "world.name")
    private String worldName = "My_world_name";

    @ConfigEntry(path = "world.size")
    private int worldSize = 100;

    public String getWorldName() {
        return worldName;
    }
    public void setWorldName(String worldName) {
        this.worldName = worldName;
    }
    public int getWorldSize() {
        return worldSize;
    }
    public void setWorldSize(int worldSize) {
        this.worldSize = worldSize;
    }
}
```

### `@ConfigComment`
`ConfigComment`アノテーションでコメントを追加できます。

```java
@StoreAt(filename="config.yml") // Explicitly call out what name this should have.
@ConfigComment("This is my config.yml file") // Note that the comment will automatically
@ConfigComment("It is for my addon") // be proceeded with a # and space
public class Settings implements ConfigObject {
    @ConfigEntry(path = "world.name")
    @ConfigComment("This is the name of the world.")
    private String worldName = "My_world_name";

    @ConfigEntry(path = "world.size")
    @ConfigComment("Size - minimum is 10, max is 100")
    private int worldSize = 100;

    public String getWorldName() {
        return worldName;
    }
    public void setWorldName(String worldName) {
        this.worldName = worldName;
    }
    public int getWorldSize() {
        return worldSize;
    }
    public void setWorldSize(int worldSize) {
        this.worldSize = worldSize;
    }
}
```

### ロードと保存

Addonクラスでconfigを読み込むには：

```java
Settings settings = new Config<>(this, Settings.class).loadConfigObject();
```

Addonクラスでconfigを保存するには：

```java
Settings settings = new Settings();
new Config<>(this, Settings.class).saveConfigObject(settings);
```

読み込んだ直後に保存するのがいいです。設定ファイルが最新のオプションとコメントで更新されます。初期configを作るには、jarに入っているデフォルトconfig.ymlをAddonの`saveDefaultConfig()`メソッドで保存してください。config.yml以外を使ってる場合は`saveResource(resourcePath, replace)`が使えます。

### デフォルト設定ファイル
アドオンのjarにデフォルトのconfig.ymlを入れます。アドオンの`saveDefaultConfig()`メソッドでファイルシステムに保存します。全体的な流れはこんな感じです：

1. saveDefaultConfig() - config.ymlが存在しなければ、jarからデフォルトを保存
2. Config APIでconfigをロードして、管理者の設定を取得
3. Config APIでconfigを保存してconfig.ymlを最新オプションで更新

詳しくはJavaDocsを読んでください。
