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

## Linux - HELP NEEDED
- [Download](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) and Install .NET Core 8
- [Download](https://github.com/ReneNulschDE/mbapi2020/releases/tag/v0.23.0-beta.1) the latest package for your processor architecture
- Here we need some text on how to create and register a .desktop file
  ```
  [Desktop Entry]
  Version=1.0
  Type=Application
  Name=MBTockenCreator
  Exec=~/FILELOCATION/mb-token-requestor %u
  Icon=
  MimeType=x-scheme-handler/rismycar;
  Terminal=True
  ```

