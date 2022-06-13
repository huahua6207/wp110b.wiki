* 可以在Google Chrome中點擊右鍵，選擇檢查，裡面的console就是一個可以寫程式的環境。

## 執行

* 在&lt;body&gt;或&lt;head&gt;中放入&lt;script&gt;，要有結尾。
```
<script>程式碼</script>
```

* 引用.js檔
```
<script src="檔名.js"><script>
```

* 使用console.log()輸出
```
console.log(變數);
```

## 變數

* 使用var宣告變數，並用 = 設定此變數的值。若要宣告多個變數，需用逗號分隔。
```
var x; x = 1;
var y = 10;
```

```
var x,y;
var x = 1 , y = 2;
```

## for迴圈

* 寫法與C語言相同。
```
for (var i=0; i<10; i++)
{
     程式碼;
}
```

* 使用break跳出整個迴圈。

* 使用continue跳過剩餘程式碼，直接執行下一次迴圈。

## 字串

* 使用var宣告，並使用單引號或雙引號。
```
var s = 'string';
```

| 屬性 | 表現 |
|---|---|
| .length | 取字串長度 |
| .substr(a,b) | 從第b個開始取出長度為a的子字串 |
| .substring(a,b) | 從第a個開始取到第b個的子字串 |
| .toUpperCase() | 小寫轉大寫 |
| .toLowerCase() | 大寫轉小寫 |
| .trim() | 移除首尾空白 |
| str1.concat(str2) | str1 + str2 |
| .charAt(n)  | 取出第n個字元 |
| .charCCodeAt(n)  | 取出第n個字元的unicode |
| .slice(n)  | 切出第n個字元之後的字串 |

## 矩陣

* 使用var宣告。
```
var a = [x , y , z];       
```

| 屬性 | 表現 |
|---|---|
| .push(n) | 在陣列最後面加入新資料n |
| .conct([1,2,3]) | 將兩陣列相加 |
| .join() | 將陣列所有資料按指定的分隔符號輸出 |
| .pop() | 移除陣列最後面的資料 |
| .shift() | 移除陣列最前面的資料 |
| .reverse() | 將陣列內所有資料倒轉 |
| .sort() | 移除陣列最前面的資料 |
| .slice(a,b) | 從第a個開始切出到第b個前一個資料的子矩陣 |

## 時間

* 使用var宣告，並使用Date()。
```
var today = new Date();
```

| 屬性 | 表現 |
|---|---|
| .getHours() | 取得時 |
| .getMinutes() | 取得分 |
| .getSeconds() | 取得秒 |
| .getDay() | 取得星期幾 |
| .getDate() | 取得幾日(0到31) |
| .getMonth() | 取得月份(0到11,0為一月，11為十二月) |
