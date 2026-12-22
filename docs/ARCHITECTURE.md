# Architecture (proposal)

Sensor adapters → Feature encoders → Temporal fusion / attention → Event router → Reflex / LLM request / Memory candidate.

入力は音声、映像、デスクトップ、IoT。既存認識器と独自注意モデルを分離する。NPU優先、CPU/GPUは明示的な代替経路。固定長時系列特徴量、欠損マスク、時刻、信頼度を候補とする。イベントはバージョン付き構造化データとし、観測と推測を区別する。

NINE-Core、Agent、Talk、共有記憶、イベントバスは任意の外部接続先。Sense単体で試験可能にする。反射候補は許可済み表現に限定し、外部操作を直接実行しない。

Phase 0で実機互換性を確認するまでモデル構造・通信方式・依存バージョンは未確定。
