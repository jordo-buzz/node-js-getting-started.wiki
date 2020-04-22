# Github Notes

- Prerequisites
    - Must have a github account, you can create one for free [here](https://github.com/join).
    - Must have github CLI
        - Mac `brew install git` (get [homebrew](https://brew.sh/))
        - [Windows](https://gitforwindows.org/) - Download installer to get the Git Shell

- [Best Cheat Sheet Ever](https://github.github.com/training-kit/downloads/github-git-cheat-sheet.pdf)

### Heroku Workflow

Say you want to redeploy something to your personal heroku site. You have to get those changes into Git first so that Heroku knows what to deploy. To do that:

- Make sure you're in the directory of your repo with `pwd`, then check the `git status`:

```sh
$ pwd
/path/to/your/repo/node-js-getting-started  # <-- make sure you're in the right place!!! (this should be your repo!!!)

$ git status
On branch master
Your branch is up to date with 'origin/master'.

# Changes not staged for commit:
#   (use "git add <file>..." to update what will be committed)
#   (use "git checkout -- <file>..." to discard changes in working directory)
#
#	modified:   views/pages/index.ejs
#
# Untracked files:
#  (use "git add <file>..." to include in what will be committed)
#
#	.vscode/
#	package-lock.json

# no changes added to commit (use "git add" and/or "git commit -a")
```

- `git status` tells you what's going on, and what files you've touched.

- **Don't worry about Untracked files**

- We need to now "stage" these with `git add`:

```sh
$ git add views public
$ git status
On branch master
Your branch is up to date with 'origin/master'.

# Changes to be committed:
#  (use "git reset HEAD <file>..." to unstage)
#
#	modified:   views/pages/index.ejs
```

- Now we need to commit (checkpoint) these files with `git commit`:

```
git commit -m "update personal site"
```

- You can put whatever after the `-m`

- Now we need to upload these to github, doing:

```
git push
```

- Then tell heroku to get the latest changes from github:

```
git push heroku master
```

### Creating a New Repo on Github from Scratch

- Step 1: [Create a Repository](https://help.github.com/en/enterprise/2.14/user/articles/creating-a-new-repository)
    - It's easiest to create one in the web interface, then download (pull) it.
    - `README` (we have a blank one at first) -- file which displays text when you open a repo.
    - `.gitignore` -- tells Git to not worry about certain types of files, we don't want any junk files!
    - `license` (not needed for now -- helps people maintain intellectual property in their code)

- Step 2: clone the remote repo to your local machine (fancy way of saying, copy the files from the Github site to your folders)
    - go to Terminal / Github Shell
    - cd to the location you would like to place the repo (see Terminal Notes / Cheat Sheet)

    ```
    git clone <URL from Github Site>
    ```

- Step 3 copy whatever files you need into the repo locally
    - in your Terminal

    ```
    cp -r <source_location> <destination_location>
    ```
    - source_location: where to copy files FROM
    - destination_location: where to copy files TO

- Step 4 push the files back up to Git
    - “stage“ the files using git add 
    - we did `git add .`, meaning stage everything in my current location
        - we ran this from inside of Desktop/HW_Catalog
    - “commit” the files using git commit
        - we did:
            - `git commit -m “Proof of Concept”`
    - finally, “push” the files to Git
        - we did:
            - `git push`
