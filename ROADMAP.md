# NINE-Sense — Development Roadmap

Always-on Perception & Attention Engine for Local AI

## Vision

ローカルAIに常時稼働する感覚器・注意機構・反射制御を提供する。NPUを優先活用し、大型LLMへの不要な推論要求を減らす。常時知覚、選択的思考、必要時行動を基本とする。

## Design principles

- NPU First: 実機でNPU実行とシステム全体の消費電力を検証する。
- Local First: クラウドを必須としない。
- Standalone: NINE-Core、NINE-Agent、NINE-Talkを必須依存にしない。
- Model Agnostic: Muse Glimmerを初期教師候補とし、交換可能にする。
- Modular: センサー、認識器、注意モデル、バックエンドを分離する。
- Privacy by Design: 生映像・音声の永続保存は既定で無効。明示的な停止・許可機構を設ける。
- Safety: センサー出力は観測・候補であり、外部操作の権限を付与しない。

## Architecture

Sensor adapters → Feature encoders → Temporal fusion / attention → Event router → Reflex / LLM request / Memory candidate

感覚器には既存認識モデルを活用し、感覚統合・注意・反射・推論昇格判断を独自モデル（Muse Sensor、仮称）として開発する。NINE-Talkは独立したフロントエンドとし、共有記憶・推論・エージェントは交換可能な接続先とする。

## Milestones

| Version | Scope | Exit criteria |
| --- | --- | --- |
| v0.0.1 | 環境監査 | NPU型番・ドライバ・OpenVINO対応・CPU/GPU/NPU基準性能を記録 |
| v0.1.0 | 常時入力・プラグイン基盤 | 入力停止、イベント仕様、疑似センサー、障害時復旧をテスト |
| v0.2.0 | 音声・視覚・PC状態認識 | VAD、呼びかけ、人物検出、PC状態イベントを個別検証 |
| v0.3.0 | 教師データ・学習基盤 | Museによる判断ラベル生成、人間による訂正、データ分割、再現可能な学習 |
| v0.4.0 | 独自Sensorモデル・NPU実行 | 小型モデルを学習・変換・量子化し、NPU実行を証明 |
| v0.5.0 | 感覚統合・注意・反射 | 時系列融合、重要度、反射候補、LLM昇格判定を評価 |
| v0.6.0 | 外部連携 | NINE-Core、NINE-Agent、NINE-Talk、共有記憶との任意接続 |
| v1.0.0 | 安定運用 | 24時間以上の連続試験、障害復旧、プライバシー・権限検証、運用文書 |

## Candidate development environment

- Intel NPU driver / OpenVINO / NNCF / PyTorch / ONNX
- Audio: Silero VAD, openWakeWord, ReazonSpeech or Whisper, WebRTC APM
- Vision: OpenCV, Open Model Zoo, lightweight detection models
- Desktop: Windows UI Automation / Graphics Capture, platform adapters
- Integration: versioned event schemas, NATS or equivalent optional transport
- Observability: structured logs, latency and resource metrics

候補技術は採用確定ではない。ライセンス、実機互換性、性能をPhase 0で確認する。

## Model development

1. ルールベースの基準実装を作る。
2. センサー特徴量と状況イベントから教師ラベルを生成する。
3. 小型モデル（初期候補1–5M parameters）から学習する。
4. 固定長時系列入力、ONNX/OpenVINO変換、量子化を検証する。
5. 誤反応・見逃し・教師ラベル品質を評価し反復する。

教師モデルの出力利用条件とデータ利用許諾を事前に確認する。

## Evaluation

- CPU/GPU/NPUで同一条件の遅延・電力・メモリを比較する。
- NPU実行デバイスを明示し、CPUフォールバックをNPU対応成功とみなさない。
- 注意判定の適合率・再現率、不要なLLM起動率、重要イベント見逃し率を測る。
- 初期目標: 注意推論50ms以内、単純反射100ms以内、24時間連続稼働。
- 目標値は未測定であり、実機監査後に改訂する。

## Status

Planning only. No implementation or benchmark results are claimed.
