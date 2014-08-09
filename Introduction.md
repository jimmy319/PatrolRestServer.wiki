#Installation#

PatrolRestServer 主要由兩個部份組成

1. RESTAPI:提供 App 端 BLE 巡邏應用所需的 API
2. Management tool:後台管理 (巡邏點、使用者、記錄管理)

*Note:此安裝流程僅適用於 windows os*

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
3. 修改 dependency 設定檔

    var i=0;
    i<1;