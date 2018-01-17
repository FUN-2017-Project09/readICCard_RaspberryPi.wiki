前提：GitHubのアカウントを持っている
1. hogeディレクトリに移動する.
1. GitHubからリポジトリをクローンしてくる(必要ならばGitHubのアカウント名とパスワードを入力)
1. nfcpy-suica-sampleディレクトリ内のStationCode.csvをhoge/trunk/examplesの下に移動させる.（mvでなくcpでも良い）
1. history.pyというファイルを作成し,以下Referenceサイト内の「ブロックをパースする」項目下のコードを写す.
1. 実行する
(持っていない場合はzipを解凍できるソフトを導入し、GitHubからダウンロードしたzipを解凍すること)

```
cd hogehoge
git clone https://github.com/m2wasabi/nfcpy-suica-sample.git
mv nfcpy-suica-sample/ StationCode.csv /Desktop/hoge/trunk/examples
sudo python trunk/examples/history.py
```

参考サイト   
http://raspberry.mcoapps.com/archives/128