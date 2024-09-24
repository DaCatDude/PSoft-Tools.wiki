This is a page about CFGs. They are control flow graphs that represent code graphically and show the different paths that can occur based on the input provided.

The start of a CFG is an entry block. The end of a CFG is an exit block. Statements are put into rectangles and if statements are put into diamonds, since they are decision blocks. The central concept involved in a CFG is branch coverage, which checks whether the statements of an if-else get run.

![](https://www.researchgate.net/publication/265743237/figure/fig2/AS:669457961730107@1536622624824/TCSS-control-flow-graph-example.ppm)
In this example, we have 2 if-else statements, so we have 4 branches. Let's say we have input that covers 1 if part and 1 else part, which means we have a branch coverage of 2/4.

For this project, we need to work on determining branch coverage based on the given code and input. This is done by checking once you are inside an if or else statement and using some sort of counter to find the branch coverage. In terms of implementation, one idea could be using an array of boolean values, which are set initially to false but are turned into true if an if or else statement has been entered. Another idea could be to create a counter, but there would need to be some checking to ensure no repeats.