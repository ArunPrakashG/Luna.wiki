First things first, this guide will help you install .NET Core 2.x as well as .NET Core 3.0.0
Also, this guide will only work if you have your raspberry pi setup initially. (I am using Raspbian OS)

#  Installing .NET Core 2.2 Runtime and SDK
1. Open **Terminal**. (Well, duh!)
2. Run `sudo apt-get install curl libunwind8 gettext` and press `Y` to install.
3. Run `wget https://download.visualstudio.microsoft.com/download/pr/9650e3a6-0399-4330-a363-1add761127f9/14d80726c16d0e3d36db2ee5c11928e4/dotnet-sdk-2.2.102-linux-arm.tar.gz` command to fetch the sdk package.
4. Run `wget https://download.visualstudio.microsoft.com/download/pr/9d049226-1f28-4d3d-a4ff-314e56b223c5/f67ab05a3d70b2bff46ff25e2b3acd2a/aspnetcore-runtime-2.2.1-linux-arm.tar.gz` command to fetch the runtime package.
5. Run `mkdir -p $HOME/dotnet && tar zxf dotnet-sdk-2.2.102-linux-arm.tar.gz -C $HOME/dotnet` command to make a `dotnet` directory in `home` path and extract the sdk package into the folder.
6. Run `tar zxf aspnetcore-runtime-2.2.1-linux-arm.tar.gz -C $HOME/dotnet` command to extract the ASP.NET core runtime package.
7. Run `export DOTNET_ROOT=$HOME/dotnet` to create an Environment variable **DOTNET_ROOT** with path to the dotnet folder.
8. Run `export PATH=$PATH:$HOME/dotnet` to add the path to the paths environment variable.
9. Run `dotnet --info`.
10. If all went well, you can see the installed SDK and Runtime version of dotnet.

# Installing .NET Core 3.0.0 Runtime and SDK
1. Open **Terminal** ((duh!) * 2)
2. Run `sudo apt-get install curl libunwind8 gettext` and press `Y` to install.
3. Run `wget https://download.visualstudio.microsoft.com/download/pr/e9d4b012-a877-443c-8344-72ef910c86dd/b5e729b532d7b3b5488c97764bd0fb8e/aspnetcore-runtime-3.0.0-linux-arm.tar.gz` command to fetch the ASP.NET runtime package.
4. Run `wget https://download.visualstudio.microsoft.com/download/pr/0c5e013b-fa57-44dc-85bf-746885181278/58647e532fcc3a45209c13cdfbf30c74/dotnet-runtime-3.0.0-linux-arm.tar.gz` command to fetch the runtime package.
5. Run `mkdir -p $HOME/dotnet && tar zxf dotnet-runtime-3.0.0-linux-arm.tar.gz -C $HOME/dotnet` command to make a `dotnet` directory in `home` path and extract the sdk package into the folder.
6. Run `tar zxf aspnetcore-runtime-3.0.0-linux-arm.tar.gz -C $HOME/dotnet` command to extract ASP.NET Core runtime package.
7. Run `export DOTNET_ROOT=$HOME/dotnet` to create an Environment variable **DOTNET_ROOT** with path to the dotnet folder.
8. Run `export PATH=$PATH:$HOME/dotnet` to add the path to the paths environment variable.
9. Run `dotnet --info`.
10. If all went well, you can see the installed SDK and Runtime version of dotnet.

You actually don't need both of them installed for General usage or running the assistant. Just install the latest version!
A very detailed guide by Scott -> [Installing .NET Core package](https://www.hanselman.com/blog/InstallingTheNETCore2xSDKOnARaspberryPiAndBlinkingAnLEDWithSystemDeviceGpio.aspx)