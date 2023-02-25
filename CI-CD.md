## [CI](https://github.com/LeoAndo/AndroidGithubSearch/blob/develop/.github/workflows/ci.yml)

全てのフレーバーでビルドすると時間がかかるため、developmentのみビルドしています。<br>

https://github.com/LeoAndo/AndroidGithubSearch/blob/develop/.github/workflows/ci.yml#L51:L63<br>
のアップロード設定を行い、Actionから成果物のダウンロードが可能です。<br>
ex: https://github.com/LeoAndo/AndroidGithubSearch/actions/runs/4270690139<br>

<img width="752" alt="スクリーンショット 2023-02-26 0 42 30" src="https://user-images.githubusercontent.com/16476224/221366040-6c519c4e-fd54-40c0-b17a-89cf597bebd8.png">

## [CD](https://github.com/LeoAndo/AndroidGithubSearch/blob/develop/.github/workflows/release.yml)
[tag](https://github.com/LeoAndo/AndroidGithubSearch/tags) の新規作成をトリガーにリリース署名されたapkとaabファイルを作成しAssetsとして公開されます。<br>
ex: https://github.com/LeoAndo/AndroidGithubSearch/releases/tag/v1.0.9