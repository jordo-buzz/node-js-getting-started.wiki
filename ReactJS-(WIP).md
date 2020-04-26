# Personal Site with ReactJS
### Creating our own Frontend Client
and we back, thanks to [this tutorial](https://kbroman.org/github_tutorial/pages/init.html) for providing background on connecting Express<>ReactJS

### Prerequisites
- See [Part 1](https://github.com/joor-jordanb/node-js-getting-started/wiki/Build-Your-Own-Personal-Site), all of the prerequisites from Part 1 will be used in Part 2 :D 
- For ref: [Command Line Cheat Sheet](https://github.com/joor-jordanb/node-js-getting-started/wiki/Command-Line-CheatSheet)

- Mac, using **Terminal** (Applications -> Terminal)
- Windows, using **Power Shell** (Search Programs -> PowerShell)

### Diving on In
- In a place on file system w proper permission (must be under your user)
  - Make sure all of these are installed
```sh
cd ~/path/to/your/workspace
mkdir personal-site  # makes a directory for your site
cd personal-site  # changes to that directory

node --version # ( prints v8.11.3, anything in this region should be fine )
npx --version # ( prints 9.7.1, anything in this region should be fine, part of node, MAKE SURE THIS IS INSTALLED )

git --version # ( just doublechecking that it's installed )
heroku --version # ( mind as well doublecheck this here  )
```

- Make sure to set up this folder as a git repo
```sh
# ( in your personal-site directory )
git init
```

### Setup the React frontend
  - We use the `npx` `create-react-app` command to speed up the process
  - Here we will create a directory called `react-frontend`
```sh
# in your personal-site directory
npx create-react-app react-frontend
```

- `cd` into the `react-frontend` directory and run `npm start` to see the out-of-the-box react app
- TODO: link to react docs
```sh
cd react-frontend
npm start  # (oo ahh)
# Hit Ctrl+C to stop running the app locally
```

### Setup the Express API
  - This does things like route URLs to our React components
  - We'll use `npx` `express-generator` to speed up the process
  - Here we will create a directory called `express-api`

```sh
# ( in your personal-site directory )
npx express-generator express-api
```
- `cd` into the `express-api` directory and run `npm install` to setup everything for express
- run `npm start` to test out the out-of-the-box express app
```sh
cd express-api
npm install
npm start  # (oo ahh)
# Hit Ctrl+C to stop running the app locally
```
