```
Authentication plugin 'mysql_native_password' cannot be loaded: dlopen(/opt/homebrew/Cellar/mysql/9.0.1_6/lib/plugin/mysql_native_password.so, 0x0002): tried: '/opt/homebrew/Cellar/mysql/9.0.1_6/lib/plugin/mysql_native_password.so' (no such file), '/System/Volumes/Preboot/Cryptexes/OS/opt/homebrew/Cellar/mysql/9.0.1_6/lib/plugin/mysql_native_password.so' (no such file), '/opt/homebrew/Cellar/mysql/9.0.1_6/lib/plugin/mysql_native_password.so' (no such file)
```

- エラー発生.

```
brew install mysql-shell
```

ログイン

```
 mysqlsh --uri mysql://uwsfzqyqzxbmtrur:<your_password>@bpibb0xpmwvlcubwsjnk-mysql.services.clever-cloud.com:3306/bpibb0xpmwvlcubwsjnk
```
