### 個人ブランチの作成
1. GitBashでspeedプロジェクトにcdする。<br>

2. ローカルブランチを作成する<br>
`git checkout -b kato`<br>

3. githubにpushする<br>
`git push origin kato`<br>

### コード修正の手順
1. 作業開始する前にmasterブランチを個人ブランチにマージする。<br>
`git checkout master`<br>
`git pull`<br>
`git checkout kato`<br>
`git merge master`<br>
　<br>
コンフリクトが発生すると以下のメッセージが表示される。<br>
`CONFLICT (content): Merge conflict in コンフリクトしたファイル名`<br>
ローカルのファイルが中途半端にマージされた状態になっているため、手でソースを直す。<br>
ソース修正後、addコマンドを実行する。<br>
`git add コンフリクトを修正したファイル名`<br>
（例）`git add ../index.html`<br>
その後、commitコマンドを実行する。<br>
`git commit`<br>
※git commitコマンド後にviが起動した場合、:!qとキー入力してviを終了させる<br>
　<br>
コンフリクトが発生していない場合、または、上記でコンフリクトを修正してcommitした後は、githubにpushする。<br>
`git push`<br>

2. 個人ブランチでソース修正を行う。<br>

3. 修正後、commit＆pushをする。

4. GithubのPull requestのnew pull requestボタンを押下する。

5. baseにmaster、compareに個人ブランチを指定する。

6. Create Pull requestボタンを押下する。

7. コメントを入力する必要があれば入力をして、Create Pull requestボタンを押下する。

8. Project右上のAdd cardsを押下して、起票したPull requestを対応中に配置する。

9. 分科会の時にPull requestで修正内容をチェックして、OKであれば分科会時にmasterにマージする。

### 課題管理
1. Issuesに起票する。<br>

2. Project右上のAdd cardsを押下して、起票したIssuesを未対応に配置する。<br>
※対応必須の課題は「未対応（マスト）」に配置する。<br>

### 作業管理
課題対応の場合、Projectの対応中のところに、未対応のIsuuesをD&Dで移動する。<br>
その他の作業の場合、+ボタンから作業を追加する。<br>
作業完了した場合、対応完了のところにD&Dで移動する。<br>

### コミットとissueとpull requestの紐づけ
コミットコメント内に、close #(issue番号)を含めると、pull requestでマージしたタイミングでissueがcloseされる。
