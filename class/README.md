# Lab 04 - SOP/POS and KMaps

In this lab, you’ve learned how to apply KMaps, Sum Of Products and Products of
sums to simplify digital logic equations. Then, you’ve proven out that they work
using an implemented design on your Basys3 boards.

## Rubric

| Item | Description | Value |
| ---- | ----------- | ----- |
| Summary Answers | Your writings about what you learned in this lab. | 25% |
| Question 1 | Your answers to the question | 25% |
| Question 2 | Your answers to the question | 25% |
| Question 3 | Your answers to the question | 25% |

## Lab Summary

Summarize your learnings from the lab here.



## Lab Questions

### Why are the groups of 1’s (or 0’s) that we select in the KMap able to go across edges?

In the Kmap the left edges touches the right edge and the top touches the bottom as well. So the cells on the furthest left are actually touching the cells on the furthest right. This is why you are allowed to make groups that "wrap" across the edges

### Why are the names Sum of Products and Products of Sums?

In sum of products, you first take the products and then take their sum. IN products of sums you first take the sum and then take their product.


### Open the test.v file – how are we able to check that the signals match using XOR?

In the test.v the two signals are compared by xor because when xor is 0 the signals are equal and when its 1 its different. in the test a non zero xor means that the outputs do not match so it triggers the fail message.
