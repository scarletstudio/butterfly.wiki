## Your first app pull request!

### Step 1: Change some code

- Find the GitHub issue for your core project
- Find the starter code mentioned in that issue
- Update your component in the starter code:

Right now your component probably has a line like this that just returns an empty `div`:

```js
return <div />
```

Change that to a paragraph that includes a message (replace `YOUR_NAME` with your name):

```js
return <p>YOUR_NAME was here!<p/>
```

### Step 2. Confirm that it worked

- Run Storybook to view our app components:

```bash
run storybook
```

- Find the Storybook page for your component
- Take a screenshot showing that your component has been updated to show your name
- If your component is live in the Butterfly app, open the app running on port 4000 of your GitPod
  - Find your component in the app and take a screenshot showing that it has been updated to show your name
  - If your component is not live in the app, take a screenshot of where you expect it to show up once it is live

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
- Upload the two screenshots you took by dragging and dropping the files onto the pull request description editor
  - You can also find the upload button to upload them via file picker
- Click the button on the pull request screen to open your new pull request
- Set your mentor as the reviewer for the pull request and send them a link on Slack
- Once your mentor reviews and approves your pull request, click the button to merge it into the repository