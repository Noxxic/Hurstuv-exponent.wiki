library(pracma)

file<-read.table(file.choose(), header = F)

hurstexp(file$V1,8,TRUE)