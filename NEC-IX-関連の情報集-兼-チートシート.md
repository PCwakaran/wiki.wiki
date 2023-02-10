# はじめに

編集中のページです。ご注意ください  
また、予告なしに削除、あるいは編集される場合があります

# もくじ

- コマンドリファレンスリンク
- 絶対覚えておくべき操作

## コマンドリファレンスリンク

[コマンドリファレンスマニュアル🔗](https://www.support.nec.co.jp/View.aspx?id=3170102594)

## 絶対覚えておくべき操作

- コンフィグに入る
  - `enable-config` 省略形：`en`

```
Router# enable-config
Enter configuration commands, one per line. End with CNTL/Z.
Router(config)# 
```

- コンフィグから抜ける
  - `exit` ショートカット：[Ctrl] + [Z]

```
Router(config)# exit
Router#
```

- admin ユーザーとパスワードの追加
  - ユーザー名：`myname`
  - パスワード：`mypassword`

```
Router(config)# username myname password plain 1 mypassword administrator
```

___

※随時加筆・修正します
<div align="right">_Edited by_ はるさめ@<a href="https://twitter.com/HarusameTech" rel="noopener noreferrer">HarusameTech</a></div>