# **GitHub Actions Introduction**
***
## What are GitHub actions?
GitHub actions allow for certain actions in the repository to be automated. The actions are triggered by an event ([possible events](https://help.github.com/en/actions/automating-your-workflow-with-github-actions/events-that-trigger-workflows)) and allow for various actions to be achieved. For example, you could have a pull request automatically be generated when "push -f" is in the commit message. 

To find more detailed information on actions that can occur look [here](https://help.github.com/en/actions/automating-your-workflow-with-github-actions/using-actions-from-github-marketplace-in-your-workflow) to help your search. 

Much more detailed information can be found [here](https://help.github.com/en/actions) for how to use actions effectively. I am only going to be including details about the files written for this project in the GNC and FSW repositories. 

## How are we using them?
### GNC Repository
In the GNC repo we are using GitHub actions to ensure that our changes are backwards compatible with previously written functions and tests. In addition, if tests have been written for new functions it will make sure those pass as well. 

Currently there is one GitHub action enabled on the repository that occurs on two different events. The location of the file is [here](https://github.com/spacecraft-design-lab-2019/GNC/blob/master/.github/workflows/pythonpackage.yml) and I will go through some of the lines below. 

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

### Groundtruth-Simulator Repository
In the Groundtruth-Simulator repo we are using GitHub actions to ensure that our changes are backwards compatible with previously written functions and tests (both verification (pytests) and validation (sim runs). In addition, if tests have been written for new functions it will make sure those pass as well.

Currently there are two GitHub action enabled on the repository that occur on two different events. The location of the files are [here for pytest checks](https://github.com/spacecraft-design-lab-2019/groundtruth-simulator/blob/master/.github/workflows/pythonpackage.yml) and [here for validation checks](https://github.com/spacecraft-design-lab-2019/groundtruth-simulator/blob/master/.github/workflows/validation.yaml). The pytest file is the same as the GNC folders action. Please see above for description on that GitHub action. Below I will talk about the validation file which creates artifacts from testing to help reviewers. Specifically, I will talk about lines that are new from the pytest file so if something doesn't make sense check above first.

The **event triggers** are denoted on line 3: `on: [pull_request]`, this tells GitHub to run this action when a pull request event is triggered. **Note:** a pull request event doesn't just include creating it, it also includes editing it, so if additional changes are made to the request it will be checked again. This event only runs for a pull request because comments are written to the request and artifacts need to be saved to the PR. 

When the event is triggered, GitHub sets up a VM running `runs-on: ubuntu-latest` and `python-version: [3.6]`. Note, multiple versions of python could be tested if wanted, thus the matrix line, however, this isn't needed for this project. 

Requirements for FSW are in  [requirements.txt](https://github.com/spacecraft-design-lab-2019/groundtruth-simulator/blob/master/requirements.txt) file. See GNC section for how this is used. **NOTE:** This means you MUST add new dependencies to this file in order for things to pass. 

Where this action really differs from the GNC action is this next section. In lines 20-21: 

```
    - name: Run git clone
      run: sh ./git_script.sh
```
runs a [bash script](https://github.com/spacecraft-design-lab-2019/groundtruth-simulator/blob/master/git_script.sh) which just git clones the GNC repository into the top level of groundtruth-simulator. This means that we can now access all of the GNC algorithms in the VM for this action. 

Lines 26-27: 
```
    - name: Create Path
      run: mkdir -p path/to/artifact
```
creates the path to the artifact in the VM. This path has to be used to be able to save the artifact from the action page (will be shown later don't worry). 

Lines 28-29:
```- name: Run File
      run: python ./Simulator/work_flow_plot_generation.py
```
Runs the simulator run file I created. This file lives [here](https://github.com/spacecraft-design-lab-2019/groundtruth-simulator/blob/master/Simulator/work_flow_plot_generation.py). It runs a simulation run, the time can be set in the line that sets [tspan](https://github.com/spacecraft-design-lab-2019/groundtruth-simulator/blob/3058550dca1aaaec70e3621c535fb250b6e58a9c/Simulator/work_flow_plot_generation.py#L29), while the saving of plots happens [here](https://github.com/spacecraft-design-lab-2019/groundtruth-simulator/blob/3058550dca1aaaec70e3621c535fb250b6e58a9c/Simulator/work_flow_plot_generation.py#L105). Note that the path to the saved plots must be given as `path/to/artifact` for this to work properly. 

Next, the action pushes these plots saved to this path to an artifact section using these lines:
```
    - uses: actions/upload-artifact@v1
      with:
        name: my-artifact
        path: path/to/artifact
```

The last thing the action does is comment on the pull request reminding the creator to save and paste these plots into a comment so that the reviewer can make sure they look okay. This is done using:
```
    - name: Respost - Response Post
      uses: rytswd/respost@v0.1.0
      with:
          title: Automated Reminder
          body: "Click on **Checks** and go to Validation. Download the artifacts, unzip the folder, and upload the images to a comment in the pull request for review."
      env:
        GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

## **Pull Request on groundtruth-simulator repo instructions**
All the push behavior is the same as the GNC folder. 

For pull requests when the action runs it will create artifacts you need to upload for the reviewer. To do this:
1. Create a pull request

2. Wait for checks to run

3. Click on checks
![](https://github.com/spacecraft-design-lab-2019/documentation/blob/master/GNC/Images/checks.JPG)

4. Click on Validation Tests and 3.6
![](https://github.com/spacecraft-design-lab-2019/documentation/blob/master/GNC/Images/actions_page.JPG)

5. Click on artifacts and download the artifacts
![](https://github.com/spacecraft-design-lab-2019/documentation/blob/master/GNC/Images/artifacts.JPG)

6. Go back to the pull request and comment the plots
![](https://github.com/spacecraft-design-lab-2019/documentation/blob/master/GNC/Images/comment.JPG)


Make sure that you assign reviewers so they can check your plots being pushing to master!
