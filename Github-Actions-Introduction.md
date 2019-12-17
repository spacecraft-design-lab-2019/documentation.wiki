# **GitHub Actions Introduction**
***
## What are GitHub actions?
GitHub actions allow for certain actions in the repository to be automated. The actions are triggered by an event ([possible events](https://help.github.com/en/actions/automating-your-workflow-with-github-actions/events-that-trigger-workflows)) and allow for various things to be done. For example, you could have a pull request automatically be generated when "push -f" is in the commit message. 

Much more detailed information can be found [here](https://help.github.com/en/actions) for how to use actions effectively. I am only going to be including details about the files written for this project in the GNC and FSW repositories. 

## How are we using them?
### GNC Repository
In the GNC repo we are using GitHub actions to ensure that our changes are backwards compatible with previously written functions and tests. In addition, if tests have been written for new functions it will make sure those pass as well. 

Currently there is on GitHub action enabled on the repository that occurs on two different events. The location of the file is [here](https://github.com/spacecraft-design-lab-2019/GNC/blob/master/.github/workflows/pythonpackage.yml) and I will go through some of the lines below. 

The **event triggers** are denoted on line 4: `on: [push, pull_request]`, this tells GitHub to run this action when a push is made to a branch or when a pull request event is triggered. **Note:** a pull request event doesn't just include creating it, it also includes editing it, so if additional changes are made to the request it will be checked again. 

When the event is triggered, GitHub sets up a VM running `runs-on: ubuntu-latest` and `python-version: [3.6]`. Note, multiple versions of python could be tested if wanted, thus the matrix line, however, this isn't needed for this project. 

The VM then checks out the branch, `- uses: actions/checkout@v1`, and setups Python `uses: actions/setup-python@v1`. Next, to be able to run the packages we need on the branch, it runs 
```
run: | 
    python -m pip install --upgrade pip 
    pip install -r requirements.txt
```
which installs all dependencies from the [requirements.txt](https://github.com/spacecraft-design-lab-2019/GNC/blob/master/requirements.txt) file. **NOTE:** This means you MUST add new dependencies to this file in order for things to pass. 

Lastly, the action runs pytest:

```
run: |
    pip install pytest
    pytest
```
where if any pytests in the repository fails, the commit/pull request will show up as a fail.

**Expected Results for GNC Folder**
When a push/pull request event is triggered you should see a green check mark if things **pass** next to the appropriate place. For a push request check the commit list. For example, 

![](https://github.com/spacecraft-design-lab-2019/documentation/blob/master/GNC/Images/commitex.JPG)

the green check can be seen in the image above showing that the pytests all passed for the commit. 

If things **fail** you should see a red X. An example can be seen below with the red X. 
![](https://github.com/spacecraft-design-lab-2019/documentation/blob/master/GNC/Images/fail_ex.JPG)

Pull requests operate similarly. Make sure that when you create the pull request you wait until the checks pass before pushing to master. The status of the actions will be in the pull request details (don't have example as there are no open pull requests currently but it is in your face). This will help ensure our old code does not break. 
