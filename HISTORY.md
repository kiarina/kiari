# HISTORY

## 2027-01-01: v0.7.0 リリース（chrome-bridge-sdk 0.7 に追随）

- 作業 PC: MacBook Pro M1 Max
- 制約を `chrome-bridge-sdk>=0.7,<0.8` に上げ、lock は chrome-bridge の 2 つだけを 0.7.0 にした。README と `docs/concepts/chrome-tool-and-bridge.md` の版・session の範囲・`previous_ids` を直した。製品のコードは変えていない
- 道具の引数は変わらない。出力は、タブの一覧に `previous_ids` が増える。SDK の `tab_id`（操作ごとにタブを名指しする形）は使っていない
- 確かめたこと: `mise run ci`（561 passed / 9 skipped）、実物の結合テスト（専用の Chromium と別の port。拡張機能 0.6.0 と 0.7.0 で 6 件ずつ通過、サーバーは SDK が起こした 0.7.0）。普段の Chrome では流していない
- 急いだ理由: SDK は同じ minor のサーバーとしか組めず、Spirits アプリの本番が 2027-01-01 に Chrome Bridge 0.7.0 になって、kiari 0.6.0 はその PC の 8765 で `chrome` の道具を使えなくなっていた
- 道具の引数は同じだが、0.6 系のサーバーと組めなくなるので、0.6.0 のときと同じく minor を上げた。`kiarina[all]` の下限は 2.50.2（例に使う `gpt-sol` が 2.46.0 からのため）
- kiarina の了承（2027-01-01「公開して」）で公開した（`5136164`、tag `v0.7.0`）。公開済みの kiarina だけの環境（`UV_NO_SOURCES=1`）でも lint とテストが通った
- 使う側: kiari-plugins（`cc548e8`。17 のコマンドの `--help` まで）と、spirits-garden の `projects/cognition-node` の lock（`ca30912ca`）を 0.7.0 にした。MacBook Pro の `kiari` コマンドも 0.7.0 にし、Spirits アプリの 8765 のサーバーからタブの一覧を読めた（拡張機能 0.6.0。そのとき開いていたタブは 0）
- `tasks/release-v0-7-0.md` を閉じた

## 2026-12-31: 依存の定期保守と、kiarina-python の文書の同期

- kiarina を `1c115c35`（2.43.0）から `91be2525`（2.50.2）へ、ほかの依存も lock を全部上げた。pypdf 7.4.2・filelock 4.7.0 で
  security alert が直る。Pillow 13.0.0 の alert（CVE-2026-137940）は直った版がまだ無い
- main の CI の失敗（2026-12-05）は、GitHub のファイルを取るテストが token なしの API の rate limit（403）に当たったものだった。
  CI と release の workflow のテストの段に `GITHUB_TOKEN` を渡した
- mypy 2.5 が `asyncio.to_thread(click.edit, ...)` を bytes の overload と取り違えるので、lambda で呼ぶ形にした。動きは同じ
- kiarina 2.46.0 で `gpt-6.1-sol` が消えたので、help と profile のひな形の例を `gpt-sol` にした
- `docs/concepts/kiarina-python/` を lock の版へ同期した。runner は 2.21.0、base は 2.28.0 から、
  11 パッケージに広がっていたずれを解消し、`tasks/kiarina-docs-sync-runner-base.md` を閉じた
- croniter 8 は有効な cron 式の一部の意味を変えるため入れず、`tasks/croniter-8.md` に残した
- 確かめたこと: `mise run ci`（561 passed / 9 skipped）、外部エディタの経路、`GITHUB_TOKEN` ありの GitHub のテスト、streamlit の headless 起動。
  画面と実 LLM の呼び出しは確かめていない

## 2026-11-03: Sectionのresize修正をgit依存へ取り込む

- kiarina-pythonのgit参照を`5b3ebab1`から`4aed3a00`へ更新した。同一リポジトリに由来するkiarina群29件のpinだけを更新し、それ以外のpackageのversion/sourceは不変であることを確認した。
- BaseSectionの`resize`共通入口と`_resize`拡張契約、provider補正を保ったlimits非累積、固定部分の容量エラー、一時resizeとAgentのpool更新の違いを既存の技術文書へ反映した。kiari側に独自Sectionはなく、製品ソースの変更は不要だった。
- kiariのtext_file_view/subprocess/runtime既存テスト32件成功（1.22秒）。kiariの更新済み環境で基盤の標準Prompt/SectionContainer回帰22件成功（0.91秒）。Ruff/format・mypyを確認した。実LLM/外部サービスを使うテストは実行していない。
- 公開済みバージョン番号は変更していない。新しい挙動はgit pinの実装に基づくため、PyPIだけでの提供を確認したことにはしない。既存のrunner/base文書同期タスクは別件として残す。

## 2026-10-15: v0.6.0 リリース（chrome-bridge-sdk 0.6 に追随）

- 作業 PC: MacBook Pro M1 Max
- chrome-bridge 0.6.0（拡張機能 0.6.0: タブを切り替えて戻っても ref を保つ）の公開で、SDK 0.5 の kiari は 8765 で動く 0.6 系のサーバーと組めなくなった
  （SDK がサーバーの minor の一致を確かめる）。制約を `chrome-bridge-sdk>=0.6,<0.7` に上げ、README と `docs/concepts/chrome-tool-and-bridge.md` の版と ref の寿命を直した
- 確かめたこと: `mise run ci`、`UV_NO_SOURCES=1` の `mise run ci`、`make chrome_test`（普段の Chrome。拡張機能は 0.5.0、kiari が起こした 0.6.0 のサーバー。6 件通過）
- Unreleased にあった kiarina 2.36.1 への追随（chat provider の改名など）も同じ版に入れた。`tasks/chrome-bridge-sdk-0-6.md` を閉じた

## 2026-09-30: v0.5.1 リリース（`stop_event` を渡されたら SIGINT に触らない）

- `run_schedule` / `run_watch` は `graceful_shutdown` でプロセス全体の SIGINT のハンドラを差し替えていた。Spirits Garden の Brain が
  1 プロセスで複数の `run_schedule` を並べて動かすと、呼び出し側のシグナルの処理を上書きし、終了の順によっては古いハンドラが残る
- `stop_event` を渡されたときは、停止を呼び出し側が管理しているものとして、シグナルに触らないようにした（`e71cd58`）。
  `stop_event` なしの動きは変えていない
- 事前に `UV_NO_SOURCES=1` で PyPI の kiarina だけを使い `mise run ci` が通ることを確認した

## 2026-09-30: v0.5.0 リリース（kiarina 2.34.0 の runner_id に追随）

- kiarina 2.34.0 が `RunContext.node_id` を廃止して `runner_id`（実行している主体。既定は毎回新しい ULID）を足したのに合わせ、
  `RunOptions.node_id` を `runner_id` にした（`6ea5b95`）。`kiarina[all]` の floor を `>=2.34.0` に上げた
- ファイルの判定は kiarina 側で node の比較をやめたため、runner_id をマシンごとに固定する理由がなくなった。
  `user_data_dir/node_id.txt` の読み書きを消した
- `--runner-id` は `RunOptions` に対応する項目が無く、これまで黙って捨てられていた。`create_run_context(run_options)` を足し、
  batch・console・watch・schedule の基底 handler で session の RunContext に渡すようにした。Slack・fastapi・streamlit は
  利用者ごとに RunContext を組み立てるので既定の ULID のまま
- 事前に `UV_NO_SOURCES=1` で PyPI の kiarina 2.34.0 を解決し、`mise run ci` が通ることを確認した（561 passed / 9 skipped）
- kiari-plugins の `text_embedding` も `runner_id` に直し、依存の下限を kiari>=0.5.0・kiarina>=2.34.0 に上げた（kiari-plugins `ee82cd3`）

## 2026-09-28: v0.4.0 リリース（Chrome Bridge SDK 0.5 対応）

- 定期保守で上げた `chrome-bridge-sdk>=0.5,<0.6`（`017788d`）を利用者へ届けるためにリリースした。
  Chrome Bridge 0.5 の server を要求するため（extension は 0.4.1 以降と互換）、0.x の破壊的変更として minor を上げた
- kiari のコードは v0.3.0 から変わっておらず、kiarina 2.33.0 の新しい API へは依存していないので、
  `kiarina[all]` の floor は `>=2.32.0` のまま据え置いた
- 事前に `UV_NO_SOURCES=1` で PyPI の kiarina 2.33.0・chrome-bridge-sdk 0.5.0 を解決し、
  `mise run ci` が通ることを確認した（559 passed / 9 skipped、coverage 90%）

## 2026-09-28: 外の条件を待つものを `waiting/` へ分ける規則にした

- タスク管理の規則を変えた（agent リポジトリと共通）。`tasks/` は今すぐ着手できるものと kiarina の判断待ち、
  `waiting/` は上流のリリースや相手の返事など外の条件を待つもの（1 件 1 ファイル、確かめ方と確かめる目安の日付を持つ）。
  タスクが外の条件待ちに入ったらタスクを消して `waiting/` に 1 件作り、条件が満たされたら新しいタスクを起こす。
  `AGENTS.md` を更新し、タスク一覧の「待機中」を「後回し」に改め、「待ち（`waiting/`）」の節を足した
- 既存の 2 件はどちらも外の条件を待っていないので `tasks/` に残した。`tasks/kiapi-web-search-empty-result.md` には、
  kiapi 側で 2026-09-26 に直した検索 0 件の問題が原因だった可能性を追記した

## 2026-09-20: v0.3.0 リリースと released-dependency gate の修正

- kiarina を 2.32.0（git HEAD `d03fbc0`）へ上げ、`kiarina[all]` の floor を `>=2.32.0` へ
  引き上げた。`timezone` rename の公開依存を確定する release gate タスクはこれで解消した
- `docs/concepts/kiarina-python/` を lock に同期した。`History.memory_graph`（kiarina-agi-data
  2.31.0 で `History.embeddings` を置き換え）を data model の図と逆引きへ追加し、
  Documented Versions を kiarina 2.32.0 / agi-data 2.31.0 / agi-data-builder 2.32.0 /
  agi-file 2.32.0 / lib-firebase-rtdb 2.30.1 へ更新した
- **release gate が機能していなかった**。`release-pypi.yml` は `uv sync --no-sources` で
  released kiarina を入れるが、続く `mise run ci` は `uv run` 経由でテストを実行するため
  `uv.lock` から再 sync され、git HEAD の kiarina が入り直していた（ローカルで 29 packages の
  入れ替わりを確認）。job 全体に `UV_NO_SOURCES=1` を設定して修正した
- 修正後の構成（PyPI の kiarina 2.32.0）で `UV_NO_SOURCES=1 mise run ci` が通ることを確認した
  （559 passed / 9 skipped、coverage 90%）

## 2026-09-14: watch modeの公開APIと外部stop_event注入

- `run_watch`を`_operations/`から`_helpers/`へ移し、`kiari.cli.watch`の公開APIとして
  exportした。Spirits GardenのBrainが私有パスへ直接依存していた状態を解消する
  （2026-08-10のschedule modeと同じ形）
- `run_watch`へ外部`stop_event`注入を追加した。SIGINTと同じイベントを共有するため、
  外部停止でもqueue済みのeventを処理してから終了する
- テストは公開面からのimportへ切り替え、外部stop_eventでの停止テストを追加した

## 2026-09-01: タスク管理を `tasks/` へ移行

- `NEXT_TASK.md` と `MEMO.md` を廃止し、1 タスク 1 ファイルの `tasks/` へ置き換えた
  （spirits-garden / dqxtool と同じ構成）
- 残っていた 3 件を `tasks/kiapi-web-search-empty-result.md`、
  `tasks/timezone-rename-release-gate.md`、`tasks/config-merge-output-command.md` へ移した
- `AGENTS.md` に「タスク管理の使い分け」と、ポインタだけを置く「タスク一覧」を追加した
- `docs/playbooks/kiarina-python-docs-sync.md` の引き継ぎ先を `tasks/` へ更新した

## 2026-08-30: 技術ドキュメントを英語へ統一

- ルートと package の README、`ARCHITECTURE.md`、`docs/` 以下の技術文書を英語の正典へ統一した
- 存在しない `README.ja.md` へのリンクと sdist 設定を削除し、release 手順を
  `docs/runbooks/release.md` へ移動した
- `docs/concepts/kiarina-python/` は複数文書をまとめる主題別ディレクトリとして維持した
- ローカル Markdown リンク、英語化対象の日本語残存、sdist 内容を確認し、package build が成功した

## 2026-08-30: timezone の設定名を統一

- `RunOptions.time_zone`、profile の `time_zone` key、CLI の `--time-zone` を、それぞれ
  `timezone`、`timezone`、`--timezone` へ破壊的に変更した
- kiarina-python の `RunContext.timezone` / `RunContextSettings.timezone` への変更に追従し、
  schedule、status、chat/tool log まで同じ名称へ統一した

## 2026-08-30: kiari の user directory を `~/.kiari` 配下へ統一

- platformdirs / XDG の OS 別既定値を使わず、config、data、cache をそれぞれ
  `~/.kiari/config`、`~/.kiari/data`、`~/.kiari/cache` へ固定した
- 通常 CLI、FastAPI worker、Streamlit worker が同じ初期化処理を使うようにした

## 2026-08-27: Slack OAuth server のログから接続先設定を除外

- CodeQL が検出した clear-text logging 2 件を受け、環境から設定可能な Slack OAuth server の
  host / port を起動前後のログへ含めないようにした
- 任意の listen address で実際に server lifecycle を通し、設定値がログへ残らないことをテストした

## 2026-08-27: 定期依存・セキュリティ巡回

- Dependency graph が Pillow 12.3.0 と kiarina 2.27.0 を取り込み、保留していた Pillow の
  Dependabot アラート 18 件がすべて自動的に fixed になったことを確認した
- lockfile の通常互換更新と kiarina-python git HEAD の再固定を行い、直接依存を制約内の
  最新安定版へ揃えた
- GitHub Actions の mise-action と mise runtime を更新し、通常 CI の `GITHUB_TOKEN` を
  `contents: read` に制限した

## 2026-08-21: kiarina 2.25.0 追従と v0.2.0 リリース

- kiarina-lib-firebase の TokenStore / token_manager_registry 化に合わせ、RTDB watcher の
  `FileTokenCache` と `token_data_file_path` を削除し、ID token を registry から取得する形へ移した
  （トークンファイルのパスは `KIARINA_LIB_FIREBASE_TOKEN_DATA_FILE_PATH` へ移動）
- 依存を全面更新し、Pillow 12.3.0 で残っていた Dependabot アラート（Pillow のみ 18 件）を解消した。
  直接依存はすべて PyPI 最新に一致し、mcp 2.0 / openai 3 / redis 8 などの新メジャーは
  kiarina・LangChain 側の制約で据え置き
- lint・mypy、テスト 544 件、package build が成功することを確認した

## 2026-08-10: Dependabot 更新とセキュリティ修正

- Dependabot PR 10 件を取り込み、GitPython 3.1.58、pypdf 6.15.0、cryptography 50.0.0、
  LangChain 1.3.9、GitHub Actions などへ更新した
- 拡張した依存範囲を lockfile に反映し、mypy 2.3.0、puremagic 2.2.0、Rich 15.0.0 で
  lint・通常テスト 539 件・package build が成功することを確認した
- Pillow 12.3.0 は kiarina-agi-data-builder 2.19.0 の `pillow<12` 制約と競合するため、
  上流制約の更新後に対応する残タスクとした

## 2026-08-10: schedule modeの公開APIと外部stop_event注入

- `run_schedule`を`_operations/`から`_helpers/`へ移し、`kiari.cli.schedule`の公開APIとして
  exportした。外部runtime（Spirits GardenのBody常駐化）が私有パスへ直接依存していた状態を解消する
- `run_schedule`と`graceful_shutdown`へ外部`stop_event`注入を追加した。SIGINTと同じイベントを
  共有するため、外部停止でも実行中のrequestは完了してからloopを抜ける
- テストは公開面からのimportへ切り替え、外部stop_eventでの停止テストを追加した

## 2026-07-29: Pub/Subの処理成功後ACKを追加

- watch処理の成功後に`WatchEvent.acknowledge()`、失敗・キャンセル・queue timeout時に
  `WatchEvent.release()`を呼ぶライフサイクルを追加した
- Pub/Sub watcherは受信直後のACKを廃止し、処理中のack deadlineを延長したうえで、成功時ACKまたは
  失敗時の即時再配信を行うようにした

## 2026-07-27 依存パッケージを更新

- `make upgrade` で依存を更新し、kiarina 2.19.0、Ruff 0.16.0、FastAPI 0.140.0、
  Streamlit 1.60.0 などへ追従した
- kiarina 2.19.0 の capability-aware PDF / video analysis bundle、FileBundle manifest、
  OpenAI cost record の変更を確認し、kiarina-python concept 文書を同期した
- lint・mypy、通常テスト 540 件、package build が成功した

## 2026-07-26 テストアセットを外部配布へ移行

- テストで使う text / image / audio / PDF / video の5アセットを `kiarina/test-assets` の
  `kiari-assets-v1` から取得する構成へ移行した
- `make download-test-assets` と `mise run setup` でリポジトリ名に対応するアセットを
  `tests/assets/` へ展開し、取得失敗を明示的なセットアップ失敗として扱うようにした
- GitHub Actions の通常CIとPyPIリリース検証でも、テスト実行前にアセットを取得するようにした
- リポジトリ管理下に残っていたテスト用メディアを削除した

## 2026-07-26 静的解析設定を kiarina-python と同期

- Ruff の検査対象を pycodestyle、Pyflakes、isort、flake8-bugbear、flake8-comprehensions、pyupgrade、Ruff 固有ルールへ拡張した
- mypy を strict mode にし、`kiari/` 本体の既存コードを strict 検査へ適合させた
- lint 実行時の暗黙 auto-fix を廃止し、書き換えを `mise run format` に限定した
- 型エイリアスを Python 3.12 の `type` 文へ統一し、非同期 task と外部ライブラリ境界の型を明示した
- `kiarina[all]` を 2.18.0 へ更新し、runtime-checkable Protocol を受け取れる
  `ComponentRegistry` に合わせて registry の `type-abstract` 抑制を削除した

## 2026-07-25 Chrome Bridge SDK 0.4 対応

- `chrome-bridge-sdk` / server の依存を 0.4 系へ更新し、browser-native dialog を支配的な PageState として表示するようにした
- `dialog_respond` action を追加し、dialog snapshot の厳密な ref を使った accept / dismiss と prompt text の応答を利用可能にした
- dialog 応答後の document snapshot に付随する recording / download metadata を tool 出力へ保持した
- 実 SDK・実 extension integration test に confirm dialog の観測と応答を追加した

## 2026-07-24 Streamlit 実行モードのリファクタ移植

- `kiari/streamlit` を独立した Streamlit project、`kiari/cli/streamlit` を server 起動 interface として実装した
- CLI で検証済みの Profile 名と RunOptions を version 付き・permission `0600` の startup payload で child process へ渡す境界を追加した
- browser-session / OIDC の差し替え可能な認証、所有者付きでグローバルに一意な agent ID の作成・選択・削除を追加した
- GUI console、Event streaming、添付、ASR/TTS、履歴操作、session-local RunOptions 更新、agent 単位の排他実行を現行 kiarina agent API 上へ移植した

## 2026-07-24 FastAPI 実行モードのリファクタ移植

- `kiari/fastapi` を独立した ASGI project、`kiari/cli/fastapi` を server 起動 interface として実装した
- CLI で検証済みの Profile 名と RunOptions を version 付き・permission `0600` の一時 JSON payload に固定し、reload / 複数 worker へ同じ値を引き渡す境界を追加した
- health endpoint、NDJSON Event stream、request 単位の実行設定・serialized Event・run kwargs、差し替え可能な FastAPIHandler / Authenticator を現行 kiarina agent API 上へ移植した
- none / Bearer 認証、streaming error Event、History 保存、cost flush、worker lifespan の runtime 初期化と finalizer を追加した

## 2026-07-24 kiarina-agi-data のモデル関係を文書化

- `History → Event → Message → Content → FileInfo` の所有関係と、各型の責務を整理した
- Event stream、tool call loop、History 永続化、FileInfo pool の hydrate / dehydrate を開発ガイドへ集約した

## 2026-07-24 FileInfo と data-builder の開発ガイド整備

- `FileInfo`、ファイル I/O、builder の package 境界と、kiari の attachment から agent pre-run、provider 変換までの処理順を文書化した
- `pinned`、`inline`、`metadata_only`、`content_only`、`no_merge`、`group`、`unique_key`、`keep_from_end` の作用範囲と相互作用を整理した

## 2026-07-24 Chrome Bridge SDK ベースの chrome tool

- `chrome-bridge-sdk` 0.3 系を導入し、単一の `chrome` tool から browser instance、tab、accessibility snapshot、strict ref 操作、navigation、wait、upload/download、screenshot、console log、video recording の全23操作を利用可能にした
- 各 action が独立した exclusive session を取得・解放し、SDK エラーの `code`、`retryable`、`outcome_unknown` を tool error に保持するようにした
- screenshot は画像 attachment、snapshot は accessibility tree、その他の typed SDK result は用途別テキストまたは snake_case JSON として返すようにした
- 未使用だった Playwright/CDP ベースの Chrome 起動・process kill と Chrome finalizer を削除し、ユーザーの Chrome と SDK managed server を kiari が終了しない所有権へ変更した
- mock ベースの Chrome tool テストを、実 SDK・実 extension・専用 loopback fixture を通す `costly` integration test へ置き換え、`make chrome_test` で明示実行できるようにした
- Chrome tool と Chrome Bridge の責務境界、session/target/ref、error、ownership、実環境テスト、SDK 更新手順を concept 文書へ集約した

## 2026-07-19 依存整理と kiarina[all] への移行

- pyproject.toml の dependencies を 82 → 34 個に削減。全 import 実測(kiari/tests の直接 import + kiarina-python 側の未宣言遅延 import + 設定ファイルの文字列指定)に基づき、完全未使用のものを削除
- kiarina を 2.14.0 → 2.16.0 に upgrade し、`kiarina[all]` に切り替え。kiarina が遅延 import する SDK 群(openai / google-genai / onnxruntime / langchain-anthropic 等 / pypdf)の直接宣言は extras に委譲
- 例外として残したもの: `puremagic`(kiarina-utils-file 2.16 時点でも未宣言の遅延 import)、`audioop-lts`(kiari 直接利用の pydub が Python 3.13 で必要)
- fastapi / uvicorn / streamlit は未実装 CLI スタブ用に維持。streamlit-aggrid は削除
- docs sync playbook 実施済み(overview.md の Documented Versions を 2.16 系に更新。2.15/2.16 の変更は文書本文に影響なし)
- どこからも参照されていなかった tests/data/python/mcp_server_math.py を削除(依存 `mcp` は langchain-mcp-adapters 削除で消えた)
# 2026-08-12 HistoryRepositoryのGCS / Firebase Storage境界を分離

- GCS HistoryRepositoryをAssetRepository経由からGoogle Cloud Storage clientの直接利用へ変更し、
  agentのdata / cache asset権限からHistory制御状態を分離した
- Firebase ID tokenと更新可能なtoken providerに対応するFirebase Storage HistoryRepositoryを
  `impl/history_repository_impl/firebase_storage/`へ追加した
- GCS / Firebase StorageともRunContextからprovider固有のobject nameを解決し、History JSONを
  round-tripするcontract testを追加した
