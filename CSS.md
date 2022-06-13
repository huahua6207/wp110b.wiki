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

* CSS的註解以 / * 開始， * / 結束。
```
    <style>
    /*註解*/
    p{
        color: red;
    }
    </style>
```

* id選擇器可以精確鎖定想要改變的東西，以#定義。(只能有一個)
```
<head>
<style>
#p1
{
	text-align:center;
	color:red;
} 
</style>
</head>

<body>
<p id="p1">Hello World!</p>
<p>這個段落不會被影響</p>
</body>
```
* class選擇器用於描述一組樣式，用.class可以選擇需要的樣式。(可以有很多個)
```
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
```

## text

* 顏色 : 可使用以下三種方式 : 
1. 指定顏色名稱，如red。
2. 指定RGB值，如rgb(255,255,255)。
3. 指定16進位值，如ff0000。
```
body {color:red;}
h1 {color:#ff0000;}
h2 {color:rgb(0,0,0);}
```

*對齊 : 使用text-align設置。當text-align設置為justify，每行寬度相同，左右等距。
```
h1 {text-align:center;}
h2 {text-align:right;}
h3 {text-align:justify;}
```

*修飾 : 屬性皆為text-decoration。
| 值 | 表現 |
|---|---|
| none | 刪除底線 |
| overline | 上劃線 |
| line-through | 劃掉 |
| underline | 底線 |

*轉換 : 可將所有字母變為大寫或小寫，或每個單字的第一個字母大寫。屬性皆為text-transform。
| 值 | 表現 |
|---|---|
| uppercase | 所有字母變為大寫 |
| lowercase | 所有字母變為小寫 |
| capitalize | 每個單字的第一個字母大寫 |

## 字體

* 使用font-family屬性設置文本的字體，可設置多於一個，若系統不支援第一種字體，會自動嘗試下一種。多種字體間使用分號隔開。若字體名稱超過一個字，須加上引號。
```
p{font-family:"Times New Roman", Times, serif;}
```
* 使用font-style屬性將文字設置為斜體。
```
p {font-style:italic;}
```

* 尺寸 : 使用font-size屬性設置文本大小。分為絕對大小跟相對大小。

## link 

* link分為四種狀態 : 
1. link : 未點擊過。
2. visited : 已點擊過。
3. hover : 鼠標停留在link上。
4. active : link被點擊的時候。

* link樣式可以使用任何屬性，如color，decoration，background-color，font等。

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

* 邊框可以有1到4個值 : 
1. 輸入4個值
```
輸入 : border-style:dotted solid double dashed
輸出 : 上邊框dotted，右邊框solid，下邊框double，左邊框dashed。
```
2. 輸入3個值
```
輸入 : border-style:dotted solid double
輸出 : 上邊框dotted，左、右邊框solid，下邊框double
```
3. 輸入2個值
```
輸入 : border-style:dotted solid
輸出 : 上、下邊框dotted，左、右邊框solid。
```
4. 輸入1個值
```
輸入 : border-style:dotted
輸出 : 4個邊框皆為dotted。
```

* 邊框可以簡寫，可以在border屬性中設置寬度、樣式、顏色。
```
border:5px solid red;
```

* margin和padding

![圖片](https://github.com/huahua6207/pic/blob/main/VlwVi.png)

mardin與padding可以單獨改變上下左右的距離，也可以同時改變。
可以有1到4個值，與邊框樣式簡寫方式相同。
```
margin-top:100px;
margin-bottom:100px;
margin-right:50px;
margin-left:50px;

padding-top:25px;
padding-bottom:25px;
padding-right:50px;
padding-left:50px;
```


## 列表

* 分為有序及無序。
1. 有序(ol) : 列表的標記使用數字或字母。
```
ol.a {list-style-type: upper-roman;}
ol.b {list-style-type: lower-alpha;}
```
2. 無序(ul) : 列表的標記使用特殊圖形。
```
ul.a {list-style-type: circle;}
ul.b {list-style-type: square;}
```

## 表格

* 表格邊框使用border屬性。
```
單框
table
{
    border-collapse:collapse;
}

雙框
table,th,td
{
    border: 1px solid black;
}
```
* 使用width和height屬性定義寬度和高度。
* 使用text-align和vertical-align屬性對齊文字。前者為水平對齊(置左、置中、置右)，後者為垂直對齊(置上、置中、置下)。
```
td
{
    text-align:right;
}

td
{
    height:50px;
    vertical-align:bottom;
}
```
