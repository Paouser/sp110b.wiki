<h1>CentOS 6</h1>
<h2>基本語法</h2>

```
1. quota：顯示並限制帳號的磁碟用量

 a. quota：顯示自己的磁碟用量

 b. quota [-u] ghoseliang：顯示ghoseliang的磁碟用量

 c. quota -g：顯示群組的磁碟用量

 d. quota -l：只顯示本地端的檔案系統，不顯示網路連線的檔案系統(NFS)

 e. quota -s：顯示使用者的磁碟用量限制、已使用的空間、與inodes

 f. quota -v：顯示有設定磁碟容量限制的檔案系統
```
```
2. quotacheck：檢查帳號磁碟空間的限制

 a. quotacheck -a：檢查所有列在『/etc/fstab』中的檔案系統(不包含NFS)

 b. quotacheck -b：在寫入新資料前，強迫備份

 c. quotacheck -f：強迫檢查，並將容量記錄檔寫入

 d. quotacheck -v：列出顯示結果，預設是安靜模式
```
```
3. quotaoff：關閉帳號磁碟空間的限制

 a. quotaoff -a：將所有檔案系統的配額限制關閉

4. quotaon：開啟帳號磁碟空間的限制

 a. quotaon -a：將所有檔案系統的配額限制開啟
```
```
5. reboot：重新開機

 a. reboot：重新開機

 b. reboot -d：不寫入wtmp的記錄中

 c. reboot -f：強迫重新開機，不呼叫shutdown

 d. reboot -i：在重新開機前，先關閉所有網路介面

 e. reboot -n(or sync)：在重新開機前，先將記憶體中的資料回存硬碟
```
```
6. rm：刪除檔案或目錄

 a. rm -d 目錄：直接刪除目錄，而不刪除目錄下的檔案，這會造成其內檔案失去連結，並可能需透過『fsck』方能

     修復。

 b. rm -f 檔案或目錄：強制刪除

 c. rm -i 檔案或目錄：刪除前會先詢問使用者

 d. rm -r 檔案或目錄：將檔案或目錄底下的所有檔案與子目錄一起刪除

7. rmmod：移除載入的模組

 a. rmmod -w 模組名稱：等待該模組停止使用再移除
```
<a href="https://dotblogs.com.tw/ghoseliang/2013/02/22/91671" target="_blank">以上指令參考至此網站</a>