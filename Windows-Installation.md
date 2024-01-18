# Windows Installation (Updated 01-XX-2024)

## Installation Requirements
- [Node.JS](https://nodejs.org/en/download/) (LTS Version Recommended) 
- [Git](https://git-scm.com/downloads)
- [VSCode](https://code.visualstudio.com/download) (Recommended)
  - Note: We highly recommend using VSCode for your IDE because of the extension integration.



## Configuration
### VSCode
1. Install the [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) and [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) extensions.
2. For Prettier, go to `File > Preferences > Settings` and search for `Format On Save`. Check the box to enable it.
 - File is found at the top left corner of the screen in VSCode. 

### Git 
1. Open a terminal (Windows Key and look up "Terminal") and run `git config --global user.name "Your Name"` and `git config --global user.email`
2. Confirm that the changes were made by running `git config --global --list`



## Project Installation
**NOTE:** It's recommended to create a `Project` folder for this project and future projects.
### VSCode method (easiest)
1. If you have a folder called Project, open the folder in VSCode. If not, create a folder called Project and open it in VSCode.
2. Click on the Source Control icon on the left side of the screen (looks like a branch).
3. Click "Initialize Repository"
4. Click on the three dots (...) and click Clone Repository.
5. Paste the following link into the box: `https://github.com/BroncoDirectMe/Frontend.git`
6. Click on the folder icon and select the Project folder.

### Terminal method (recommended)
1. Open the folder where you want the project to be located. Ideally, this would be the `Project` folder.
2. Right click the File explorer and select "Open in Terminal"
3. Run `git clone https://github.com/BroncoDirectMe/Frontend.git`



## Project Dependency Installation
1. In VSCode where you opened the project, open a terminal (Terminal > New Terminal)
2. Run `npm install` to install all the dependencies for the project.



## Testing the Project
1. In VSCode's integrated terminal, run `npm run build`
2. Go to `chrome://extensions/` and ensure **Developer mode** is turned on.
3. If you've previously built the extension, remove / uninstall the extension. This includes the production version of the extension (what's currently on the Chrome Webstore).
4. Click the **Load unpacked** button and navigate to your `dist` folder generated in the Frontend folder.
5. The extension is now installed.
- **NOTE: You will have to remove / uninstall the extension and re-navigate to your dist folder every time you make changes**










