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

### ルータの名前の変更

- 付けたい名前：`IX2215`

```
Router(config)# hostname IX2215
IX2215(config)#
```

この名前は SSH 等でコンソールに入ったときや、Web コンソールにアクセスした際に表示されます

### admin ユーザーとパスワードの追加

- ユーザー名：`myname`
- パスワード：`mypassword`

```
Router(config)# username myname password plain 1 mypassword administrator
```

### コンフィグの保存

- `write memory` 省略形： `wr m`

```
Router(config)# write memory
Building configuration...
% Warning: do NOT enter CNTL/Z while saving to avoid config corruption.
Router(config)#
```

### 各種ログインを有効化する

#### SSH
```
Router(config)# ssh-server ip enable
```

#### Telnet

```
Router(config)# telnet-server ip enable
```

#### Web コンソール

```
Router(config)# http-server ip enable
```
___

※随時加筆・修正します

## 執筆者一覧
- はるさめ [@HarusameTech](https://twitter.com/HarusameTech)
- mkaraki