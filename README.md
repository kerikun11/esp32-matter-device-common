# esp32-matter-device-common

ESP32 Matterデバイス向けの、アプリケーションに依存しない共通ESP-IDFコンポーネント。
ESP-IDF上のコンポーネント名は `device_common`。

単体でファームウェアをビルドするプロジェクトではない。
利用側のリポジトリで `firmware/components/device_common/` にGit submoduleとして組み込み、
デバイス固有のアプリケーションから利用する。現在は
[esp32-matter-light](https://github.com/kerikun11/esp32-matter-light) と
[esp32-matter-turntable](https://github.com/kerikun11/esp32-matter-turntable) が利用する。

## 提供する機能

- ボタンとRGB LEDのドライバ
- NVSを使った設定保存、ログ・ロック・ランタイム関連の共通機能
- ネットワーク状態の監視とMatter共通サービス
- HTTPヘルパー、Web資産配信、OTAサービス
- 複数デバイスで共有するWebのCSS・JavaScriptと、Web資産を結合・最小化・gzip圧縮するCMake関数
- Python標準ライブラリで動作するOTA CLI（情報取得・ファームウェア更新）

## ディレクトリ構成

| パス                     | 内容                                              |
| ------------------------ | ------------------------------------------------- |
| `CMakeLists.txt`         | ESP-IDFコンポーネントの登録と依存関係             |
| `idf_component.yml`      | ESP-IDFコンポーネントマネージャーの依存パッケージ |
| `include/device_common/` | ファームウェアから利用する公開ヘッダ              |
| `src/`                   | コンポーネントの実装                              |
| `web/`                   | デバイスのWeb UIで共有するCSS・JavaScript         |
| `cmake/`                 | Web資産の生成など、ESP-IDFプロジェクト用関数      |
| `tools/ota/`             | OTA CLIと使い方                                   |
| `tools/web/`             | Web資産の生成ツール                               |
| `tests/`                 | ESP-IDFを使わずに実行できるホストテスト           |

## デバイスファームウェアからの利用

利用側リポジトリのルートでsubmoduleを初期化する。

```sh
git submodule update --init --recursive
```

デバイスファームウェアの `main/CMakeLists.txt` で `device_common` を依存関係に追加する。
公開ヘッダは次のようにincludeする。

```cmake
idf_component_register(
  SRCS "app_main.cpp"
  INCLUDE_DIRS "."
  PRIV_REQUIRES device_common
)
```

```cpp
#include "device_common/network/network_health.h"
```

デバイスのWeb UIで共有CSS・JavaScriptを使う場合は、
ファームウェアの `main/CMakeLists.txt` からWeb資産を登録する。
HTMLでは `@common/` を使い、このリポジトリの `web/` 内のファイルを参照する。

```cmake
include("${CMAKE_CURRENT_LIST_DIR}/../components/device_common/cmake/web_assets.cmake")
device_common_web_assets(${COMPONENT_LIB} "${CMAKE_CURRENT_LIST_DIR}/../web/index.html")
```

このコンポーネントはデバイス固有の `main/` や設定に依存しない。
デバイス固有の処理は利用側リポジトリに置く。共通コンポーネントから固有コードを参照しない。

## テスト

このリポジトリのルートで実行する。

```sh
python -m unittest discover -s tests -v
```

ESP-IDFファームウェアは、利用側のリポジトリでビルドする。

## 共通コンポーネントの更新

このリポジトリで変更・テストしてcommit・pushする。
その後、各デバイスのリポジトリでsubmoduleの参照commitを更新し、利用側でもcommitする。

```sh
git submodule update --remote firmware/components/device_common
git add firmware/components/device_common
```

ライセンスは [LICENSE.md](LICENSE.md) を参照。既存ファイルの著作権表示を維持する。
