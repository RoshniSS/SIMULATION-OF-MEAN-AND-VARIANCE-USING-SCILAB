# SIMULATION-OF-MEAN-AND-VARIANCE-USING-SCILAB
Simulation of Mean and Variance using SCILAB: This experiment involves generating a set of random data samples using SCILAB and calculating their mean and variance. It helps analyse the average value, data distribution, and deviation of samples from the mean.
# AIM: 
To write a program for mean, variance and cross correlation in SCILAB and verify the output. 
# EQUIPMENTS Needed 
 Computer with i3 Processor 
 SCI LAB 
# Algorithm 
1. Define the Function: Specify the function you want to simulate. For example, 
f(x)=sin⁡(x)f(x) = \sin(x)f(x)=sin(x) or any other function. 
2. Generate Sample Points: Decide on the range and the number of sample points. Generate 
these sample points within the desired range. 
3. Evaluate the Function: Compute the function values at each of these sample points. 
4. Compute Mean, Variance and Cross Correlation: Use Scilab's functions to calculate the 
mean and variance of the computed function values. 
5. Display Results: Output the computed mean variance and Cross Correlation 
# PROCEDURE 
 Refer Algorithms and write code for the experiment. 
 Open SCILAB in System 
 Type your code in New Editor 
 Save the file 
 Execute the code 
 If any Error, correct it in code and execute again 
 Verify the generated results
# CODE
<pre>
clc;
clear;

// Input signals
x = [6 9 12 15 18];
y = [4 7 10 13 16];

// Number of samples
N = length(x);

// Mean
Mean_x = sum(x) / N;

// Variance
Variance_x = sum((x - Mean_x).^2) / N;

// Display only values
disp(Mean_x);
disp(Variance_x);

// Cross correlation
Rxy = xcorr(x, y);

// Cross-correlation waveform
figure();
plot(Rxy);
xlabel("Lag");
ylabel("Cross Correlation");
title("Cross Correlation Waveform");
xgrid();
</pre>
# CALCULATION 
<img width="844" height="1374" alt="image" src="https://github.com/user-attachments/assets/6af37b87-09f3-4ddb-b052-8cc4c059fd06" />
<img width="856" height="1328" alt="image" src="https://github.com/user-attachments/assets/bb401f93-bee4-4985-b5be-af511b648703" />

# MODEL GRAPH
<img width="1459" height="896" alt="image" src="https://github.com/user-attachments/assets/dc3ee32c-18fd-4b12-bc5c-7c27a970f3e2" />

# RESULT 
<img width="1280" height="680" alt="image" src="https://github.com/user-attachments/assets/02db467d-5a64-4220-993b-57b76d148a38" />

<img width="1573" height="514" alt="image" src="https://github.com/user-attachments/assets/29f5936a-a658-4487-88e6-eacb396ec03d" />
