# BentoBox永続メタデータAPI

BentoBoxでは、ユーザー、プレイヤー、島にメタデータを永続的に保存できます。
独自のデータベースを作らず、このAPIでデータを保存できるアドオンもあります。
たとえば Borderアドオンは、ユーザーが境界表示をオンにしているかオフかを示すbooleanを保存するだけです。これをデータベーステーブルに入れるのは無駄なので、ユーザークラス経由で Playerオブジェクトにメタデータとして置けます。

## クイック例

### メタデータの設定
文字列キーと、保存したいオブジェクトを持つ新しい`MetaDataValue`を渡してメタデータを設定します。
```
// Place a boolean tag on the user with the value of true and name it Border_state
user.putMetaData("Border_state", new MetaDataValue(true));
```

### メタデータの確認
メタデータは文字列キーで読み込みます。戻り値は`Optional`なので、存在するかどうかを確認できます。
```
// Check if the user has the metadata called Border_state
boolean on = user.getMetaData("Border_state").map(md -> md.asBoolean()).orElse(false);
```

`getMetaData`は`Optional`を返します。存在しないキーを確認すると`Optional.empty()`が返されます。
存在チェックだけしたいなら`isPresent()`を使います。

```
if (user.getMetaData("My_key").isPresent()) {
    // Do something
} else {
    // Do something else
}
```

`ifPresent()`メソッドを使うこともできます：

```
user.getMetaData("My_key").ifPresent(key -> System.out.println("Your key value is " + key.asInt()));
```

通常は値を取得して処理したいなら、`map()`と`orElse()`を使うのが一番便利です。

### メタデータの削除
キーを指定して島またはユーザーからメタデータを削除します。

例:
```
island.removeMetaData("Bank_balance");
```
削除されたかどうかを確認したい場合、`removeMetaData`は削除されたデータの`MetaDataValue`を返します。存在しなかった場合は`Optional.empty()`か`null`を返します。

## サポートされる値
以下の型でメタデータを保存できます。

* String
* Integer
* Float
* Double
* Long
* Short
* Byte
* Boolean

## ゲッター
型を指定しないでデータを保存できますが、取得する時は正しいゲッターを使う必要があります。
間違ったゲッターだとデータは`null`になります。

* `asInt()`
* `asFloat()`
* `asDouble()`
* `asLong()`
* `asShort()`
* `asByte()`
* `asBoolean()`
* `asString()`

例：
```
String nameTag = user.getMetaData("Level_nametag").map(MetaData::asString).orElse("No nametag");
```

## キーの命名規則
キーの名前は自由ですが、他のアドオンと衝突を避けるため、慣例としてアドオン名をプレフィックスにします。例：

* Level_name
* Challenges_latestChallenge
* Border_state
* など

## 島とプレイヤーオブジェクトのメタデータ
島とプレイヤーオブジェクトは、ユーザークラスと同じメタデータAPIを持ちます。プレイヤーオブジェクトのメタデータも操作できますが、ユーザークラスを通じた方がいいです。

島のメタデータはサーバーシャットダウン時またはデータベース定期保存時に保存されます。
