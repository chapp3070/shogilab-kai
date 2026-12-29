# 将棋ラボ・改の配布ページ

Android アプリ「将棋ラボ・改」を配るための、1枚だけのページです。公開しているのは https://chapp3070.github.io/shogilab-kai/ です。

アプリのソースと APK は、ここにはありません。ソースは [joban-tree](https://github.com/chapp3070/joban-tree) に、APK はその [GitHub Releases](https://github.com/chapp3070/joban-tree/releases) に置いています。ページのボタンは、そのファイルへ直接つながっています。

不具合の報告や、権利についての連絡は [Issues](https://github.com/chapp3070/shogilab-kai/issues) へお願いします。だれでも読める場所なので、個人の情報は書かないでください。

## 新しい版を出すとき

例は 0.3.0 です。コマンドは Git Bash で動かします。

### 1. APK を作る（joban-tree で）

1. `android/app/build.gradle.kts` の `versionCode` を1つ増やし、`versionName` を新しい版にする
2. joban-tree の README の「[配布用の APK を作る](https://github.com/chapp3070/joban-tree/blob/feat/start-positions/README.md#配布用の-apk-を作る)」のとおりに作り、`shogilabkai-0.3.0.apk` という名前にする。鍵は、前の版と同じ `debug.keystore` を使う（新しく作らない）
3. **前の版と同じ鍵で署名できているかを確かめる。** 次のコマンドで出る証明書の SHA-256 が、このページの「署名の証明書」の値と同じならよい。違う鍵で署名すると、更新として入れられず、入れ直した人のデータが消える（`ANDROID_HOME` は、Android の開発ツールを入れたフォルダ）

```
"$ANDROID_HOME/build-tools/37.0.0/apksigner.bat" verify --print-certs shogilabkai-0.3.0.apk
```

### 2. GitHub Releases に置く

説明文（`notes.md`）は、[前の版のもの](https://github.com/chapp3070/joban-tree/releases)を書き直して使います。ソースコードの場所の3つ（この版のタグ、やねうら王のコミット、エンジンのビルドの手順）は、GPLv3 のために必ず書きます。

`YaneuraOu-96b9ae5.tar.gz` は、やねうら王のソースの一式です。エンジンのコミットを変えていなければ、前の版に付けたものをそのまま使います。

```
git tag android-v0.3.0 <APK を作ったコミット>
git push origin android-v0.3.0
gh release create android-v0.3.0 -R chapp3070/joban-tree --verify-tag -t "将棋ラボ・改 0.3.0" -F notes.md shogilabkai-0.3.0.apk YaneuraOu-96b9ae5.tar.gz
```

`--verify-tag` は、タグが無いときに、別のコミットのリリースができるのを防ぎます。

### 3. ページを直す

`index.html` の次の所を直して `main` に push すると、数分でページに出ます（GitHub Pages）。

- 版と日付、`android-v0.2.0` と `shogilabkai-0.2.0.apk` を使っている所の全部
- 大きさの2か所（ボタンの MB と、「ファイルの確認」のバイト数）
- ファイルの SHA-256。証明書の SHA-256 は変わらない
- 「動作の確認」。その版で確かめたことに書き直す
- 機能、入れ方、画面の画像、元のアプリの版、エンジンのコミットは、変わったときだけ

最後に、ページのボタンから APK を取り直して、SHA-256 がページの値と同じかを確かめます。

## 画像と書体

画面の画像は、1080×2424 の端末で撮り、時計の帯と下の操作の帯を除いて 720×1480 にしたものです。`-dark` が付くほうは、暗い配色のときに出ます。

`fonts/joban-mincho-600.woff2` には、題と見出しに使う字しか入っていません。見出しの字を変えたら、joban-tree の `src/assets/fonts/joban-mincho-600.woff2` から作り直してください。

```
pip install fonttools brotli
pyftsubset joban-mincho-600.woff2 --text="題と見出しに使う字を全部" --flavor=woff2 --layout-features=palt,kern --name-IDs='*' --output-file=fonts/joban-mincho-600.woff2
```

## ライセンス

GPLv3（`LICENSE`）です。ただし、`fonts/` の書体は [Noto Serif JP](https://github.com/google/fonts/tree/main/ofl/notoserifjp) を題と見出しの字だけに削ったもので、SIL Open Font License 1.1（`fonts/OFL-NotoSerifJP.txt`）です。

「将棋ラボ・改」は、skiri7kenteki さんの Web アプリ [joban-tree](https://github.com/skiri7kenteki/joban-tree)（GPLv3）を、2026年12月に Android 向けに作り直した改造版です。元のアプリの作者は関わっていません。

Copyright © 2026 skiri7kenteki（元のアプリ）、chapp3070（改造した部分と、このページ）
