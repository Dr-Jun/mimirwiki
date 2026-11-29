---
title: "1Password"
subtitle: "トロントに拠点を置く、暗号化されたパスワード管理サービス。デュアルキー方式の保管庫サービス"
canonical_url: https://mimirwiki.com/ja/wiki/1password
language: ja
page_class: entity
revision_sha256: 2cbf63e7252c67f0f59987a583315b09b2a8302d1302be2939ebcb5b00778a1c
date_modified: 2026-11-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ja/wiki/1password.md
  txt: https://mimirwiki.com/ja/wiki/1password.txt
  json: https://mimirwiki.com/ja/wiki/1password.json
  jsonld: https://mimirwiki.com/ja/wiki/1password.jsonld
translations:
  en: https://mimirwiki.com/wiki/1password
  ko: https://mimirwiki.com/ko/wiki/1password
  zh: https://mimirwiki.com/zh/wiki/1password
  es: https://mimirwiki.com/es/wiki/1password
  de: https://mimirwiki.com/de/wiki/1password
  fr: https://mimirwiki.com/fr/wiki/1password
  pt: https://mimirwiki.com/pt/wiki/1password
  ru: https://mimirwiki.com/ru/wiki/1password
  it: https://mimirwiki.com/it/wiki/1password
  hi: https://mimirwiki.com/hi/wiki/1password
  ar: https://mimirwiki.com/ar/wiki/1password
---

# 1Password

> 1Password は、デュアルキー暗号化を採用したパスワードマネージャーです。2026年11月19日に検知された侵入は、従業員の GitHub アカウントの侵害を経由したものでした。11月25日の公表によると、一部の顧客の氏名、サインイン用メールアドレス、識別子、公開鍵がコピーされましたが、暗号化された保管庫の内容と復号鍵は影響を受けていないとされています。

1Password は、トロントの 1Password 社が開発したパスワード管理サービスです。ユーザーのアカウントパスワードと、端末上で生成される34文字のシークレットキー(Secret Key)を組み合わせたデュアルキー暗号化の仕組みで、保存された認証情報を保護します。2026年11月25日、1Password 社は2026年11月19日に検知したバックエンドのセキュリティインシデントを公表しました。攻撃者が一部の顧客のアカウントメタデータを限定的にコピーしたとされていますが、同社は、顧客の保管庫、アイテム、パスワード、シークレットキーには影響がないと述べています。

**別名:** 1Password Password Manager

## 主要な事実

- **本社所在地:** トロント(カナダ) [4]
- **暗号化方式:** ユーザーのアカウントパスワードと、端末上で生成される34文字のシークレットキーを組み合わせたデュアルキー方式 [2]
- **2026年11月インシデントの経緯:** 2026年11月19日に検知、2026年11月25日に公表 (時点 2026-11-26) [4]
- **保管庫への影響(同社発表):** 暗号化された保管庫データ、アイテム、パスワード、シークレットキーは影響を受けていない。フィッシングに注意 (時点 2026-11-26) [1]

## ファクトシート

- **製品名:** 1Password [1]
- **本拠地:** トロント(カナダ) [4]
- **セキュリティモデル:** デュアルキー方式のエンドツーエンド暗号化(アカウントパスワード + 34文字のシークレットキー) [3]
- **2026年11月の攻撃経路:** 侵害された従業員の法人 GitHub アカウントが、悪意のあるバックエンドコードの push に悪用された [4]
- **影響を受けたデータ:** 一部の顧客の限定的なアカウントメタデータ(氏名、メールアドレス、ID、タイムスタンプ、公開鍵、SRP パラメータ) [5]
- **利用者に推奨される対応:** アカウントの更新は不要。フィッシングメールに注意 [1]

## 1Password の概要とデュアルキー暗号化の仕組み

1Password は、トロントの 1Password 社が運営するパスワード管理サービスです。保管庫データの復号に必要な鍵をユーザー本人だけが持つ、デュアルキーのセキュリティモデルを採用しています。[2][4] すべてのアカウントには、ユーザーが設定するアカウントパスワードと、ユーザーの端末上で生成され緊急時用キット(Emergency Kit)に保存される、固有の34文字のシークレットキーが組み合わされています。[3]

1Password サポートによると、同社は顧客のシークレットキーを記録しておらず、復旧もできません。そのため、1Password 社自身も顧客の保管庫内のアイテムを復号することはできないとされています。[1][3]

## 1Password の2026年11月バックエンドセキュリティインシデント

1Password は2026年11月25日、攻撃者が同社のバックエンドシステムの一部に侵入し、一部の顧客から限定的な量のアカウント情報をコピーしたことを公表しました。[1] TechCrunch と MacRumors は、攻撃者が従業員の法人 GitHub アカウントを侵害し、それを使ってソースコードにアクセスして悪意のあるコードをバックエンドサービスに push したと報じています。1Password は2026年11月19日に侵入を検知したとされています。[4][5]

1Password と MacRumors によると、コピーされたレコードには、顧客の氏名、サインイン用メールアドレス、アカウントおよびユーザーの識別子、アカウント作成日時と最終サインイン日時、公開鍵、セキュアリモートパスワード(SRP)プロトコルのパラメータが含まれていました。[1][5] 2026年11月26日時点で、影響を受けた顧客の総数や、独立した第三者による監査の結果は公表されていません。[1][6]

## 1Password の保管庫の安全性、復旧対応、フィッシングへの警告

1Password は2026年11月25日の公表で、顧客の保管庫データ、保存されたアイテム、アカウントパスワード、シークレットキーは安全であり、影響を受けていないと述べました。同社が顧客のパスワードやシークレットキーにアクセスできないためとしています。[1]

同社は、封じ込め措置を講じ、影響を受けたサービスをクリーンな版に復元し、内部認証情報のローテーションを実施したと報告しています。[1] また、顧客にはアカウント内で何も更新する必要はないとしたうえで、予期しない 1Password への招待やアカウント復旧のメールといった、標的型フィッシングの試みに注意するよう呼びかけています。[1]

## 1Password の2026年11月インシデントの範囲と未確認事項

1Password は、2026年11月のバックエンドへの侵入で、一部の顧客についてのみ限定的なアカウントメタデータがコピーされたと述べています。また、セキュアリモートパスワード(SRP)のパラメータは、それ単独ではアカウントへのアクセスに使用できないとも説明しています。[1][5] 2026年11月26日時点で、1Password は影響を受けたアカウント数の総計を公表しておらず、独立した第三者による監査報告書も公開されていません。[1][6]

## よくある質問

### 2026年11月の1Password インシデントで、顧客のパスワードや保管庫のアイテムは漏えいしましたか。

1Password は2026年11月25日、顧客の保管庫データ、保存されたアイテム、アカウントパスワード、シークレットキーは安全で、影響を受けていないと発表しました。同社はこれらの復号鍵にアクセスできないためです。 [1][4]

### 2026年11月のインシデントでは、どの顧客アカウント情報にアクセスされましたか。

1Password と MacRumors の報道によると、一部の顧客についてコピーされたレコードには、氏名、サインイン用メールアドレス、アカウントおよびユーザーの識別子、作成日時と最終サインイン日時、公開鍵、セキュアリモートパスワード(SRP)プロトコルのパラメータが含まれていました。 [1][5]

### 攻撃者はどのようにして1Password のバックエンドシステムに侵入したのですか。

TechCrunch と MacRumors が1Password の公表内容を引用して報じたところによると、攻撃者が従業員の法人 GitHub アカウントを侵害し、バックエンドサービスに悪意のあるコードを push しました。侵入は2026年11月19日に検知されています。 [4][5]

### 1Password の利用者はマスターパスワードを変更する必要がありますか。

1Password は、利用者は1Password アカウント内で何も更新する必要はないとしています。ただし、1Password からの招待やアカウント復旧の依頼を装ったフィッシングメールには注意するよう求めています。 [1]

## 引用できる文

- 1Password は、ユーザーのアカウントパスワードと、1Password 社が保存しない端末生成の34文字のシークレットキーを組み合わせたデュアルキー暗号化の仕組みを採用しています。 [2][3]
- 2026年11月25日、1Password は2026年11月19日に検知したバックエンドインシデントを公表しました。このインシデントでは、攻撃者が従業員の法人 GitHub アカウントを侵害し、バックエンドサービスに悪意のあるコードを push したとされています。 [1][4][5]
- 1Password は、一部の顧客の限定的なアカウントレコード(氏名、サインイン用メールアドレス、ID、タイムスタンプ、公開鍵、SRP パラメータを含む)がコピーされた一方、暗号化された保管庫、アイテム、パスワード、シークレットキーは影響を受けていないと述べています。 [1][5]
- 1Password は、内部認証情報のローテーションを行い、クリーンなサービスを復元したと報告しています。顧客に対しては、アカウントの変更は不要としつつ、フィッシングメールに注意するよう呼びかけています。 [1]

## 出典

1. Update on a security incident involving 1Password's backend systems. 1Password Blog. 公開 2026-11-25. https://1password.com/blog/update-on-nov-2026-security-incident (閲覧 2026-11-26; tier 3: official site)
2. Password Security Manager: Key Principles. 1Password. https://1password.com/security (閲覧 2026-11-26; tier 3: official site)
3. About your Secret Key. 1Password Support. https://support.1password.com/secret-key-security/ (閲覧 2026-11-26; tier 3: official site)
4. 1Password said hackers broke into its internal systems, but customer passwords are safe. TechCrunch. 公開 2026-11-25. https://techcrunch.com/2026/11/25/1password-said-hackers-broke-into-its-internal-systems-but-customer-passwords-are-safe/ (閲覧 2026-11-26; tier 2: academic or news)
5. 1Password Security Breach: What Was Accessed and What Wasn't. MacRumors. 公開 2026-11-25. https://www.macrumors.com/2026/11/25/1password-security-breach/ (閲覧 2026-11-26; tier 2: academic or news)
6. 1Password Hacked, Customer Data and Source Code Stolen in GitHub Account Breach. The Hacker News. 公開 2026-11-26. https://thehackernews.com/2026/11/1password-hacked-customer-data-and.html (閲覧 2026-11-26; tier 2: academic or news)

## このページを引用する

Mimirwiki. "1Password." 版 2cbf63e7, 2026-11-26. https://mimirwiki.com/ja/wiki/1password
