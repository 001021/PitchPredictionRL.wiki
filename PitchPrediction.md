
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


* Brief description


    내용내용내용

* Objective


    내용내용내용



* Expected effect


    내용내용내용

# Key features


    내용내용내용

* Pitch prediction


    내용내용내용

* Reinforcement learning


    내용내용내용

* pitching motion detetcion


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

김민준
박준영
윤주은