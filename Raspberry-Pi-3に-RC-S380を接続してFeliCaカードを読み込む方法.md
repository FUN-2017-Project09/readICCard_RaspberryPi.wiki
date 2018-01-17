前提：raspbian・Python2が入っている.apt-getが最新バージョン.
1. lsusbでカードリーダーが認識されているかチェックする(下参照)
1. Desktopとかにmkdirでディレクトリを作り,そのディレクトリに移動する.
1. Pythonモジュールをインストール.
1. bzrをインストール.
1. nfcpyをインストール.
1. 動作チェック(tagtool.py showだと1度,showを-lに変えると連続で読み取る)
   
インストールに必要な入力
```
mkdir hoge
cd hoge
sudo apt-get -y install python-pip python-usb
sudo pip install libusb1 pyserial
sudo apt-get install bzr
bzr branch lp:bfcpy trunk
sudo python trunk/examples/tagtool.py
```

lsusb
```
$ lsusb
Bus 001 Device 005: ID 054c:06c3 Sony Corp.
```
Sony Corp.があればOK

参考サイト  
http://coro.hatenadiary.jp/entry/2015/12/23/233434
http://www.neko.ne.jp/~freewing/raspberry_pi/raspberry_pi_3_felica_nfc_rc_s380/