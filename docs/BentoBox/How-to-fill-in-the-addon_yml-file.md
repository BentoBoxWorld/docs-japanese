# addon.ymlファイルの記入方法

## このファイルとは何ですか？

**addon.yml**ファイルは、BSkyBlockがアドオンをロードする際に必要な情報を提供します。属性をセットで指定し、各属性は新しい行に、インデントなしで定義します。

このファイルがないか、正しく記入されていない場合、BSkyBlockはアドオンをロードして`INVALID_DESCRIPTION`とマークします。

## 必須属性

### name

**説明：** アドオンの名前です。

**コード：**
```yaml
name: "MySuperAddon"
```

**注意事項：**
1. 英数字とアンダースコア（a-z,A-Z,0-9, \_）のみ使用できます。
2. スペースは使えず、自動的にアンダースコアに変換されます。
3. BSkyBlock API全体でアドオンを識別するために使われます。
4. ユーザーが`/bsadmin version YourSuperAddon`と入力したときに表示されます。

### main

**説明：** `BSAddon`を拡張するクラスへのパスです。

**コード：**
```yaml
main: fr.poslovitch.myaddon.MySuperAddon
```

**注意事項：**
1. Bukkitと同じように、クラスファイルを含む完全な名前空間を指定します。たとえば名前空間が`fr.poslovitch.myaddon`でクラスが`MySuperAddon`なら、`fr.poslovitch.myaddon.MySuperAddon`と指定します。

### version

**説明：** アドオンのバージョンです。

**コード：**
```yaml
version: 1.0.0
```

**注意事項：**
1. 文字列なら何でも大丈夫ですが、通常はMajorRelease.MinorRelease.FixRelease形式（例：3.6.1）です。
2. ユーザーが`/bsadmin version YourSuperAddon`と入力したときに表示されます。

## オプション属性

必須属性に加えて、アドオンの詳細情報をBSkyBlockに提供できます。

これらは任意で指定できます。

### authors

**説明：** アドオンを作成した開発者を記載できます。複数人でも自分だけでも大丈夫です。

**コード：**
```yaml
authors: ["Poslovitch", "Tastybento", "you, maybe? :P"]
# アドオンのauthorsリストに私たちのニックネームを追加することを遠慮なくしてください。ありがたく思います！
```

**注意事項：**
1. 開発者にクレジットを与えます
2. ユーザーが`/bsadmin version YourSuperAddon`と入力したときに表示されます。

### description

**説明：** アドオンが何をするかの説明です。

**コード：**
```yaml
description: "It makes you die when you jump. So 2017."
```

**注意事項：**
1. 複数行で説明できます（_詳しく説明するなら複数行あると便利ですから！_）。
2. ユーザーが`/bsadmin version YourSuperAddon`と入力したときに表示されます。

### website

**説明：** アドオンまたは作者のウェブサイトです。

**コード：**
```yaml
website: "https://github.com/tastybento/bskyblock"
```

**注意事項：**
1. 専用サイトがなければ、GitHubリポジトリのリンクで大丈夫です。
2. ユーザーが`/bsadmin version YourSuperAddon`と入力したときに表示されます。
