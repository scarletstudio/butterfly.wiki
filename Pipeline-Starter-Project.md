## Your first pipeline pull request!

### Step 1: Change some code

- Find the GitHub issue for your core project
- Find the starter code mentioned in that issue
- Update your code in the starter function:

Right now your function probably does not do much. Update the function body to log a message (replace `YOUR_NAME` with your name):

```python
inp.logger.info("YOUR_NAME was here!")
```

### Step 2. Confirm that it worked

- Go to the terminal in GitPod that is running your Python virtual environment
  - It should be the last terminal on the list on the right-hand side
  - The command line should have a prefix `(.venv)`
- Open Prefect dashboard to run our offline pipelines:

```bash
run dash
```

- In Prefect dashboard, click on flows
- Click on the matching flow
- Click on the run button on the tab at the top of the page
- Use these parameters (they should be filled in by default):
  - `community` (string) = `demo`
  - `engine` (string) = `main`
  - `force` (boolean) = `false`
  - `release` (string) = `2022-04-17`
- Click on the run button in the bottom of the page
- When the run completes, go to the logging tab and find your message
- Take a screenshot of the dashboard showing your message

### Step 3: Commit your change

- Create a branch for your work

Prefix your branch with your initials. My initials are `vk`, use your own initials instead:

```bash
git checkout -b vk_first_pr
```

- Check to see which files you changed

```bash
git status
```

- Add your changes to prepare for a commit

```bash
git add -A
```

- Create a commit with a message (change `YOUR_NAME` to your name):

```bash
git commit -m "YOUR_NAME's first commit."
```

- Push your branch to the repository, it will not work the first time, read the output and copy the command it tells you to run:

```bash
git push
```

### Step 4: Open a pull request

- Go to the repository on GitHub
- Now you will see a message to compare and open a pull request for the branch you pushed, click on it
- Upload the screenshot you took by dragging and dropping the file onto the pull request description editor
  - You can also find the upload button to upload it via file picker
- Click the button on the pull request screen to open your new pull request
- Set your mentor as the reviewer for the pull request and send them a link on Slack
- Once your mentor reviews and approves your pull request, click the button to merge it into the repository