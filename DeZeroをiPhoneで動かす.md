DeZeroは、すべてのコードがPythonで実装されています。そのため、DeZeroをスマートフォン上でも（スマートフォンのCPUを使って）動かすこともできます。
ここでは、iPhone（もしくはiPad）でDeZeroを動かす方法を説明します。

### Pythonista

iPhoneのアプリに、[Pythonista](https://apps.apple.com/jp/app/pythonista-3/id1085978097)があります。このPythonistaというアプリを使うと、iPhoone上でPythonを動かすことができます。

なお、Pythonistaで`pip`コマンドを使うには、`Stash` をインストールする必要があります。詳しくは、下記を参考にしてください。

参考：https://qiita.com/maboy/items/cef5dee13d5b2e9ac843

### DeZeroのインストール

Pythonista で`Stash`をインストールしたら、次のコマンドでDeZeroをインストールします。

```
pip install dezero
```

これで、iPhone上で——iPhoneのCPUを使って——DeZeroを実行することができます。

下の画像は、本書の[steps/step24.py](https://github.com/oreilly-japan/deep-learning-from-scratch-3/blob/master/steps/step24.py)を実行した様子です。正しく実行できていることが確認できます。

![Pythonista](https://raw.githubusercontent.com/oreilly-japan/deep-learning-from-scratch-3/images/pythonista_wiki.png)





