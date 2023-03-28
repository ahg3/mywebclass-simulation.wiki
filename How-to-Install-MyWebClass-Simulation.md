**Prerequisites**

Ensure you have these softwares installed to your computer before proceeding.
* Github
* Pycharm
* Node.js
* Git

Before proceeding onto the installation of the MyWebClass Simulation, follow the below steps:
1. Form a group of 2-3 individuals
2. Assign roles and responsibilities to each team member based on their strengths and interests.
3. Clone the project repository and add your team members as collaborators. 

**Installation of MyWebClass Simulation**

To install and run the MyWebClass-simulation project
1. Open PyCharm and create a new project from the cloned repository.
2. Click the drop down menu and select "Get from VCS". 
3. Paste the link into Pycharm and then click "clone". 

Next we need to install npm dependencies. 
1. Download the appropriate version of [Node.js](https://nodejs.org/en/download) from the following site.
2. Open the file and follow the prompts in installing the file.
3. Open the terminal window in PyCharm (click View > Tool Windows > Terminal) and type the following command

For global installation:
* npm install --global <package_name>
* yarn global add <package_name>
* pnpm --global add <package_name>

To install a package as a project dependency or a development dependency:
* npm install --save <package_name> or npm install --save-dev <package_name>
* yarn add <package_name> --dev
* pnpm add --save-dev <package_name>

4. Install all dependencies listed in a package.json file.
In the embedded Terminal (⌥ F12) , type one of the following commands:
* npm install
* yarn install
* pnpm install

After installation, run the following command:
* npm run start

This will start the local server and open the project in your default browser at http://localhost:3000/.

Install Playwright by using the command:
* npx install playwright

To record a Playwright test, start a Chromium window by typing the following command: npx playwright codegen localhost:3000
