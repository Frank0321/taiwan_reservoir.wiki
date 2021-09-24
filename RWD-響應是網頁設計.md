## 介紹
- 隨著螢幕大小而有改變
- ![範例](https://cdn-images-1.medium.com/max/800/1*NicYQl7TnJ_EYx6VMaaFGA.gif)

## 實作
- 在 <style> 中，加入 sreen 螢幕的大小，並依此修改內容物的大小
```
<style>
@media screen and (min-width:1000px){ 
 .box{
   width: 500px;
   background-color: green;
 }
}
@media screen and (min-width:500px){ 
 .box{
   width: 1000px;
   background-color: blue;
 }
}
</style>
```
- box 的大小與顏色會根據螢幕的大小而改變

## 注意事項
- 好的 RWD 設定，應該如它的定義「使網頁內容能夠在不同裝置下，都可以呈現出適切的內容」

## 參考資料
- [Day6 如何做出響應式網頁(RWD)？](https://ithelp.ithome.com.tw/articles/10203671)
- [RWD 響應式網頁](https://medium.com/neptune-coding/html-css%E6%95%99%E5%AD%B8-11-rwd-%E9%9F%BF%E6%87%89%E5%BC%8F%E7%B6%B2%E9%A0%81-c6865c68936d)