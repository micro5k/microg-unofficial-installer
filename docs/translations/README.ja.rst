..
   SPDX-FileCopyrightText: 2016 ale5000 <https://github.com/ale5000-git>
   SPDX-FileCopyrightText: 2026 dgtlchika <https://github.com/dgtlchika>
   SPDX-License-Identifier: CC-BY-SA-4.0
   SPDX-FileType: DOCUMENTATION

###########################
microG unofficial installer
###########################

.. list-table::
   :align: center

   *  -  `English <../../README.rst>`_
      -  **日本語**

.. image:: https://img.shields.io/badge/Author-ale5000-blue?style=flat&logo=github&cacheSeconds=21600
   :alt: Author: ale5000
   :target: https://github.com/ale5000-git

.. image:: https://app.readthedocs.org/projects/microg-unofficial-installer/badge/?version=latest&style=flat
   :alt: ドキュメントの状態
   :target: https://microg-unofficial-installer.readthedocs.io/

.. image:: https://codecov.io/gh/micro5k/microg-unofficial-installer/branch/main/graph/badge.svg
   :alt: Codecov のコードカバレッジ
   :target: https://codecov.io/gh/micro5k/microg-unofficial-installer

.. image:: https://api.reuse.software/badge/github.com/micro5k/microg-unofficial-installer
   :alt: REUSE 準拠の状態
   :target: https://api.reuse.software/info/github.com/micro5k/microg-unofficial-installer


概要
====

microG unofficial installer は、ale5000 が作成した
フラッシュ可能な zip です。Android 2.2 から 16 までで
microG を簡単にインストールできます。

Android の深い知識は必要ありません。面倒な部分は
インストーラーが引き受けます。✨

インストーラーは競合する GApps を自動で整理します。
しかも競合するものだけを整理します。礼儀正しいのです。🎩

このプロジェクトは GitHub_、GitLab_、そして XDA_ で
公開されています。

.. _github: https://github.com/micro5k/microg-unofficial-installer

.. _gitlab: https://gitlab.com/micro5k/microg-unofficial-installer

.. _xda: https://xdaforums.com/t/3432360/

**重要:** 通常のフラッシュ可能な zip としての
インストールに加えて、将来的には *Magisk* モジュール
としてのインストールにも対応する計画があります
（ただし短期的ではありません）。

コード内には *Magisk* への言及がいろいろありますが、
対応はまだ **できていません**\ 。


.. _readme-download:

ダウンロードとインストール
==========================

最新の安定版リリースか、危険を好むなら nightly
ビルドを入手してください。下のバッジは現在の
バージョンとダウンロード統計を示しています。

.. image:: https://img.shields.io/github/v/release/micro5k/microg-unofficial-installer.svg?cacheSeconds=3600
   :alt: GitHub: 最新リリースのバージョン
   :target: ../INSTRUCTIONS.rst

.. image:: https://img.shields.io/github/downloads/micro5k/microg-unofficial-installer/total.svg?cacheSeconds=3600
   :alt: GitHub: OSS の総ダウンロード数
   :target: ../INSTRUCTIONS.rst

.. image:: https://img.shields.io/github/downloads/micro5k/microg-unofficial-installer/latest/total.svg?cacheSeconds=3600
   :alt: GitHub: 最新 OSS リリースのダウンロード数
   :target: ../INSTRUCTIONS.rst

.. image:: https://img.shields.io/github/downloads/micro5k/microg-unofficial-installer/nightly/total.svg?cacheSeconds=600
   :alt: GitHub: 最新 OSS nightly のダウンロード数
   :target: ../INSTRUCTIONS.rst

`フラッシュする前にインストール手順を読んでください
<../INSTRUCTIONS.rst>`_
*（10 分読む方が、1 時間かけてフラッシュし直すよりましです）*


コード解析
==========

はい、コードは実際に lint されています。いいえ、
いつもきれいだったわけではありません。はい、今は
良くなっています。🔍

ビルドを健全に保つため、push のたびに CI パイプラインが
動きます。code-lint ワークフローはスタイルと正確さを
チェックし、nightly ワークフローは完全な自動ビルドを
検証します。さらに SonarQube、Codacy、CodeFactor が
複数の角度から継続的にコード品質を解析します。
lint は 1 つでは決して十分ではないからです。

.. image:: https://github.com/micro5k/microg-unofficial-installer/actions/workflows/code-lint.yml/badge.svg
   :alt: コード lint: CI の状態
   :target: https://github.com/micro5k/microg-unofficial-installer/actions/workflows/code-lint.yml

.. image:: https://github.com/micro5k/microg-unofficial-installer/actions/workflows/auto-nightly.yml/badge.svg
   :alt: Nightly ビルド: CI の状態
   :target: https://github.com/micro5k/microg-unofficial-installer/actions/workflows/auto-nightly.yml

.. image:: https://sonarcloud.io/api/project_badges/measure?project=micro5k_microg-unofficial-installer&metric=reliability_rating
   :alt: SonarQube: 信頼性評価
   :target: https://sonarcloud.io/summary/new_code?id=micro5k_microg-unofficial-installer

.. image:: https://app.codacy.com/project/badge/Grade/e372a72b55f54bcf80966c8266e3e7fb
   :alt: Codacy: コード品質グレード
   :target: https://app.codacy.com/gh/micro5k/microg-unofficial-installer/dashboard

.. image:: https://www.codefactor.io/repository/github/micro5k/microg-unofficial-installer/badge
   :alt: CodeFactor: コード品質
   :target: https://www.codefactor.io/repository/github/micro5k/microg-unofficial-installer


コントリビューション
====================

プロジェクトを改善したい場合は、
`コントリビューションガイドライン
<../CONTRIBUTING.rst>`_ を確認してください。

すべてのコントリビューターに感謝します！ 🎉
本気です。すべてのバグ修正、改善、創造的な不満が
このプロジェクトをより良くしてきました。

詳しくは `コントリビューター一覧
<../CONTRIBUTORS.md>`_ を確認してください。

*（タイプミスの修正でもカウントされます。たぶん。
どちらにしても、とても注意深くレビューします。）*


寄付
====

.. image:: https://img.shields.io/badge/Donate-FFF000?style=for-the-badge&logo=ko-fi&logoSize=auto&logoColor=black&cacheSeconds=21600
   :alt: このプロジェクトを支援する
   :target: ../DONATE.rst

私は自分の余暇を使って、1 人でこのプロジェクトを
維持しています。その余暇は有限で貴重なもので、
睡眠、ターミナルを見つめながら食べる食事、たまに
ある社会的な義務と競合しています。

時間やフラストレーションの節約になったなら、開発への
支援を検討してもらえるとうれしいです！

|  方法が気になりますか？
|  `このプロジェクトの燃料になる方法
   <../DONATE.rst>`_ をすべて確認してください。
   コーヒー、温かい言葉、暗号資産、どれも歓迎です。
|  *（プレッシャーはありません。でもコーヒーは
   バグが少し速く直る助けにはなります。）*


商用利用について
================

このソフトウェアの商用利用、商用再配布、企業での
導入は許可されています。コアインストーラーファイルに
適用される **Archive Packaging Exception** のおかげで、
それらのコンポーネントを自分自身のインストール可能な
アーカイブ（リカバリでフラッシュ可能な ZIP、ROM、
圧縮パッケージなど）の中に安全に同梱できます。
その際、GPLv3 のコピーレフト条項が、独立した
派生ではないモジュールにまで及ぶことはありません。


ライセンス
==========

..
   REUSE-IgnoreStart

このプロジェクトは **GNU General Public License
v3 or later**\ （GPLv3+）の下でライセンスされ、
圧縮パッケージでの安全な再配布を助ける
**Archive Packaging Exception** が付いています。

-  **コアライセンス**: GPLv3 の全文は `LICENSE.rst
   <../../LICENSE.rst>`_ にあります。
-  **例外条項**: アーカイブ作成に関する具体的な
   許可は `LICENSE-EXCEPTION.rst
   <../../LICENSE-EXCEPTION.rst>`_ に詳しく
   書かれています。

**あなたにとっての意味:** このソフトウェアを
自分自身のアーカイブ（フラッシュ可能な ZIP や
tarball など）に、同梱するモジュールが独立していて
このソフトウェアからの派生でない限り、
プロプライエタリなモジュールや異なるライセンスの
モジュールと一緒に同梱できます。

**開発者向けの注意:** コアインストーラーファイルでは、
アーカイブパッケージング例外を有効にするため、
次の SPDX 識別子が使われています。

.. code:: yaml

   SPDX-License-Identifier: GPL-3.0-or-later WITH LicenseRef-Archive-packaging-exception

Most documentation is licensed under **CC BY-SA 4.0**, while
このリポジトリ内の他のコンポーネントは、それぞれの
アップストリームライセンスに従います。

..
   REUSE-IgnoreEnd


著作権
======

..
   REUSE-IgnoreStart

© 2016-2019, 2021-2026 ale5000

..
   REUSE-IgnoreEnd
