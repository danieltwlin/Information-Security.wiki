
HomeLinuxnetstat 檢查不尋常連線
netstat 檢查不尋常連線 Sam Tang  06 January 2015  Linux  No Comments

 
netstat 是一個十分好用的網絡管理工具，而其中一個用途是查看不尋常連線，例如當一個 IP 發送大量連線到伺服器，那麼伺服器很大機會是否遭受 DoS 或 DDoS 攻擊。

以下是一些實用的 netstat 語法，可以檢查主機的連線數量：

顯示主機上所有已建立的連線:

# netstat -na
1
# netstat -na
顯示所有 port 80 的連線，並把結果排序:

# netstat -an | grep :80 | sort
1
# netstat -an | grep :80 | sort
列出主機上有多少個 SYNC_REC，一般上這個數字應該相當低:

# netstat -n -p|grep SYN_REC | wc -l
1
# netstat -n -p|grep SYN_REC | wc -l