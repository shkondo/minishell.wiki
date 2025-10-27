# Minishell

## 目次


## モジュール構成図


## コーディング規約k(The Norm)
### 命名規則

- 構造体: `s_`で開始
- typedef: `t_`で開始
- union: `u_`で開始
- enum: `e_`で開始
- グローバル変数: `g_`で開始
- 識別子: 小文字、数字、アンダースコアのみ(snake_case)
- ファイル/ディレクトリ名: 小文字、数字、アンダースコアのみ

### フォーマット規則

- 関数は最大25行(関数の括弧を除く)
- 1行最大80カラム(タブは1文字ではなく表示幅でカウント)
- インデント: 4文字幅のタブ
- 関数は空行で区切る
- 関数内で変数宣言は先頭にまとめ、その後空行を1つ配置
- 1行に1つの命令または制御構造のみ
- 制御構造は中括弧を使用(単一行の単一命令は例外)

### 関数規則

- 最大4つの名前付きパラメータ
- 引数なしの関数は明示的に`void`をプロトタイプに記述
- 関数ごとに最大5つの変数宣言
- 戻り値は括弧で囲む(戻り値がない場合は除く)

### ヘッダーファイル

- ヘッダインクルード、宣言、define、プロトタイプ、マクロのみ
- 二重インクルード防止(例: `FT_FOO_H`)
- .cファイルを他の.cやヘッダーにインクルード禁止

### 禁止事項

- `for`、`do...while`、`switch`、`case`、`goto`
- 三項演算子(`?:`)
- 可変長配列(VLA)
- 暗黙的な型宣言
- `const`や`static`でないグローバル変数(プロジェクトで明示的に許可されていない限り)

### Makefile

必須ルール: `$(NAME)`、`all`、`clean`、`fclean`、`re`
不必要なリリンクは禁止
コンパイルフラグ: `-Wall -Wextra -Werror` + `cc`

## テストケース
### 1. 基本コマンド実行
```bash
# 絶対パス
/bin/ls
/bin/echo Hello World

# 相対パス
./minishell

# PATH環境変数を使用
ls -la
pwd
```

### 2. ビルトインコマンド
```bash
echo "test"
echo -n "no newline"
cd /tmp
pwd
export TEST_VAR=hello
env | grep TEST_VAR
unset TEST_VAR
exit
```

### 3. リダイレクション
```bash
echo "test" > file.txt
cat < file.txt
echo "append" >> file.txt
cat << EOF
line1
line2
EOF
```

### 4. パイプ
```bash
ls -la | grep minishell
cat file.txt | grep test | wc -l
echo "test" | cat | cat | cat
```

### 5. 環境変数展開
```bash
echo $USER
echo $HOME
echo $PATH
echo $?
export VAR=test
echo $VAR
```

### 6. クォート処理
```bash
echo 'single quotes: $USER is not expanded'
echo "double quotes: $USER is expanded"
echo "$USER lives in $HOME"
```

### 7. シグナル処理
```bash
# プロンプトでctrl-C → 新しい行表示
# プロンプトでctrl-D → 終了
# プロンプトでctrl-\ → 何もしない
# cat実行中にctrl-C → 中断
# cat実行中にctrl-D → 終了
```

### 8. エラーハンドリング
```bash
/bin/notexist        # コマンドが存在しない
cat nonexistent.txt  # ファイルが存在しない
cd /root             # 権限エラー
```

### 9. 複雑なケース
```bash
echo "test" | cat > file.txt && cat file.txt
(ls && echo "success") || echo "failure"
ls *.c
export A=1 B=2 C=3
cd .. && pwd && cd -
```

### 10. メモリリークチェック
```bash
# Linuxの場合
valgrind --leak-check=full --show-leak-kinds=all ./minishell

# macOSの場合
leaks -atExit -- ./minishell
```

## 参考文献
[Man page of BASH](https://linuxjm.sourceforge.io/html/GNU_bash/man1/bash.1.html)<br>
[Index of /gnu/bash](https://ftp.gnu.org/gnu/bash/)<br>
[Tutorial - Write a Shell in C](https://brennan.io/2015/01/16/write-a-shell-in-c/)

[C言語で自作shell作ってみた(コマンド実行とリダイレクト)](https://shivashin495.hatenablog.com/entry/2021/12/03/165748)

[Linuxで簡単なシェルを自作してみた(1)|外部コマンドの実行](https://dampgblog.hinohikari291.com/linux-shell-implementation-externalCommands/)


[Linuxで簡単なシェルを自作してみた(2)|パス名展開と引用符削除](https://dampgblog.hinohikari291.com/linux-Shell-Implementation-PathnameExpansion/)

[自作bash shellを作っていくう🐚](https://zenn.dev/rt3mis10/articles/6d174909ad8c80)
