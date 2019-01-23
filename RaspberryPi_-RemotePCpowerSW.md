Welcome to the RaspberryPi_-RemotePCpowerSW wiki!
Sorry this wikipage is japanese only.

ラズパイで遠隔でPCの電源をONしたい！！<BR>
Raspberry PiのGPIOを直付でやろう！<BR>
これは通電がばらついていきなり電源ボタン押下状態になるのでノーグッド<BR>
ほかにもトランジスタによるものなんかもあったんですが割と制御しにくい（能力不足）なので駄目！<BR>
行き着いた先がリレーモジュールによるスイッチングです。<BR>
電源投入後もプルダウン（IN）になってるGPIO24を利用しています。さもないとRaspberry Piが不意の再機動や電源投入直後に通電してまいます。<BR>
ググってもSODIAL(R) リレーモジュール<BR>
https://www.amazon.co.jp/gp/product/B00L11KL10<BR>
しかでてこなかったのでポチッと買ったのですが、待てど暮せどものが届かないので
我が秋月電商さんのリレーモジュールで対応しました<BR>
<BR>
詳しくは<BR>
まず用意するもの<BR>
１：Raspberry Pi（イーサネットでもWIFIでもいいのでTCPIPで通信できる何かのシリーズ）<BR>
　　私はRaspberry Pi2B+でやってます、<BR>
　　お買い求めは秋月にもありますし、ネットの国内通販でも買えます。スイッチサイエンスとか？<BR>
２：適当な長さのオスメスジャンパー線（ブレッドボードで使うあの配線です。PCの中に成果物を入れる場合は短くても10センチ程度でもいいいです。外に置きたい場合はそれなりに長めのをどうぞ！<BR>
３；リレーモジュールAE-RELAY953B-5V<BR>
　　http://akizukidenshi.com/catalog/g/gK-11245/<BR>
　　５Vで十分ですというか１２Vはでかすぎます。よくあるSODIALとは配線が違いますがそのへんの合わせは後ほど