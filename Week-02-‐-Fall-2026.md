There are a couple of things that I realized I didn't do in class. While I was up front, I noticed that the code I was writing wasn't being linted, but I neglected to investigate why. As a result, I did not show how to make sure that my linters were actually set up.

Below, there are a few things that I'll show:
1. **Syncing your forked repo** -- What to do when I make updates to the course repository
2. **Syncing your local repo** -- What to do when you make some changes on GitHub and want those changes locally
3. **Installing dependencies** -- How to use NPM to install packages listed in a project

### Syncing your forked repo

> **Why:** occasionally there may be changes that I've made in my copy of the code that might be worthwhile to merge into your copies (I'll remember to tell you when that happens in the future).

If you open your fork of _intro-js-exercises_ on GitHub in the browser and see a banner that says that your branch is "1 commit behind" (maybe more), that means there are changes that I made to the upstream repository _after_ you forked the repo.

<img width="960" height="600" alt="Screenshot From 2026-09-02 23-13-08" src="https://github.com/user-attachments/assets/1ad2bb50-a087-4dad-812b-676a709a6767" />

You can pull the changes that I made into your repo by going over to the **Sync fork** button and choosing **Update branch**.

<img width="960" height="600" alt="Screenshot From 2026-09-02 23-13-13" src="https://github.com/user-attachments/assets/e0865a79-f57b-4bc9-9e5a-4d8d313a405f" />

After you do that, the banner at the top should say that your branch is "up to date".

<img width="960" height="600" alt="Screenshot From 2026-09-02 23-13-23" src="https://github.com/user-attachments/assets/b43d7c48-a889-4284-a30a-5fc850f8cff7" />

### Syncing your local repo

> **Why:** Syncing your code on GitHub with the course repository updates the code in your account, but not on your local computer; you still have to pull those changes down from your account.

You'll want to go into VS Code or GitHub Desktop to download the updates to your local clone. Using VS Code, I do this by going to the _Source Control_ tab, opening the menu, selecting **Fetch**, and then clicking the **Sync Changes** button (or I could both fetch and sync at the same time by selecting the **Pull** menu option).

<img width="960" height="600" alt="Screenshot From 2026-09-02 23-13-52" src="https://github.com/user-attachments/assets/e251e327-aa7a-4d0c-9b01-d749106e4b6c" />

<img width="960" height="600" alt="Screenshot From 2026-09-02 23-14-03" src="https://github.com/user-attachments/assets/2fa0cd06-0a4f-46c9-87ae-2a782d4b7fdc" />

### Installing dependencies

> **Why:** Many JavaScript project authors will include a file that lists all the packages that are needed to work with or run the code in that project. There are, thankfully, standard ways to install those packages (known as "dependencies").

Now that you've downloaded all the changes I made upstream, you can install the repository dependencies. These are usually listed in the _package.json_ file.

<img width="960" height="600" alt="Screenshot From 2026-09-02 23-14-18" src="https://github.com/user-attachments/assets/1ec8deb4-61ed-4d91-9b14-cd7de61a58de" />

If you open a terminal in the project's folder and run `npm install` (assuming you have `node` and `npm` installed), NPM will read those dependencies from the _package.json_ file and install the packages.

There are a few ways to open a terminal in VS Code. You can use the **Terminal** menu, or you can search for "terminal new" in the super menu, or you can use the shortcut key (which you can see on the right side in the super menu).

<img width="960" height="600" alt="Screenshot From 2026-09-02 23-14-35" src="https://github.com/user-attachments/assets/810ccd3c-4213-41b4-870b-0b865e10a8de" />

<img width="960" height="600" alt="Screenshot From 2026-09-02 23-14-47" src="https://github.com/user-attachments/assets/1e223265-6ea9-4b69-9e01-7ebb9c45ec0f" />

Once `npm install` completes you will have a new folder in your repository named _node_modules_. This is a self-contained space where NPM installs project dependencies. You should almost never commit what's in _node_modules_ into your repository.

<img width="960" height="600" alt="Screenshot From 2026-09-02 23-15-04" src="https://github.com/user-attachments/assets/cccc3e12-6356-46f2-a922-33a7a9380307" />

<img width="960" height="600" alt="Screenshot From 2026-09-02 23-15-13" src="https://github.com/user-attachments/assets/a3ffdb51-7ba0-4583-9b22-0c0a4e43ee9f" />

Now, with the dependencies (like `eslint`) installed, VS Code should be able to show you linter issues in line.

<img width="960" height="600" alt="Screenshot From 2026-09-02 23-15-20" src="https://github.com/user-attachments/assets/5c8905c9-2881-4c03-989a-2c5b103875d3" />
