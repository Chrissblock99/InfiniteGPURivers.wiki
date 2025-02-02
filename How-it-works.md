This article will explain how the erosion algorithm from [this research paper](http://www.cescg.org/CESCG-2011/papers/TUBudapest-Jako-Balazs.pdf) is extended to work on infinite terrains. Understanding the internals of the erosion algorithm is not required to understand this article.

The erosion algorithm operates on a 2D plane of data (terrain height, water height, water velocity, etc.). <br>
Actual erosion is done in iterations, so at iteration 0 nothing changes and at iteration 1 a single step of computation has been done on each point. <br>
To compute the next iteration at a point (x, y) it takes the 3x3 area around that point and does some calculations on it. <br>
Heres a simplifed example: <br>
![image](https://github.com/user-attachments/assets/fef42855-34cb-43a6-af82-46d59472c3c4) <br>
The initial terrain is represented by the bottom line of squares and the next iteration is shown above that. <br>
This is 1D so instead of taking a 3x3 area it only takes 3 surrounding elements. <br>
Because the results are written to a different place than where we read from, all steps of the same iteration can be executed in parallel. <br>
![image](https://github.com/user-attachments/assets/92089515-8fda-419e-8923-78eb68d942b7) <br>
But we don't have infinite resources so we can only compute a limited amount of steps at once. <br>
![image](https://github.com/user-attachments/assets/55b411c0-4b90-4ee4-951a-54169f1d9743) <br>
Which means we can end up with shapes like this: <br>
![image](https://github.com/user-attachments/assets/3a342ae4-4472-4c46-b694-7b4e27e39898) <br>
But this isn't a problem as it can be iterated in just 5 steps: <br>
![image](https://github.com/user-attachments/assets/19417d71-a4ed-4578-84a7-5e6320c1b58c) <br>
<br>
In conclusion we can iterate on any flat region of iterations that we find and also iterate over inclines. <br>
Do not confuse this with actual physical features, this is only talking about the "shape" of iterations.


