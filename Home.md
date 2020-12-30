# 定数

* PUZZLE_BURGER_COLOR_NONE: 無効なタイルと判定する色

## タイル種別 (ePuzzleBurgerTile)

組み合わせるタイルの種類。ds_grid `_grid` に格納される

|  定数名  | 値 | 説明  |
| ---- | ---- |---- |
|  None  |  0  |  なし  |
|  Red  |  1  |  赤タイル  |
|  Green  |  2  |  緑タイル  |
|  Blue  |  3  |  青タイル  |

## ライン種別 (ePuzzleBurgerLine)

タイルを接続したラインの定義。ds_grid `_grid_line` に格納される

|  定数名  | 値 | 説明  |
| ---- | ---- |---- |
|  None  |  0x00  |  なし  |
|  Horizontal  |  0x01  |  横方向へ接続する線  |
|  Vertical  |  0x02  |  縦方向に接続する線  |
|  Cross  |  0x04  |  十字IDの開始  |
|  CrossLeft  |  0x04  |  十字(左に接続)  |
|  CrossTop  |  0x08  |  十字(上に接続)  |
|  CrossRight  |  0x10  |  十字(右に接続)  |
|  GrossBottom  |  0x20  |  十字(下に接続)  |

## 答え種別 (ePuzzleBurgerAnswer)

接続したラインが正しいかどうかの情報。ds_grid `_grid_answer` に格納される

|  定数名  | 値 | 説明  |
| ---- | ---- |---- |
|  None  |  0  |  なし  |
|  Open  |  1  |  判定中  |
|  Incorrect  |  2  |  不正解  |
|  Correct  |  3  |  正解  |

## 方向 (ePuzzleBurgerDir)

方向定数

|  定数名  | 値 | 説明  |
| ---- | ---- |---- |
|  None  |  -1  |  なし  |
|  Left  |  0  |  左  |
|  Top  |  1  |  上  |
|  Right  |  2  |  右  |
|  Bottom  |  3  |  下  |
|  Max  |  4  |  最大  |

## タップ状態 (ePuzzleBurgerTapState)

スワイプ状態の管理。 `_tap` に格納される

|  定数名  | 値 | 説明  |
| ---- | ---- |---- |
|  None  |  0  |  操作なし  |
|  Tap  |  1  |  スワイプ中  |

## 状態 (ePuzzleBurgerState)

ゲームの状態。`_state` に格納される

|  定数名  | 値 | 説明  |
| ---- | ---- |---- |
|  Main  |  0  |  メインゲーム中  |
|  Completed  |  1  |  ゲームクリア  |
|  End  |  2  |  終了  |

## ユーザー定義イベント (ePuzzleBurgerUser)

|  定数名  | 値 | 説明  |
| ---- | ---- |---- |
|  CalculateCorrect  |  0  |  正解判定  |
|  Main  |  1  |  メインゲーム  |
|  Completed  |  2  |  ゲームクリア  |
|    |  3  |    |
|    |  4  |    |
|    |  5  |    |
|    |  6  |    |
|    |  6  |    |
|    |  7  |    |
|    |  8  |    |
|    |  9  |    |
|    |  10  |    |
|    |  11  |    |
|    |  12  |    |
|    |  13  |    |
|  Init  |  14  |  初期化  |
|  CreateQuestion  |  15  |  問題作成  |

# プロパティ

|  定数名  | 初期値 | 説明  |
| ---- | ---- |---- |
|  _ofs_x  |  256  |  ゲームエリアの左上座標(X)  |
|  _ofs_y  |  64  |  ゲームエリアの左上座標(Y)  |
|  _size  |  96  |  1つあたりのタイルのサイズ  |
|  _grid_w  | 10   |  フィールドの幅  |
|  _grid_h  | 6   |  フィールドの高さ  |
|  _color_red  |  c_red  |  赤タイルの色  |
|  _color_green  |  c_green  | 緑タイルの色   |
|  _color_blue  |  c_blue  |  青タイルの色  |
|  _color_select  |  c_yellow  |  ラインを引く場所を選択しているときの色  |
|  _color_correct  |  c_aqua  |  正解時のラインの色  |
|  _color_incorrect  |  c_red  |  不正解時のラインの色  |

# メンバ変数

* _stage: ステージ数
* _state: 状態 (ePuzzleBurgerState)
* _cnt: カウンタ
* _completed: ゲームクリアしたかどうか
* グリッド
  * _grid: タイル
  * _grid_line: タイル接続情報
  * _grid_answer: 正解判定情報
  * _line_list: 接続先選択中 (`ePuzzleBurgerTapState.Tap`) のライン情報
* _tap: タップ状態 (ePuzzleBurgerTapState)
* _start_idx_x: 接続開始座標(X)
* _start_idx_y: 接続開始座標(Y)

# メンバ関数

* _get_tile_type(i, j): 座標指定でタイル情報を取得
* _get_tile_color(i, j): 座標指定でタイルの色を取得
* _to_dir(dx, dy): XYから向き(ePuzzleBurgerDir)を取得