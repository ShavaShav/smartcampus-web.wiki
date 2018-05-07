Prerequisites: Git (see [here](https://www.atlassian.com/git/tutorials/install-git) for help installing)

Use your terminal or [Git Bash](https://gitforwindows.org/)(Windows) for running the commands in the wiki.

## 1. Install NodeJS
* MacOS/Linux: Recommended to use NVM (node version manager). Download and run install script:
```
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.11/install.sh | bash
```
Restart terminal, then install node:
```
nvm install --lts
nvm use --lts
```

* Windows: Download [NodeJS](https://nodejs.org/en/download/) and install.

***

Verify that you have node and npm (node package manager):
```
$ node -v
v8.11.1
$ npm -v
5.6.0
```

## 2. Clone project
```
git clone https://github.com/SmartCampusUWindsor/smartcampus-web.git
```

## 3. Install dependencies
```
cd smartcampus-web
npm install
```

You can run `CI=true npm test` after to verify everything works.

## 4. Start development server
```
npm start
```
Use `ctrl-c` to stop. 

Visit [http://localhost:3000](http://localhost:3000) to see development build. The server automatically restarts when files change.

## 5. Start the back-end server

Setup [smartcampus-api](https://github.com/SmartCampusUWindsor/smartcampus-api) and [start the dev server](https://github.com/SmartCampusUWindsor/smartcampus-api/wiki/Setting-up-local-dev-environment#7-start-development-server).

`.env` holds the URL of the back-end api, which is defaulted to port 8000 (`smartcampus-api` dev server). If you want to use something different, create an `.env.local` file to override.
