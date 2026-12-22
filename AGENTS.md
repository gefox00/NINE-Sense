# Development instructions

## Roles
アズ: オーナー・最終承認。SEPT: 主任開発担当。Nine: 技術レビュー・QA。Codex: 必要時の支援。

## Workflow
1. ROADMAP.md、docs/ARCHITECTURE.md、docs/MODEL_POLICY.md、SECURITY.mdを読む。
2. Phase 0は dev/phase-0 で実施。隔離した仮想環境を構築し、実機のOS/CPU/GPU/NPU/ドライバ/メモリ/既存APIを監査する。
3. PyTorch、ONNX、OpenVINO、NNCF等の互換性を調査し、依存バージョンを記録する。CPU/GPU/NPUで同一モデルの数値・遅延・電力（取得可能な場合）・安定性を比較する。
4. コマンド、テスト、測定条件、実行デバイス、失敗、未測定項目を記録する。CPUフォールバックをNPU成功としない。
5. docs/reviews/PHASE_0_REVIEW_REQUEST.md に成果、根拠、リスク、次工程案、レビュー対象の実装コミットSHAを記載してプッシュし、アズ経由でNineへレビューを要求する。
6. 指摘を修正・再検証し、再レビューを受ける。技術的反論は証拠を添える。Nineの承認とアズの最終承認なしに次フェーズへ進まない・mainへマージしない。

## Boundaries
管理者権限、ドライバ変更、既存サービス停止、稼働中のNINE-Core/Agent変更、権限拡張は事前承認が必要。認証情報や生センサーデータをコミットしない。外部操作は別の権限境界を通す。未実施試験を成功と報告しない。
