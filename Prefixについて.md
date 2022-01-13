# Prefixを追加、編集、削除する
Prefixはコマンドで設定することができます。<br>
データベースに接続できていない場合は保存されません。
|コマンド|説明|
|-|-|
|`/prefix list <player>`|Prefixの一覧を表示します。|
|`/prefix add <player> <id> <prefix> [description ...]`|Prefixを追加します。<br>IDが登録済みの場合、上書きされます。<br>descriptionは空白を含めることができます。|
|`/prefix remove <player> <id>`|指定したIDで登録されているPrefixを削除します。|
# Prefixを取得する
初回の取得の場合、データベースへアクセスを行うため、ラグが発生します。<br>
そのため、非同期で処理する必要があります。<br>
プレイヤーがログインしている場合はログイン時にPrefixを取得するため、その必要はありません。
```Java
// 存在するプレイヤーのUUIDを取得。
UUID uuid = player.getUniqueID();

// プレイヤーに設定されている全てのPrefixの最終的な形を取得。（表示用）
// プレースホルダが適用されています。
String prefix = PrefixManager.getPrefix(uuid);
// プレイヤーに設定されている全てのPrefixをListとして取得。
// プレースホルダは適用されていません。
List<Prefix> prefixes = PrefixManager.getPrefixes(uuid);
```
# プレースホルダ
Prefixには、特殊な記号を使うために使用可能なプレースホルダが用意されています。
|プレースホルダ|対応する文字|
|-|-|
|`:star:`|✫|
|`:flower:`|✿|
|`:arrow:`|➳|
|`:heart:`|❤|
|`:star2:`|✯|
|`:check:`|✔|
|`:s:`|☯|