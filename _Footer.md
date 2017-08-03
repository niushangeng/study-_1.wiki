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




