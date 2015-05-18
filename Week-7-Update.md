### [Week 7 Update ](http://github.com/shl202/BirdNest/wiki/Week-7-Update)

May 15, 2015

Our labor is not in vain!!!

This week, we got the classification algorithm to work decent sample size, and have a quite satisfactory accuracy. See our detailed classification report [here ](https://github.com/shl202/BirdNest/blob/master/doc/Classification%20Report.pdf). We plan to use this as another layer of information we can use to find bird’s nests! We are considering the following approaches for the upcoming week(s):

1. Location the environment birds build their nests in (namely trees)
 * Identify and remove dead material from the images (rock, road, water, etc) using NDVI.
 * Use machine learning algorithm to find leaves among the living material and give them a higher normalized   score for the picture.

2. Location unidentified objects and assume there’s a chance that’s bird nest
 * Identify and remove living material from the images (leaves, grass, etc) using NDVI.
 * Use machine learning algorithm to identify and remove road, water, rock, etc.
 * Assume remaining materials could be bird nests and give them a higher normalized score for the picture.

3. Why not use both?
 * Use both methods 1 and 2 to find the score of the image.
 * Use both scores to produce the final result!

_____________________________________________________________________________________________________________


### [Week 6 Update ](http://github.com/shl202/BirdNest/wiki/Week-6-Update)

May 8, 2015

_____________________________________________________________________________________________________________

### [Milestone Update](https://github.com/shl202/BirdNest/blob/master/doc/ProjectMilestoneReport.pdf)

May 5, 2015

_____________________________________________________________________________________________________________

### [Week 5 Update](https://github.com/shl202/BirdNest/wiki/Week-5-Update)

May 1, 2015

_____________________________________________________________________________________________________________

### [Week 4 Update](https://github.com/shl202/BirdNest/wiki/Week-4-Update)

April 24, 2015

_____________________________________________________________________________________________________________