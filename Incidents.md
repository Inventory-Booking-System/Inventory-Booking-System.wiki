# Overview

* The Incident module is used when damage is caused to equipment. You can specify the cost of each type of equipment, as well as a group of people to notify when the damage occurs.

* A grand total of the damage to the equipment is calculated and emailed to the specified users.

* Once an incident has been resolved, you can close the ticket (optionally specifying the outcome of the incident).

## Dashboard

* This the the overview of all incidents currently in the inventory booking system. From here you can see outstanding incidents as well as resolving any incidents that have been completed.

TODO: Picture of Incident Dashboard

## Creating a new incident

* When creating a new loan you will be presenting with the following model.

![Create Incident Model](https://github.com/Dragnogd/Inventory-Booking-System/assets/6664974/a661bcad-0143-4517-8b3c-1905a0dc950f)

* **Title:** A tile to easily identify the setup

* **Start Date** From here you can specify the date & time that the incident occured

* **Distribution Group:** Select the group of users that should be notified via email of the incident

* **Location:** Here you can select what location the incident took place in.

* **Equipment Issues:** This will list all the various types of equipment that can be damaged along with the cost.

* **Evidence Link** A location linking to evidence of the incident. For example CCTV footage

* **Details** A description of the incident

* **Shopping Cart:** On the right hand side is the shopping cart. This will list all equipment issues that you have added. At the top it will calculate the total cost of the incident based on all the equipment that has been added. You can increment the same equipment type multiple times (for example if 5 keyboards have been damaged).

* **Save:** Once the incident is fully filled out, press the save button to create the incident. This will generate and send an email to the specified distribution group with a receipt of the damage.
