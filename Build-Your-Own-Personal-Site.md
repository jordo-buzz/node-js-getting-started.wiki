# Build Your Own Personal Site
_(from Scratch, for free, in about an hour)_

This is a fork from the heroku [Node JS Getting Started Repo](https://github.com/heroku/node-js-getting-started). It's main intention is a jumping off point for people who would like to have their own personal website built from scratch. In this context, from scratch means using your own HTML, CSS, JS files over a more shiny solution like Squarespace or Wordpress. The main motivation for this is price. We can knock our annual subscription costs down to just the [price of the domain name](https://domains.google/) if we use the free tier from heroku. Beyond that, you'll learn about web development and that knowledge is valuable in and of itself :D 

## Prerequisites:
- Create [Github Account](https://github.com/join) (Free)
  - We'll keep all of our code in Github, and use github's command line tool to speed up shipping our code.
- Create [Heroku Account](https://signup.heroku.com/) (Free)
  - Heroku will be our “cloud application platform” (oooo fancy) but really it’s just gonna host / serve our website for us from the cloud.

### Other Helpful Resources:
- [Github Notes / Cheat Sheet](https://github.com/joor-jordanb/node-js-getting-started/wiki/Github-CheatSheet)
- [Command Line Notes / Cheat Sheet](https://github.com/joor-jordanb/node-js-getting-started/wiki/Command-Line-CheatSheet)

### Mac Prerequisites (Mac Only!!)

- Install [Homebrew](https://brew.sh/): we’ll use this to speed up some installations.

  - Open your Terminal (Applications -> Terminal)

    - To check if Homebrew is already installed, type `brew help` into your Terminal and press Enter. If it says `command not found`, then we need to install it. If it lists out the `help` documentation for brew, it is installed and you can skip to 'background on homebrew'

  - Copy the command from [the Homebrew home page](https://brew.sh/) into your Mac's Terminal, it should look something like:
  ```
  $ /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
  ```
  - Press Enter and wait, it will take a couple minutes to install. Once it completes, check if it's installed with `brew help`.

  - background on homebrew — it’s a package manager but they throw beer lingo in random places lol

    - It’s a command line tool that lets you install, uninstall, update packages (aka modules that other people have written so that you don’t have to :D )

- Use Homebrew to install Git
    - Check if Github is installed first. Go to your Terminal (Applications -> Terminal) and type `github --version`. If it lists out the github version, then it's installed. If you get `command not found`, do the following:
    ```
    $ brew install git
    ```
    - See how much easier that is than having to go to Chrome -> Github -> Download Github -> Finder -> Install Github ?? This is the beauty of package managers like Homebrew and NPM (we'll use this later).

- Use Homebrew to install Heroku
    - Same deal as with github:
    ```
    $ brew install heroku
    ```
    - Check if it's installed with `heroku --version`

- Use Homebrew to install Node
    ```
    $ brew install node
    ```
    - Check if it's installed with `node --version`

### Windows Prerequisites (Windows Only!!)
- [Install Github](https://git-scm.com/download/win)
  - Download the Installer and follow the instructions to install github on your Windows.
  - Open the Git Shell
  - Type `git --version` to doublecheck that it's installed properly.

- [Install Heroku](https://cli-assets.heroku.com/heroku-x64.exe)
  - Download the Installer and follow the instructions to install Heroku on your Windows.
  - Open Windows Power Shell and use `heroku --version` to check that it's installed properly

- [Install Node](https://nodejs.org/dist/v12.16.2/node-v12.16.2-x86.msi)
  - Download the Installer and follow the instructions to install Node on your Windows.
  - Open Windows Power Shell and use `node --version` to check that it's installed properly

## Steps

### Fork the Repo! (Make your own copy on Github)

- Login to your Github Account, and go to the [Heroku Getting Started Repo](https://github.com/heroku/node-js-getting-started) -- you must have an account to Fork the repo!!

- Fork the repo by selecting the 'Fork' option:
![image](https://user-images.githubusercontent.com/41012778/79754662-e3408700-82e5-11ea-8486-c265420f8ca8.png)

- This will bring you back to your github account where you now have your own personal copy of the getting started project.

### Clone the Repo! (Make your own copy on your Computer)

- On **your repo** click the 'Clone or Download' dropdown and then copy the URL to your clipboard (see below)

![image](https://user-images.githubusercontent.com/41012778/79755347-f7d14f00-82e6-11ea-97d8-7cca5d6a1bc7.png)

- Go to your Terminal and type the following:
  - Note -- you'll want to navigate in your Terminal / Command Prompt to a directory (folder) where your project can live long-term. See the Command Line Notes / Cheat Sheet for more info.

```
$ cd <the folder you want to put everything in>

$ git clone <your repo's URL>

$ cd node-js-getting-started

```

### Deploy the App locally

- To test out what this thing looks like without having to actually put it online, we can do what's called 'deploying the app locally'. This means running the application on your computer as the server. In your command line, inside of the `node-js-getting-started` folder:

```
$ npm install
$ npm start
```

- go to `http://localhost:5000` in your browser to test if it’s working, you should see:

![image](https://user-images.githubusercontent.com/41012778/79756126-26035e80-82e8-11ea-8bc3-892f5a5afa20.png)

### Use Heroku to deploy the site to the web

```
$ heroku create
$ git push heroku master
$ heroku open
```

- It will take a couple seconds, but it should redirect you to your browser where you can see the site deployed onto the web with a designated URL that Heroku picked. These URLs can be swapped for your own domain, once you purchase it! 

![image](https://user-images.githubusercontent.com/41012778/79757117-9f4f8100-82e9-11ea-988a-46b543e399eb.png)

### Personalize the Site!!

- We can now update the starter code to give this website a more personal feel. See my [first wave of changes](https://github.com/joor-jordanb/node-js-getting-started/commit/59109e4f2a8d9a003d52502033451f8197b3dd8f?diff=split) when I was personalizing my site. The "diff" that is linked here shows a few updates:
![image](https://user-images.githubusercontent.com/41012778/79758149-0588d380-82eb-11ea-87c1-f904a52b0bb9.png)

- The idea is that you can build off of this starter site and add whatever you'd like. In upcoming tutorials we'll personalize everything about this site, but for now have fun with it and see what you can update! I added a picture, my linkedin, and my github.


### Test Out Your Changes!!
- The flow for quickly testing out changes to your site is the following:

  - Update some code, say your [`views/pages/index.ejs`](https://github.com/joor-jordanb/node-js-getting-started/blob/master/views/pages/index.ejs#L16)

  - Go to `localhost:5000` in your browser, refresh the page and you should see your changes

    - If you don't see anything, go to your Terminal/Power Shell -> Go to your repo -> `npm start`

  - Once you are satisfied, we need to push the changes to git so that heroku knows what to deploy. To do this:

    - Go to your Terminal/Github Shell and run:
    ```
    $ git status
         <it will output the files that have changed, IN RED>

    $ git add views public
        <it will output the files that have changed, IN GREEN>
    ```

    - Do not pay attention to any other files besides the ones in `views` and `public`

    - We just performed the `git add` command, which is known as "staging". This means "get my files ready to be uploaded to Git, but don't upload them quite yet".

    - Next:
    ```
    $ git commit -m "personal site update"
    ```

    - Here we are "committing", it's special Github language which means "checkpoint"-ing. We're just letting github know what we're going to include when we upload.

    - You can put whatever you want in the quotes after the `-m`, it's just a message to mark the commit with

    - Now we need to send everything to Git. Do:
    ```
    $ git push
    ```

  - Finally to get Heroku to deploy the latest code from Github, all you need to do is:

    ```
    $ git push heroku master
    $ heroku open
    ```

:D