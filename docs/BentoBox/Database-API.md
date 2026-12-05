# はじめに

BentoBoxは開発者向けのデータベースAPIを提供しているので、自分で作る必要はありません。フラットファイル、MySQL、MongoDB、SQLite、PostgreSQL、MariaDBなどから選べます。どれが使われてるか気にしなくて大丈夫です。YAMLはデータベースとしてはサポートされなくなりましたが、Config APIで設定ファイルには引き続き使われることに注意してください。

## 哲学

BentoBoxデータベースはNoSQLアプローチを使ってます。JavaオブジェクトをJSON「ブロブ」でデータベースに保存します。各テーブルは特定のJavaオブジェクト（島、プレイヤー、チャレンジなど）用で、各エントリは1つのオブジェクトです。テーブルには一意のIDとJSONオブジェクトの2列があります。PostgreSQLなどはJSONオブジェクトをバイナリで保存でき、このアプローチを効率的に処理できます。

### BentoBox外からデータにアクセスするには？
ほとんどのサポート済みデータベース（MySQL、PostgreSQLなど）はJSONクエリをサポートしています。フラットファイルベース（JSONとSQLite）はサポートしていません。各データベースのJSONクエリについてはドキュメントを確認してください。

## 方法

クラスをBentoBoxデータベースに保存するには：

1. DataObjectを拡張するクラスを作る
2. クラスのフィールドを定義する
3. **uniqueId**という名前のStringフィールドが必要です。これはデータベースがオブジェクトを識別するために使う一意のID（キー）です
5. 保存したいフィールドすべてに@Exposeアノテーションをつける
6. [ゼロ引数コンストラクター](https://en.wikipedia.org/wiki/Nullary_constructor)があることを確認する
7. すべてのフィールドにゲッターとセッターを作る（ほとんどのIDEで自動生成できます）

**警告：** クラスの完全なカノニカル名がテーブル作成に使われますが、最大長は**64文字**のみです。パッケージとクラス名が十分に短いことを確認してください。またBentoBoxはプレフィックスを持てるので、カノニカル名の合計を約60文字以下にしてください。

カスタムフィールドなど一部の型は、シリアライズ・デシリアライズを処理する独自のAdapterクラスが必要かもしれません。

## 例
```
public class Names implements DataObject {

    @Expose
    private String uniqueId = ""; // name
    @Expose
    private UUID uuid;
    
    public Names() {}
    
    public Names(String name, UUID uuid) {
        this.uniqueId = name;
        this.uuid = uuid;
    }
    
    @Override
    public String getUniqueId() {
        return uniqueId;
    }

    @Override
    public void setUniqueId(String uniqueId) {
        this.uniqueId = uniqueId;        
    }

    /**
     * @return the uuid
     */
    public UUID getUuid() {
        return uuid;
    }

    /**
     * @param uuid the uuid to set
     */
    public void setUuid(UUID uuid) {
        this.uuid = uuid;
    }


}
```

## uniqueID

DataObjectインターフェースではgetUniqueId()とsetUniqueId()メソッドをオーバーライドする必要があります。uniqueIdはデータベース内のオブジェクトを識別する文字列です。典型的には、プレイヤーのUUID（文字列に変換）です。オブジェクトが1つだけなら、uniqueIdを定数にできます（例：「TopTen」）。uniqueIdはそのタイプのオブジェクトのスコープ内で一意である必要があります。すべてのオブジェクト型にわたって一意である必要はありません。

# データベースオブジェクトのインスタンス化

データオブジェクトを作ったら、インスタンス化して使う必要があります。プラグインを第1引数に、クラスを第2引数にしてBSBDatabaseオブジェクトを作ります。例：

`BSBDatabase<Names> names = new BSBDatabase<>(plugin, Names.class);`

# データベースへのデータ保存

データベースに書き込むには：

1. オブジェクトのインスタンスを作る（例：Namesクラス）
2. コンストラクターまたはセッターでデータを入れる
3. saveObject()メソッドで保存する

例：

`names.saveObject(new Names(user.getName(), user.getUniqueId()));`

saveObject()を繰り返し呼ぶことで複数のオブジェクトを保存できます。同じuniqueIdを持つオブジェクトは自動的に上書きされます。

# データベースからのデータロード

ロードには2つの方法があります。uniqueIdで特定のレコード（オブジェクト）をロードするか、このタイプのすべてのオブジェクトを一度にロードします。

## 単一オブジェクトのロード

必要なレコードのuniqueIdを知っていることが必要です。loadObject()メソッドにuniqueIdを渡します。例：

`Names loadedName = names.loadObject("tastybento");`

必要なデータがわかっていて、確実に存在する場合は、ロードしたオブジェクトから直接取得できます：

`UUID uuid = names.loadObject(string).getUuid();`

## すべてのオブジェクトのロード

データベース全体をメモリにロードしなければいけない場合があります。必要な時だけにしてください。すべてのオブジェクトをロードするにはloadObjects()を使います。Listで返されます。例：

`List<UUID> uuids = names.loadObjects();`

ロードは時間がかかるので、ゲーム中はメインスレッドで行わないでください。非同期スレッドでロードしてください。

# データベース内のオブジェクト存在確認

オブジェクトが存在するかどうかを確認するには、uniqueIdが必要です。こうします：

`return names.objectExists("tastybento") ? "he exists in the db" : "who?";'`

存在確認も時間がかかるので、可能ならメインスレッドで行わないでください。

# データベース内のオブジェクト削除

オブジェクトを削除するにはuniqueIdが必要です。こうして削除します：

`names.deleteObject("tastybento");`

削除に失敗するとコンソールにエラーを出しますが、それ以外は静かです。

現在、すべてのオブジェクトを一度に削除する方法はありません。

# データベースのクローズ

プラグインが無効化される時に自動的にクローズされますが、手動でクローズしたい場合はこれを使ってください：

`names.close()`

接続とJDBCリソースがすぐに解放されます。

# オブジェクトタイプのサポート

*YAMLデータベースはサポートされなくなりました！*
データベースはGSONを使ってオブジェクトをシリアライズします。ほとんどの汎用オブジェクト型と[ConfigurationSerializable](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/configuration/serialization/ConfigurationSerializable.html)を実装するBukkitクラスがサポートされています。例：

* World
* Location
* Vector（BukkitのVector）
* PotionEffectType
* など

カスタムオブジェクトをシリアライズして保存したい場合は、Bukkitの[ConfigurationSerializable](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/configuration/serialization/ConfigurationSerializable.html)インターフェースを実装してください。
