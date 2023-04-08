```
在鍵盤按CTRL+C，輸入命令 netstat -an ，看看有沒有對應自己電腦主機的IP，
如果有連接在自己電腦上的IP，那麼說明你的電腦可能已被監控。
```

* 如何解決電腦被監控的問題
```
如果已經確定自己的電腦被監控了，那應該怎樣去解決這個問題呢？
1 打開“開始”功能表中的“執行”程式，然後輸入 services.msc 命令，按“確定”，就能打開系統服務編輯器。

2020-2-26  鐘雅婷  資深軟體經理
 
27
摘要

大部分人都擁有自己的電腦，會用來工作、學習或者娛樂，那各位是否曾經想過自己的電腦可能已被監控了呢？如果電腦被監控了，所有在電腦上的操作都會被人發現，隱私也會因此遭到別人的侵犯。那麼，我們應該怎樣去發現自己的電腦是否已被監控了呢？如果發現真的被監控了，那應該怎樣去解決？


目錄

[一、電腦被監控的後果](https://www.reneelab.net/computer-is-monitored.html#_Toc17708685)

[二、如何檢測電腦是否被監控](https://www.reneelab.net/computer-is-monitored.html#_Toc17708686)

[三、如何解決電腦被監控的問題](https://www.reneelab.net/computer-is-monitored.html#_Toc17708687)

[四、使用Renee SecureSilo保護重要檔案資訊](https://www.reneelab.net/computer-is-monitored.html#_Toc17708688)

[五、總結](https://www.reneelab.net/computer-is-monitored.html#_Toc17708689)

一、電腦被監控的後果
如果電腦被遠端監控了，那麼在對方的電腦中，可以清楚地看到被監控者電腦桌面上的所有畫面，而且還能對其進行操作，查看檔案，監控者甚至可以進行影片監控，用戶攝像頭前的狀況會被看得一清二楚。
二、如何檢測電腦是否被監控
如果您已經好像被電腦監控了，那應該怎麼做才能檢測呢？下面將會有詳細的檢測過程能幫到您。
1打開“開始”功能表中的“執行”程式，然後輸入CMD命令，按“確定”，就能打開命令執行介面。
2在命令執行介面，先輸入ipconfig，然後回車，找到自己的電腦的IP地址。
3在鍵盤按CTRL+C，輸入命令netstat -an ，看看有沒有對應自己電腦主機的IP，如果有連接在自己電腦上的IP，那麼說明你的電腦可能已被監控。
三、如何解決電腦被監控的問題
如果已經確定自己的電腦被監控了，那應該怎樣去解決這個問題呢？

1打開“開始”功能表中的“執行”程式，然後輸入services.msc命令，按“確定”，就能打開系統服務編輯器。

2進入系統系統服務編輯器視窗後，拖動右側捲軸，找到“Remote Desktop Configuration”，找到後按兩下，打開內容視窗。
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