# アプリ開発時の準備 (重要)

秘匿情報の管理を`local.properties`で行っています。

## STEP1: fine-grained personal access tokenの作成
[手順](https://docs.github.com/ja/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token#fine-grained-personal-access-token-%E3%81%AE%E4%BD%9C%E6%88%90) に沿ってaccess tokenを作成し、`local.properties`の11行目の通り設定値を追加してください。
<img src= "https://user-images.githubusercontent.com/16476224/208823985-4d0fa8ec-ef81-48de-94e7-8552728e304a.png" />

**STEP2以降は、ローカル環境でリリースビルドを行いたい場合に必要です。<br>**

## STEP2: リリース用の署名ファイルの作成
[手順](https://developer.android.com/studio/publish/app-signing?hl=ja#generate-key)　を参考に作成し、プロジェクトの直下に配置してください<br>
<img width="503" alt="スクリーンショット 2023-03-11 18 20 03" src="https://user-images.githubusercontent.com/16476224/224476190-6aff7ef9-de6b-4004-9e04-566eaddc0e5b.png">


## STEP3: リリース用の署名ファイルのパスワード設定

`local.properties`の10-12行目の通り設定値を追加してください。

<img width="1367" alt="スクリーンショット 2023-02-26 0 36 55" src="https://user-images.githubusercontent.com/16476224/221365837-270e05fa-d3d7-4663-b611-1e2744e81fca.png">
