# HTML

## 需要開頭及結尾

例如&lt;html&gt;要加&lt;/html&gt;

| 語法 | 功能 |
|---|---|
| html | 文件宣告 |
| body | 文件主體 |
| title | 網站標題 |
| font | 字體 |
| h1~6 | 字體大小 |
| B | 粗體 |
| I | 斜體 |
| br | 換行 |
| table | 表格 |
| caption | 表格標題 |
| pre | 按照程式碼中的格式表現 |
| p | 段落 |

其中字體大小可以在句子前加#，加一個會等同於h1，兩個等同於h2，以此類推。

## 特殊符號

| 顯示符號 | 程式碼 |
|---|---|
| &lt; | & l t ; |
| &gt; | & g t ; |
| &amp; | & a m p ; |
| &quot; | & q u o t ; |

## 其他

| 顯示 | 程式碼 |
|---|---|
| 超連結 | < a href="http://example.com" >連結</a> |
| 圖片 | < img src="圖片.jpg" alt = "載入失敗會出現的字" width="寬度" height = "高度"> |
| 分隔線 | --- 或 *** |

---

# CSS

* CSS語法可分為兩部分，選擇器跟聲明。聲明由屬性跟值組成，多個聲明之間用分號隔開。<br>在下面的語法中，P是選擇器，{}內是聲明，color和text-align是屬性，red和center是值。
```
p
{
    color:red;
    text-align:center;
}
```

* CSS分為三種引入方式
1. Inline : 使用style屬性進行設定。
```
<h1 style="color:blue;">
```
2. Internal : 使用<style></style>標籤進行設定。
```
<head>
<style>
body {background-color: powderblue;}
h1   {color: blue;}
p    {color: red;}
</style>
</head>
```
3. External : 獨立設定在副檔名為css的檔案，然後在HTML文件使用<link>進行設定。
```
<head>
  <link rel="stylesheet" href="styles.css">
</head>
```

* CSS的注釋以 / * 開始， * / 結束。

* id選擇器可以精確鎖定想要改變的東西，以#定義。(只能有一個)
```
<!DOCTYPE html>
<html>
<head>
<style>
#para1
{
	text-align:center;
	color:red;
} 
</style>
</head>

<body>
<p id="para1">Hello World!</p>
<p>這個段落不會被影響</p>
</body>
</html>
```
* class選擇器用於描述一組樣式，用.class可以選擇需要的樣式。(可以有很多個)
```
<!DOCTYPE html>
<html>
<head>
<style>
.center
{
	text-align:center;
}
</style>
</head>

<body>
<h1 class="center">標題置中</h1>
<p class="center">段落置中</p> 
</body>
</html>
```

## 背景

| 效果 | 屬性 |
|---|---|
| 顏色 | background-color |
| 圖片(全部覆蓋) | background-image |
| 圖片(覆蓋範圍設定) | background-repeat |
| 圖片(改變位置) | background-position |
| 圖片(屬性) | background-attachment |

背景顏色
```
body {background-color:#b0c4de;}
```

背景圖片
```
body
{
background-image:url('example.png');
background-repeat:no-repeat;
background-position:right top;
}
```

* background-attachment可分為三種 : 
1. scroll : 背景圖片會隨著外圍頁面滾動而移動。
2. fixed : 不會移動。
3. local : 區塊內滾動時，背景圖片會跟著移動。

## 邊框

| border-style值 | 邊框樣式 |
|---|---|
| none | 無 |
| dotted | 點線 |
| dashed | 虛線 |
| solid | 實線 |
| double | 兩個邊框(邊框寬度使用border-width值) |
| groove | 槽道(效果取於border-color的值) |
| ridge | 山脊(效果取於border-color的值) |
| inset | 凹陷(效果取於border-color的值) |
| outset | 突出(效果取於border-color的值) |

* 寬度 : 可以指定值，如5px，也可以使用thick、medium、thin。
```
p
{
    border-style:solid;
    border-width:5px;
}

w
{
    border-style:solid;
    border-width:medium;
}
```

* 顏色 : 屬性border-color可以設置邊框顏色。可使用以下三種方式 : 
1. 指定顏色名稱，如red。
2. 指定RGB值，如rgb(255,255,255)。
3. 指定16進位值，如ff0000。
```
n
{
    border-style:solid;
    border-color:red;
}

h
{
    border-style:solid;
    border-color:#98bf21;
}
```