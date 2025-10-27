# Minishell

## 目次


## モジュール構成図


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


4. パイプ
bashls -la | grep minishell
cat file.txt | grep test | wc -l
echo "test" | cat | cat | cat


5. 環境変数展開
bashecho $USER
echo $HOME
echo $PATH
echo $?
export VAR=test
echo $VAR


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