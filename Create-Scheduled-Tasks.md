The Inventory Booking System uses background tasks to perform jobs such as 
sending emails.

# Task Scheduling on Windows

## 1) Create the Queue Task

We'll configure the Queue Task to run continuously, attempting to start every 
5 minutes if not already running.

1. From the **Start** menu, open **Task Scheduler**

2. In the pane on the left, select **Task Scheduler Library**, then in the 
**Actions** pane, click **Create Task**

3. In the **Create Task** window on the **General** tab, enter `Inventory Booking System Queue` in the **Name** box

4. On the **Triggers** tab, click **New**

5. In the **New Trigger** window, under **Settings**, select **Daily**

    Under **Advanced settings**, check **Repeat task every** and change the 
    dropdown to **5 minutes**

    Click **OK**

6. On the **Actions** tab, click **New**

7. In the **New Action** window, enter the path to your `php.exe` in the 
**Program/script** box, e.g. `C:\PHP\8.1\php.exe`

    Enter `artisan queue:work` in the **Add arguments** box

    Enter the path to your Inventory Booking System directory in the 
    **Start in** box, e.g. `C:\inetpub\inventory-booking-system\`

    Click **OK**

8. In the **Create Task** window, on the **Settings** tab, ensure the **If the
task is already running, then the following rule applies** option is set to 
**Do not start a new instance**

    Click **OK** to create the task

## 2) Create the Schedule Task

The Schedule Task performs operations such as creating emails for overdue
bookings, which are then sent by the queue task.

We'll configure the schedule task to run every minute.

1. From the **Start** menu, open **Task Scheduler**

2. In the pane on the left, select **Task Scheduler Library**, then in the 
**Actions** pane, click **Create Task**

3. In the **Create Task** window on the **General** tab, enter `Inventory Booking System Schedule` in the **Name** box

4. On the **Triggers** tab, click **New**

5. In the **New Trigger** window, under **Settings**, select **Daily**

    Under **Advanced settings**, check **Repeat task every** and enter 
    **1 minute** in the dropdown box

    Click **OK**

6. On the **Actions** tab, click **New**

7. In the **New Action** window, enter the path to your `php.exe` in the 
**Program/script** box, e.g. `C:\PHP\8.1\php.exe`

    Enter `artisan schedule:run` in the **Add arguments** box

    Enter the path to your Inventory Booking System directory in the 
    **Start in** box, e.g. `C:\inetpub\inventory-booking-system\`

    Click **OK**

8. In the **Create Task** window, on the **Settings** tab, ensure the **If the
task is already running, then the following rule applies** option is set to 
**Do not start a new instance**

    Click **OK** to create the task