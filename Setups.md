# Overview

* Setups are similar to loans but will also notify the user when a setup is upcoming in the next 30 minutes. This is useful for departments which have to do regular setups such as setting up AV equipment.

## Dashboard

* This the the overview of all setups currently in the inventory booking system. From here you can see what bookings are upcoming.

TODO: Picture of Setups Dashboard

## Creating a new setup

* When creating a new loan you will be presenting with the following model.

![Create Setup Model](https://github.com/Dragnogd/Inventory-Booking-System/assets/6664974/49f328e3-4ed7-44a0-b1c8-3daf770c2e7e)

* **Title:** A tile to easily identify the setup

* **Start Date/End Date:** From here you can specify the duration of the booking. This is also used to send setup reminder emails to the user and the users setting up the booking

* **User:** Select the user you are creating the booking on behalf of

* **Equipment:** This will list all assets that are currently avaliable for booking out. This will take into accounts bookings that are already in the system as well as overdue bookings which have not been returned. It will blocked out any assets being used for a setup

* **Location:** Here you can select what location the setup is taking place in.

* **Shopping Cart:** On the right hand side is the shopping cart. This will list all assets that have been included in the loan being created. If you make a mistake adding an asset, you can use the bin icon to remove it from the booking.

* **Save:** Once the loan is fully filled out, press the save button to create the booking. This will generate and send an email to the user.
