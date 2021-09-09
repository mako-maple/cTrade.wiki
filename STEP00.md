# quickfix をコピー
Copy Repository  [http://github.com/quickfix/quickfix.git](http://github.com/quickfix/quickfix.git)

> ### 古いリポジトリをクローンする
> $ git clone https://github.com/xxx/old-repository.git  
> $ cd old-repository　

> ### 古いリポジトリのGitの更新情報を削除する
> $ rm -rf .git　.gitignore

> ### 新しいリポジトリを新規作成する
> $ git init  
> $ git add .  
> $ git commit -m "Initial commit"  
> $ git remote add origin https://github.com/xxx/new-repository.git  
> $ git push -u origin master  

# コンパイル

```
./bootstrap  
./configure  --with-openssl  --with-python3  
make && make check  
```

### 注意

check でエラーになる場合は ruby のインストールを確認のこと  
make が途中で止まってしまう場合、configure ファイルの中の -O2 を削除のこと（コンパイル最適化が仮想環境で邪魔する場合がある）




