Welcome to the LAB13 wiki!

a. Description about the ICP

--- The description of the ICP was to use a simple autoencoder-reconstructing the existing image, and apply a stacked autoencoder. Understanding the basics of autoencoder, roles of autoencoder in unsupervised learning, and various type that can be used.

b. Objective 

--- The objective of the autoencoder was to add additional hidden layer. After doing so make prediction on the test data and visualize one of the reconstructed version of the test, and visualize the same test data before reconstruction using Matplotlib. Then a denoising autoencoder was added to see if it would improve the results, and finally plot loss and accuracy using history object. 


c. Design/ implementation(include screenshots with explanations)

[Question 1, 2, and 4 images]
1. The autoencoder model is created using encoding dimension of 32 floats. Which was obtained from using compression factor of 24.5 with the assumption that the input is 784 floats. Then the encoded representation of the model is created and additional hidden layer is added by incrementing the encoding dimension by 32, with activation of 'relu'. The previous encoded layer is attached to it by passing to the next layer. Similarly adding additional layer to decoded portion of the code. Then the model is mapped into inputs for its reconstruction and compiled. Once the model is created the it is loaded into is appropriate train and test data. The X_train and X_test will need to be normalized and converted to float before reshaping it.  
![](https://github.com/irfancheemaa/LAB13/blob/main/screenshots/l.1.JPG)

2. The model is fitted using the train set and validated using the test set. The history is displayed for the model with no additional hidden layer and one with additional layer. We can see that the model does a better job at validating loss once additional layers are added.
![](https://github.com/irfancheemaa/LAB13/blob/main/screenshots/l.2.JPG)

3. First n is set to 5 for the range that will be used to look at the images. Encoder and decoder are created to check images against each other. Then a loop is generated go over the images and then pass in the test image to see the results. 
![](https://github.com/irfancheemaa/LAB13/blob/main/screenshots/l.3.JPG)

4. This is just basic images of the plot history. 
![](https://github.com/irfancheemaa/LAB13/blob/main/screenshots/l.4.JPG)

[question 3 ,2 and 4 images]

5. Only thing new added was the denoising and the previous code stayed the same. The purpose of of adding the denoising is to force the autoencoder to learn useful features by adding random noise to its inputs and making it recover the original noise free data. 
![](https://github.com/irfancheemaa/LAB13/blob/main/screenshots/dn1.JPG)

6. The images shows the test image by looping through n numbers of time. 
![](https://github.com/irfancheemaa/LAB13/blob/main/screenshots/dn2.JPG)


7. Visualizing the results and graphing it.
![](https://github.com/irfancheemaa/LAB13/blob/main/screenshots/dn3.JPG)
![](https://github.com/irfancheemaa/LAB13/blob/main/screenshots/d4.JPG)


d. Video link 

----https://umkc.hosted.panopto.com/Panopto/Pages/Sessions/List.aspx#folderID=%2234cb76b4-a97e-4230-a18f-a96e01768c30%22

e. Conclusion 

i. What you have learned from the ICP

--- From this ICP I learned why a denoising autoencoder is used. The purpose of the denoising autoencoder is to force the autoencoder to learn useful features by adding random noise to its inputs and making it recover the original noise free data. Also the main point I took away from this ICP was that encoder compress the input and produce the code and the decoder reconstructs the input only using this code. 

ii. What the challenges you have faced

--- Had few issues how to setup the testing of the data.

