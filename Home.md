
# **KitVault — User Guide**

_KitVault_ is a small web application for managing your football kit collection.
You can add kits, upload or link images, view stats, and take a jersey quiz based on questions stored in MongoDB.

This guide explains how to use each part of the app.

**## Home Page**

The home page gives a quick introduction to the app and links you to the collection page.
Click “View My Kits” to get started.

**## Collection Page**

This is where all your kits appear. Each kit is shown as a card with its image, club, season and value.

From here you can:

* Add a new kit

* Open a kit to see its details

* Edit or delete a kit

* Use filters and sorting 

**## Adding a Kit**

Click _“Add Kit”_ to open the form.

You can enter:

* Name

* Club

* Season

* Brand

* Player (optional)

* Condition

* Value

* Image

The image field accepts:

* A file upload

* A pasted image URL

The app will automatically detect whether it’s a file path or an external link.

Click Save to add the kit to your collection.

**## Kit Details ##**

Clicking on any kit card on the My Kits page will open its detail page.

Here you can:

* View a larger image

* Edit any field in the details of the kit

* Delete the kit

* Return to the My Kits page

**## Quiz Page ##**

The quiz page loads 10 random multiple-choice questions from MongoDB and tests your knowledge of football kits.

### **How it works:**

* Each question has four options

* You get immediate feedback after selecting an answer

* A progress bar shows how far you are through the quiz

* At the end, you see your score and accuracy
