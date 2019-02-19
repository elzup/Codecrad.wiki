Welcome to the Codecrad wiki!

## editor tips
プログラミングにおける細かい編集単位



削除: del, erase

```diff
-const aDel = "hogeErase"
+const a = ""
```

行入れ替えソート: chain, line

```diff
chain1
-chain3
chain2
+chain3

+line1
line2
line3
-line1
```


引数削除

```diff
-hoge(a, b, del1, del2)
+hoge(a, b)
```


一文字削除パターン

```diff
-tickXtack
-tickYtack
-tickztack

+ticktack
+ticktack
+ticktack
```

張替え

```diff
const koura = 0

-console.log(noko2)
-console.log(pata2)
-console.log(kuribo)
+console.log(koura)
+console.log(koura)
+console.log(koura)
```