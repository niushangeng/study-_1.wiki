?function_name #查看函数格式
example(function_name) #函数示例
setwd("C:\\Users\\Administrator\\Desktop") #锁定路径
library(ggplot2) #引入ggplot2库
housing <- read.csv("landdata-states.csv") #读取excel文件，并命名为housing

ggplot(housing,aes(x=Home.Value)) + geom_histogram() #ggplot绘图标准格式，ggpplot(数据源，aes(定义x,y轴))+几何形状(geom+几何())

ggplot(subset(housing,State %in% c("MA","TX")),aes(x=Date,y=Home.Value,color=State)) + geom_point()

data_Q1 <- subset(housing,Date==2017.06)
ggplot(data_Q1,aes(y=Structure.Cost,x=Land.Value)) + geom_point()

data_Q1$pred.SC <- predict(lm(Structure.Cost~log(Land.Value),data=data_Q1)) #$:添加列名称,lm：拟合关系，不做关系类型判断

p1 <- ggplot(data_Q1,aes(x=log(Land.Value),y=Structure.Cost))#定义基础x轴和y轴，和演算逻辑
p1 + geom_point(aes(color=Home.Value)) + geom_line(aes(y=pred.SC)#添加图形呈现的几何形态

p1 + geom_text(aes(label=State),size=3) #将标签以文本方式呈现

library(ggrepel)
p1 + geom_point() + geom_text_repel(aes(label=Sate),size=3) #引入ggrepel,添加文本标签

p1 + geom_point(aes(color=Home.Value,shape=Region)) #用两个变量定义标签颜色，形状

setwd("C:\\Users\\Administrator\\Desktop\\Rgraphics\\dataSets")
dat <- read.csv("EconomistData.CSV")
head(dat)

library(ggplot2)
p1 <- ggplot(dat,aes(x=CPI,y=HDI))
p1 + geom_point()
p1 + geom_point(color="blue") #单独对标签标记单一颜色，color="",且要在aes()之外，或者说aes()之内均为变量

args(function) #查看函数参数

p3 <- ggplot(housing,aes(x=State,y=Home.Price.Index)) + theme(legend.position="top")
p4 <- p3 + geom_point(aes(color=Date),size=1.5)

p4 + scale_x_discrete(name="State Abbreviation") + scale_color_continuous(name="date",breaks=c(1976,1994,2013),
labels=c("76","94","13"),low="blue",high="red")

主要语法：

getwd() #获取当前路径
setwd() #设置新的工作目录

data <- read.csv("source.csv")
data_1 <- subset(data,model="ziying")
data_2 <- subset(data,as.Date(start_date)>as.Date("2017-01-01") # as.Date 转化为日期

write.csv(data,"output.csv") #使用write.csv创建新的csv，将data数据写入output表格

library("XML")
library("methods")
result <- xmlParse(file="input.xml") #xml文件由xmlParse()读取

library("rjson")
result <- fromJSON(file="input.json") #使用fromJSON()读取json文件
result_1 <- as.data.frame(result) #使用as.data.frame()将json格式转化为数据帧

dnorm(x,mean,sd) #正态分布函数，x是数字的向量，mean是样本数据的平均值，sd是标准差，它的默认值为1
例如： x <- seq(-10,10,by=0.1)   y <- dnorm(x,mean=2.5,sd=0.5)
rnorm()

dbinom(x,size,prob) #二项分布函数，x是数字的向量，size是实验的数量，prob是每个试验成功的概率
例如： x <- seq(0,50,by=1)   y <- dbinom(x,50,0.5)

cbind和rbind区别：
cbind是列合并，即m+n列；rbind是行合并，即m+n行

x <- c(rnorm(100,14,5),rep(10,5)) #rnorm：100个平均值为14，sd(标准差)为5的数，rep：5个10

ggplot2里的所有函数可以分为以下几类：
用于运算（我们在此不讲，如fortify_，mean_等）
初始化、展示绘图等命令（ggplot，plot，print等）
按变量组图（facet_等）
真正的绘图命令（stat_，geom_，annotate），这三类就是实现一个函数一个图层的核心函数
微调图型：严格意义上说，这一类函数不是再实现图层，而是在做局部调整
scale_：直译为标尺，这就是与aes内的各种美学（shape、color、fill、alpha）调整有关的函数
guides：调整所有的text
coord_：调整坐标
theme：调整不与数据有关的图的元素的函数

ggplot(mpg, aes(class, fill = manufacturer)) +
  geom_bar() #bar和histgram只能有一个变量，这里用fill来填充颜色

ggplot(mpg, aes(cty, hwy)) +
  geom_point() +
  xlab("city miles per gallon") + #x轴名称
  ylab("highway miles per gallon") + #y轴名称
  ggtitle("city vs. highway miles per gallon") #图标标题

new_function <- function(i){ if(i >= 0) {data$add = 1} else{data$add = 0} return(i) }


