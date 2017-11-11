Welcome to the MagicHand wiki!
Welcome to the MagicHand wiki!




# 各モジュール

* トラックボールドライバ
* トラックボールからキャンバスへの書き込み
* パターン認識へ向かうキャンバスの待ち行列
* パターン認識
* 数式化
* 数値計算
* 結果出力
* デバイス製作




# フォルダの役割について:
* Source 

    プログラムコードが入れられます

* Source/MagicHand/Lib

    本デバイスで使用されるライブラリが入れられます. 
    __必ず, 最新版のライブラリを入れてください.__

* Source/LibTest

    ライブラリのテストコードが入れられます
    ライブラリの動作確認用です.
    最新のライブラリ状態にする必要はありません.

* Souce/MagicHand

    本デバイスのメインコードが入れられます.

# [GUGEN2017](https://gugen.jp/)
* **応募締め切りは11/24(金)** 目指せ賞！！


# メモリの使用状況

## RAM

全メモリ 8k

使用中

* OS: 4 kbyte
* Sketcher: 32 x 4 = 128 byte
* CanvasQueue: 8 x 10 = 80 byte
* StrokeDiscriminator: 15 x 15 x 4 + 36 x 4 = 1044 byte

# タスク一覧

* TrackBallRightRotationTask
* TrackBallLeftRotationTask
* TrackBallUpRotationTask
* TrackBallDownRotationTask

* SketchCanvasFromTrackBallTask
* DiscriminatorTask
* CaluculateAndOutputTask

# セマフォ一覧

* tracBallLeftRotationSem
* trackBallRigthRotationSem
* trackBallUpRotationSem
* trackBallDownRotationSem

* canvasQueueSem
* strokeQueueSem
    
