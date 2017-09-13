# keycloak-documentation 翻訳プロジェクト

本プロジェクトは、[keycloak-documentation](https://github.com/keycloak/keycloak-documentation)の翻訳プロジェクトです。

## 翻訳手順について

翻訳対象のテキストは、リポジトリ内の[i18n/poディレクトリ](https://github.com/openstandia/keycloak-documentation/tree/translation/i18n/po)配下で`po`ファイルとして管理しています。
`po`ファイルは、ソフトウェアの国際化ライブラリである[gettext](https://www.gnu.org/software/gettext/)で利用されている翻訳リソースファイルです。
この`po`ファイル内に、翻訳対象の英語原文と対応する訳文を書いていきます。

最初にツールにより、訳文は空である`po`ファイルをまとめて生成していますので、翻訳者は対応する訳文を追記していくのが主なタスクになります。以下、詳細な翻訳手順になります。

## 事前設定

翻訳作業の効率化や用語の統一のため、[Google Translator Toolkit](https://translate.google.com/toolkit/list)を利用しています。
翻訳メモリファイルを共有しますので、使用されるGoogleアカウントを事前にご連絡ください。

TODO: 用語集を作るのはこれからなので、でき次第使い方を書く

## 翻訳手順(gitを使える方用)

1. 作業用のブランチを`translation`ブランチより作成します。ブランチ名は任意ですが、作業対象のドキュメント名などを入れると良いでしょう。

```
git checkout translation
git checkout -b getting_started
```

2. [Google Translator Toolkit](https://translate.google.com/toolkit/list)を活用して翻訳します。
    1. 翻訳対象の`po`ファイルを、[Google Translator Toolkit](https://translate.google.com/toolkit/list)にアップロードします。アップロードの際に、**ツール** をクリックして、**翻訳メモリを選択 (オプション)** から `keycloak` を選択します。
    2. [Google Translator Toolkit](https://translate.google.com/toolkit/list)上で訳文を書いていきます。
    3. 翻訳完了後、`po`ファイルをローカルにダウンロードします。
3. 翻訳完了後、`po`ファイルをcommit、pushして`translation`ブランチに対してプルリクエストを出します。
4. レビュアーにより修正依頼がある場合は、修正して再度commit、pushします。
5. レビュアーによりマージされれば完了です！


## 翻訳手順(ブラウザのみの利用の方)

1. GitHubの画面から、作業用のブランチを`translation`ブランチより作成します。ブランチ名は任意ですが、作業対象のドキュメント名などを入れると良いでしょう。[参考: [※Gitコマンド使いません] Githubのブラウザのみでブランチ切ってプルリクするまで](http://qiita.com/sue738/items/7b979c554a03441901c6#1-%E6%96%B0%E3%81%97%E3%81%84%E3%83%96%E3%83%A9%E3%83%B3%E3%83%81%E3%82%92%E4%BD%9C%E6%88%90%E3%81%99%E3%82%8B)
2. 翻訳対象の`po`ファイルをGitHubの画面から開きます。
3. [Google Translator Toolkit](https://translate.google.com/toolkit/list)を活用して翻訳します。
    1. GitHubの画面より`po`ファイルをダウンロードします。画面右上の **Raw** ボタンを右クリックして **対象をファイルに保存(IEの場合)** でダウンロードできます。
    2. ダウンロードした`po`ファイルを、[Google Translator Toolkit](https://translate.google.com/toolkit/list)にアップロードします。アップロードの際に、**ツール** をクリックして、**翻訳メモリを選択 (オプション)** から `keycloak` を選択します。
    3. [Google Translator Toolkit](https://translate.google.com/toolkit/list)上で訳文を書いていきます。
    4. 翻訳完了後、`po`ファイルをローカルにダウンロードします。
    5. 翻訳後の`po`ファイルをGitHubにコミットします。再度、GitHubの画面から対象の`po`ファイルを開き、今度は画面右上の編集アイコンをクリックします。編集画面が開きますので、翻訳後の内容をテキストエディタで開いてコピーし、貼り付けます。画面最下部にコミットメッセージの入力欄があるので、簡単に作業内容の説明を書いて **Commit changes**ボタンをクリックし、コミットします。
3. コミット完了後、GitHubの画面から`translation`ブランチに対してプルリクエストを出します。
4. レビュアーにより修正依頼がある場合は、GitHubの画面で修正ファイル再度開き、commitします。
5. レビュアーによりマージされれば完了です！


## 技術的な仕組みについて

[keycloak-documentation](https://github.com/keycloak/keycloak-documentation)は、2017/09/12時点では[AsciiDoc](https://github.com/asciidoc/asciidoc)で書かれています。
本家の更新に翻訳が追随しやすいように、[po4a](po4a.alioth.debian.org)を使って[AsciiDoc](https://github.com/asciidoc/asciidoc)から翻訳対象のテキスト(`po`ファイル)を抽出し、管理しています。
