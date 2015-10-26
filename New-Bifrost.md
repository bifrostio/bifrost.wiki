由於 Bifrost 之前為雛形展示的專案，目前正在與台北市社會局的成員討論並且修改成符合目標使用者的專案，日前與社會局成員討論過後正在進行流程與視覺的重新設計。下一版本目前沒有任何釋出時程的規劃。

本次修改的所有工作將會列在 [New Bifrost](https://github.com/bifrostio/bifrost/milestones/New%20Bifrost) 這個 milestone 內，所有原碼在正式釋出之前都會放在 [develop branch](https://github.com/bifrostio/bifrost/tree/develop)

# 流程

經過上次開會討論後，在捐贈流程上不需要在地圖為主的使用介面，所以這次流程設計時改用列表式的使用介面，地圖的部分只需用再點選地址開啟 google maps 即可。

![流程草案](https://cldup.com/SPP_v8_9PJ.png)
[流程草案](https://github.com/bifrostio/bifrost/blob/docs/bifrost-flow.pdf), [OmniGraffle 源檔](https://github.com/bifrostio/bifrost/raw/docs/bifrost-flow.graffle)

流程草案目前正在與社會局成員討論中。

# 視覺設計

目前視覺設計的工作尚未有人認領，歡迎聯絡 Yuren (yurenju -AT- gmail.com) 跳坑！

# 技術細節

## 後端

後端目前依然採用 loopback，依照本次流程與設計的更動，將會修改目前的 database model。

## 前端

之前採用 Angular.js 實作前端目前在 develop branch 已經全部砍掉重練，下個版本將會採用 webpack + react + redux 重新實作。

# 目前進度

* **流程設計討論：進行中**
* **後端 model 更動：進行中**
* **前端架構重新改動 ：進行中**
* 視覺設計：這個坑形跟你好像... 來跳吧！
* 前端實作：尚未開始

