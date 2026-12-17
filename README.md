# Instructions for a first node application

## Phase 1: Set up

### Create your Repo

Whenever you are creating a new application, the first step will be to create a repository, so go ahead and create a repo in GitHub, call it "my-first-node-app"

Set the following:
* Description: My first Node Application using Docker
* Choose visibility: Public
* Add Readme: On
* Add .gitignore: Node
* License: MIT

Then [Create repository]


### Clone your Repo

Clone the repository into your computer inside your development directory. You can use GitHub Desktop for this.

### Set up the Docker Container configuration

1. Open Visual Studio Code (VSC) and open the directory containing your recently created repository.
![Visual Studio Window](images/my-first-repo-vsc.png)
2. Trust it if you need to do it.
2. Open Extensions with Cmd+Shift+X on macOS or Ctrl+Shift+X on Windows/Linux.
3. Search for Dev Containers.
4. Install the Microsoft extension.
5. Within VSC create a directory called `.devcontainer`
6. Inside the `.devcontainer` directory create two files:
   * `devcontainer.json` (it will contain the instructions for VSC to use a container for your app)
   * `Dockerfile` (it will contain the instructions on how to build the container for your app)
7. Copy the following code into `devcontainer.json`
```json
{
    "name": "My First Node Application",
    "build": {
        "dockerfile": "Dockerfile"
    },
    "remoteUser": "root",
    "customizations": {
        "vscode": {
            "extensions": [
                "dbaeumer.vscode-eslint",
                "esbenp.prettier-vscode",
                "bradlc.vscode-tailwindcss",
                "ms-vscode.vscode-typescript-next",
                "ms-azuretools.vscode-docker"
            ]
        }
    },
    "forwardPorts": [
        3000,
	    1455
    ],
    "portsAttributes": {
        "3000": {
            "label": "First Node",
            "onAutoForward": "notify"
        }
    }
}
```
8. Copy the following code into `Dockerfile`
```dockerfile
FROM node:22-bookworm

WORKDIR /workspace

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        git \
        gh \
        curl \
    && rm -rf /var/lib/apt/lists/*

CMD ["sleep", "infinity"]
```
9. Create the container and connect to VSC
   1. Reopen the directory in container click on the `><` button on the lower left corner of your VSC window
    ![Status Bar disconnected](images/reopen-container1.png)
   2. Click on "Reopen in Container"
    ![Menu Reopen in Container](images/reopen-container2.png)
   3. Once it finishes installing the status bar will look like this:
    ![Status Bar connected](images/reopen-container3.png)
10. You can set up this container to be authenticated to your GitHub account to do so follow the steps:
    1. Open a new terminal
       ![Open Terminal](images/open-terminal1.png)
       ![Terminal opened](images/terminal-opened.png)
    2. On the terminal authenticate:
       1. Type the command `gh auth login`
       2. Select `> Github.com`
       3. Select `> SSH`
       4. Type `Y`
       5. Press enter to leave passphrase empty
       6. Set the title to: `FIRSTNODEAPP`
       7. Select `> Login with web browser`
       8. Follow the instructions
   ![Authenticated terminal](images/authenticated-terminal.png)
11. Commit and push your initial setup. If you succesfully autheticated your container to GitHub then you can follow these steps to commit and push from within VSC:
    1. Click on the git icon at the left toolbar
    2. Type the commit comment
    ![](images/press-git-on-toolbar.png)
    3. Stage all changes
    ![](images/stage-all-changes.png)
    4. Press Commit
    ![](images/commit.png)
    5. Press Sync Changes to push
    ![](images/push.png)

You have finished configuring your application, now it's time to create the program.


## Phase 2: Create the Node App

### Smoke Test
We will create a simple Node application that outputs "Phase 2: Smoke Test OK"

To do this, create a file named `smoke.js` and copy the following code:
```js
// smoke.js

const http = require("http");

const server = http.createServer((req, res) => {
  res.writeHead(200, { "Content-Type": "text/plain" });
  res.end("Phase-0 smoke test OK\n");
});

server.listen(3000, "0.0.0.0", () => {
  console.log("Listening on http://0.0.0.0:3000");
});

```
Try to make sense of the code before running it.

Run the program by typing the following in the terminal:
```shell
node smoke.js
```

VSC will ask you if you want to open this on a browser, you can click on "Open in Browser" or you can alternatively open a browser window and go to the server address: `http://localhost:3000`

![Open in browser](images/open-in-browser.png)

Your browser should look like this:

![Browser opened](images/browser-opened1.png)

Try to request the following URL: `http://localhost:3000/index.html`
* What happened?
* Why?

### Another Test

We are going to create a simple Node application that has the following behavior:
1. When requested a `/` it will respond "Hello World"
2. When requested a `/time` it will give the current date and time
3. When requested anything else it will give a 404 Not Found error

Create another file named `time.js` and copy the following code:
```js
// time.js

const http = require("http");

const server = http.createServer((req, res) => {
  if (req.method === "GET" && req.url === "/") {
    res.writeHead(200, { "Content-Type": "text/plain" });
    res.end("Hello World\n");
  } else if (req.method === "GET" && req.url === "/time") {
    const currentTime = new Date();

    res.writeHead(200, { "Content-Type": "text/plain" });
    res.end(`${currentTime.toString()}\n`);
  } else {
    res.writeHead(404, { "Content-Type": "text/plain" });
    res.end("404 Not Found\n");
  }
});

server.listen(3000, "0.0.0.0", () => {
  console.log("Listening on http://0.0.0.0:3000");
});

```
Stop the previous server by pressing Ctrl+C in the terminal, then 
run the new program with `node time.js` open in browser and test the following requests:

1. `http://localhost:3000/`
1. `http://localhost:3000/time`
1. `http://localhost:3000/something`

Did you get the expected results?
Try to make sense of `time.js` code.

Go to the README.md file of your repo and create a section named "Reflections"
```md
# My First Node Application

## Reflections
```
Inside this section answer the following questions:
1. What do you think the `req` variable represents?
2. What do you think the `res` variable represents?
3. What happens when you request `http://localhost/time` and then refresh the page?
4. How does the server know what to do when the request is `/`, the request is `/time` or anything else?

---

Once you are finished, commit and push your repo and submit your repo URL to the associated Canvas assignment.

---






         


