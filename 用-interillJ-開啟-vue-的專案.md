
# 專案設定

## 使用 cmd 啟動
- 啟動指令 `npm run serve`
- 如果需要加上 port ，則為 `npm run serve -- -- port 4200`

## 使用 ide 啟動

0. 確認有沒有 node_modules 檔案夾，沒有則使用 terminal 移動到專案，並下 `npm install`

1. File => Project Structure => Modules
2. delete 目前的專案
   - ![](https://github.com/Frank0321/taiwan_reservoir/blob/master/src/assets/image/Remove%20Module.png)

3. add => import Module => 選擇目前的專案檔案夾 => create module from existing sources => next => finish
   - ![](https://github.com/Frank0321/taiwan_reservoir/blob/master/src/assets/image/add%20Module.png)

4. Edit Configuration
   1. 選擇 `npm`
   - ![](https://github.com/Frank0321/taiwan_reservoir/blob/master/src/assets/image/choose%20npm.png)

   2. scripts 選擇 `serve`
   - ![](https://github.com/Frank0321/taiwan_reservoir/blob/master/src/assets/image/choose%20serve.png)

5. run 就會自動執行 vue 的專案

## 設定環境變數

### 修改 port
先進入 Edit Configurations
- 選擇 Environment
  ![](https://github.com/Frank0321/taiwan_reservoir/blob/master/src/assets/image/%E4%BF%AE%E6%94%B9port_1.jpg)
- 輸入 
  ![](https://github.com/Frank0321/taiwan_reservoir/blob/master/src/assets/image/%E4%BF%AE%E6%94%B9port_2.jpg)
  - Name : port  
  - Value : 3000