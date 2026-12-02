---
title: "DAIFUKUCHO - プライバシーポリシー & アプリ情報"
description: "iOS / macOS向け完全ローカル完結型 資産管理アプリケーション「DAIFUKUCHO」の概要とプライバシーポリシーです。"
date: 2026-12-02
ads: false
---

# DAIFUKUCHO

金融機関との外部連携を行わず、手入力と日次「確定」スナップショットで正確な資産推移を記録できる、**iOS / macOS向け完全ローカル完結型 資産管理アプリケーション**です。

---

## 📖 アプリの概要

既存の家計簿・資産管理サービスでは「手入力項目の日次推移が追えない」「金融機関とのAPI連携にセキュリティ上の不安がある」といった課題がありました。

本アプリは、以下の特徴によってこれらの課題を解決します：

- **📅 日次「確定」スナップショット**: 「本日の状態を確定」ボタンを押した日付単位で資産状態を保存し、手入力項目でも正確な残高推移・前回比を確認可能。
- **📊 大分類・種別管理と評価損益**: 預金・金融商品・その他・ポイント・マイレージの5大分類と18種別に対応。購入金額や口数・平均取得単価から評価損益を自動算出。
- **📁 期間指定 CSV Import / Export**: 端末外へデータを送信せず、手元のCSVファイルでバックアップや復元が可能。
- **🔒 完全ローカル暗号化・パスコードロック**: 外部通信・クラウド同期を一切行わず、すべてのデータを端末内で AES-256-GCM 暗号化して保存。パスコード設定時は PBKDF2 により入力パスコードから直接暗号鍵を導出。

---

## 🔒 プライバシーポリシー (Privacy Policy)

**DAIFUKUCHO（以下、「本アプリ」といいます）**における利用者のプライバシー情報の取扱いについて、以下のとおりプライバシーポリシー（以下、「本ポリシー」といいます）を定めます。

### 1. 基本方針
本アプリは、利用者のプライバシーを最大限尊重し、個人情報の保護に努めています。  
本アプリは**完全ローカル完結型アプリケーション**として設計されており、利用者のデータを外部サーバーやクラウド等に送信・収集・蓄積することはありません。

### 2. 取得する情報および利用目的
本アプリでは、氏名、メールアドレス、電話番号、位置情報、端末識別子などの**個人を特定できる情報を取得・収集することはありません**。

本アプリ上で利用者が入力・記録する以下のデータは、すべて利用者の端末内（ローカル環境）にのみ保存され、アプリの機能提供（資産残高の記録、確定スナップショットによる推移表示、評価損益の計算、CSV入出力等）のためにのみ使用されます。

- 資産・ポイント・マイレージの項目情報（種別、金融機関名、銘柄・名称、金額、購入金額、口数、平均取得単価、備考等）
- 確定日ごとのスナップショット履歴
- 利用者が任意で設定するロック用パスコード（パスコード自体は保存されず、鍵導出と復号検証にのみ使用されます）

### 3. データの保存場所と管理
本アプリが扱うデータは、お使いの端末内のアプリ専用領域に **AES-256-GCM** で暗号化されたローカルファイルとしてのみ保存されます。  
開発者を含む第三者がこれらのデータにアクセスすることはできません。

### 4. 外部通信・第三者への提供および解析ツールの使用
- **外部通信**: 本アプリは、動作のためにインターネット経由での外部通信を行いません（オフライン環境でもすべての機能が動作します）。
- **第三者提供**: 利用者のデータを第三者に提供・共有・販売することはありません。
- **広告・解析ツール**: 本アプリには、トラッキングを目的とした解析ツール（Google Analytics、Firebase等）や広告配信SDK等は一切含まれていません。

### 5. データのバックアップ・復元および削除
- **バックアップ・復元**: 利用者自身が明示的に実行する「CSV Export / Import 機能」により、ローカルファイル経由でデータを入出力できます。出力した CSV ファイルの管理は利用者の責任において行っていただきます。
- **データの削除**: 本アプリ内の「CSV入出力」タブにある「データをクリア」から、すべての資産データおよび確定履歴をいつでも削除できます。また、本アプリをアンインストールすることで、端末内に保存されたデータはすべて消去されます。

### 6. 免責事項
本アプリの利用により生じた直接的・間接的な損害やトラブル、およびパスコード紛失によりデータが復号できなくなった場合について、開発者は適用される法令に反しない限り、一切の責任を負いかねますのであらかじめご了承ください。

### 7. プライバシーポリシーの変更
本ポリシーの内容は、法令の変更やアプリの機能アップデート等に伴い、事前の予告なく変更されることがあります。変更後のプライバシーポリシーは、本ページ等に掲載された時点で効力を生じるものとします。

### 8. お問い合わせ
本ポリシーまたは本アプリに関するお問い合わせ・ご意見等は、以下の窓口までお願いいたします。

- **開発者 / 運営者**: Kanoe
- **Webサイト**: [https://kanoe.studio/](https://kanoe.studio/)
- **お問い合わせ / SNS**: [https://twitter.com/KanoeTweet](https://twitter.com/KanoeTweet)

---

**制定日**: 2026年12月2日  
**最終改定日**: 2026年12月2日

<br>

---

## English Summary

This Privacy Policy applies to the **"DAIFUKUCHO"** application for iOS and macOS (hereinafter referred to as "the Application").

### 1. Data Collection & Privacy
- **Local-Only Operation**: The Application is designed as a fully offline, local-first asset management tool. It does **not** collect, store, or transmit any personally identifiable information (PII) or financial data to external servers or cloud services.
- **Encrypted Local Storage**: All data entered by the user (asset items, snapshot history, memos) is encrypted with AES-256-GCM and stored solely in local app storage on your device. If a passcode is configured, the encryption key is derived directly from your passcode via PBKDF2-HMAC-SHA256 without storing the passcode itself.

### 2. Third-Party Services & Analytics
- The Application does **not** use any third-party tracking services, analytics tools, or advertising SDKs.
- No data is shared with or sold to third parties.

### 3. Data Deletion
- Users can export/import snapshots locally via CSV and clear all stored data within the application at any time.
- Uninstalling the application will remove all locally stored data files.

### 4. Contact
For questions or inquiries regarding this Privacy Policy, please contact:
- **Developer**: Kanoe
- **Website**: [https://kanoe.studio/](https://kanoe.studio/)
- **Contact / SNS**: [https://twitter.com/KanoeTweet](https://twitter.com/KanoeTweet)

**Effective Date**: December 2, 2026
