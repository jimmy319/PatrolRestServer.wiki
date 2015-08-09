#Installation#

PatrolRestServer 主要由兩個部份組成

1. RESTAPI:提供 App 端 BLE 巡邏應用所需的 API
2. Management tool:後台管理 (巡邏點、使用者、記錄管理)

*Note:此安裝流程僅適用於 windows os*

##Part1 Web Server##

###安裝 Node.js###

1. 前往 [Node.js 官網](http://nodejs.org/) 下載安裝檔
2. 安裝 Node.js
3. 以管理員身份開啟 cmd 視窗(ctrl+R->enter cmd->ctrl+shift+enter)，輸入`node -v`，出現版本號碼即代表安裝成功

###安裝 Express.js###

1. 建立一個 web root folder 例: `C:\nodeServer`
2. 移動至該目錄，使用 npm 工具安裝 express.js: `c:\nodeServer>npm install -g express`
3. 安裝 express generator (need to be installed since express 4.0): `C:\nodeServer>npm install -g express-generator`

###建立一個 Express project###

1. 移動至 web root folder 例: `C:\nodeServer`
2. 建立 express project by `C:\nodeServer>express restAPI` (restAPI 為 project name)
3. 進入 project folder (restAPI)，修改 dependency 設定檔 package.json，在 dependency 物件加入下列兩個屬性: `"mongodb": "*"` & `"mongoskin": "*"`，修改後的文件如下所示:

    {
    "name": "application-name",
    "version": "0\.0\.1",
        "private": true,
        "scripts": {
            "start": "node ./bin/www"
        },
        "dependencies": {
            "express": "~4.0.0",
            "static-favicon": "~1.0.0",
            "morgan": "~1.0.0",
            "cookie-parser": "~1.0.1",
            "body-parser": "~1.0.0",
            "debug": "~0.7.4",
            "jade": "\*",
            "mongodb": "\*",
            "mongoskin": "\*"
        }
    }

4. 回到 cmd 視窗移動至 project 目錄，輸入`C:\nodeServer\restAPI>npm install`，開始安裝所需 resource

###啟動 Web server###

1. 移動至 project 目錄，`C:\nodeServer\restAPI`
2. 輸入`npm start`啟動 server
3. 出現以下訊息表示成功開啟

    \> application\-name\@0\.0\.1 start D:\\sites\\node\\nodetest1
    \> node \.\/bin\/www
4. 至 Browser 輸入 `http://localhost:3000/` 測試是否成功

***

##Part2 MongoDB##

###安裝MongoDB###

1. 下載 MongoDB [安裝檔](https://www.mongodb.org/downloads) 
2. 安裝 MongoDB (一鍵安裝)

###啟動MongoDB###

1. 移動至 project 目錄(C:\nodeServer\restAPI\)，建立 database 資料存放位置: `C:\nodeServer\restAPI>mkdir data`
2. 移動至 mongoDB 安裝目錄之下的 bin(Default: C:\Program Files\MongoDB 2.6 standard\bin)，輸入以下指令啟動 db
   `C:\Program Files\MongoDB 2.6 standard\bin>mongod --dbpath C:\nodeServer\restAPI\data`，即完成啟動
3. 至 Browser 輸入 `http://localhost:27017/` 測試是否可以連線成功

###建立預設資料###

1. 建立 database 'restAPI': 移動至 mongoDB 安裝目錄之下的 bin(Default: C:\Program Files\MongoDB 2.6 standard\bin)，
   輸入以下指令建立 database `C:\Program Files\MongoDB 2.6 standard\bin>mongo` 進入 mongo shell 輸入 `use restAPI`
   完成建立 DB
2. 建立有 root 權限的 super user: `db.user.insert({name:'xxx',email:'xxx',pwd:'xxx',cardId:'77777777',isSuper:'1'})`

***

##Part3 Import Repository##

###Clone remote repository###

1. 下載 source code [git repo](https://github.com/jimmy319/PatrolRestServer.git)
2. 覆蓋到 project folder `C:\nodeServer\restAPI`
3. 到 node cmd 視窗，`ctrl+c` shut down server，再輸入 `npm start` 重啟即完成 server 設定

***

##Part4 Run Socket Server##

1. 新開一個 cmd console
2. 進往 project folder `C:\nodeServer\restAPI` 下的 socketServer 目錄
3. run `node index.js` 即成功開啟 socket server (port: 55056)

Note: 如果發生 econnrefused error 導致 socket server crash，請先確認 Node Web Server 是否正常運作

Note: Log 會寫在 socketServer 根目錄下以供 debug 用