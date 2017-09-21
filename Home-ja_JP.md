# keycloak-documentation 翻訳プロジェクト

本プロジェクトは、[keycloak-documentation](https://github.com/keycloak/keycloak-documentation)の翻訳プロジェクトです。

## 翻訳手順について

翻訳対象のテキストは、リポジトリ内の [i18nディレクトリ](https://github.com/openstandia/keycloak-documentation-i18n/tree/translation/i18n) 以下で `po` ファイルとして管理しています。
`po`ファイルは、ソフトウェアの国際化ライブラリである[gettext](https://www.gnu.org/software/gettext/)で利用されているテンプレートファイルと翻訳リソースファイルです。対応言語ごとに`po`ファイルを作成し、英語原文に対応する訳文を書いていきます。

翻訳者は`po`ファイルを作成し訳文を書いていくのが主なタスクになります。なお、`po`ファイルの初回の生成はツールにより自動で行いますので、翻訳者が手動で作成する必要はありません。以下、詳細な翻訳手順になります。

## 事前準備

翻訳作業の効率化や用語の統一のため、[Crowdin](https://crowdin.com/project/keycloak-documentation-i18n)というサービスを利用しています。[Crowdin](https://crowdin.com/project/keycloak-documentation-i18n)のアカウント作成し、[keycloak-documentation-i18n プロジェクトページ](https://crowdin.com/project/keycloak-documentation-i18n) より翻訳参加を申し込んでください。

TODO: 用語集を作るのはこれからなので、でき次第使い方を書く

## 翻訳手順

1. [Crowdin](https://crowdin.com/project/keycloak-documentation-i18n)から、翻訳する言語をクリックします。
2. 翻訳対象の`po`ファイルをクリックして編集画面を開きます。
3. Crowdin上の編集画面で訳文を書いていき、保存します。
4. 翻訳が完了したファイルは、レビュアーがCrowdin上でチェックします。
5. 翻訳されたファイルは、[Crowdin](https://crowdin.com/project/keycloak-documentation-i18n)からGitHubに自動的にプルリクエストが出されます。この際、pushされたブランチに対しても[CircleCI](https://circleci.com/gh/openstandia/keycloak-documentation-i18n)による自動ビルドが行われ、翻訳後のドキュメントが生成されます。[CircleCI](https://circleci.com/gh/openstandia/keycloak-documentation-i18n)のビルド結果のArtifactsからダウンロードして確認することができます。
4. レビュアーはプルリクエスト内容をレビューし、マージします。
5. [CircleCI](https://circleci.com/gh/openstandia/keycloak-documentation-i18n)で自動ビルドされ、公開先サイトにアップロードされます。

## 技術的な仕組みについて

[keycloak-documentation](https://github.com/keycloak/keycloak-documentation)は、2017/09/12時点では[AsciiDoc](https://github.com/asciidoc/asciidoc)で書かれています。
本家の更新に翻訳が追随しやすいように、[po4a](po4a.alioth.debian.org)を使って[AsciiDoc](https://github.com/asciidoc/asciidoc)から翻訳対象のテキスト(`po`ファイル)を抽出し、管理しています。
