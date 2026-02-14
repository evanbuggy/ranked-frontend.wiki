You can contribute to this project with whatever means you're used to, but this may help anyone who has not developed using Linux with Node or a JS framework before.

This page will be updated over time if needed when more software is introduced.

# Windows

The easiest way to develop on Windows is through WSL with Ubuntu. An official Microsoft guide on installation can be found [here](https://learn.microsoft.com/en-us/windows/wsl/install).

# Visual Studio Code and WSL

The WSL extension for VS Code makes development in your Linux environment much easier. An official Microsoft guide on installation can be found [here](https://code.visualstudio.com/docs/remote/wsl).

# Dependencies

## Node Version Manager (NVM)

1. Run `sudo apt-get update` to ensure your package repository is updated.
2. Install curl with `sudo apt install curl`.
3. Run `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash` to install NVM. Verify the installation with `nvm --version`.
4. Install the latest version of Node.js with `nvm install --lts`, or install a specific version instead.
5. You can install and use different Node versions if necessary. List installed versions of Node with `nvm ls` and use a specific version with `nvm use <version>`, for example, `nvm use 25.2.1`.

## Installing packages with Node Package Manager (NPM)

1. Clone the project with `git clone https://github.com/evanbuggy/ranked-frontend.git`.
2. Verify your NPM installation with `npm --version`.
3. Install the project's dependencies with `npm install`. This will automatically install all the packages detailed in the `package.json` file to `/node_modules`. The .gitignore file in this repo should already exclude this folder from commits.
4. Test the app with `npm run dev`.