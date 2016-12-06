If you create a Visual Studio Xamarin Forms solution with the existing Xamarin Forms template, you get this error message when you try to install the [Microsoft Authentication Library (MSAL)](https://www.nuget.org/packages/Microsoft.Identity.Client/) into the solution's Portable Class Library (PCL) via Nuget: 

> Could not install package 'Microsoft.Identity.Client 1.0.304142221-alpha'. You are trying to install this package into a project that targets '.NETPortable,Version=v4.5,Profile=Profile111', but the package does not contain any assembly references or content files that are compatible with that framework.

Since MSAL does not target the .NETPortable framework, you'll need to remove the Windows Phone 8.1 build target from the Xamarin Forms and Windows Phone 8.1 project from your Xamarin Forms solution. 

Removing the Windows Phone project is easy. Simply locate the Windows Phone 8.1 project in your solution. Right-click the project name, and select **Remove** from the menu.

![](https://github.com/microsoftgraph/xamarin-csharp-connect-sample/blob/master/readme-images/RemoveWinPhone8.png "Find and remove the Windows Phone 8.1 project")

##Remove the Windows Phone 8.1 build target

Removing the Windows Phone 8.1 build target requires a few extra steps, because removing this target will require the Portable Class Library project to opt into [NuGet 3.0](http://blog.nuget.org/20150720/nuget-3.0.0.html) support. In order to upgrade to NuGet 3.0 from the Xamarin Forms PCL, you'll need to remove all NuGet packages (in this case, just the Xamarin.Forms package), remove the Windows Phone 8.1 build target, and then add all of the NuGet packages that you need, including and especially Xamarin.Forms and MSAL. In order to do that, follow these steps:

1. Right-click the PCL project name, and select **Manage NuGet Packages**. 
2. In the NuGet Package Manager page, select the **Installed** tab, and you'll see the **Xamarin.Forms** package. Note the version number that you're using so that you'll know which version to choose when you re-install the package (unless you want to upgrade to the latest stable version). 
    ![](https://github.com/microsoftgraph/xamarin-csharp-connect-sample/blob/master/readme-images/NuGetXamFormsRemove.png "Uninstall the Xamarin.Forms package in the Package Manager")
3. Select the **Uninstall** button to remove the Xamarin.Forms package.
4. Right-click the PCL project (at the top of the Solution Explorer), and select **Properties**.
5. From the **Library** tab of the Project properties page, select the **Change** button at the bottom of the **Targeting** section.
    ![](https://github.com/microsoftgraph/xamarin-csharp-connect-sample/blob/master/readme-images/PCLProjects.png "Select the Change button in the PCL project properties page")
6. In the **Change Targets** window, uncheck the Windows Phone 8.1 and Windows Phone Silverlight 8.1 targets. Select OK.

    ![](https://github.com/microsoftgraph/xamarin-csharp-connect-sample/blob/master/readme-images/RemoveWinPhone8Target.png "Uncheck the Windows Phone 8.1 and Windows Phone Silverlight 8.1 targets")
7. Return to the NuGet Package Manager page. Select the **Browse** tab. Use the search box at the top to find and reinstall the **Xamarin.Forms** package.
8. Select the Include pre-release box next to the search box and search for **Microsoft.Identity**. This is the MSAL package. Install the latest version of the package.
    ![](https://github.com/microsoftgraph/xamarin-csharp-connect-sample/blob/master/readme-images/MSALPackage.png "Install the Microsoft.Identity package")

Now you can get started writing code that uses MSAL to authenticate users with either work or school or consumer Microsoft accounts. Be sure to add MSAL to all of the projects in your Xamarin Forms solution, not just the PCL.