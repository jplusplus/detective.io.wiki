In this tutorial, we will use Detective.io to visualize the network around Carlos Slim’s family. Carlos Slim is an oligarch based in Mexico, whose tentacles extend to many facets of the Mexican society.

# Sign up or log in

The first step is to login or create an account. To create an account, go to detective.io/signup. You will need a valid email address. 
[![Signup](http://i.imgur.com/SsgHqv7.png)](http://i.imgur.com/SsgHqv7.png)
[![Account created](.png)](.png)
Detective.io will send you an activation link. Click on it to validate your account. 
[![Activate](http://i.imgur.com/lTLZAGC.png)](http://i.imgur.com/lTLZAGC.png)
[![Activated](http://i.imgur.com/ucWHtwo.png)](http://i.imgur.com/ucWHtwo.png)
You can then login at detective.io/login.
[![Login](http://i.imgur.com/7EZyNSv.png)](http://i.imgur.com/7EZyNSv.png)

# Create a data collection

You are now on your Dashboard, where you can start a new data collection. Click on “Create new data collection”.
[![Dashboard](http://i.imgur.com/iZPtpIK.png)](http://i.imgur.com/iZPtpIK.png)

# Choose a data structure template

At this step, we will choose the structure of the data collection. In this example, we will investigate Carlos Slim’s family and businesses. The template that includes these data models is Corporate Networks.
[![Choose template](http://i.imgur.com/X4AXkJH.png)](http://i.imgur.com/X4AXkJH.png)
Click “Customize” when you’re done.
[![Click Customize](http://i.imgur.com/HRAM27v.png)](http://i.imgur.com/HRAM27v.png)

# Customize the data structure

This step lets you see and customize your data structure. You see on the left panel what your data structure looks like. You can also modify the data structure. 
[![Edit data structure](http://i.imgur.com/pIHS4AO.png)](http://i.imgur.com/pIHS4AO.png)
In this case, we will add “Non-profit Organizations” to the data structure, because Carlos Slim uses them to extend his influence. To do so, click on “Add a new data model” on the right hand side.
[![Add data model](http://i.imgur.com/EwtLtbW.png)](http://i.imgur.com/EwtLtbW.png)
Type in “Non-Profit” as the name. 
[![Add non profit as name](http://i.imgur.com/5Z7XykB.png)](http://i.imgur.com/5Z7XykB.png)
The first property of this data model is the name, because all of the items “Non-Profit” must have a name (e.g “Carlos Slim Health Institute”). Add the other properties you will need for your investigation, such as “address”. For each new property, you need a data type. “Short text” is the default option.
[![Add address](http://i.imgur.com/WYErZcC.png)](http://i.imgur.com/WYErZcC.png)
Add also the date the Non-Profit was established as “date founded”. Here, change the data type to “date”.
[![Add founded](http://i.imgur.com/kDJ8eiu.png)](http://i.imgur.com/kDJ8eiu.png)
When you’re done, click “Save”.
[![Save](http://i.imgur.com/PVZpU6h.png)](http://i.imgur.com/PVZpU6h.png)
You now need to add the relationships between the Non-Profits and the other data model. We’ll start by adding a relationship for people who are on the board of an Non-Profit. Click “Add new relationship”.
Indicate what are the two data models linked by the new relationship. In this case, it will be “Person” and “Non-Profit”.
[![Add rel](http://i.imgur.com/9QLrTcn.png)](http://i.imgur.com/9QLrTcn.png)
Give a name to your relationship. Here, the name will be “Sits on the board”, because the relationship is from a Person to a Non-Profit. Think of it as the sentence “a **Person** _Sits on the board_ of a **Non-Profit** ”. The reverse relationship is the name for the relationship that goes in the opposite direction, from a Non-Profit to a Person. Let’s call it “Directors”.
[![Add names](http://i.imgur.com/RJgDMbk.png)](http://i.imgur.com/RJgDMbk.png)
Relationships can also have properties, called _fields_ . Let’s add “from” and “to” as the properties of this relationship, in order to indicate the dates when a person started to sit on the board of a Non-Profit and the date she resigned.
[![Add fields](http://i.imgur.com/Y4v3XV9.png)](http://i.imgur.com/Y4v3XV9.png)
Click “Save” when you’re done.
Let’s add a a new data model to our data structure before we get started, real estate.
[![Add real estate](http://i.imgur.com/qYmvLg1.png)](http://i.imgur.com/qYmvLg1.png)
And a few more relationships:
* Person owns Real Estate
* Company owns Real Estate
* Non-Proft owns Real Estate
* Person involved in Real Estate (with property “type of involvment”)
* Company involved in Real Estate (with property “type of involvment”)
* Non-Profit owns Non-Profit

[![final structure](http://i.imgur.com/178Lfwq.png)](http://i.imgur.com/178Lfwq.png)
Once you’re done, click “Describe”.

Don't worry too much about your data structure though, you can always change it later.

# Give a name to your data collection

You can now name your data collection and give it a cover picture. The cover picture must be hosted online already. In this case, we can take a picture from Wikipedia [at this address](http://upload.wikimedia.org/wikipedia/commons/b/b4/Carlos_Slim_Helu.jpg).
[![add name](http://i.imgur.com/qVSu09h.png)](http://i.imgur.com/qVSu09h.png)
You can also decide to make your data collection private.
When you’re done, click “Create the data collection”.
[![create data collection](http://i.imgur.com/w8xWqma.png)](http://i.imgur.com/w8xWqma.png)

# Add data

You’re now all set to add data.
Click “Add items”.
[![add items](http://i.imgur.com/LCjKbW2.png)](http://i.imgur.com/LCjKbW2.png)
We’ll start by adding Carlos Slim himself, so we choose “Person”.
[![add Carlos Slim](http://i.imgur.com/SQRn4tH.png)](http://i.imgur.com/SQRn4tH.png)
[![add Carlos Slim](http://i.imgur.com/uuSxpXD.png)](http://i.imgur.com/uuSxpXD.png)
You can add information about him in the field “Comment” or “Bio”. Each time you add a bit of information, make sure to indicate the source using the “Add sources” button to the right.
[![Add text](http://i.imgur.com/JRwuyP5.png)](http://i.imgur.com/JRwuyP5.png)
[![Add source](http://i.imgur.com/nctz46b.png)](http://i.imgur.com/nctz46b.png)
You can also add relationships with other people. Go down to “Is parent of” and add two of his sons, Patrick and Marco Antonio.
[![Add sons](http://i.imgur.com/kcm8EtY.png)](http://i.imgur.com/kcm8EtY.png)
You see that it automatically creates the files for Patrick and Marco Antonio below.
For each of the three, you can add a relationship with Grupo Carso, Slim’s main holding. Under “Is a Director of”, you can create “Grupo Carso”.
[![add Grupo Carso](http://i.imgur.com/MlYGZ6X.png)](http://i.imgur.com/MlYGZ6X.png)

# See the network

Once you have added information, you can click on “See in details” to go to the front-end of your data collection.
[![See in details](http://i.imgur.com/4jtv8NZ.png)](http://i.imgur.com/4jtv8NZ.png)
Click on “Network” to visualize the network.
[![Network](http://i.imgur.com/vy3plFA.png)](http://i.imgur.com/vy3plFA.png)
[![Network](http://i.imgur.com/OskW58A.png)](http://i.imgur.com/OskW58A.png)

# Invite co-workers

Adding data takes time. That’s why it’s easier to work as a team. To invite people, go back to your Dashboard by clicking on the menu on the left hand side.
[![Add collaborators](http://i.imgur.com/MWLdyti.png)](http://i.imgur.com/MWLdyti.png)
Click on Collaborators.
[![Collaborators](http://i.imgur.com/c1KF2fL.png)](http://i.imgur.com/c1KF2fL.png)
You can here invite people by adding their email addresses or their usernames.
[![Add collab](http://i.imgur.com/hNgRUdc.png)](http://i.imgur.com/hNgRUdc.png)
Once you have added a user, you can make it Admin, so that she can invite other users, or simply Contributor.
[![Add collaborators](http://i.imgur.com/KpUxceb.png)](http://i.imgur.com/KpUxceb.png)

# Investigate

You’re now all set to aggregate all the information you can find and explore the influence network you build! [See it here](https://www.detective.io/nkb2/carlos-slims-network/network/).
[![Network](http://i.imgur.com/trDtn1l.png)](http://i.imgur.com/trDtn1l.png)
You have more features to explore, such as importing CSV files, using the graph search engine or embedding the network visualizations. Stay tuned for the next tutorials!
