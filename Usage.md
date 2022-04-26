## Init Peixos

Run peixos using GUI (RECOMMENDED): 
The graphical interface allows the user to select the video, video background and number of trajectories and mode **automatic tracking** and **ui validation**. 
```
python peixos/main_gui.py
```


Run peixos using Console: 

```
python peixos/main_console.py --path_to_video=../video --path_to_video_back=../video_background --num_of_elements=elements 
```

Required elements: 
```
-- mode                     Mode A/ MV (required, A: Automatic, MV: Manual_validation) 

--path_to_video             Path to video (required) 

--path_to_video_background  Path to video background (required)

--path_to_trajectories      Path to trajectories file (optional)

--num_of_elements           Number of elements to track (required, range (2, N))
```

## How it works: Automatic tracking 


## How it works: UI Validation 

![alt text](
https://github.com/albertcalv/LYD-Peixos/blob/master/doc/main_validation.png)

### Debug Parameters 
- **Show only one fish**: Show only the tag for candidate 
- **Show Binary Frame**: Show the binary frames 
- **Show Bounding Boxes**: show all Bounding Boxes in the system (note that a candidate can have several Bounding Boxes) 
- **Show Trajectories**: show the trajectory for the last 10 frames 
- **Show Candidate Zone**: - 
- **Show Error Zone**: Show uncertainty area around the candidate

### Early Stopping
These modes allows to stop the automatic execution if the system detects irregularities to manual validation
- **Stop if not assigned**: stop the execution if exists untagged candidates
- **Stop if Long Jumps**: stop the execution if detected impossible jumps between two frames

### Post Processing
- **Post Processing** remove impossible positions. This situation occurs because the candidates can have multiples bounding boxes.  


