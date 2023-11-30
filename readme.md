# TsumTsum/ツムツム 破解

主要是記錄怎麼改Tsum改金幣與Tsum經驗值

全部的脫殼IPA都放[在這](https://github.com/liaojack8/TsumTsum-Crack/releases/tag/Ori-IPA-Files)

每次官方版更, 修改後用新Tag發布

---

## 第一步:IPA脫殼 (首要之務)

首先, 手機越獄是必須

### Frida脫殼法

* 軟體源: `https://build.frida.re`
* 安裝Frida
* 確認SSH連線(root)
* 使用Frida脫殼, https://github.com/AloneMonkey/frida-ios-dump
* 1. 改dump.py的SSH連線內容, 一般只改IP
* 1. 1 手機一定要接上USB線
* 2. 脫殼拿ipa`python3 dump.py com.linecorp.LGTMTMG -o TsumTsum.ipa`或日版`python3 dump.py com.linecorp.LGTMTM -o ツムツム.ipa`

### 用bfdecryptor脫殼

裝好bfdecryptor後, 到設定把開關打開, 就會自動脫殼

Dumped IPA路徑在應用程式的資料夾下, 同時裝有Filza的情況下會比較好操作, 可以直接LanDrop出來

![](screenshot/IMG_0065Merge.jpg)

### 使用DumpBinaryFiles脫殼

裝好插件之後直接就能透過選單進行Dump

<!-- ![](screenshot/IMG_0064.png) -->
<img src="screenshot/IMG_0064.png" width = "40%" height = "40%">

不過他只Dump二進制文件出來, 並非整個IPA

拿出dumped ipa後, 取得`TsumTsum.app/payload/TsumTsum`, 這是主要的修改目標

## 第二步:數值修改

### 原理: ARM64組合語言

```
節錄自 https://www.jianshu.com/p/b9301d02a125
算术运算指令
7、ADD指令（相加）
  格式：ADD{条件}{S} 目的寄存器，操作数1，操作数2
  解释：ADD指令用于把两个操作数相加，并将结果存放到目的寄存器中。
      操作数1应是一个寄存器，操作数2可以是一个寄存器，被移位的寄存器，或一个立即数。
  示例：
    ADD     R0，R1，R2              ； R0 = R1 + R2
    ADD     R0，R1，#256            ； R0 = R1 + 256
    ADD     R0，R2，R3，LSL#1       ； R0 = R2 + (R3 << 1)
    
```

### 金幣

尋找點為01 **01** 02 0B, 修改點為粗體的第二個01

256倍

0101020B->0121020B

1024倍

0101020B->0129020B

摸索出來的改法

![image](screenshot/2023-11-28_02h07_50.png)

`lsl` 表示Logical Shift Left, 平移補0, 相當於乘2

`lsl #1` 平移1位, 等價倍數x2^1=2

`lsl #10` 平移10位, 等價倍數x2^10=1024

https://henrybear327.gitbooks.io/gitbook_tutorial/content/Assembly/ARM-Instruction/LSL-LSR/index.html


### Tsum經驗值

尋找點為01 **05** 00 11, 修改點為粗體的05

網傳修改01 6A 98 52, 待實測

縮小範圍, 更詳細的尋找點([來源](https://apk.tw/blog-2062833-31171.html)) 2801084A 01050011

32倍

01050011 -> 01850011

128倍

01050011 -> 01050211

1024倍

01050011 -> 01051011

摸索出來的改法

![image](screenshot/2023-11-28_02h24_54.png)

01050011 => w1=w8+1

01850011 => w1=w8+0x21

相差0x20=32倍

摸索出來的找法

TE位址通常在C之前

`01050011`若多組, 嘗試找`2801084A 01050011`

若還是多組, 依TE和C的位址判定, 通常不會太遠

以`1.42.1`與`1.65.0`兩版交叉比對

`0AXXXX52 08696AB8 2801084A 01050011`歸納出的搜查點

### 玩家經驗值
尋找點為E1 03 14 AA -> 01 01 00 0B

## SCORE(COMBO)
01 01 17 0B -> 01 01 00 0B

似乎是8192倍

0101170B -> 01094011


## 第三步:解除安裝機型限制

請見[Fix_Info.plist](./Fix_Info.plist)

修改相容機型, 修改iOS版本要求

改相容機型則在`UISupportedDevices`

改版本要求關鍵Key值有3個

`MinimumOSVersion`, `DTPlatformVersion`, `DTSDKName`

## 第四步:去除登入跳轉Line App

根據`LINE.ipa`抽出的[Info.plist](./LINE.app-Info.plist)
`CFBundleURLTypes`, 一共向系統註冊了六個`CFBundleURLSchemes`, 位於L466:L534處
```
line://
lineauth://
fb106149969545611://
line-lmtg://
lineauth2://
com.googleusercontent.apps.4586549225-g1e3esf4geaagv7anjjefdptnlb41dug://
```
由於iOS9之後為了隱私權的更新, 某應用要調用LINE的URL scheme, 也需要在Info.plist中的`LSApplicationQueriesSchemes`下面進行宣告註冊

```
苹果为什么要这么做？

在 iOS9 之前，你可以使用 canOpenURL: 监测用户手机里到底装没装微信，装没装微博。
但是也有一些别有用心的 App ，这些 App 有一张常用 App 的 URL scheme
然后他们会多次调用canOpenURL: 遍历该表，来监测用户手机都装了什么 App
比如这个用户装了叫“大姨妈”的App，你就可以知道这个用户是女性
这是侵犯用户隐私的行为。
```

因此我們抽出`TsumTsum.ipa`的Info.plist
```
<key>LSApplicationQueriesSchemes</key>
<array>
    <string>http</string>
    <string>https</string>
    <string>lineauth</string>
    <string>lineERR3rdp.com.linecorp.LGTMTMG</string>
    <string>fbapi</string>
    <string>fb-messenger-api</string>
    <string>fb-messenger-api20140430</string>
    <string>fb-messenger-platform-20150128</string>
    <string>fb-messenger-platform-20150218</string>
    <string>fb-messenger-platform-20150305</string>
    <string>fbauth</string>
    <string>fbauth2</string>
    <string>fbshareextension</string>
    <string>fbapi20150629</string>
    <string>fbapi20150313</string>
    <string>fbapi20140410</string>
    <string>fbapi20140116</string>
    <string>fbapi20131219</string>
    <string>fbapi20131010</string>
    <string>fbapi20130702</string>
    <string>fbapi20130410</string>
    <string>fbapi20130214</string>
</array>
```

進行比對後, 推測TsumTsum進行帳號綁定時, 跳轉Line使用的是URL scheme`lineauth://`

因此對`TsumTsum的Info.plist`下`LSApplicationQueriesSchemes`進行修改, 刪掉該項註冊值

分析到這邊試了都沒用, 登入還是照跳App, 不知道是iOS機制更新, 還是Line出陰招, 又或是同一開發者所以有權限?

於是, 我再次回到手機上找突破口

<!-- ![IMG_0050](screenshot/IMG_0050.png) -->
<img src="screenshot/IMG_0050.png" width = "40%" height = "40%">
我發現在手機未安裝Line的情況下, 初始進遊戲登入選擇Line登入時會載入瀏覽器核心, 用網頁授權登入

並且找到一個切入點取得對應網址

https://access.line.me/dialog/oauth/login?otpId=12345678&country=TW&lang=zh-Hant-TW&mcc=0&channelId=1398386324

其中`channelId=1398386324`為Line內部對於Tsum Tsum的編號

實際上可用手機訪問http://u.line.me/ch/1398386324, 可跳轉TsumTsum的App Store頁面

此段分析讓我想回到二進制文件搜尋, 關鍵字:`access.line.me`

![2023-11-29_02h35_55](screenshot/2023-11-29_02h35_55.png)
果然在裡面發現了跳轉的網頁網址, 雖然是rc階段用的, 但差不多了

在上下文也發現到關鍵字串`lineauth://authorize`, 說也奇怪, Info.plist已經進行修改, 他怎麼還有權限未詢問就跳轉呢

附近也還有beta用的網頁登入網址

總之, 把lineauth隨便換掉, 結束這回合

![2023-11-29_02h45_01](screenshot/2023-11-29_02h45_01.png)

最後測試過, LSApplicationQueriesSchemes不用改動

搜`lineauth://`, 取代為`lineautn://`即可

其實找出跳轉Line使用的是URL scheme`lineauth://`後

就可以到`TsumTsum.app/payload/TsumTsum`搜尋了, 也能直接打完收工

算是有走了一點彎路

## 第五步:通過過越獄檢測 未完成

### 路徑檢測抹除
"Check if a device is jailbroken"
![](screenshot/2023-11-29_12h30_12.png)

### Mach-O cryptid 修改
回到Mac上用otool
`otool -arch arm64 TsumTsum -l | grep -C5 LC_ENCYPTION`

![](screenshot/截圖%202023-11-29%20中午12.42.18.png)

我們獲取到了
```
cryptoff    2588672 #是MachO文件已加密数据段的偏移量，而偏移量前面的都是未加密的数据段。
cryptsize   4096    #是MachO文件中已加密的真实数据段大小
cryptid     0       #一般已加密是用1表示，未加密用0表示
```
確定了cryptid為0, 會被檢測到IPA受竄改, 最重要的是`cryptoff`與`cryptsize`這兩個值
我們將利用他把cryptid改回1

這邊用到[MachOView](https://github.com/fangshufeng/MachOView)

![](screenshot\截圖%202023-11-29%20下午1.13.24.png)
單純紀錄一下回寫後的差異
![](screenshot\2023-11-29_13h20_12.png)

```
dump出来的数据是没有Mach-O头部信息的，需要修复才能使用。这里采用最快捷的办法，将dump出来的数据重新写回到砸壳前的文件从而替换加密的数据。
```
所以我們需要原版的IPA與Dumpd IPA, 聯合把Mach-O Header的資訊回寫
檔案大小一致
![Alt text](screenshot/image.png)
這邊我們用上了[DD for Win](http://www.chrysocome.net/downloads/dd-0.5.zip)

`dd if=./TsumTsum of=./TsumTsumStock bs=1 seek=4096 conv=notrunc`

## 參考資料
https://9ketsuki.info/line-disny-tsumtsum-cheat/

http://webgetmoney.blog.jp/archives/35575068.html

https://www.jianshu.com/p/b9301d02a125

https://armconverter.com/?disasm

https://armconverter.com/?code

https://www.jianshu.com/p/37a71cc24055

https://developers.line.biz/en/docs/line-login-sdks/ios-sdk/swift/setting-up-project

https://zgao.top/ios%E9%80%86%E5%90%91%E4%BA%94-lldb%E6%89%8B%E5%8A%A8%E7%A0%B8%E5%A3%B3%E5%B9%B6%E4%BF%AE%E5%A4%8Dmach-o/

http://www.chrysocome.net/downloads/dd-0.5.zip

https://github.com/fangshufeng/MachOView

## 金幣修改倍率速查表

| 倍率 | HEX Value |
| -------- | -------- |
|2倍|05|
|4倍|09|
|8倍|0D|
|16倍|11|
|32倍|15|
|64倍|19|
|128倍|1D|
|256倍|21|
|512倍|25|
|1024倍|29|
|2048倍|2D|
|4096倍|31|
|8192倍|35|
|16384倍|39|
|32768倍|3D|
|65536倍|41|
|131072倍|45|
|262144倍|49|
|524288倍|4D|
|10485766倍|51|
|20971532倍|55|
