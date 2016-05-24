# Welcome to the endSemProj_NUCoins wiki!

**Requires Node.js.**

**Live Link**
https://nustcoin.firebaseapp.com/

**General Information**

Our system asks for your email ID, after it checks it against the existing email ID’s in our database. You’ll fall under one of the following cases:
•	Your email is invalid: It means that your email doesn’t exist in our database. You are not allowed to use our website because you’re not a part of NUST. 
Note:  Currently only a few email ID’s have been added to the system for testing. You’ll find the list at Appendix A.

•	Your email has been accepted: This case has the following sub-cases:
a)	Your account exists: You have used this website before and you’re asked to enter your password. You can login after entering the correct password and pressing “login”.
b)	Your account doesn’t exist: You are asked to enter your first, last name, gender as well as the password that you’d like to use in the future. After pressing “Go”, you are redirecting to your homepage and you can login next time using case a.

### What to expect after logging in?
 Our website “NUCoins” has three different views.
Note: You can only have one of the three views depending on which category you belong to. For now, only a limited number of email ID’s have been added in our database for testing purposes. To check which category you belong to, please consult the list at Appendix A.
## 1.	Student View: 
In this view you’ll be able to:
a)	Send Coins to one of your NUSTIAN friends (any other student at NUST who has registered himself on NUCoins)
b)	Send coins to a Vendor at NUST. This is only for purchasing an item from the cafeteria/shop.
c)	You can receive NUCoins from an admin or a student. 
d)	Buy a ticket of one of the upcoming events being shown on the “Events” Page. NUCoins will be transferred to the society/event representative and you’ll get a receipt as a proof. It will also show up in your transaction history. You can show the take a picture of that record and show it to the concerned person before entering in the event. (as a part of ticket check)
e)	If you have lots of NUCoins in your account and you wish to get them converted into Cash, you can withdraw any amount you like provided that it doesn’t exceed your existing balance. You can do this on the Withdrawal page. You’ll be asked to enter your password as well the name of the beneficiary. You yourself could be the beneficiary or you could make the receipt on someone else’s name. You can use that receipt to get Cash from any exchange booth at NUST.
Note: You won’t be provided with any cash since this system hasn’t been deployed yet.

f)	 Past events will get deleted on pressing “update events” button on the events page.
g)	See your balance on your homepage.
h)	If your balance is insufficient to perform a, b or c, you can recharge your account using a special code. You can buy it from the exchange booth at your department at NUST. You can buy codes worth 300PKR to 1500PKR. 
Note: For testing purposes, we’ll provide you with the codes for free.
i)	You’ll be able to look at “About us” and “FAQs” page while you’re logged in as well as when you’re not logged in.
j)	You’ll be able to edit your Profile. You can change your first or last name as well as your password on the “Profile” page. You’ll have to enter your old password as well the new password you’d like to change it to. The update button will only work if you’ve entered the correct old password. This protects you from someone else changing your password if you forgot to logout and the session hasn’t expired yet.
k)	You can rate the website out of 10. You can do this on your profile Page. When you press logout, you’re given an option to rate before logging out.
l)	You can see recent events on your homepage.
m)	You can also see your recent Transactions on your homepage which will involve Recharging, withdrawal, receiving as well as sending NUCoins.
n)	On clicking “Transaction Details” button on the homepage, you can see all the transactions you’ve done.

## 2.	Admin View: 
Note: This view has been made for all the lecturers at NUST
In this view you’ll be able to:
o)	Award Coins to one of your students at NUST.
p)	See your balance on your homepage.
q)	If your balance is insufficient to perform a, b or c, you can recharge your account using a special code. You can buy it from the exchange booth at your department at NUST. By this recharge method, the university will give you funds for providing students with an incentive.
Note: For testing purposes, we’ll provide you with the codes for free.
r)	You’ll be able to look at “About us” and “FAQs” page while you’re logged in as well as when you’re not logged in.
s)	You’ll be able to edit your Profile. You can change your first or last name as well as your password on the “Profile” page. You’ll have to enter your old password as well the new password you’d like to change it to. The update button will only work if you’ve entered the correct old password. This protects you from someone else changing your password if you forgot to logout and the session hasn’t expired yet.
t)	You can rate the website out of 10. You can do this on your profile Page. When you press logout, you’re given an option to rate before logging out.
u)	You can view the top 2 frequent users of NUCoins on your homepage. 
v)	You can also see the Average Rating of the website as well as the number of people who rated the website on your home page.
w)	You can also see your recent Transactions on your homepage which will involve Recharging as well as sending NUCoins.
x)	On clicking “Transaction Details” button on the homepage, you can see all the transactions you’ve done.


## 3.	Vendor View: 
In this view you’ll be able to:
a)	Receive Coins from NUSTIAN students for your products.
b)	If you have lots of NUCoins in your account and you wish to get them converted into Cash, you can withdraw any amount you like provided that it doesn’t exceed your existing balance. You can do this on the Withdrawal page. You’ll be asked to enter your password as well the name of the beneficiary. You yourself could be the beneficiary or you could make the receipt on someone else’s name. You can use that receipt to get Cash from any exchange booth at NUST.
Note: You won’t be provided with any cash since this system hasn’t been deployed yet.
c)	See your balance on your homepage.
Note: For testing purposes, we’ll provide you with the codes for free.
d)	You’ll be able to look at “About us” and “FAQs” page while you’re logged in as well as when you’re not logged in.
e)	You’ll be able to edit your Profile. You can change your first or last name as well as your password on the “Profile” page. You’ll have to enter your old password as well the new password you’d like to change it to. The update button will only work if you’ve entered the correct old password. This protects you from someone else changing your password if you forgot to logout and the session hasn’t expired yet.
f)	You can rate the website out of 10. You can do this on your profile Page. When you press logout, you’re given an option to rate before logging out.
g)	You can also see your recent Transactions on your homepage which will involve Withdrawal as well as receiving NUCoins.
h)	On clicking “Transaction Details” button on the homepage, you can see all the transactions you’ve done.

     

**## # ## Transaction Rules**

### Following are valid transactions:
•	Student ->Student (Student to Student)
•	Admin ->Student (Admin to Student)
•	Student->Vendor (Student to Vendor)


 Pages 
•	Transaction details page: Shows you your transaction history. Each transaction comprises of a Title, description, Date, Time and Amount. 
•	Events Page: Lists all the upcoming events along with their ticket prices. Each event has a clickable link to a details page as well as a ‘Buy ticket’ button.
•	Events Detail Page: The details page is specific to the event. 
•	Profile Page: The input fields on first and last name are auto filled on this page. You can update your profile. You can also update your password after entering your old password.
•	Withdrawal Page: You can withdraw a minimum of 10PKR (1PKR =NUC) by filling a small form that includes your password, amount, name of beneficiary.
•	Homepage:
1.Student View
•	Transfer option
•	List of top 5 recent Transactions
•	List of recent events
•	Current Balance
•	Transaction History Button
•	Recharge account via code option
2.Admin View
•	Transfer option
•	List of top 5 recent Transactions
•	Current Balance
•	Transaction History Button
•	Recharge account via code option
•	List of top 2 most frequent users
•	Number of users who rated the website
•	Average rating of the website

3.Vendor View
•	List of top 5 recent Transactions
•	Current Balance
•	Transaction History Button
