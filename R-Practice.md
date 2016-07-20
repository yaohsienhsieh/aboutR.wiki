# R指令：

* reading JSON file in R

`library(rjson)`

`path <- "WHERE/YOUR/JSON/IS/SAVED"`

`c <- file(path, "r")`

`l <- readLines(c, -1L)`

`json <- lapply(X=l, fromJSON)`

* reading JSON file in R

http://www.tutorialspoint.com/r/r_json_files.htm

* 彩色圓餅圖

`pie(as.integer(COUNTS),PID , col = rainbow(24),radius = 1.0 , clockwise =  TRUE)` 

` pie(as.integer(heisenberg$X_COUNT),PID) `

`percentlabels<- round(100*B/sum(B), 1)`

`pielabels<- paste(percentlabels, "%", sep="")`

`pie(CS ,main="TEST" ,col=colors(), labels=pielabels)`

`http://www.theanalysisfactor.com/r-tutorial-part-14/`
