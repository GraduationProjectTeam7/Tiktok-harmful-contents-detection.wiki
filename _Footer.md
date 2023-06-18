# Our Goal

* Classify and block TikTok harmful content.

![image](https://github.com/GraduationProjectTeam7/Tiktok-harmful-contents-detection/assets/130433286/cf10fe43-3b53-4332-9602-1c17358d6c0d)

Recently, as the number of tiktok users increases, stimulating content is increasing. Adults as well as teenagers are indiscriminately exposed to such stimulating content. We want to encourage a correct video media culture by filtering harmful content on TikTok in real time.



# Used technology in project
* HOG(Histogram of Oriented Gradients)

![image](https://github.com/GraduationProjectTeam7/Tiktok-harmful-contents-detection/assets/130433286/4525830d-97b3-486d-a9c1-633a98877978)
![image](https://github.com/GraduationProjectTeam7/Tiktok-harmful-contents-detection/assets/130433286/03318e79-ba4f-46de-bd60-af4f3c9b7e63)

HOG is a feature extraction algorithm used in the field of computer vision. It is used to simplify images and express features by extracting edge (boundary) and direction information from an image and discarding irrelevant information. HOG extracts features by focusing on the direction of the pixel area instead of the pixel values of the image, so it can express the shape and structure of an object well.

* Convert RGB to HSV 

![image](https://github.com/GraduationProjectTeam7/Tiktok-harmful-contents-detection/assets/130433286/57229bc5-bee8-4718-a4fc-ee1ff8d8fe9e)

It takes an RGB image as input and converts it to an HSV image using OpenCV. In HSV images, H stands for Hue, S stands for Saturation, and V stands for Value.

* HOI(Human Object Interaction)

![image](https://github.com/GraduationProjectTeam7/Tiktok-harmful-contents-detection/assets/130433286/c3d7b41a-6dcc-42fc-87cf-72353ef6e916)

Unlike conventional object detection, HOI detection detects human-object interaction. On the left, object detection simply finds objects or people and classifies them, while on the right, HOI detection adds a process of localizing and classifying objects and people and then finding interactions between them, that is, interaction associations. 

![image](https://github.com/GraduationProjectTeam7/Tiktok-harmful-contents-detection/assets/130433286/b8b7c181-4820-423b-bbc8-34738b0ed43b)

In our project, features that convert RGB to HSV and triples that represent interactions between people and objects with HOI are combined to form a single feature vector.

* SVM(Support Vector Machine)

![image](https://github.com/GraduationProjectTeam7/Tiktok-harmful-contents-detection/assets/130433286/cf0f0ac1-758d-4bce-b8d6-05278082cae1)

Train a binary classification model by inputting the generated feature vectors into a SVM model.

# Overall structure

![image](https://github.com/GraduationProjectTeam7/Tiktok-harmful-contents-detection/assets/130433286/e571db89-4369-4df3-866f-e54abdaa6916)

# Plan

![image](https://github.com/GraduationProjectTeam7/Tiktok-harmful-contents-detection/assets/130433286/d2005d78-6102-4cd2-83eb-f89bfca45a2d)

# Members
| 이름 |   학번   |  e-mail  |
|------|---|---|
|Kim Yuheun|202035511|shelly7610@naver.com|
|Park Minseo|202035520|m950312@gachon.ac.kr|
|Kim Rina|202135720|krn2363@gachon.ac.kr|
|Kim Yerim|202135740|yeye0923@gachon.ac.kr|
|Baek Chaeyoon|202135779|tia510@gachon.ac.kr|