This wikipage is intended to provide guidelines on how to proceed with implementing modules for Repository Miner  (RM) and Visminer Dashboard (VD).

Once you have decided to engage in development, please, make sure that:

1. You have forked the "master" branch into a release candidate branch. You must name the new branch as to inform the new version number of the release, _e.g._, visminer_v1_0_0, visminer_v1_1_1, etc. The "vX_Y_Z" format corresponds to MAJOR_MINOR_PATCH:

* MAJOR version number changes whenever there is some significant change, _e.g._, a large change to a software package.
* MINOR version number changes when a new minor feature is introduced.
* PATCH version number changes when a new build of the software is released to correct small bugs.

2. Once you get your coding done, you will run testing steps to guarantee that requirements of functionality (does your implementation fulfills its intended purpose?) and quality (does your implementation causes other modules/functionalities to crash?) are met;  

3. After running all tests, you will require a pull-request to merge the resulting code with the "master" branch. One important step is to provide a very detailed description of your implementation, so that code peer reviewers can be fully instructed about what you have done. You will **NEVER** push code to "master" branch directly;

4. Even if you have been given rights to merge pulls, you will invite a reviewer to evaluate your implementation, _i.e._, do **NOT** merge your own pulls. A code reviewer will lay fresh eyes on your code and possibly spot flaws and propose improvements; 

5. Once the reviewer has provided his feedback by either accepting or rejecting your pull, you will close both your branch and pull-request;

6. If the pull is accepted, either you or the reviewer will merge the branch;

7. After merging your pull-request you will tag the master branch under the same version number originated by the execution of step #1. By doing so we will be able to keep full track of milestone/issues + version entries;

8. You will send a message to members of Visminer Group (visminer@googlegroups.com) to inform about the additions/modifications implemented by you.

If your intention is to contribute to Visminer Dashboard, plus to previous steps, please, make sure that:

1. You will avoid modifying existing perspectives. Instead, you must create a new one to implement all functionalities and visualizations you desire;

2. Once your code is merged and members of the group agree about merging your perspective with other existing one, you will start a new pull-request cycle to implement the necessary adaptations.    

We also would like to state that:

1. A richly detailed log about the rejection/acceptance of candidate pulls must be provided for historical purpose. GITHUB enables the addition of follow-ups to pull-requests;

2. Partial rejection/acceptance may occur and logs must be added as well to inform the parts that were rejected/accepted. The same branch can be reused to implement modifications prior to reissuing pull-requests;

3. You may push code directly to master if it is the case that a major bug is found and it prevents RM and VD from functioning. However, It is mandatory to avoid such situations to favor release candidate cycles if only minor bugs are found. If any, you will inform the members of the group about your decision.   