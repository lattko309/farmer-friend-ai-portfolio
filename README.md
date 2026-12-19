# 🌱 Farmer Friend AI

**ミャンマーの農家を支援する農業AIアプリ**

An agricultural AI assistant designed for Myanmar farmers.

**個人開発・研究プロトタイプ | Development V2**

Developer: lattko309

## 開発背景・目的

ミャンマーで農業に携わった経験をきっかけに、農家が病害虫や農薬に関する情報を簡単に調べられるアプリを開発しています。

通信環境が不安定な地域でも利用できるように、葉画像のAI判定は端末内で実行する設計としました。

外部の生成AI APIキーを使用せず、画像データの整理、AIモデルの学習、評価、モバイルアプリへの実装に取り組んでいます。

## 主な機能

| 機能 | 概要 |
|---|---|
| 植物病害AI判定 | ブラックグラムの葉画像を7クラスに分類 |
| オフラインAI | インターネット接続なしで葉画像を判定 |
| 害虫識別 | 写真から害虫の候補を表示する試験機能 |
| 病害ライブラリ | 病害の症状・原因・予防方法を学習 |
| 農薬情報検索 | ミャンマーの農薬研究情報をオンラインで検索 |
| 履歴管理 | 病害判定・害虫識別・農薬検索の履歴 |
| 多言語対応 | 日本語・英語・ミャンマー語（一部翻訳未完了） |

## 農薬データベース

| 項目 | 件数 |
|---|---:|
| 研究用データ総数 | 4,736 |
| 研究検索対象 | 3,703 |

2026年12月20日時点の記録です。

ミャンマーの農薬情報を基に整備した研究用データベースです。農薬の使用を自動的に推奨するものではありません。

## AI Model Evaluation

### ブラックグラム葉画像分類モデル

| Evaluation Metric | Result |
|---|---:|
| Classes | 7 |
| Total Dataset | 5,045 images |
| Training | 3,532 images |
| Validation | 756 images |
| Testing | 757 images |
| Test Accuracy | **92.73%** |
| Macro F1-score | **92.09%** |
| Balanced Accuracy | **94.59%** |
| Correct Predictions | 702 / 757 |

### TensorFlow Lite Model Comparison

| Model | Size | Accuracy | Macro F1 |
|---|---:|---:|---:|
| Float32 | 3.60 MB | 92.73% | 92.09% |
| Optimized Model | 1.08 MB | 89.70% | 88.68% |

評価結果は2026年12月12日のテストデータ757枚に基づきます。実際の農地での診断精度や害虫識別モデルの精度を保証するものではありません。

## System Architecture

```mermaid
flowchart TD
    A[Flutter Mobile App]
    B[TensorFlow Lite]
    C[Offline Leaf Classification]
    D[Python / FastAPI]
    E[(Agricultural Research Database)]
    F[(Firebase / Firestore)]

    A --> B
    B --> C
    A --> D
    D --> E
    F -. Data Sync .- E
```

## 使用技術 / Technologies

| Technology | Purpose |
|---|---|
| Flutter / Dart | Mobile Application |
| Python | AI Training and Data Processing |
| MobileNetV3Small | Image Classification |
| TensorFlow Lite | On-device AI Inference |
| FastAPI | Backend API |
| Firebase / Firestore | Database Integration |
| SQLite | Local History Management |
| Git / GitHub | Version Control |

## 今後の開発計画

- AIモデルの精度向上と追加データによる検証
- 対応作物と害虫の種類の拡充
- 多言語表示の改善
- ミャンマーの農薬情報の検証と更新
- 実際の農業環境での動作検証
- 農家が安心して利用できるシステムの開発

将来的には、ミャンマーの農家に信頼され、日々の農作業に欠かせないアプリを目指しています。

## English Overview

Farmer Friend AI is a personal agricultural research project designed to support Myanmar farmers.

The application combines offline plant disease classification, experimental pest identification, agricultural knowledge, pesticide research information and multilingual support.

The independently trained MobileNetV3Small model achieved 92.73% test accuracy on 757 black gram leaf images.

Leaf image inference runs directly on the mobile device without an external generative AI API key. Pesticide research information requires an internet connection.

## Development Status

Research Prototype - Development V2

This public repository is a documentation-only portfolio.

Source code, credentials, training datasets, model binaries, pesticide databases and unapproved third-party images are not publicly distributed.

AI results are reference information, not definitive diagnoses. Pesticide research records are not usage recommendations.

---

Developed by MYO KYAW LATT

Farmer Friend AI | 2026
