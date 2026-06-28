# Mamoritan — Privacy Policy / プライバシーポリシー

# English

**App:** Mamoritan ("the App")
**Publisher / Data Controller:** Dofim
**Contact:** dofim11151906@gmail.com
**Last updated:** 2026-06-28

## 1. Summary (the short version)

Mamoritan is an offline-first emergency-stock tracker. **We run no servers, we
collect no analytics, and your data stays on your device** unless you choose to
turn on optional cloud sync. When you do, your data is sent only to a storage
location **you** own and control (your own database or your own Google Drive /
Dropbox account) — never to us. We have no ability to see, access, or recover
your data.

## 2. Who we are

Mamoritan is published by Dofim. The App is sold as a one-time
purchase through the Apple App Store and Google Play. There is no account to
create, no login to us, no subscription, and no license server.

## 3. What data the App stores, and where

All data you enter is stored **locally on your device** (in the App's on-device
database and the operating system's secure storage). This includes:

- **Emergency stock & pantry items** — names, categories, quantities, units,
  calorie values, expiry dates, reminder settings, optional notes, and optional
  item photos.
- **Household profile** — household size, target number of days, a household
  display name, an optional household photo, and notification preferences.
- **App settings** — theme (light/dark) and language (English/Japanese).
- **Shopping list** — items you plan to buy.
- **Family & friends ("household") data** — for each person you add: their name,
  role (family/friend), an optional photo, an optional short message, and their
  latest safety status (e.g. "safe" / "needs help") with an optional message.
- **Optional sync credentials** — if you set up cloud sync, the database URL,
  username, and password/token you enter are stored in your device's **secure
  storage** (iOS Keychain / Android Keystore), not in ordinary app storage.

By default, **none of this leaves your device.**

## 4. Data we do NOT collect

- We operate **no backend servers** of our own.
- We do **not** collect analytics, usage statistics, advertising identifiers, or
  crash telemetry, and we include **no third-party trackers or ad SDKs**.
- We do **not** collect your location. (A location field exists in the data model
  as a reserved, always-empty placeholder for a possible future feature; the
  current App never captures, stores, or transmits location data.)
- We have **no way to identify you** and hold no copy of your data.

## 5. Optional cloud sync ("Bring Your Own Database")

Cloud sync is **off by default and entirely optional** — the App is fully
functional with no provider connected. If you turn it on, you choose **one** of
the following, and your stock/household data is replicated to a destination
**you** control. Mamoritan has no servers in this path and never receives a copy
of your data.

| Method | What it is | What is sent, and to whom |
|---|---|---|
| **Self-hosted CouchDB / IBM Cloudant** | A CouchDB-compatible database endpoint you provide | Your App data is replicated to the database at the URL you enter, using the credentials you enter. The operator of that database (you, or your chosen provider such as IBM Cloudant) controls it. |
| **Google Drive** | Sync via a folder in your own Google account | Your App data is stored as files in a "Mamoritan Sync" folder in **your** Google Drive. The App requests the narrowest scope (access only to the files it creates — it cannot see the rest of your Drive). |
| **Dropbox** | Sync via a folder in your own Dropbox account | Your App data is stored as files in a "Mamoritan Sync" folder in **your** Dropbox, within an app-scoped folder. |

**Sharing with family.** If you share your sync database or folder with family
members, the data in it — including names, photos, messages, and safety
statuses — replicates to the devices and accounts of everyone you share it with.
Share only with people you trust, and only the data you intend to share.

**Third-party providers.** When you use Google Drive or Dropbox, your use of
that service is governed by that provider's own privacy policy and terms:

- Google Privacy Policy — https://policies.google.com/privacy
- Dropbox Privacy Policy — https://www.dropbox.com/privacy
- If you self-host CouchDB or use IBM Cloudant, that database is governed by your
  own configuration and your provider's terms (e.g. IBM's privacy policy).

We are not responsible for the privacy practices of these third parties; we
recommend you review their policies.

## 6. Permissions the App may request

- **Notifications** — to remind you before items expire and to alert you about
  family status broadcasts. Notifications are generated **on your device**; no
  notification content is sent to us or to any server.
- **Camera / Photo library** (if you add item or person photos) — used only to
  attach the image you choose; the image is stored locally (and synced only if
  you have enabled sync).
- **Network access** — used **only** when you have enabled cloud sync, to reach
  the database or storage provider you chose. With sync off, the App makes no
  network connections for your data.

## 7. Children's privacy

The App does not knowingly collect personal data from children, and we receive no
data at all. If you choose to enter information about children in your household
(for example a child's name or photo as a family member), that information is
stored locally on your device and only leaves it if **you** enable sync to your
own storage. You are responsible for any personal information you choose to enter
about others.

## 8. Data retention and deletion

Because your data lives on your device (and in any storage you connected), **you
control retention and deletion:**

- Delete individual items, people, or your data within the App.
- Uninstalling the App removes its local data from that device.
- If you used cloud sync, delete the "Mamoritan Sync" folder/files from your
  Google Drive or Dropbox, or delete the data in your CouchDB/Cloudant database,
  to remove the synced copy. Disconnecting sync in the App stops further syncing
  and forgets the connection on that device, but does not delete files already in
  your storage.

We hold no copy of your data and therefore cannot delete, export, or recover it
on your behalf.

## 9. Security

- Sync credentials are stored in your device's secure storage (iOS Keychain /
  Android Keystore), not in plain app storage.
- Cloud sync connections use the security provided by the endpoint you configure
  (we recommend HTTPS endpoints) and by Google/Dropbox.
- No security measure is perfect; you are responsible for securing the storage
  account or database you connect, and for the devices you share data with.

## 10. Your rights

Because we hold none of your data, requests to access, correct, export, or erase
your personal data are satisfied **by you, on your own device and in your own
storage**, using the controls described above. If you have questions about this,
contact us at dofim11151906@gmail.com.

Depending on where you live, you may have rights under laws such as Japan's Act
on the Protection of Personal Information (APPI), the EU/UK GDPR, or the
California Consumer Privacy Act (CCPA). As we are not a data controller of any
data held on our servers (we have none), these rights are exercised directly
through your device and your chosen storage provider.

## 11. Changes to this policy

We may update this policy as the App evolves. The "Last updated" date will change
and, where appropriate, we will note material changes in the App or its store
listing. Continued use after an update constitutes acceptance of the revised
policy.

## 12. Contact

Questions about this policy or the App's privacy practices:
Dofim — dofim11151906@gmail.com

---
---

# 日本語

**アプリ名：** Mamoritan（以下「本アプリ」）
**提供者／個人情報取扱事業者：** Dofim
**連絡先：** dofim11151906@gmail.com
**最終更新日：** 2026-06-28

## 1. 概要（要点）

Mamoritan はオフライン優先の防災備蓄管理アプリです。**当方はサーバーを運用せず、
利用状況の収集も行わず、お客様のデータは端末内に保存されます。** 任意のクラウド
同期を有効にした場合のみ、データは **お客様自身が** 所有・管理する保存先（ご自身の
データベース、または Google ドライブ／Dropbox アカウント）にのみ送信されます。
当方には送信されません。当方がお客様のデータを閲覧・取得・復元することはできません。

## 2. 当方について

本アプリは Dofim が提供しています。本アプリは Apple App Store および
Google Play での買い切り（一度きりの購入）です。当方へのアカウント作成、ログイン、
サブスクリプション、ライセンスサーバーはありません。

## 3. 本アプリが保存するデータと保存場所

お客様が入力したすべてのデータは、**お客様の端末内**（本アプリの端末内データベース
および OS のセキュアストレージ）に保存されます。これには以下が含まれます。

- **備蓄品・パントリーの品目** — 名称、カテゴリ、数量、単位、カロリー値、賞味期限、
  リマインダー設定、任意のメモ、任意の品目写真。
- **世帯プロフィール** — 世帯人数、目標日数、世帯の表示名、任意の世帯写真、通知設定。
- **アプリ設定** — テーマ（ライト／ダーク）と言語（英語／日本語）。
- **買い物リスト** — 購入予定の品目。
- **家族・友人（「世帯」）情報** — 追加した各人について：名前、続柄（家族／友人）、
  任意の写真、任意の短いメッセージ、最新の安否ステータス（例：「無事」／「助けが必要」）
  と任意のメッセージ。
- **任意の同期認証情報** — クラウド同期を設定した場合、入力したデータベース URL・
  ユーザー名・パスワード／トークンは、通常のアプリ保存領域ではなく端末の
  **セキュアストレージ**（iOS キーチェーン／Android キーストア）に保存されます。

初期状態では、**これらのデータが端末外に出ることはありません。**

## 4. 当方が収集しないデータ

- 当方は **独自のバックエンドサーバーを一切運用しません。**
- 利用解析、利用統計、広告 ID、クラッシュ情報などを **収集しません**。
  **第三者のトラッカーや広告 SDK も含みません**。
- **位置情報を収集しません。**（データモデルには将来機能のための予約済みで常に空の
  位置情報フィールドが存在しますが、現行の本アプリが位置情報を取得・保存・送信する
  ことはありません。）
- 当方には **お客様を特定する手段がなく**、データの控えも保持しません。

## 5. 任意のクラウド同期（「Bring Your Own Database」）

クラウド同期は **初期状態では無効で、完全に任意** です。プロバイダー未接続でも本アプリ
は完全に動作します。有効にする場合、以下の **いずれか1つ** を選択し、備蓄・世帯データ
は **お客様が** 管理する保存先に複製されます。この経路に Mamoritan のサーバーは存在せず、
当方がデータの控えを受け取ることはありません。

| 方法 | 内容 | 送信される内容と送信先 |
|---|---|---|
| **自己ホスト CouchDB／IBM Cloudant** | お客様が用意する CouchDB 互換のデータベースエンドポイント | 入力した URL のデータベースへ、入力した認証情報を用いてデータが複製されます。そのデータベースの運営者（お客様、または IBM Cloudant 等の選択した提供者）が管理します。 |
| **Google ドライブ** | ご自身の Google アカウント内のフォルダー経由で同期 | データは **お客様の** Google ドライブ内「Mamoritan Sync」フォルダーにファイルとして保存されます。本アプリは最小限の権限（自身が作成したファイルのみへのアクセス。ドライブの他のファイルは見えません）のみを要求します。 |
| **Dropbox** | ご自身の Dropbox アカウント内のフォルダー経由で同期 | データは **お客様の** Dropbox 内「Mamoritan Sync」フォルダー（アプリ専用フォルダー内）にファイルとして保存されます。 |

**家族との共有について。** 同期用のデータベースやフォルダーを家族と共有すると、その中
のデータ（名前、写真、メッセージ、安否ステータスを含む）が、共有相手全員の端末・
アカウントに複製されます。信頼できる相手にのみ、共有する意図のあるデータのみを共有
してください。

**第三者プロバイダーについて。** Google ドライブまたは Dropbox を利用する場合、その
サービスの利用は各提供者のプライバシーポリシーおよび規約に従います。

- Google プライバシーポリシー — https://policies.google.com/privacy
- Dropbox プライバシーポリシー — https://www.dropbox.com/privacy
- CouchDB を自己ホストする場合や IBM Cloudant を利用する場合、そのデータベースは
  お客様自身の設定および提供者の規約（例：IBM のプライバシーポリシー）に従います。

これら第三者のプライバシー慣行について当方は責任を負いません。各ポリシーのご確認を
お勧めします。

## 6. 本アプリが要求する場合のある権限

- **通知** — 品目の賞味期限前のリマインダーや、家族の安否ブロードキャストの通知に
  使用します。通知は **端末内で** 生成され、通知内容が当方やサーバーに送信される
  ことはありません。
- **カメラ／写真ライブラリ**（品目や人物の写真を追加する場合） — 選択した画像を
  添付するためにのみ使用します。画像は端末内に保存されます（同期を有効にした場合
  のみ同期されます）。
- **ネットワークアクセス** — クラウド同期を有効にした場合に **のみ**、選択した
  データベースまたはストレージプロバイダーへの接続に使用します。同期が無効の場合、
  本アプリがデータのためにネットワーク接続を行うことはありません。

## 7. 子どものプライバシー

本アプリは子どもの個人情報を意図的に収集することはなく、当方はいかなるデータも受け
取りません。世帯の子どもに関する情報（家族としての名前や写真など）を入力する場合、
その情報は端末内に保存され、**お客様が** ご自身のストレージへの同期を有効にした場合
にのみ端末外に出ます。他者に関して入力する個人情報については、お客様が責任を負います。

## 8. データの保持と削除

データはお客様の端末内（および接続した任意のストレージ）に保存されるため、**保持と
削除はお客様が管理します。**

- 本アプリ内で、個々の品目・人物・データを削除できます。
- 本アプリをアンインストールすると、その端末からローカルデータが削除されます。
- クラウド同期を利用した場合、同期済みの控えを削除するには、Google ドライブまたは
  Dropbox の「Mamoritan Sync」フォルダー／ファイルを削除するか、CouchDB／Cloudant
  データベース内のデータを削除してください。本アプリで同期を切断すると以降の同期は
  停止し、その端末の接続情報は破棄されますが、ストレージ内の既存ファイルは削除され
  ません。

当方はデータの控えを保持していないため、お客様に代わって削除・エクスポート・復元を
行うことはできません。

## 9. セキュリティ

- 同期認証情報は、通常のアプリ保存領域ではなく端末のセキュアストレージ（iOS
  キーチェーン／Android キーストア）に保存されます。
- クラウド同期の接続は、お客様が設定するエンドポイント（HTTPS エンドポイントを推奨）
  および Google／Dropbox が提供するセキュリティに依拠します。
- 完全なセキュリティ対策は存在しません。接続するストレージアカウントやデータベース、
  およびデータを共有する端末の安全管理はお客様の責任となります。

## 10. お客様の権利

当方はお客様のデータを一切保持しないため、個人データへのアクセス・訂正・エクスポート・
削除のご請求は、上記の機能を用いて **お客様ご自身の端末およびストレージ上で** 実現
されます。ご不明な点は dofim11151906@gmail.com までお問い合わせください。

お住まいの地域によっては、日本の個人情報保護法（APPI）、EU／英国の GDPR、カリフォルニア
州消費者プライバシー法（CCPA）などに基づく権利を有する場合があります。当方は自社
サーバー上にデータを保持する取扱事業者ではない（サーバーを持たない）ため、これらの
権利はお客様の端末および選択したストレージプロバイダーを通じて直接行使されます。

## 11. 本ポリシーの変更

本アプリの進化に伴い、本ポリシーを更新する場合があります。「最終更新日」が更新され、
重要な変更がある場合は適宜、本アプリまたはストア掲載情報でお知らせします。更新後の
継続利用は、改定後ポリシーへの同意とみなされます。

## 12. お問い合わせ

本ポリシーまたは本アプリのプライバシー慣行に関するお問い合わせ：
Dofim — dofim11151906@gmail.com
