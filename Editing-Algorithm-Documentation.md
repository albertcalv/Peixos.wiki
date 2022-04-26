## Overview 

The Tracking Algorithm is built in a rule system that, based on the movement of the animal **A** in the previous three frames **F-2**,**F-1** and **F** estimates the position of the fish at position **F+1**. This approach makes possible to track any type of animals in low-quality videos.

The process of assigning positions can be explained in four steps: 
1. **Image Detection**: We detect the position of each fish at frame **F** and Bounding Box candidates at frame **F+1**.
2. **Rule System**:For each animal at frame **F**, we select the Bounding Boxes at frame **F+1** that are candidates for that fish. 
3. **Position Estimation at F+1**: For each animal, we estimate its position at frame **F+1**.
4. **Smart Assignation**: We smartly assign a bounding box to each fish. 

**NOTE** The system requires manual identification of animals for three first frames 

```
For each Frame (F) in Frames:
    For each Animal (A) in F:  
       Compute: Detection of Bounding box B
       Compute: Candidates Information
    Candidates Assignation
```


## Image detection


 
## Rule System


![](https://github.com/albertcalv/LYD-Peixos/blob/master/doc/rules_interpretation.JPG)

The candidates are determined using three logical rules: 

#### Front Rule  :

In general, the animals move forward, and therefore this is the most important rule to detect bounding box candidates, since it focuses in detecting bounding box in front of the animal. 

Being **P1** the position of the animal **A** at frame **F** and **P2** of the animal A at frame **F-1**, **min_dist** the distance between the closer Bounding Box at frame **F+1** to animal **A** at frame **F**, **dis_rule_front** an offset set in config.ini, and **max_dist_front** the maximum distance that an animal can move in one frame (value also set in config.ini), a Bounding Box B at frame **F+1** is a candidate for **A** at **F** if:

_dist(B,F)<min( (min_dist + dis_rule_front)* 1, max_dist_front ) and abs(angle) < front_angle_ 

where **angle** corresponds the abs(angle) between the vector **P1**-**P2** and the vector **P1**-**B**, and **front_angle** corresponds to the angle where the animal can move forward.

#### Behind Rule : 

In spite of that the animals move forward, we also needed to include a rule that considers that the animal can move backwards. This is necessary for the animals that can move backwards but also to improve the tracking process in videos with low quality where the animal do not move.

The definition of the behind_rule is similar to the forward_rule: Being **P1** the position of the animal **A** at frame **F** and **P2** of the animal A at frame **F-1**, **min_dist** the distance between the closer Bounding Box at frame **F+1** to animal **A** at frame **F**, **dis_rule_behind** an offset set in config.ini, and **max_dist_behind** the maximum distance that an animal can move backwards in one frame (value also set in config.ini), a Bounding Box B at frame **F+1** is a candidate for **A** at **F** if:

_dist(B,F)<min( (min_dist + dis_rule_behind)* 1, max_dist_behind ) and abs(angle) < behind_angle_ 

where **angle** corresponds the abs(angle) between the vector **P1**-**P2** and the vector **P1**-**B**, and **front_angle** corresponds to the angle where the animal can move backward.

  
#### Inner Rule  :  

This third rule does not considers the angle when looking for Bounding Box candidates, and are useful for animals (or other elements such as kylobots) that can move at all directions, but also for videos where the low quality of the image can difficult the tracking process. 

Being **P1** the position of the animal **A** at frame **F** and **P2** of the animal A at frame **F-1**, **min_dist** the distance between the closer Bounding Box at frame **F+1** to animal **A** at frame **F**, **dis_rule_inner** an offset set in config.ini, and **max_dist_innr** the maximum distance that an animal can move in one frame (value also set in config.ini), a Bounding Box B at frame **F+1** is a candidate for **A** at **F** if:

_inner_rule = distance[j] < min( (min_dist + dis_rule_inner), max_dist_inner )_

## Position Estimation at F+1 

<img align="center" src = "https://github.com/albertcalv/LYD-Peixos/blob/master/doc/gir2_interpretation.png" width="420">

1. We calculate V<sub>2 to 1</sub>, that is the movement of the animal A between frames **F-2** and **F-1**.
2. We apply V<sub>2 to 1</sub> to A at frame F-1 (i.e. A<sub>F-1</sub> + V<sub>2 to 1</sub>). The result is the estimated position of the animal A at frame F if the animal would be moving forward.
3. The real position of the animal at frame F and the estimated position corresponds to an error **E** that corresponds to a change of direction (i.e. if the animal is turning to the left or to the right) or a change of velocity (i.e. if the animal is increasing the velocity or decreasing it) in comparison to the previous frame.
4. We calculate V<sub>1 to 0</sub>, that is the movement of the animal A between **F-1** and **F**.
5. We apply V<sub>2 to 0</sub> to A at frame F (i.e. A<sub>F</sub> + V<sub>1 to 0</sub>). **E** is added to the result: The resulting position corresponds to the estimated position of the animal A at frame F+1.

## Smart Assignation 

The assignation of the position of the animals at **F+1** is set as follows:

1. For each animal A, we order by proximity with the estimated position calculated in the previous step the candidate positions (that is, the Bounding Boxes at **F+1**) 
2. For those animals that have only one candidate position, we assign the position and remove the candidate for all the other animals.
3. For the rest of the animals, we assign the best "global candidate" (that is, the candidate position closer) to the fish. That candidate is removed for all the other animals. This process is done iteratively until no animal stays unassigned.
4. In case an animal is not assigned because it had no good "unique" candidate, we assign to that animal its best position candidate (in spite of it is already assigned to another animal, that is there is a collision and more than one animal is assign to the same position). 



