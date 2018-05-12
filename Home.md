Welcome to the RallyRuleBasedReminder wiki!

I have created this tool for my RallyDev based agile project. 

I have noticed that my team has spent a considerable amount of time to figure out missing information on Rally defects. Either 'found in iteration' was missing or 'release' name was missing or 'testcase script' was missing. 
SQE team also had complaints that developer forgot to put 'fixed in build' value or 'resolution description' for fixed defects.

I created a rule-based tool which can be used for any rally based project to manage all these, the tool can work with any set of rules you are following in your rally project. 
It uses one of valid rally account and makes API calls to fetch details. Further, it processes those details to match with your rule if there are issues it will send email to a group for whatever issues are found.

This is how rule file looks like.

<span>
(DEFECT_STATE == FixMade AND (RESOLUTION == BLANK OR (RESOLUTION != BLANK AND RESOLUTION_DESCRIPTION == BLANK))),Resolution details should not be blank when state is fix made

DEFECT_STATE == FixMade AND FIXED_IN_BUILD == BLANK,Found In Build should not be blank when state is fix made
</span>

The output of this rally issues will be emailed to a group or individual emails as per your configuration.
Please check sample rule file in project directory for more on it.

Above is the primary problem I tried to fix with this project, however, it can also consider many other elements. It can go over a project, child projects and releases. 
You can schedule it to run specific time of day for every working day. 
It can consume different group set(rules by email group).

