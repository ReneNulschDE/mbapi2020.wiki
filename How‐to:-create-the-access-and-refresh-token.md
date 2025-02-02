File is work in progress...

## MacOS
- [Download](https://github.com/ReneNulschDE/mbapi2020/releases/tag/v0.23.0-beta.1) the latest macos package
- Install the package
- Run the app "MBAPI2020 Token Helper"
  1. Click "Start Authentication", a MacOS warning will appear - click on continue
  2. Safari will start and ask for your MB credentials
  3. At the end of the process, the Tokens are visible in the app.

## Windows (10 or higher)
- [Download](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) and Install .NET Core 8
- [Download](https://github.com/ReneNulschDE/mbapi2020/releases/tag/v0.23.0-beta.1) the latest package for your processor architecture
- Unzip the file
- Start `mb-token-requester.exe`
  1. The app will open a standard browser window
  2. Enter you're MB credentials and allow the URlhandler process start
  3. At the end of the process, the Tokens are visible in the app.

## Linux-x64 
(Most desktop distributions like CentOS Stream, Debian, Fedora, Ubuntu, and derivatives) only
- [Download](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) and Install .NET Core 8
- [Download](https://github.com/ReneNulschDE/mbapi2020/releases/tag/v0.23.0-beta.1) the latest package ()
- Modify the `mb-shortcut-handler.desktop` file and set the correct file location in the line "Exec..."
- Copy the file `mb-shortcut-handler.desktop` to `~/.local/share/applications/`
- Run `update-desktop-database -v ~/.local/share/applications` to update the mimetype-cache
- Make the program executable with `chmod +x mb-token-requester`
- Start `mb-token-requester`
  1. The app will open a standard browser window
  2. Enter you're MB credentials and allow the URlhandler process start
  3. At the end of the process, the Tokens are visible in the app.
