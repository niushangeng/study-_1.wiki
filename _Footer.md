?function_name #查看函数格式
example(function_name) #函数示例
setwd("C:\\Users\\Administrator\\Desktop") #锁定路径
library(ggplot2) #引入ggplot2库
housing <- read.csv("landdata-states.csv") #读取excel文件，并命名为housing

ggplot(housing,aes(x=Home.Value)) + geom_histogram()

ggplot(subset(housing,State %in% c("MA","TX")),aes(x=Date,y=Home.Value,color=State)) + geom_point()

data_Q1 <- subset(housing,Date==2017.06)
ggplot(data_Q1,aes(y=Structure.Cost,x=Land.Value)) + geom_point()

