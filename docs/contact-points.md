# 営業時間・注文窓口の統一案

調査日: 2026-09-12
調査対象: `Sasuraimitsu/sakanayajapon`（公開中5ページ） / `sakanayajapon-air` / `sakanaya-japon/sakanaya-productlist`

ページ改修に入る前に、ここを確定させる必要があります。
表示内容が食い違ったままレイアウトだけ直しても、矛盾がそのまま新しいサイトに移るだけだからです。

---

## 1. 営業時間の食い違い（実測）

| ファイル | 日本語 | 英語 |
|---|---|---|
| `aboutus.html` (L220 / L262) | 毎日 10:00〜19:30（国民の休日を除く） | Daily 10:00am–7:30pm (Closed on public holidays) |
| `q&a.html` (L197 / L251) | 火曜〜日曜 11:00〜18:00（祝日除く） | Tuesday–Sunday, 11:00 AM to 6:00 PM (Except national holidays) |

**日数も時間帯も一致していません。** 月曜が定休かどうかすら、ページによって答えが違う状態です。

### 付随して確認が必要な点

`q&a.html` には以下の記述があります（L161 / L215）。

> 注文の締切時間はありますか？ → **16:30が締切**です。ご希望の**2時間前**までにご注文ください。

`q&a.html` の営業時間（18:00 まで）だと、16:30 締切 + 2時間後配送 = **18:30 で閉店後**になります。
`aboutus.html` の 19:30 までなら整合します。

→ **2026-09-13 確定: `aboutus.html` の「毎日 10:00〜19:30（国民の休日を除く）」が正しい。**
　 したがって `q&a.html` の「火曜〜日曜 11:00〜18:00」が誤りであり、修正対象です。

### 統一案

1. ~~**正となる値を1つ決める**（推奨: `aboutus.html` 側）~~ → **確定済み**
2. ~~**営業時間を書くページを `aboutus.html` 1か所に限定する**~~
3. ~~`q&a.html` からは営業時間の記述を削除し、「営業時間は ABOUT US をご覧ください」のリンクに置き換える~~

→ **2026-09-22: 2・3 は採用せず、`site-info.js` による単一情報源化（§3の案）で解決しました。**
　 両ページとも `data-info="hours"` を参照するだけになったため、値の二重管理は解消されています。
　 記述を1ページに寄せなくても、更新漏れは物理的に起こりません。

同じ情報を2か所に書く限り、いつかまた片方だけ古くなります。書く場所を減らすのが唯一の根本対策です。

---

## 2. 注文・問い合わせ窓口の一覧（実測 8系統 → 整理後 7系統）

| # | 窓口 | URL / ID | 掲載場所 | 想定用途 |
|---|---|---|---|---|
| 1 | Telegram グループ（個人向け） | `t.me/+UZAm7-eLzD0yZTA1` | index, menu, howto, aboutus, q&a | 個人注文 |
| 2 | ~~Telegram グループ（法人向け）~~ | ~~`t.me/+9MZ3SB5xav42YjZl`~~ | — | **廃止済**。後継は #9 |
| 3 | Telegram チャンネル | `t.me/fishstoreJapon` | aboutus, q&a | 情報発信？ |
| 4 | Telegram 公式 | `t.me/SAKANAYAJAPON` | 現行カタログ | 法人問い合わせ |
| 5 | Telegram Bot | `t.me/sakanaya_bot` | 現行カタログ / `-air` | 注文受付ボット |
| 6 | LINE Mini App | `miniapp.line.me/2006469733-lgZj9vJ4` | menu, howto, aboutus, q&a | 個人注文 |
| 7 | LINE 公式アカウント | `line.me/R/ti/p/@sakanayajapan` | q&a のみ | 個人問い合わせ |
| 8 | Facebook | `facebook.com/fishstorejapan` | 全ページ（**2026-09-14 に統一済**） | SNS |
| 9 | Telegram（法人向け・現行） | `t.me/sakanayaorder` | `-air` | 法人の注文・問い合わせ |

### 問題点

- ~~**Facebook が2つの異なるURLで掲載**~~ → **2026-09-14 解決**。
  `facebook.com/fishstorejapan` に全8箇所を統一し、追跡パラメータ `?mibextid=ZbWKwL` も除去しました。
- ~~**法人向けグループ #2 の扱いが不明**~~ → **廃止済みと確定**。現行の法人窓口は `@sakanayaorder`（#9）。
  `-air` の案内2箇所を差し替え済みです。
- ~~**LINE ID の表記ゆれ**~~ → **現状維持で確定**。
  LINE 側は `@sakanayajapan`（japan）で登録済みのため、変更すると友だち追加リンクが切れます。
  ブランド表記 `JAPON` との不一致は許容します。
- **Telegram が依然として4系統**あります（#1 個人グループ / #3 チャンネル / #5 Bot / #9 法人）。
  役割は分かれていますが、お客様から見た使い分けの説明がページ上にありません。
  Phase 1 で個人/法人の導線を分ける際に、それぞれ1つだけ見せる形にするのが望ましいです。

### 統一案

**「1導線あたり1窓口」まで絞り込む**ことを提案します。

| 導線 | 主窓口（ボタンで大きく出す） | 副窓口（フッターに小さく） |
|---|---|---|
| 個人（For Home） | LINE Mini App #6 | Telegram グループ #1 / LINE公式 #7 |
| 法人（For Business） | Telegram Bot #5（カタログ経由） | Telegram 法人 #9 |
| SNS | Facebook #8（`fishstorejapan`） | Telegram チャンネル #3 |

**2026-09-14 確定**: #7（LINE公式アカウント）は**個人のお客様向けの問い合わせ窓口として残します**。
Mini App への一本化は行いません。#2（旧法人グループ）のみ廃止です。

**2026-09-23 確定**: 上の表は**日本語版**に適用します。**英語版の注文窓口は Telegram #3 のまま**です
（§4「英語版の注文窓口」を参照）。

---

## 3. 実装案: 情報を1か所にまとめる

Phase 2 で共通CSS化を行うとき、同時に**表示内容の単一情報源**も作ることを推奨します。
以下をそのまま `assets/js/site-info.js` として置けば動きます。

```javascript
// assets/js/site-info.js
// 営業時間・窓口URLの唯一の情報源。変更はこのファイルだけを書き換える。
// 各ページは <script src="assets/js/site-info.js" defer></script> を読み込むだけでよい。

const SITE_INFO = {
  // ── 営業時間（2026-09-13 確定。変更時はここだけ書き換える） ──
  hours: {
    ja: '毎日 10:00〜19:30（国民の休日を除く）',
    en: 'Daily 10:00am–7:30pm (Closed on public holidays)',
  },
  orderDeadline: {
    ja: '16:30（ご希望の配送時間の2時間前までにご注文ください）',
    en: '4:30 PM (at least 2 hours before your desired delivery time)',
  },

  // ── 注文窓口（2026-09-14 確定） ──
  order: {
    lineMiniApp:  'https://miniapp.line.me/2006469733-lgZj9vJ4', // 個人向け 主
    telegramHome: 'https://t.me/+UZAm7-eLzD0yZTA1',              // 個人向け 副
    lineOfficial: 'https://line.me/R/ti/p/@sakanayajapan',       // 個人向け 問い合わせ（ID は japan のままで確定）
    telegramBot:  'https://t.me/sakanaya_bot',                   // 法人向け 主
    telegramBiz:  'https://t.me/sakanayaorder',                  // 法人向け 副（旧グループから移行済み）
  },

  // ── SNS（2026-09-14 確定） ──
  social: {
    facebook: 'https://www.facebook.com/fishstorejapan',
    telegramChannel: 'https://t.me/fishstoreJapon',
  },

  // ── 法人向けカタログ（Org 側で稼働中の本番） ──
  catalogUrl: 'https://sakanaya-japon.github.io/sakanaya-productlist/',
};

/**
 * data-info 属性を持つ要素に SITE_INFO の値を流し込む。
 *   <span data-info="hours.ja"></span>
 *   <a data-info-href="order.lineMiniApp">ご注文</a>
 * 値が見つからない場合は既存のHTMLをそのまま残す（空欄にして事故らせない）。
 */
function applySiteInfo(root = document) {
  const dig = (path) => path.split('.').reduce((o, k) => (o == null ? undefined : o[k]), SITE_INFO);

  root.querySelectorAll('[data-info]').forEach((el) => {
    const v = dig(el.dataset.info);
    if (typeof v === 'string' && v !== '') el.textContent = v;
    else console.warn('[site-info] 未定義のキー:', el.dataset.info);
  });

  root.querySelectorAll('[data-info-href]').forEach((el) => {
    const v = dig(el.dataset.infoHref);
    if (typeof v === 'string' && v !== '') {
      el.href = v;
      if (/^https?:/.test(v)) { el.target = '_blank'; el.rel = 'noopener noreferrer'; }
    } else {
      console.warn('[site-info] 未定義のキー:', el.dataset.infoHref);
    }
  });
}

document.addEventListener('DOMContentLoaded', () => applySiteInfo());
```

HTML 側はこう書きます。

```html
<!-- aboutus.html -->
<li><strong>営業時間：</strong><span data-info="hours.ja">毎日 10:00〜19:30（国民の休日を除く）</span></li>

<!-- q&a.html：営業時間を持たせず、同じ値を参照するだけにする -->
<p><strong>営業時間：</strong><span data-info="hours.ja"></span></p>

<!-- 注文ボタン -->
<a class="float-btn btn-line" data-info-href="order.lineMiniApp">📲 Order by LINE</a>
```

HTML に元の文字列を残しておけば、**JS が読み込めなかった場合でも正しい営業時間が表示されます**
（`textContent` の上書きに失敗しても空欄にならない）。
`q&a.html` のように参照専用にする箇所だけは空にして、更新漏れを物理的に起こせなくします。

---

## 4. 確定をお願いしたい項目

| # | 項目 | 選択肢 |
|---|---|---|
| ~~1~~ | ~~正しい営業時間~~ | ✅ **確定: 毎日 10:00〜19:30（国民の休日を除く）** |
| ~~2~~ | ~~定休日~~ | ✅ **確定: 定休日なし（国民の休日のみ休業）** |
| ~~3~~ | ~~Facebook の正URL~~ | ✅ **確定: `facebook.com/fishstorejapan`**（全8箇所を統一済み） |
| ~~4~~ | ~~LINE ID の綴り~~ | ✅ **確定: `@sakanayajapan` のまま**（変更すると友だち追加リンクが切れるため） |
| ~~5~~ | ~~法人向け Telegram グループ #2~~ | ✅ **確定: 廃止済み。現行は `@sakanayaorder`** |
| ~~6~~ | ~~LINE 公式アカウント #7~~ | ✅ **確定: 個人のお客様向け問い合わせ窓口として残す** |

**全6項目が確定しました。** 反映状況は以下のとおりです。

| 反映内容 | 状態 |
|---|---|
| `q&a.html` の営業時間を「毎日 10:00〜19:30」に修正（日英2箇所） | ✅ 完了 |
| Facebook URL を `fishstorejapan` に統一（index / aboutus / q&a 計8箇所） | ✅ 完了 |
| 追跡パラメータ `?mibextid=ZbWKwL` の除去 | ✅ 完了 |
| `-air` の法人窓口を `@sakanayaorder` に差し替え | ✅ 完了 |
| LINE ID・LINE公式アカウント | 変更なし（現状維持で確定） |
| `assets/js/site-info.js` による単一情報源化 | ✅ 完了（2026-09-22。4ページの営業時間・締切・住所・電話・Email・窓口URL 計38箇所を `data-info` / `data-info-href` 化） |

### 英語版の注文窓口（✅ 2026-09-23 確定）

単一情報源化は**遷移先を変えずに**実施したため、日英で着地先が異なる箇所が残っていました。
確認の結果、**英語版は Telegram のままで確定**です。変更は行いません。

| # | 箇所 | 着地先 | 状態 |
|---|---|---|---|
| A | `faq.html` 英語版「How can I place an order?」 | Telegram チャンネル #3（`t.me/fishstoreJapon`） | ✅ 現状維持で確定 |
| B | `aboutus.html` 英語版の CTA ボタン | 同上 #3 | ✅ 現状維持で確定 |

日本語版は LINE Mini App #6、英語版は Telegram #3 という**意図的な使い分け**です。
§2 の統一案「1導線あたり1窓口」は日本語版に適用し、英語版はその例外として扱います。
食い違いではないので、揃えようとしないでください。

将来 #6 に寄せる場合は、`data-info-href` の値を `social.telegramChannel` → `order.lineMiniApp` に
差し替えるだけで済みます（該当2箇所）。

---

## 5. 2026-11-07 個人向け Telegram の整理（注文 Bot 稼働に伴う）

個人向けの Telegram 注文 Bot（`@sakanaya_order_bot`、注文画面 `t.me/sakanaya_order_bot/menu`）と
Telegram Business 化した店アカウント（`@sakanayajapon`）が稼働したため、§2 で「4系統」と指摘していた
個人向け Telegram を整理した。**「注文」と「相談」を分ける**のが基本方針。

### 窓口（整理後）

| 導線 | 注文（大きく出す） | 相談（人が返事をする） | SNS |
|---|---|---|---|
| 個人・日本語 | LINE 注文画面 `order.lineMiniApp`（主）／Telegram 注文画面 `order.telegramOrderApp`（副） | LINE 公式 `order.lineOfficial`／店アカウント `order.telegramShop` | Facebook |
| 個人・英語 | Telegram 注文画面（主）／LINE 注文画面（副） | 店アカウント／LINE 公式 | Facebook |
| 法人 | カタログ → 法人向け Bot（@sakanaya_bot。リンクはカタログ側が持つ。未使用だった `order.telegramBot` は 2026-11-20 に削除） | `order.telegramBiz`（2026-11-21 から `@sakanaya_bot`。§6） | — |

- 主・副の違いは**並び順だけ**（`html[lang]` で CSS の `order` を切り替える）。両方とも常に表示する。
- 旧個人グループ `t.me/+UZAm7-eLzD0yZTA1`（`order.telegramHome`）は**サイトから外した**。グループは存続。
- Telegram チャンネル `social.telegramChannel` は配信専用。注文の着地先には使わない
  （英語版 FAQ・aboutus の CTA はチャンネル → 注文画面に差し替え）。
- Facebook は注文窓口ではない（aboutus の「Order by Facebook」を外した）。

### Telegram 側の役割分担（サイトの外側）

| 場所 | 役割 |
|---|---|
| 店アカウント `@sakanayajapon` | 人と話す窓口。Bot の自動返信は「注文画面の入口を渡す案内係」 |
| Bot `@sakanaya_order_bot` | 注文の受付と通知（確認・受付・出発・配達完了）。注文画面（Mini App）はここに属する |
| チャンネル `@fishstoreJapon` | 一斉配信（毎朝のおすすめ）。投稿のボタンから注文画面へ |
| 注文画面 `t.me/sakanaya_order_bot/menu` | すべての入口の合流点。サイト・チラシ・チャンネル・店アカウントの案内がここを指す |

### 表示内容の整合（Bot と合わせた）

| 項目 | サイトの値 | 根拠 |
|---|---|---|
| 営業時間 | 毎日 10:00〜19:30（変更なし） | Bot 側をサイトに合わせた |
| 注文締切 `orderDeadline` | 受け取り・配送時間の1時間半前まで（手巻き寿司セットは3時間前まで） | Bot の規則 |
| 店舗 | 店頭受け取りあり。住所は `company.address`、地図 `pickup.mapUrl` | Bot の店頭受け取り |
| 支払い | KHQR（QR コード決済）＋現金（お受け取り時） | Bot の支払い方法 |
| 配送 | プノンペン市内。Grab の実費はお客様負担 | 従来どおり（Bot も同じ） |

### 未対応・申し送り

- クメール語の表示は見送り（注文画面は日・英・クメール語に対応）。
- 注文画面（`tg/menu/index.html`）には店アカウントへの「相談する」リンクが無い。追加するなら画面の版（`APP_VERSION`）と GAS の `MINIAPP_VERSION` を上げる。
- サイトからの流入を Orders で見分けたい場合は、注文画面のリンクに `?startapp=src_web` を付け、GAS 側で `start_param` を記録する（未実装）。

## 6. 2026-11-21 法人ページの問い合わせ先を法人向け Bot に変更

- `order.telegramBiz` を `t.me/sakanayaorder` → **`t.me/sakanaya_bot`** に変更（`business/` の「Telegram で問い合わせる」）。
- 理由：`@sakanayaorder` は 2026-11-15 に**空輸専門の窓口**と整理した（表示名「Order 注文用 株式会社METIS 東京営業所」）。
  プノンペンの飲食店・小売店の問い合わせが空輸窓口に入り、P-AIR 前提の自動返答が返るのを避ける。
- `@sakanaya_bot`（表示名 SAKANAYA JAPON WholeSale）は 2026-11-20 に法人向け Bot を1本化したもの。
  未登録の人には「❓ 質問する」と電話番号の共有ボタンが出て、質問は OFFICE TEAM ORDER の「🏢 法人の質問」に届く。
  電話番号の共有で登録すると、同じトピックに「🆕 新しい登録」が届き、取引先コードの発行ボタンが出る。
- 問い合わせの説明文に「メニューの『❓ 質問する』からお送りください」を追記（日英）。
- §2 の一覧（#9 `@sakanayaorder` を法人窓口とした記述）は 2026-09 時点の記録としてそのまま残す。

### 未対応・申し送り

- 店アカウント `@sakanayajapon` のプロフィール文（Bio）が、2026-11-07 にサイトから外した旧個人グループ
  `t.me/+UZAm7-eLzD0yZTA1` を案内したまま（Telegram アプリ側で修正。サイトの変更ではない）。
- ~~`social.facebook` が開けない~~ → **2026-11-21 解決**。`facebook.com/fishstorejapan` は存在せず「このコンテンツは現在利用できません」になっていた。
  正しいページは **`facebook.com/fishstorejapon`**（ហាងត្រីជប៉ុន Sakanaya JAPAN。ユーザーの共有リンク `facebook.com/share/1DWzmWcyPz/` の転送先で確認）。
  `site-info.js` と各ページの予備リンク（index 1・faq 4・aboutus 2）を修正。共有リンクは追跡用の転送を挟むため使わない。
  §2〜§4 の `fishstorejapan` の記述は 2026-09 時点の記録としてそのまま残す。メールアドレス `fishstorejapan@gmail.com` は別物で正しい。
