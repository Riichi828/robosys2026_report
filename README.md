## プログラムについて

標準入力から受け取った角度の数値データについて、度数法（degree）と弧度法（radian）の相互変換を行うコマンド群です。

- `rad` : 度（deg）をラジアン（rad）に変換して出力する。
- `deg` : ラジアン（rad）を度（deg）に変換して出力する。

## 準備

下記のコードを順番に実行してください。

```bash
$ git clone [https://github.com/Riichi828/robosys2026_report.git](https://github.com/Riichi828/robosys2026_report.git)
$ cd robosys2026_report
$ chmod +x deg rad test.bash
```

## 使用方法

- 例1

度(deg)へ変換したい場合

```bash
$ echo 3.141592653589793 | ./deg
180.0
```

- 例2

ラジアン(rad)へ変換したい場合

```bash
$ echo 180 | ./rad
3.141592653589793
```

## 必要なソフトウェア
- Python
  - 3.10 〜 3.12

## テスト環境
- Ubuntu 24.04.1 LTS

## ライセンス
- このソフトウェアパッケージは、3条項BSDライセンスの下、再頒布および使用が許可されます。
- © 2026 Riichi Yamada
