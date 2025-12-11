
# **KitVault — User Guide**

_KitVault_ is a small web application for managing your football kit collection.
You can add kits, upload or link images, view stats, and take a jersey quiz based on questions stored in MongoDB.

This guide explains how to use each part of the app.

## **Home Page**

The home page gives a quick introduction to the app and links you to the collection page.
Click “View My Kits” to get started.

<img width="1918" height="940" alt="image" src="https://github.com/user-attachments/assets/bb021728-5e62-4a8e-8023-1454e1305894" />


## **My Kits Page**

This is where all your kits appear. Each kit is shown as a card with its image, club, season and value.

From here you can:

* Add a new kit

* Open a kit to see its details

* Edit or delete a kit

* Use filters and sorting 

<img width="1919" height="940" alt="image" src="https://github.com/user-attachments/assets/a8ccbb8f-a857-451a-bcb0-b1bacfef6735" />


## **Adding a Kit**

Click _“Add Kit”_ to open the form.

<img width="235" height="107" alt="image" src="https://github.com/user-attachments/assets/73a6cd1a-3994-40fb-b4c4-8e8d25d89306" />


You can enter:

* Name

* Club

* Season

* Brand

* Player (optional)

* Condition

* Value

* Image

<img width="1019" height="952" alt="image" src="https://github.com/user-attachments/assets/a1deb52c-a9c2-4e7a-b589-c1b19bd99e98" />


The image field accepts:

* A file upload

<img width="914" height="338" alt="image" src="https://github.com/user-attachments/assets/5325fb10-0185-40e7-bacc-4a6da1feadfa" />


* A pasted image URL

<img width="901" height="224" alt="image" src="https://github.com/user-attachments/assets/6364aedb-b3cd-473f-b445-2ba9df369247" />


The app will automatically detect whether it’s a file path or an external link.

<img width="732" height="955" alt="image" src="https://github.com/user-attachments/assets/3195ed6c-3fce-4ce9-ae3a-7f3a595fdc5e" />

Click _Add Kit_ to add the kit to your collection.

<img width="893" height="131" alt="image" src="https://github.com/user-attachments/assets/7367992a-22d6-489d-a57e-0c4294d9bc0b" />


## **Kit Details**

Clicking on any kit card on the My Kits page will open its detail page. 

<img width="1895" height="964" alt="image" src="https://github.com/user-attachments/assets/318a617b-f68f-4953-8bf1-c52a9cb64393" />


Here you can:

* View a larger image

* Edit any field in the details of the kit

* Delete the kit

* Return to the My Kits page


<img width="913" height="766" alt="image" src="https://github.com/user-attachments/assets/2d90b904-c313-44d5-b050-b86b6a344a42" />

## Stats Page

The stats page gives a breakdown of your collection. It includes:

* Total number of kits

* Total estimated value

* Average value

<img width="448" height="421" alt="image" src="https://github.com/user-attachments/assets/3cc5163d-1cbb-4a05-928b-a0d21fc2254c" />

* Most common brand

<img width="452" height="269" alt="image" src="https://github.com/user-attachments/assets/d3b7d438-6238-414f-a146-222e2536de72" />

* Most valuable kit

<img width="421" height="637" alt="image" src="https://github.com/user-attachments/assets/68300419-db62-470c-8cf2-4d9b6c09df6a" />


* Distribution by club

<img width="404" height="594" alt="image" src="https://github.com/user-attachments/assets/64b7ae20-7de4-454f-b5dc-81553c8ad32c" />


* Kits per season (bar chart)

<img width="434" height="589" alt="image" src="https://github.com/user-attachments/assets/5fd4031f-25ea-4814-9b8a-a148cece8164" />


All data updates automatically when you add, edit, or delete kits.

## Quiz Page 

The quiz page loads 10 random multiple-choice questions from MongoDB and tests your knowledge of football kits.

<img width="1073" height="777" alt="image" src="https://github.com/user-attachments/assets/74e2c92a-b2af-4ae5-8247-9c34114e1ab0" />

### **How it works:**

* Each question has four options

* You get immediate feedback after selecting an answer

* A progress bar shows how far you are through the quiz

<img width="793" height="705" alt="image" src="https://github.com/user-attachments/assets/0bf91bac-c8ca-4526-a896-4bf58415d062" />

* At the end, you see your score and accuracy

<img width="955" height="445" alt="image" src="https://github.com/user-attachments/assets/7b4a6716-217c-46c2-9960-5d43b356a724" />

