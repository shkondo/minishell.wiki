# Minishell Project Document

## 目次
1. [モジュール構成図](#anchor1)
1. [主要データフロー図](#anchor2)
1. [コーディング規約(The Norm)](#anchor3)
1. [テストケース](#anchor4)
1. [参考文献](#anchor5)

<a id="anchor1"></a>
## 1. モジュール構成図

![モジュール構成図](img/module_diagram.drawio.png)

<a id="anchor2"></a>
## 2. 主要データフロー図

![主要データフロー図](img/dataflow_diagram.drawio.png)

<a id="anchor3"></a>
## 3. コーディング規約(The Norm)
### 命名規則
| 種類 | プレフィックス | 例 |
| ---- | ---- | ---- |
| 構造体 | `s_`| `s_token` |
| typedef | `t_`| `t_token` |
| union | `u_`| `u_data` |
| enum | `e_` | `e_token_type` |
| グローバル変数 | `g_` | `g_signal` |

- 識別子: 小文字、数字、アンダースコア`_`のみ(snake_case)
- ファイル/ディレクトリ名: 小文字、数字、アンダースコア`_`のみ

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

<a id="anchor4"></a>
## 4. テストケース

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
# echo
echo "test"
echo -n "no newline"
echo -n -n -n "multiple -n"
echo $USER

# cd
cd /tmp
cd ..
cd
cd -

# pwd
pwd

# export
export TEST_VAR=hello
export VAR1=value1 VAR2=value2

# env
env
env | grep TEST

# unset
unset TEST_VAR

# exit
exit
exit 42
```

### 3. リダイレクション
```bash
# 出力リダイレクト
echo "test" > file.txt
ls -la > output.txt

# 入力リダイレクト
cat < file.txt
wc -l < file.txt

# 追記
echo "line1" > file.txt
echo "line2" >> file.txt

# ヒアドキュメント
cat << EOF
line1
line2
line3
EOF

# 複数のリダイレクト
< infile cat > outfile
> outfile cat < infile
```

### 4. パイプ
```bash
# 基本
ls -la | grep minishell
cat file.txt | grep test | wc -l

# 複数パイプ
echo "test" | cat | cat | cat

# パイプとリダイレクト
ls | grep .c > c_files.txt
< input.txt cat | grep test > output.txt
```

### 5. 環境変数展開
```bash
# 基本
echo $USER
echo $HOME
echo $PATH

# 終了ステータス
ls
echo $?
ls /nonexistent
echo $?

# 複数の変数
echo $USER $HOME

# 存在しない変数
echo $NONEXISTENT
```

### 6. クォート処理
```bash
# シングルクォート
echo 'single quotes: $USER is not expanded'
echo '$USER'

# ダブルクォート
echo "double quotes: $USER is expanded"
echo "$USER lives in $HOME"

# 混在
echo "double '$USER' single"
echo 'single "$USER" double'

# 空のクォート
echo '' "" '' ""
```

### 7. シグナル処理
```bash
# 空のプロンプトでctrl-C → 新しい行
# 空のプロンプトでctrl-D → 終了
# 空のプロンプトでctrl-\ → 何もしない

# 入力途中でctrl-C → 新しい行
# 入力途中でctrl-D → 何もしない
# 入力途中でctrl-\ → 何もしない

# コマンド実行中(cat)でctrl-C → 中断、新しいプロンプト
# コマンド実行中(cat)でctrl-D → EOFとして処理
# コマンド実行中(cat)でctrl-\ → 何もしない
```

### 8. エラーハンドリング
```bash
# 存在しないコマンド
/bin/notexist
notexist

# 存在しないファイル
cat nonexistent.txt
< nonexistent.txt cat

# 権限エラー
cd /root
cat /etc/shadow

# 空のコマンド
""
''

# 空白のみ
" "
"    "
```

### 9. 複雑なケース
```bash
# 複数のリダイレクトとパイプ
< input.txt cat | grep test | wc -l > output.txt

# 変数展開とクォート
export VAR="hello world"
echo "$VAR"
echo '$VAR'

# 環境変数の設定と参照
export A=1
export B=$A
echo $B

# パスの変更
export PATH="/bin:/usr/bin"
ls
export PATH=""
ls  # エラー

# ヒアドキュメントと変数
cat << EOF
$USER
$HOME
EOF

cat << 'EOF'
$USER
$HOME
EOF
```

### 10. メモリリークチェック
```bash
# Linuxの場合
valgrind --leak-check=full --show-leak-kinds=all --track-origins=yes ./minishell

# macOSの場合
leaks -atExit -- ./minishell

# 実行例
./minishell
> echo "test"
> ls | cat
> exit
```

### 11. 境界テスト
```bash
# 非常に長いコマンド
echo "a very very very long string..." (80文字以上)

# 多数の引数
echo arg1 arg2 arg3 ... arg100

# 多数のパイプ
cat | cat | cat | cat | cat | cat | cat | cat

# ネストしたクォート(エラー)
echo "test'nested"quote"

# 閉じられていないクォート(エラー)
echo "test
echo 'test

# 未実装の特殊文字(エラー)
echo test; echo test2
echo test \ test2
```

<a id="anchor5"></a>
## 5. 参考文献

### 公式ドキュメント
[Man page of BASH](https://linuxjm.sourceforge.io/html/GNU_bash/man1/bash.1.html)

[GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/)

[Index of /gnu/bash](https://ftp.gnu.org/gnu/bash/)

### チュートリアル
[Tutorial - Write a Shell in C](https://brennan.io/2015/01/16/write-a-shell-in-c/)

[Write Your Own Shell](https://www.cs.purdue.edu/homes/grr/SystemsProgrammingBook/Book/Chapter5-WritingYourOwnShell.pdf)

### 日本語記事
[C言語で自作shell作ってみた(コマンド実行とリダイレクト)](https://shivashin495.hatenablog.com/entry/2021/12/03/165748)

[Linuxで簡単なシェルを自作してみた(1)|外部コマンドの実行](https://dampgblog.hinohikari291.com/linux-shell-implementation-externalCommands/)


[Linuxで簡単なシェルを自作してみた(2)|パス名展開と引用符削除](https://dampgblog.hinohikari291.com/linux-Shell-Implementation-PathnameExpansion/)

[自作bash shellを作っていくう🐚](https://zenn.dev/rt3mis10/articles/6d174909ad8c80)

### システムコール・API
[man 3 readline](https://man7.org/linux/man-pages/man3/readline.3.html)

[man 2 fork](https://man7.org/linux/man-pages/man2/fork.2.html)

[man 2 execve](https://man7.org/linux/man-pages/man2/execve.2.html)

[man 2 pipe](https://man7.org/linux/man-pages/man2/pipe.2.html)

[man 2 dup2](https://man7.org/linux/man-pages/man2/dup.2.html)

[man 7 signal](https://man7.org/linux/man-pages/man7/signal.7.html)