Hey, friends with small-ish children!  I made an app!!

I'm sure all your children just do their chores consistently without complaining or arguing, but I confess that mine didn't.  We didn't expect much of them--just to clean up around the house (all the mess being theirs).  They had to get their cleaning done before they watched their shows for the day.  But we had so much fighting!

A lot of it stemmed from the fact that the older children were pretty good at cleaning, but the younger ones were much harder to motivate.  The older ones understandably felt they shouldn't have to do all the work, but had trouble getting the younger ones to do their share.

So I came up with an idea for an app that would automatically assign chores to each kid based on their abilities and preferences and give some token reward for doing work.  This is the result.

The primary help was in separating responsibility so that if one child didn't do their work, the others didn't suffer, but it's also helped them take ownership of their chores and feel more in control of the assignments.  Instead of having to pull teeth in order to get the floor clean each day, we now have that, plus kids cleaning bathrooms, taking care of our chickens, mopping, etc.  I hope it can help you the same way!

# Installation
At the moment, my app is only available on a desktop, i.e. not a mobile phone.  One day I hope to publish at least an Android app, but for now you gotta actually open the laptop.

1. Download Java (if you don't have it already or aren't sure).  Go to [www.java.com](www.java.com) and click "Download".  The web site will pick the installer you need.  Agree to the license and install it.
2. Download the app.  Go to [the Releases page](https://www.github.com/Updownquark/Chores/releases) and download the latest.

Double-click the .jar file and the app will launch.
# Initial set-up
Now it's time to set up some chores and introduce the app to your kids!
## Jobs (Chores)
Select the "Jobs" tab.  This tab should already have some sample jobs you can select from, and you're free to add your own.

Each Job has a few fields that affect which workers (kids) can take them and what they're worth.
* **Points** Each job is worth a certain number of points.  This is typically based on how difficult the job is as well as how valuable (to you, the parents) it is to have it done.
* **Min/Max Level** Each worker is assigned a level, and these fields make sure that, for example, small children aren't assigned jobs they can't handle.
* **Frequency** How often the job should get done.  This affects how often the job will be assigned to anyone.
* **Priority** If there are more jobs that your workers can do, this will help make sure that important ones get done.
* **Active** Inactive jobs will never be assigned.  So, for example, you can un-check the active box for "Mow the Lawn" during the winter when the grass doesn't grow.
* **Last Done** This is the time of the assignment where the job was last completed.  If you end up doing the job yourself, you can change this date.
* **Inclusion Labels** If this is specified, only workers that have **at least one** of these labels will be assigned this job.
* **Exclusion Labels** If this is specified, only workers that have **none** of these labels will be assigned the job.

## Workers (Kids)
Select the "Workers" tab.  This is where you enter the kids you want to assign chores to.

Each Worker has a few fields that tell the app what they can handle.
* **Level** A worker will never be assigned jobs with a min level above this or a max level below this.
* **Ability** This is how much work the app should automatically assign them (see the Points column in the Jobs tab).
* **Labels** Allows or prevents assignment of chores with relevant Inclusion or Exclusion Labels.
* **Excess Points** This is the number of points that the worker has accumulated beyond what was expected of them.
* **Job Preferences** This allows each worker to decide how much they prefer a given job over others.  The scale is 0 to 10.
  * The preferences are all relative--if the worker marks 0 or 10 against all jobs, this is equivalent to having no preference.  It's not possible to use this feature to be assigned less work.

## Assignments
Now it's time to put 'em to work!  Select the "Assignments" tab and click "New Assignment".

The app will go through the list of chores, selecting a worker to assign them to.  Chores that are long overdue will be assigned over ones that have been done more recently.  Workers that prefer a given job will tend to be assigned that job more often than workers who prefer other jobs, but the assignment is random, and unless an assignment is excluded by level or label, there's always a possibility that any job will be assigned to any worker.  The idea is that everyone should learn to do everything at some point, but it's all changeable after the fact.

After the assignment is made, the negotiating begins!
If 2 children want to trade assignments, this can be done by selecting the assignment in the list, clicking the red "X", and adding the new assignment by selecting the worker and job in the combo boxes at the bottom.

If a child wants more points, they can choose assignments that the app did not give them using these combo boxes.

## New Assignments
The app doesn't much care how often new assignments happen.  We do them weekly.  When it's time for a new batch, go through the previous assignments and enter the completion.  This is how many of the points the job could be worth that the worker has earned.  A well-done job would be worth all the points.  A half-[REDACTED]ed job would be worth half or less.  There's nothing to prevent the number being more than the job is worth, in the case of an above-and-beyond job.

If a worker has completed less work than their expected "Ability", they may be assigned more work in the new assignment.  If they've done more than their ability, they may be assigned less work in the new assignment.

After the Completion column is filled out, click "New Assignment".  The app will:
* modify the Last Done time of each job that was completed, setting it to the assignment date.
* modify each worker's points.  Each worker will be given the points they completed and subtracted their "Ability", or the points that they were expected to do.
* create a new batch of assignments.

# Points
Instead of allowing the worker to receive fewer and easier assignments, points can be redeemed for resources.  In the "Resources" tab, add resource types to redeem points for and their rate and unit.
In my family, kids are allowed to redeem their excess points for money ($0.20 per point) or screen time (2 minutes per point).  Other ideas:
* Candy (e.g. 3 skittles per point, or 10g Added Sugar if you want to be scientific)
* Special trips (e.g. 50 points is worth a trip to Chuck-E-Cheese, 25 points is worth a one-on-one parent date at an ice cream shop)
* Anything else you can think of.

To redeem points (or award them e.g. for good behavior), select the worker in the "Workers" tab and select the "Points" tab at the bottom.
Select the resource to redeem points for and the number of points to redeem, and click "Redeem Points".

The "Points" sub-tab also shows a full history of a worker's points--every time points are awarded or deducted, an entry is added to this table.  This provides more understanding about what the app is doing and verifies to the worker that their points are fully accounted for.  For example, if after an assignment a child objects, "WHAT!!! There's no way I only have 5 points left!!!" this tab can show them how their points have changed over time.

# Down the pipe
I want to add history on who did what job last just for clarity.

Feel free to suggest other features on the [Issues](https://www.github.com/Updownquark/Chores/issues) page.