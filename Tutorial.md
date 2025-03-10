# 1 Introduction

We can localize a .NET MAUI 9 application with

 - A localized strings that can change at runtime
 - Supports Intellisense and code completion so you get the correct strings
 - Make use of .NET MAUI 9 compiled-bindings for optimization and early detection of errors
 - Doesn't require a 3rd party NuGet package

# 2 Install the ResXManager extension

 - 2.1 Start Microsoft Visual Studio and open the Extensions > Manage Extensions menu

![image](https://github.com/user-attachments/assets/0bd39202-6ca7-4325-bf49-2435e9dab45f)

 - 2.2 Install the ResXManager from the Visual Studio Marketplace

![image](https://github.com/user-attachments/assets/73b3ff42-e141-45c2-99ef-dad37b58aec6)

 - 2.3 Close Microsoft Visual Studio and the ResXManager installation will start

![image](https://github.com/user-attachments/assets/56522cc7-2dea-4a0f-a587-0b713382f613)

 - 2.4 Restart Microsoft Visual Studio and check that ResX Manager is in the tools menu

![image](https://github.com/user-attachments/assets/31dffc2b-6fef-4153-b2ca-cb8d311f9630)

# 3 Create a new .NET MAUI application and enable ResXManager

 - 3.1 Create a new .NET MAUI application

![image](https://github.com/user-attachments/assets/fcfdd1c9-e131-455a-851e-e672b8800d2b)

 - 3.2 In the Resources folder create a Strings subfolder

![image](https://github.com/user-attachments/assets/c095672d-ec44-437a-95c2-1fba06a4989d)

 - 3.3 In the Strings subfolder create an AppStrings.resx resource

![image](https://github.com/user-attachments/assets/91a8033f-629a-47d0-b88c-37cea33c169f)

 - 3.4 Close the AppStrings.resx window (release file locks)

 - 3.5 Open Tools > ResX Manager and make sure AppStrings.resx is recognized (if not, use the Refresh icon)

![image](https://github.com/user-attachments/assets/9486e5e2-447f-4da3-a704-b90cb6dc64cc)

 - 3.6 Go to MainPage.xaml and right click on "Hello, World!" and select "Move to Resource" (ensure AppStrings.resx isn't opened)

![image](https://github.com/user-attachments/assets/4f70a6b8-633f-4a86-812a-414b06d12729)

 - 3.7 Make sure it's going to the AppStrings resource and change the Key name to LBL_HELLO

![image](https://github.com/user-attachments/assets/678ced52-9cfb-449c-b207-4c4d024b2260)

 - 3.8 Repeat for the "Welcome to .NET Multi-platform App UI" string giving it a Key name of LBL_WELCOME

![image](https://github.com/user-attachments/assets/4e986cb0-ecc2-4180-833f-dadf01d96191)

 - 3.9 Repeat for "Click me" string giving it a Key name of BTN_CLICK_ME

![image](https://github.com/user-attachments/assets/9132624d-0926-41f5-a9e6-cb31277d5617)

 - 3.10 Give the ContentPage a Title of "Home"

![image](https://github.com/user-attachments/assets/f9f2f3b3-71f3-4a1e-8955-43bb63757afd)

 - 3.11 Right-click on "Home" and select "Move to Resource" and give it a Key name of TITLE_HOME

![image](https://github.com/user-attachments/assets/860e52fc-1a65-4b26-91fc-f97d015dc215)

 - 3.12 Add a new XAML namespace "xmlns:resx" and set it to the "Resources.Strings" subfolder and change all "properties:AppStrings" with "resx:AppStrings"

![image](https://github.com/user-attachments/assets/2569fa79-95d9-4411-87a5-3a6fdbcd93f0)

 - 3.13 Check that the app still builds and runs

# 4 Add French, German, and Chinese (simplified) languages

 - 4.1 Open Tools > ResX Manager

![image](https://github.com/user-attachments/assets/65620a52-9801-4c68-8a47-88577002470f)

 - 4.2 Set the new language to "fr" for French

![image](https://github.com/user-attachments/assets/8e90508f-08c6-4802-b734-eb05cd816acb)

 - 4.3 Repeat with "de" for German and "zh-Hans" for Chinese (simplified)

 - 4.4 Populate "fr", "de" and "zh-Hans" with pseudo strings as per the following pattern:

| Key           | Neutral              | French (fr)             | German [de]              | Chinese [zh-Hans]        |
| ------------- | -------------------- | ----------------------- | ------------------------ | ------------------------ |
| BTN_CLICK_ME  | Click me             | Cliquez sur moi         | Klicke mich              | 点我                     |
| LBL_HELLO     | Hello, World!        | Bonjour le monde!       | Hallo, Welt!             | 你好，世界！              |
| TITLE_HOME    | Home                 | Accueil                 | Startseite               | 首页                     |
| LBL_WELCOME   | Welcome to .NET MAUI | Bienvenue sur .NET MAUI | Willkommen bei .NET MAUI | 欢迎使用 .NET MAUI       |

 - 4.5 Set CultureInfo.CurrentUICulture to French, German and Chinese (simplified) respectively and test that you can see the app in the corresponding language

```c#
	public MainPage()
	{
		CultureInfo.CurrentUICulture = new CultureInfo("fr-FR");
		//CultureInfo.CurrentUICulture = new CultureInfo("de-DE");
		//CultureInfo.CurrentUICulture = new CultureInfo("zh-CN");
		InitializeComponent();
	}
```

![image](https://github.com/user-attachments/assets/2ec3d42d-bf86-4b73-8dc7-06ca01451cca)

# 5 Change the built-in ResXCodeFileGenerator with a customize template and runtime language switching with MVVM
