# CSSE4011 Project - Activity Classification with the Thingy:52  
## Epimetheus-Purple-1 Team Member List and Roles
### George Todorovic - 43537370  
During the project, it is George Todorovic's role to select and apply an appropriate machine learning algorithm. After data has been processed through the selected algorithm, George will make ensure data has been processed accurately. Both George and Aiden will complete field testing together to collect training data for the selected algorithm. 

### Aiden Kearney - 45296662  

## Epimetheus-Purple-2 Project Overview  
Activity classification has numerous application that are currently being explored in many sectors. For example, the classifications of manual work can allow employers to make more informed decisions with regards to resource management, scheduling or worker performance. Within the medical field, classification of the daily activities of senior citizens is being explored, with the aim to improve the health and well being of seniors. Team Epimetheus-Purple, aims to design a physical activity classifier using the Nordic Thingy:52. With the use of a selected machine learning algorithm to model data and a accelerometer, this project aims to successfully classify the follow activities:
* Sitting
* Standing
* Walking
* Running  
Results and analytics will be displayed on a web dashboard.

## Epimetheus-Purple-3 Key Performance Indicators  
The following indicators have been selected to determine the success of the project over its life:  
* Development of modular sensor drivers for the MPU9250 and LIS3DH. Sensors must produce reasonable and reliable output data.  
* Collection of training data to be used for activity classification. Data should be collected for the following activities:  
  * Sitting  
  * Standing  
  * Walking  
  * Running  
* Selection and application of appropriate ML/AI algorithm to training data.
* After applying classification model to data, performed activities can be correctly classified. 
* Development of a web dashboard that displays detailed analytics, data and the current activity currently being performed. 
* Design a poster that displays:
  * Aims
  * System overview
  * Results
  * Conclusions

## Epimetheus-Purple-4 System Overview  

## Epimetheus-Purple-5 Sensor Integration  
### Epimetheus-Purple-5.1 LIS3DH  
The LIS3DH is an ultra-low-power high performance three-axis linear accelerometer. This sensor will be used to collect the orientation [x, y, z] of the wearer during an activity to identify what that current activity is classified as. 
### Epimetheus-Purple-5.2 MPU9250  

## Epimetheus-Purple-6 Wireless Network Communication  

## Epimetheus-Purple-7 Algorithms Selected
Two machine learning algorithms have been selected and will be tested to determine which algorithm produces the most accurate results. These algorithms are detailed below:

### Epimetheus-Purple-7.1 KNN classification   
Similar to practical 4, KNN will be used to classify the type of activity the user is performing. KNN algorithm works by searching a data set for the most similar number of cases, _k_. After completion of data collection for each activity analysed, data and the activity corresponding to that data will be 

### Epimetheus-Purple-7.2 Voting classification  
A voting machine learning algorithm uses the average of multiple regression or classification models in order to make a prediction. Voting is an advantageous algorithm to use when there is uncertainty in the type of algorithm that should applied to model data. Although, this does create a limitation, as data may be averaged with less effective models, resulting in inaccurate results. As this model was not covered in lecture material, approval from course admin is required. 

## Epimetheus-Purple-8 Equipment Required  
Thingy:52  

## Epimetheus-Purple-9 Progress
* 14/05/2021 - Development of LIS3DH accelerometer drivers. 
* 16/05/2021 - Selection of appropriate machine learning algorithms.














  




