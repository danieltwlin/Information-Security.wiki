[網路通訊](https://www.stockfeel.com.tw/category/allpost/internet-communication/)

## NAT 伺服器是什麼？如何運用？

 
網路[ 位址 ](https://www.stockfeel.com.tw/isearch/?query=%E4%BD%8D%E5%9D%80&utm_source=article_keyword&from_post_id=80635)轉譯（Network Address Translation, [NAT ](https://www.stockfeel.com.tw/isearch/?query=NAT&utm_source=article_keyword&from_post_id=80635)）可以改變[ 封包 ](https://www.stockfeel.com.tw/isearch/?query=%E5%B0%81%E5%8C%85&utm_source=article_keyword&from_post_id=80635)的傳送端 IP 位址與接收端 IP 位址，減少真實 IP 的使用量，也可以將私有 IP（內部 IP）改變成真實 IP（外部 IP）再傳送到網際網路，只需要向網際網路服務供應商，例如：中華電信（2412-TW）申請一個真實 IP，就可以將公司內部所有的電腦連接到網際網路了，因此 NAT [伺服器 ](https://www.stockfeel.com.tw/isearch/?query=%E4%BC%BA%E6%9C%8D%E5%99%A8&utm_source=article_keyword&from_post_id=80635)是最重要的[ 防火牆 ](https://www.stockfeel.com.tw/isearch/?query=%E9%98%B2%E7%81%AB%E7%89%86&utm_source=article_keyword&from_post_id=80635)成員，也是一種「封包過濾器（Packet filter）」。

NAT 伺服器的原理
NAT 伺服器的連接方式如＜圖一＞所示，一端連接私有網路（內部網路），由企業內部網管人員自行設定私有 IP，可以自由設定但是不可以重覆，不需要支付費用，而且可以減少真實 IP 的使用量；一端連接外部網路（網際網路），由企業向網際網路服務供應商（例如：中華電信）申請真實 IP，必須支付費用。

假設台大電機系的網管人員將網路切割為內部與外部，內部網路的網址設定為 192.168.1.1、192.168.1.2、192.168.1.3；而外部網路的網址為 140.112.66.88，則 NAT 伺服器的功能就是更改封包表頭的傳送端 IP 位址與接收端 IP 位址。

➤傳送封包：假設私有網路（內部網路）的電腦 A 要傳送封包到網際網路（外部網路），所以將封包表頭內的傳送端 IP 位址設定為 192.168.1.1，如＜圖一（a）＞所示。

➤轉送封包：NAT 伺服器將封包表頭的傳送端 IP 位址改成 140.112.66.88 再傳送到網際網路（外部網路），並且記錄這個封包來自電腦 A，如＜圖一（b）＞所示。

➤接收封包：網際網路（外部網路）要傳送封包到電腦 A，但是封包表頭的接收端 IP 位址設定為 140.112.66.88，因此先由 NAT 伺服器接收進來，如＜圖一（c）＞所示。

➤轉送封包：NAT 伺服器將封包表頭的接收端 IP 位址改成 192.168.1.1 再傳送到私有網路（內部網路）的電腦 A，如＜圖一（d）＞所示。

![](https://github.com/danieltwlin/Information-Security/blob/main/net/NAT.jpg?raw=true)