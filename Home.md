# ブランチ
- master 本家に追従
- develop reproのコード

# アップデート
元のリポジトリからmasterをアップロードする方法を記載しておきます。

```
git remote add upstream git@github.com:RobertMenke/rm-emoji-picker.git
git fetch upstream 
git merge upstream/master
npm run build-lib # dist/EmojiPicker.js の生成
npm run build-example # exampleの生成 open exmaple/index.html
```