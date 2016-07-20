# 01-RBasic-02-Data-Structure-Vectors

assignment   x <-1

expression    c(min(x)), max(x))

range(x)        3.1  10.4

sum(x)

length(x)

樣本變異數    sum((x-mean(x)^2)/(length(x)-1)

樣本變異數    vart(x)

樣本標準差    sd(x)

產生一個和x 長度一樣的向量，但是值由小到大排列     sort(x)

開根號計算    sqrt(-17)     結果NaN

換成    sqrt(-17 + 0i)    結果0+4.123106i

1:10  就會產生自1 至10的序列   

20:40  ->   20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40

2*1:10 ->  2  4  6  8 10 12 14 16 18 20

`seq`本質上就是一個「函數」，而`seq(1,10)`這段expression中，我們稱呼1 和10為這個函數的arguments。利用?seq看文件，也可以直接使用
example(seq)看範例

seq(from = 1, by =2, length = 10)`也可以讓R 知道argument `length.out`的值 是10。

rep(2,times=10)  ->  2 2 2 2 2 2 2 2 2 2

rep(x,times=2)  ->  10.4  5.6  3.1  6.4 10.4  5.6  3.1  6.4

rep(x,each=2)  ->  10.4 10.4  5.6  5.6  3.1  3.1  6.4  6.4

x > 5  ->  TRUE  TRUE FALSE  TRUE(R 會拿x （`c(10.4, 5.6, 3.1, 6.4)`）的值| 一個個的和5 做比較)

邏輯運算子「且」`&`和「或」`|`

is.na(x)  ->判斷一個向量裡面有沒有NA

NA代表的是缺失值，而NaN 往往來自於數學運算中沒有定義的行為。

| 例如：`sqrt(-17)`、`0/0`和`Inf - Inf`。在R 裡面，無限大就是`Inf`。

is.na會把NA, NaN都看成TRUE

paste("a", “b")  ->  “a b”

paste(c(“X","Y"),1:10)  ->“X 1"  "Y 2"  "X 3"  "Y 4"  "X 5"  "Y 6"  "X 7"  "Y 8"  "X 9"  "Y 10”

paste0`預設在串接字串的時候，中間是不會有空格的。paste0(c("X", "Y") 1:10)  ->  "X1"  "Y2"  "X3"  "Y4"  "X5"  "Y6"  "X7"  
"Y8"  "X9"  “Y10"

取值方法一座標：取第一個和第三個位置的值，x[c(1,3)]  ->  10.4  3.1

取值方法二邏輯向量：x[x > 5]  ->  10.4  5.6  6.4

取值方法三消去法：挑x除了第二個之外的全部的值  x[-2]  ->  10.4  3.1  6.4

取值方法四命名：names(x) <- c("a", "b", "c", “d")  ->    a    b    c    d 
                                                     10.4  5.6  3.1  6.4 

c(x,y)可以接受任何數量的向量參數，並也會依照順序一一把它們串接成一個單一向量。

範例：撰寫一個expression，內容是建立一個在x後面接上x的向量

c(x,x)

# 01-RBasic-03-Data-Structure-Object