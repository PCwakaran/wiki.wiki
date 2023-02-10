編集中のページです。ご注意ください  
また、予告なしに削除、あるいは編集される場合があります

## コマンドリファレンスリンク

[コマンドリファレンスマニュアル🔗](https://www.support.nec.co.jp/View.aspx?id=3170102594)

## 絶対覚えておくべき操作

### コンフィグに入る
- `enable-config` 省略形：`en`
- `configure terminal` 省略形：`con t` (Cisco IOS風の記述)

```
Router# enable-config
Enter configuration commands, one per line. End with CNTL/Z.
Router(config)# 
```

### コンフィグから抜ける
- `exit`
- ショートカット：[Ctrl] + [Z] (むやみに使うのは推奨しない)

```
Router(config)# exit
Router#
```

### admin ユーザーとパスワードの追加
- ユーザー名：`myname`
- パスワード：`mypassword`

```
Router(config)# username myname password plain 1 mypassword administrator
```

### コンフィグの保存
- `write memory` 省略: `wr m`

___

※随時加筆・修正します

## 執筆者一覧
- はるさめ [@HarusameTech](https://twitter.com/HarusameTech)
- mkaraki