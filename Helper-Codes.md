#Helper code to Convert NA free data set Factors to Numerics
for(i in 1:ncol(combi.imp)){
  
  if(is.factor(combi.imp[,i])){
    levels(combi.imp[,i])<-levels(as.factor(as.numeric((combi.imp[,i]))))
  }
}

#What is the percentage of each factor?

percent_data<-function(x){
freq_percent<-100*(summary(x)/sum(summary(x)))
return(freq_percent)
}
precent_data(combi.complete$MSZoning)