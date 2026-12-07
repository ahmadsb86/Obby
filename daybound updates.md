updates to daybound:
add bump mode where you type an overdue task, and it schedules it for today-today

ras mode should reassign a task to a different label (ras eca task1 should label task1 with eca). you should also be able to ras an lt task but it must then be of the form: ras <new_label> <task_name> <deadline_identifier>  where <deadline_identifier> should be something like dec5-dec12 or tmrw.

when inside any mode such as bump mode, ras mode, rename mode, etc the app should display an task id with every task (t1, t2, ... etc). Then the user should be able to reference tasks by their task id instead of their full name. so you should be able to do something like res t3, t18, t4. 

add tod shortcut for today, and nov5 as a shortcut for November 5 (basically dont require a space between month abbreviation and date)

j-dates and calculated dates: if you type jtod, jtmrw, jdec3 or j with any date, it should make it a single day task that starts and ends on that date. A number before a date such as 2dec5 should make it end on dec5 and last 2 days (Dec 4 - Dec 5).

res mode should autoclose (go out of res mode) after you res something and should  have comma seperation to res multiple tasks in one go.

session planning: typing just se and pressing enter should toggle seshion planning. when seshion planning is enabled, the calander should be replaced with a little board with tasks for the current worksession. You should be able to pull in/out  (in a toggle-like fashion) tasks from the main task list by doing se <task_name>. You should also be able to add new seshion local tasks that aren't in the main task list by typing sen <task_name>. Seshion tasks should never be synced to calendar in any way. Sec should clear the seshion tasks. Only allow seshion commands if session planning is enabled and the board is currently being showed. 



highlight shit due today in yellow if they are p1 (priority 1). Yellow + Red highlight should give Purple.

session plan:
math hw (ideal in dorm)
demaine winternship
course selection
brainstorm $900

