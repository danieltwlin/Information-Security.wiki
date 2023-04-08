* [NAT](https://github.com/danieltwlin/Information-Security/wiki/NAT)
* [Find Port](https://www.adminsub.net/tcp-udp-port-finder/80)
```
8884 : 串流 media
```
* [Net](https://github.com/danieltwlin/Information-Security/wiki/net)
* [UDP協議穿透内網]()

```
舉例來說： Grace:5438
代表有個電腦名稱叫做Grace的經由5438這個連接埠連上你
的電腦，由於不認識此人，故認定他是駭客。

接著再把這個秘密客的ip找出來：

繼續鍵入「netstat -n」，此時Foreign Address下方出現的
就是ip位置了。

舉例來說： 140.112.2.100:5438
瞧！那個從5438連進來的傢伙，IP位置就是140.112.2.100
(這是台大椰林風情BBS的位置啦，借用來說明一下..^^)，
現在把這個IP位置給記下來。

接著我們來查一下這人到底是誰？
進入台灣網路資訊中心的網頁
```
https://www.twnic.tw/whois_n.php
```
輸入剛剛那個ip查詢一下，相關資料就出來了！

正常應該是微軟，或是網路中心的服務商

```



```
在鍵盤按CTRL+C，輸入命令 netstat -an ，看看有沒有對應自己電腦主機的IP，
如果有連接在自己電腦上的IP，那麼說明你的電腦可能已被監控。
```

* 如何解決電腦被監控的問題
```
如果已經確定自己的電腦被監控了，那應該怎樣去解決這個問題呢？
1 打開“開始”功能表中的“執行”程式，然後輸入 services.msc 命令，按“確定”，就能打開系統服務編輯器。
2 進入系統系統服務編輯器視窗後，拖動右側捲軸，找到 “Remote Desktop Configuration”，找到後按兩下，打開內容視窗。
3進入內容視窗後，在“一般”下，把啟動類型設定為“停用”，然後按“套用”，遠端服務協助就被禁用了，這樣一來就能防止他人進行電腦監控行為。
```

### 檢查不尋常連線  [#](https://www.ltsplus.com/linux/netstat-check-connections)
netstat 是一個十分好用的網絡管理工具，而其中一個用途是查看不尋常連線，
例如當一個 IP 發送大量連線到伺服器，那麼伺服器很大機會是否遭受 DoS 或 DDoS 攻擊。

以下是一些實用的 netstat 語法，可以檢查主機的連線數量：

* 顯示主機上所有已建立的連線:
```
netstat -na
```

* 顯示所有 port 80 的連線，並把結果排序:
```
netstat -an | grep :80 | sort

netstat -an | findstr 80 | sort
```

* 列出主機上有多少個 SYNC_REC，一般上這個數字應該相當低:
```
netstat -n -p|grep SYN_REC | wc -l

```