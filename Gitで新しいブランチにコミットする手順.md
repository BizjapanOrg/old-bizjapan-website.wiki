# Gitで新しいブランチにコミットする手順

git pull
//エディタ上で、conflictを修正
git checkout -b "作りたいbranch名"
git add -A
git commit -m "コミットメッセージ"
git push origin "自分のいるbranch名"
pull request
//merge承認されるのを待つ！

# 間違えた場合のTips

//工程の一個前に戻す
git reset --hard
//工程の一個前に戻す
git reset --soft