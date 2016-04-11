Welcome to the RallyRuleBasedReminder wiki!

I have created this tool for my RallyDev based agile project. 

I have noticied that my team has spent considerable amout of time to figure out missing information in Rally defects. Either found in iteration was missing or release name was missing or testcase script was missing. 
SQE team also had complaints that developer forgot put 'fixed in build' value or 'resolution description' for fixed defects.

I created a rule based tool which can be used for any rally based project to manage all these which is kind of briging productivity down.

This is how rule file looks like.

<span>
DEFECT_STATE == FixMade AND (RESOLUTION == BLANK OR RESOLUTION_DESCRIPTION == BLANK),Resolution should not be blank when state is fix made
DEFECT_STATE == FixMade AND FIXED_IN_BUILD == BLANK,Found In Build should not be blank when state is fix made
</span>

Output of this rally issues will be emailed to a group or individual emails as per your configuration.
Please check sample rule file in project directory for more on it.

Above is the primary problem i tried to fix with this project, however it can also consider many other elements. It can go over project, child projects and releases. 
You can schedule it to run specific time of day for every working day. 
It can consume different group set(rules by email group).

