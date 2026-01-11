# Olah Data Semarang
# WhatsApp : +6285227746673
# IG : @olahdatasemarang_
# Sort factor analysis or principal components analysis loadings Use fa.sort (psych) With (In) R Software
install.packages("psych")
library("psych")
# Estimation Sort factor analysis or principal components analysis loadings Use fa.sort (psych) With (In) R Software
fa.sort = read.csv("https://raw.githubusercontent.com/timbulwidodostp/fa.sort/main/fa.sort/fa.sort.csv", sep = ";")
fa.sort <- fa(fa.sort[,2:26], nfactors=5, rotate="oblimin")
fa.sort <- fa.sort(fa.sort)
fa.sort
# Sort factor analysis or principal components analysis loadings Use fa.sort (psych) With (In) R Software
# Olah Data Semarang
# WhatsApp : +6285227746673
# IG : @olahdatasemarang_
# Finished