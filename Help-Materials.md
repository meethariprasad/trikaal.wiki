Algorithm 1: Linear Regression  

1. Gauss Markov Approach (or Normal Equation Methods) to Solve the Linear Regression.  
  
Theory: https://en.wikipedia.org/wiki/Gauss%E2%80%93Markov_theorem  
Practical: lm model follows Gauss Markov Approach: If you really want to know what is happening inside lm model in R and see every component getting calculated manually, then go through this code I have written, along with going through comments. https://github.com/meethariprasad/datasciencecoursera/blob/master/Learning/Linear%20Regression.R  

2. Batch Gradient Descent Iterative Method to solve the linear regression problem.  
Theory: If you want to understand theory watch these set of videos. https://www.youtube.com/watch?v=PBZUjnGuXjA&list=PLZ9qNFMHZ-A4rycgrgOYma6zxF4BZGGPW&index=5 watch from videos 5 to video 10 in playlist.  
Practical: Check page number 7 of this package to do linear regression other than  Check this Package and Example in Page number 7 for other than above stated theorem: https://cran.r-project.org/web/packages/gradDescent/gradDescent.pdf
Code is being written from scratch in https://github.com/meethariprasad/datasciencecoursera/blob/master/Learning/Linear%20Regression.R  

3. Stochastic Gradient Descent.
It is important to see how can we scale for larger data sets. Batch Gradient descent is good, but slow in converging for large data sets. We will do something different, we will stochastically perform descent.
Check this out: https://www.quora.com/Whats-the-difference-between-gradient-descent-and-stochastic-gradient-descent
Code: https://github.com/meethariprasad/datasciencecoursera/blob/master/Learning/Linear%20Regression.R 
http://leon.bottou.org/publications/pdf/compstat-2010.pdf