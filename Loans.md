# Overview

* Create a list of bookable assets between two time periods, either over part of the day or multiple days. Loans can be booked in advance or done when equipment is collected.

* Emails are sent to users when a new loan has been assigned to them, when the assets is overude and when the asset has been returned

* Loans can be booked out straight or away or made in advanced by marking it as a reservation

## Dashboard

* This the the overview of all loans currently in the inventory booking system. From here you can see what assets are currently out as well as assets that are overdue. From here you can also mark reservations as collected as well as make modifications to the original booking.

![image](https://github.com/Dragnogd/Inventory-Booking-System/assets/6664974/883028e9-ad94-4e50-b79b-ee954b6b7d99)

## Creating a new loan 

* When creating a new loan you will be presenting with the following model.

![Create Loan Model](https://github.com/Dragnogd/Inventory-Booking-System/assets/6664974/8f731969-62a7-4b6d-870a-0722f9c82def)

* **Start Date/End Date:** From here you can specify the duration of the booking. This is also used to decide when an overdue email is sent to the user

* **User:** Select the user you are creating the booking on behalf of

* **Equipment:** This will list all assets that are currently avaliable for booking out. This will take into accounts bookings that are already in the system as well as overdue bookings which have not been returned. It will blocked out any assets being used for a setup

* **Booking Type:** Here you can select whether the booking starts right away or whether it's for a future collection

* **Shopping Cart:** On the right hand side is the shopping cart. This will list all assets that have been included in the loan being created. If you make a mistake adding an asset, you can use the bin icon to remove it from the booking.

* **Save:** Once the loan is fully filled out, press the save button to create the booking. This will generate and send an email to the user.
