# 2.1 Establishing Functions
### Table 2.1 : List of  all identified functions
|Sl.no.| Funtions|
|------|---------|
|1|Controlling Bot|
|2|Display alert light|
|3|Casing|
|4|Legs Movement|
|5|Navigate through different terrains|
|6|Mechanical support to legs|
|7|Sensing obstacles|
|8|Detection of free space|
|9|Take action accordingly|
|10|Movement of bot|
|11|Obsatcle detection|


# 2.2 Function Tree
![](https://github.com/H-Division-2020-2021-Even/Repo-07/blob/main/fft.jpg?raw=true)

Fig.4: Function tree


# 2.3 List of identified Functions
1. Movement of bot.
2. Obstacle detection. 
3. Casing.

# 2.4 Establishing means- Morphological Chart
Table 2.4- Morphological Chart
|Sl.no.|Functions|Mean 1|Mean 2|Mean 3|Mean 4|
|------|---------|------|------|------|------|
|1|Movement of legs|Servo motor![](https://github.com/H-Division-2020-2021-Even/Repo-07/blob/main/Servo-Motor.jpg?raw=true)|DC motor![](https://github.com/H-Division-2020-2021-Even/Repo-07/blob/main/dc.jpg?raw=true)|Stepper motor![](https://github.com/H-Division-2020-2021-Even/Repo-07/blob/main/stepper-motor-500x500.jpg?raw=true)|Toy servo motor![](https://github.com/H-Division-2020-2021-Even/Repo-07/blob/main/toy%20servo.jpg?raw=true) |
|2|Controlling bot|Remote control![](https://github.com/H-Division-2020-2021-Even/Repo-07/blob/main/remote.jpg?raw=true)|Mobile App![](https://github.com/H-Division-2020-2021-Even/Repo-07/blob/main/mobile.jpg?raw=true)|Joystick control![](https://github.com/H-Division-2020-2021-Even/Repo-07/blob/main/joystick.jpg?raw=true)|Voice controlling ![](https://github.com/H-Division-2020-2021-Even/Repo-07/blob/main/voice.jpg?raw=true)|
|3|Obstacle Detection|Ultra sonic sensor![](https://github.com/H-Division-2020-2021-Even/Repo-07/blob/main/ultra%20sonic.jpg?raw=true)|IR sensor![](https://github.com/H-Division-2020-2021-Even/Repo-07/blob/main/ir%20sensor.jpg?raw=true)|LDR sensor![](https://github.com/H-Division-2020-2021-Even/Repo-07/blob/main/ldr.jpg?raw=true)|proximity sensor![](https://github.com/H-Division-2020-2021-Even/Repo-07/blob/main/proximity.jpeg?raw=true)|
|4|Alert message|OLED display![](https://github.com/H-Division-2020-2021-Even/Repo-07/blob/main/oled.jpg?raw=true)|LCD screen![](https://github.com/H-Division-2020-2021-Even/Repo-07/blob/main/lcd.jpg?raw=true)|LED bulbs![](https://github.com/H-Division-2020-2021-Even/Repo-07/blob/main/led.jpg?raw=true)|Mobile App Notification ![](https://github.com/H-Division-2020-2021-Even/Repo-07/blob/main/notification.jpg?raw=true)|
|5|Casing|Metallic![](https://github.com/H-Division-2020-2021-Even/Repo-07/blob/main/metal.jpg?raw=true)|Plastic![](https://github.com/H-Division-2020-2021-Even/Repo-07/blob/main/plastic.jpg?raw=true)|Fibre![](https://github.com/H-Division-2020-2021-Even/Repo-07/blob/main/fibre.jpg?raw=true)|Wooden![](https://github.com/H-Division-2020-2021-Even/Repo-07/blob/main/wooden.jpg?raw=true)|

# 2.5 Concept Generation
## 2.5.1 Concept 1
![](https://github.com/H-Division-2020-2021-Even/Repo-07/blob/main/IMG_20210701_225109__01.jpg?raw=true)

### Means Used-
1. Movement of legs- Servo motor
2. Controlling Bot- Remote control
3. Obstacle detection- Ultrasonic sensor
4. Alert message- LCD screen
5. Casing- Plastic



## 2.5.2 Concept 2

![](https://github.com/H-Division-2020-2021-Even/Repo-07/blob/main/1624212930333.jpg?raw=true)




### Means Used-
1. Movement of legs- Stepper motor
2. Controlling Bot- Mobile App
3. Obstacle detection- IR Sensor
4. Alert message- LED bulbs
5. Casing- Wooden






## 2.5.3 Concept 3
![](https://github.com/H-Division-2020-2021-Even/Repo-07/blob/main/IMG_20210620_180850__01.jpg?raw=true)


### Means Used-
1. Movement of legs- DC motor
2. Controlling Bot- Voice Control
3. Obstacle detection- UltraSonic sensor sensor
4. Alert message- OLED display
5. Casing- Fibre




## 2.5.4 Concept 4

![](https://github.com/H-Division-2020-2021-Even/Repo-07/blob/main/1624212930365.jpg?raw=true)

### Means Used-
1. Movement of legs- Toy Servo motor 
2. Controlling Bot- Joystick control
3. Obstacle detection- Proximity Sensor
4. Alert message- Mobile App Notification
5. Casing- Metal

# Product Architecture

##  Function Tree
![](https://github.com/H-Division-2020-2021-Even/Repo-07/blob/main/Clustering.jpg?raw=true)




Fig.5 : Clustering of subfunctions.
# Subsystem list 
1. Movement of bot.
2. Obstacle detection. 
3. Casing.

# Interaction between subsystems
 
### With Movement unit
|Movement unit | Obstacle detection unit| Casing| justification |
|--------------|-----------------------------|------------|------|
|Data interaction|      yes                   |  No        | there is some data transfer between obstacle detection unit and movement unit. but there is but there is no data transfer between movement and casing unit.|  
|Material interaction|  No                   |   Yes      | there is no material transfer between movement and obstacle detection unit. but there is some kind of material transfer between casing and movement unit. |
|Spatial interaction|    No                  |    Yes     | movement unit includes some alignment with casing unit. but there is no spatial interaction between movement and casing unit. |


### With Obstacle detection unit 

| Obstacle detection unit| Movement unit  | Casing| justification |
|------------------------|----------------|------------|----------|
|Data interaction|  Yes                  |No          |  there is some data transfer between obstacle detection unit and movement unit. but there is but there is no data transfer between obstacle detection and casing unit.|                 
|Material interaction| No                 |no          | no material will be interacted with both movement and casing unit. |  
|Spatial interaction| no                 |Yes         | there is material interaction between casing and obstacle detection unit since movement unit work according to the instructions of movement unit.|  


### With casing unit
| Casing unit          |Movement unit      |Obstacle detection unit | justification |
|----------------------|-------------------|------------------------|---------------|
|Data interaction      |  No               | No                     | no data will be transfer will take place with casing unit 
|Material interaction  |  Yes              | no                    | material interaction take place between casing and movement unit. but no material  interaction between casing and obstacle detection unit. | 
|Spatial interaction   |  Yes              |  Yes                   | spatial interaction occurs between both movement and obstacle detection unit. |
