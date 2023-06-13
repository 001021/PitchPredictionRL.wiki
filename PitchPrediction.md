
<p align="center"><img width="570" alt="image" src="https://github.com/001021/PitchPredictionRL/assets/75360915/609e82cd-4770-424d-b15a-782def482fb1"></p>

<div align='center'>
  <h1>⚾ Pitch Prediction</h1>
  <h3 align='center'>구종 예측 블라블라</h3>
  <br>

<a href="www.google.com">Youtube</a>
<p>
<p>
<a href="https://pitchingbaseball.duckdns.org">Website</a>

</div>



# Overview


## Brief description  
Hall of Fame outfielder and former Home Run King Hank Aaron once said:  
"_**Guessing what the pitcher is going to throw is 80% of being a successful hitter**_. The other 20% is just execution."  
  
This project aims to help batter's batting when they are in the plate by predicting the pitcher's next pitch through predicting the next pitch via a machine learning model** and **action recommendation via reinforcement learning.  
  
## Objective
The objective of this project is simple: Helping batters to improve their batting via predicting the next picth.

To accomplish this objective,  
1. We built machine learning models of every active MLB pitcher that predict the next pitch type of the pitcher.  
2. Based on the predicted result, we recommend the action that a batter should do via reinforce learning model.
3. Lastly, we provide a random video of the predicted pitch type that the pitcher throws.




## Expected effect
![image](https://github.com/001021/PitchPredictionRL/assets/94168462/55149946-4700-454d-9054-a95b0a5eaa63)

As we can see on the above graph, with the pitchers' evolution and the nature of the game (_even an MVP-level hitter can record a batting average of around .300, which means no matter how good the batter is, the pitcher wins 70% of the times_), batting average is constantly decreasing over the whole league.

We expect to batters improve their batting through our predictions and action recommendations.
# Key features


    Pitch prediction, Action recommendation, Video check

### Pitch prediction
* **Data used**    
    The MLB provides tons of pitch data freely.  
  
    We load those data through pybaseball library to do data analysis and predict the next pitch type through these data.  
  
![image](https://github.com/001021/PitchPredictionRL/assets/94168462/ba35016c-294a-44ef-adcf-2d73b92b3d6e)

* **Classifier Selection**  
    We tried 3 different classifiers – Gradient Boosting, Random Forest, Naïve Bayes Classifier.
    
    Above 3 classifiers mentioned, Gradient Boosting gives the best performance.  
  
    Gradient Boosting gives the best accuracy generally among the pitchers we’ve tested, especially when it comes to predict breaking balls (which has relatively small portion of a pitcher’s arsenal).  
  
    Tyler glasnow's confusion matrix (In order of gradient bossting, random forest, naïve bayes)
    
![image](https://github.com/001021/PitchPredictionRL/assets/94168462/88c9650e-6ebf-4d2b-8e2d-0aea26f27ced)

* **Feature selection**  
    First, we selected 10 features that are considered to be relative with pitch type in baseball common-sense and created 4 features.  
    _'balls', 'strikes','on_3b', 'on_2b', 'on_1b', 'outs_when_up', 'inning', 'pitch_number', 'score_difference', 'pre1', 'pre2', 'pre3', 'stand_L', 'stand_R'_  
  
    But we couldn’t find any significant correlation with pitch type through a correlation matrix.  
  
    Then, we tried Chi-Squared Test for feature selection.  
  
    It both selected only ‘balls’, ‘strikes’, ‘pre1’ --> but this only has led to lower performance of the models.  
  
![image](https://github.com/001021/PitchPredictionRL/assets/94168462/e1c715ae-c082-4d6b-99ac-96a8085aedd2) 
   
    After that, we only have chosen features that have p-value lower than 0.05 through Pearson’s correlation.  
  
    It still shows lower performance than the first one, but at least it showed better accuracy on most pitched pitch type. 
  
![image](https://github.com/001021/PitchPredictionRL/assets/94168462/c1cce3f8-0882-4fd0-a0e0-f0fe20629ba8)  
  
    But in most cases, models with the features that we’ve selected at first showed better performance overall.  
  
    So we trained the models for each pitchers with the features that we’ve selected at first.  

* **Model save & load**   
    After we trained each model for each pitchers, we saved the model with the player id at the server using Joblib library.    
  
    https://joblib.readthedocs.io/en/stable/  

## Reinforcement learning


    내용내용내용

## pitching motion detection (-> 영상 제공. 영어로 뭐라 해야될지 모르겠음.)


    내용내용내용

# System structure

<img width="800" alt="image" src="https://github.com/001021/PitchPredictionRL/assets/75360915/fa9ed2bc-6ac3-4ca3-adb7-fc036fcf826a"><br><br>


- [Frontend Server]  
    * The frontend server uses the React framework
    * Receives 12 game situation parameters from the user and sends them to the backend server
- [Backend Server]  
    * The backend server uses the Spring framework.
    * Proceed with verification of the value received from the front-end server
    * The backend server performs preprocessing on the received input values and sends them to the data processing server

- [Data Processing Server]  
    * Reinforcement learning, pitch prediction, and pitch tipping prediction are performed through the values ​​received from the backend server.


# User Interface
 - **Web**
<br>
<img width="800" height="700" alt="image" src="https://github.com/001021/PitchPredictionRL/assets/75360915/e4ccca4c-ef10-4e7f-a29d-0743d4c0ceaf">
<br>
<br>
<br>
<br>

 - **User Input**
> User needs to input the following baseball game situation:  
> Pitcher name, Strike count, Ball count, Base situation, Out count, Inning, Pitch count, Score difference, Last three pitches thrown
<br>
<img width="285" alt="image" src="https://github.com/001021/PitchPredictionRL/assets/75360915/fcb2c727-6379-40af-8791-69c6e0ef6722">
<br>
<br>
<br>
<br>


 - **Click Predict Button**
> Enter all the variable values regarding the game situation and click the pitch prediction button
<br>
<img width="201" alt="image" src="https://github.com/001021/PitchPredictionRL/assets/75360915/40b4bdd1-fe69-4004-8e75-3279fb5e2759"> 
<br>

<br>
<br>
<br>


 - **Result**
> The user can see three possible outcomes:  
> pitcher's next pitch prediction, recommended actions for the batter, and pitching motion analysis
<br>
<img width="482" alt="image" src="https://github.com/001021/PitchPredictionRL/assets/75360915/220493f2-9bd5-4e17-8707-a193ca915c39">
<br>

<br>
<br>
<br>

---




# Used library

### For the classification models
* **pybaseball**    
Used for collecting pitchers' data  
https://github.com/jldbc/pybaseball  

* **pandas**  
Used for data analysis  
https://pandas.pydata.org. 

* **scikit-learn**  
Used for model training  
https://scikit-learn.org/stable/  

* **Joblib**   
Used for model save & load  
https://joblib.readthedocs.io/en/stable/  
# Member Informaiton

김민준 - Web Server  
박준영 - Data Analysis  
윤주은 - Reinforcement Learning