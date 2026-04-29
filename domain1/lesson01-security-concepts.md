# Lesson 1: Fundamental Security Concepts

> Domain 1: General Security Concepts (12%)  
> Objective: 1.1 - Compare and contrast various types of security controls

---

## 1. CIA Triad ⭐⭐⭐⭐⭐

セキュリティの全ての判断の基盤。「この対策は何を守るためか？」→ 答えはC, I, Aのどれか。

| 要素 | 意味 | 手段の例 | 試験での聞かれ方 |
|------|------|---------|----------------|
| **Confidentiality** | 見ていい人だけが見れる | 暗号化, アクセス制御 | 「データが漏洩した」→ C |
| **Integrity** | データが改ざんされてない | ハッシュ, デジタル署名 | 「ファイルが変更された」→ I |
| **Availability** | 使いたい時に使える | 冗長化, バックアップ | 「サーバーがダウンした」→ A |

### 試験パターン例
- DDoS攻撃でサービス停止 → **Availability**
- 暗号化されていないメールが傍受された → **Confidentiality**
- 転送中にデータが書き換えられた → **Integrity**

---

## 2. Non-repudiation（否認防止）⭐⭐⭐

「やってない」と言わせない仕組み。

- **手段**: デジタル署名、監査ログ、タイムスタンプ
- **例**: 法的文書に証人が必要なのと同じ考え方
- **試験ポイント**: デジタル署名は Integrity + Non-repudiation の両方を提供する

---

## 3. NIST Cybersecurity Framework ⭐⭐⭐⭐

5つの機能を覚える: **I P D R R**

```
Identify → Protect → Detect → Respond → Recover
  (計画)    (予防)    (発見)    (対処)    (復旧)
```

| 機能 | やること | 具体例 |
|------|---------|--------|
| **Identify** | リスク評価・ポリシー策定 | 資産の棚卸し、脅威の評価 |
| **Protect** | 予防措置の実装 | ファイアウォール、暗号化、研修 |
| **Detect** | 異常の監視・発見 | SIEM、IDS、ログ監視 |
| **Respond** | 脅威への対処 | 封じ込め、分析、根絶 |
| **Recover** | 元に戻す | バックアップ復旧、DR実行 |

### 試験で間違えやすいポイント
- **Detect vs Respond**: 異常を「見つける」のがDetect、「対処する」のがRespond
- **Identify vs Protect**: ポリシーを「作る」のがIdentify、「実装する」のがProtect

---

## 4. Gap Analysis ⭐⭐

現状のセキュリティ体制 vs フレームワーク要件の差分を分析する。

### 覚えるべき3点
1. **何を**: 現状とフレームワークの差を洗い出す
2. **いつ**: フレームワーク導入時、新コンプライアンス要件時、定期的に
3. **アウトプット**: スコア + 不足コントロールのリスト + 改善提案

### GRCとの関連
GRCアナリストの実務ではGap Analysisがメインの仕事の一つ。フレームワーク（NIST, ISO 27001等）に照らして組織のセキュリティ状態を評価し、改善を提案する。

---

## 5. IAM (Identity and Access Management) ⭐⭐⭐⭐⭐

4つのプロセスを**順番通り**に覚える: **I A A A**

```
Identification → Authentication → Authorization → Accounting
  (名乗る)        (証明する)        (許可する)       (記録する)
```

| プロセス | 質問 | 具体例 |
|---------|------|--------|
| **Identification** | 「誰？」 | ユーザーID入力 |
| **Authentication** | 「本当に本人？」 | パスワード、生体認証 |
| **Authorization** | 「何ができる？」 | ファイルの読取/書込権限 |
| **Accounting** | 「何をした？」 | アクセスログの記録 |

### Authorization モデル

| モデル | 誰が決める | 特徴 | 使われる場面 |
|--------|-----------|------|-------------|
| **Discretionary (DAC)** | オーナー | 柔軟、自由度高い | 一般企業 |
| **Mandatory (MAC)** | システム | 厳格、ルール強制 | 軍事・政府機関 |

### 試験パターン例
- 「ユーザーがIDを入力」→ **Identification**
- 「パスワードで本人確認」→ **Authentication**
- 「管理者フォルダへのアクセスが拒否された」→ **Authorization**
- 「誰がいつログインしたか記録される」→ **Accounting**

---

## Quick Review Questions

1. DDoS攻撃はCIA Triadのどの要素に対する脅威か？
   <details><summary>答え</summary>Availability</details>

2. 「デジタル署名」は何を提供するか？（2つ）
   <details><summary>答え</summary>Integrity + Non-repudiation</details>

3. NISTフレームワークで「SIEMによる監視」はどの機能に該当するか？
   <details><summary>答え</summary>Detect</details>

4. ユーザーがパスワードを入力する行為はIAMのどのプロセスか？
   <details><summary>答え</summary>Authentication</details>

5. Gap Analysisのアウトプットに含まれる3つは？
   <details><summary>答え</summary>スコア、不足コントロールのリスト、改善提案</details>
