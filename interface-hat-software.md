# ソフトウェア
センサ用4chインターフェース基板のソフトウェアに関する情報です。
## 1. I2C 通信の有効化
本製品の I2C通信は、Fast-mode (最大400kHz) まで対応しています。  
/boot/firmware/config.txt に追記して I2C 通信の有効化とクロックの設定を行います。
```
# Uncomment some or all of these to enable the optional hardware interfaces
dtparam=i2c_arm=on,i2c_arm_baudrate=400000
```


## 2. ドライバのロード
/boot/firmware/config.txt に追記して Device Tree Overlay を有効にします。
```
[all]
dtoverlay=i2c-mux,pca9545,addr=<マルチプレクサの I2C アドレス>
dtoverlay=pca953x,pca9574,addr=<GPIO エキスパンダの I2C アドレス>
```

再起動等を行って Device Tree Blob をロードします。
```
sudo shutdown -r now
```

