# keycloak-documentation 翻訳プロジェクト

本プロジェクトは、[keycloak-documentation](https://github.com/keycloak/keycloak-documentation)の翻訳プロジェクトです。

## 翻訳手順について

翻訳対象のテキストは、リポジトリ内の[i18n/poディレクトリ](https://github.com/openstandia/keycloak-documentation-i18n/tree/translation/i18n/po)配下で`pot`、`po`ファイルとして管理しています。
`pot`と`po`ファイルは、ソフトウェアの国際化ライブラリである[gettext](https://www.gnu.org/software/gettext/)で利用されているテンプレートファイルと翻訳リソースファイルです。`pot`ファイルは翻訳対象の文字列リストを保持するファイルになっています。この`pot`ファイルに対して言語ごとに`po`ファイルを作成し、英語原文に対応する訳文を書いていきます。

翻訳者は`po`ファイルを作成し訳文を書いていくのが主なタスクになります。なお、`po`ファイルの初回の生成はツールにより自動で行いますので、翻訳者が手動で作成する必要はありません。以下、詳細な翻訳手順になります。

## 事前準備

翻訳作業の効率化や用語の統一のため、[Crowdin](https://crowdin.com/project/keycloak-documentation-i18n)というサービスを利用しています。プロジェクトに招待しますので使用される[Crowdin](https://crowdin.com/project/keycloak-documentation-i18n)アカウント名を事前にご連絡ください。

TODO: 用語集を作るのはこれからなので、でき次第使い方を書く

## 翻訳手順

1. [Crowdin](https://crowdin.com/project/keycloak-documentation-i18n)から、翻訳する言語をクリックします。
2. 翻訳対象の`pot`ファイルをクリックして編集画面を開きます。(**`po`ファイルではないので注意**)
3. Crowdin上の編集画面で訳文を書いていき、保存します。
4. 翻訳が完了したファイルは、レビュアーがCrowdin上でチェックします。
5. 翻訳されたファイルは、[Crowdin](https://crowdin.com/project/keycloak-documentation-i18n)からGitHubに自動的にプルリクエストが出されます。この際、pushされたブランチに対しても[CircleCI](https://circleci.com/gh/openstandia/keycloak-documentation-i18n)による自動ビルドが行われ、翻訳後のドキュメントが生成されます。[CircleCI](https://circleci.com/gh/openstandia/keycloak-documentation-i18n)のビルド結果のArtifactsからダウンロードして確認することができます。
4. レビュアーはプルリクエスト内容をレビューし、マージします。
5. [CircleCI](https://circleci.com/gh/openstandia/keycloak-documentation-i18n)で自動ビルドされ、公開先サイトにアップロードされます。

## 技術的な仕組みについて

[keycloak-documentation](https://github.com/keycloak/keycloak-documentation)は、2017/09/12時点では[AsciiDoc](https://github.com/asciidoc/asciidoc)で書かれています。
本家の更新に翻訳が追随しやすいように、[po4a](po4a.alioth.debian.org)を使って[AsciiDoc](https://github.com/asciidoc/asciidoc)から翻訳対象のテキスト(`pot`ファイル)を抽出し、管理しています。
なお、[po4a](po4a.alioth.debian.org)により`po`ファイルも生成されますが、[Crowdin](https://crowdin.com/project/keycloak-documentation-i18n)側では`pot`ファイルを翻訳すると`po`ファイルが生成され保存されるようになっています。
