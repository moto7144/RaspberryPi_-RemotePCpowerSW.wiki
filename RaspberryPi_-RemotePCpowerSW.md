Welcome to the RaspberryPi_-RemotePCpowerSW wiki!
Sorry this wikipage is japanese only.

ラズパイで遠隔でPCの電源をONしたい！！
Raspberry PiのGPIOを直付でやろう！
これは通電がばらついていきなり電源ボタン押下状態になるのでノーグッド
ほかにもトランジスタによるものなんかもあったんですが割と制御しにくい（能力不足）なので駄目！
行き着いた先がリレーモジュールによるスイッチングです。
電源投入後もプルダウン（IN）になってるGPIO24を利用しています。さもないとRaspberry Piが不意の再機動や電源投入直後に通電してまいます。
ググってもSODIAL(R) リレーモジュール
https://www.amazon.co.jp/gp/product/B00L11KL10
しかでてこなかったのでポチッと買ったのですが、待てど暮せどものが届かないので
我が秋月電商さんのリレーモジュールでたいおうしました
による
詳しくは
のちのち説明します。