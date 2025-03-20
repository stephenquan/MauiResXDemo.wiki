# 1 Introduction

We can localize a .NET MAUI 9 application with

 - Localized strings that can change at runtime
 - Supports Intellisense and code completion so you get the correct strings
 - Make use of .NET MAUI 9 compiled bindings for optimization and early detection of errors
 - Doesn't require a 3rd party NuGet package (however, it requires a 3rd party extension instead)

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

# 5 Enable runtime language switching

 - 5.1 Tools > ResX Manager

 - 5.2 Right-click on "Resources\Strings\AppStrings" change the "Code Generator" to "Text template"

![image](https://github.com/user-attachments/assets/37098885-755e-45f6-b9f8-bfd68f003745)

 - 5.3 Go to Solution Explorer and check that you have the `AppStrings.Designer.tt` file

![image](https://github.com/user-attachments/assets/da15f0ee-e15e-43ac-9fa4-e775afb8a11f)

 - 5.4 Scroll to the top of Solution Explorer and open Resources.Designer.t4 and the entire file (see https://github.com/stephenquan/MauiResXDemo/blob/main/Resources.Designer.t4)

![image](https://github.com/user-attachments/assets/1df076b5-738b-4d25-99fa-c025cfa29521)

 - 5.5 Scroll back down to AppStrings.Designer.tt and right-click and select "Run Custom Tool"

![image](https://github.com/user-attachments/assets/c951c8b7-2e0d-4d70-a1df-287da0c95fc4)

 - 5.6 Change the LBL_HELLO `x:Static` reference with a Binding, e.g.

From: `{x:Static resx:AppStrings.LBL_HELLO}`
To: `"{Binding LBL_HELLO, x:DataType=resx:AppStringsObj, Source={x:Static resx:AppStrings.Instance}}"`

 - 5.7 Repeat for LBL_WELCOME, BTN_CLICK_ME and TITLE_HOME

 - 5.8 Implement a simple language switch in XAML

```xaml
 <HorizontalStackLayout HorizontalOptions="Center" Spacing="25">
     <Button Clicked="OnLanguageClicked" Text="en-US" />
     <Button Clicked="OnLanguageClicked" Text="fr-FR" />
     <Button Clicked="OnLanguageClicked" Text="de-DE" />
     <Button Clicked="OnLanguageClicked" Text="zh-CN" />
 </HorizontalStackLayout>
```

 - 5.9 Implement the OnLanguageClicked code-behind

```c#
private void OnLanguageClicked(object sender, EventArgs e)
{
	Button btn = (Button)sender;
	CultureInfo.CurrentUICulture = new CultureInfo(btn.Text);
	AppStrings.Invalidate();
}
```

With this implementation, you can remove the hard-coded test from the constructor.

 - 5.10 Test the language switcher

![MauiResXDemo](https://github.com/user-attachments/assets/7422f94e-4f19-4e4c-ad8e-aac1a7e222e5)

# 6 Adding localization in the code-behind

 - 6.1 Change the CounterBtn.Text assignment to prepare it for localization

```c#
private void OnCounterClicked(object sender, EventArgs e)
{
	count++;
	/*
	if (count == 1)
		CounterBtn.Text = $"Clicked {count} time";
	else
		CounterBtn.Text = $"Clicked {count} times";
	*/
	CounterBtn.Text = string.Format("Clicked {0} times", count);
	SemanticScreenReader.Announce(CounterBtn.Text);
}
```

 - 6.2 Right-click on "Clicked {0} times" and select "Move to Resource"

![image](https://github.com/user-attachments/assets/394334ad-439b-4249-baa3-ce5aa6005b3f)

 - 6.3 Name the resource Key BTN_CLICKED_N_TIMES

![image](https://github.com/user-attachments/assets/fbefa625-7b95-4d26-8873-17a0170bf11e)

 - 6.4 Tidy-up the code-behind

```c#
private void OnCounterClicked(object sender, EventArgs e)
{
	count++;
	/*
	if (count == 1)
		CounterBtn.Text = $"Clicked {count} time";
	else
		CounterBtn.Text = $"Clicked {count} times";
	*/
	CounterBtn.Text = string.Format(AppStrings.BTN_CLICKED_N_TIMES, count);
	SemanticScreenReader.Announce(CounterBtn.Text);
}
```

 - 6.5 Supply strings for French, German, and simplified Chinese

| Key                 | Neutral           | French          | German           | Chinese     |
| ------------------- | ----------------- | --------------- | ---------------- | ----------- |
| BTN_CLICKED_N_TIMES | Clicked {0} times | Cliqué {0} fois | {0} Mal geklickt | 点击了{0} 次 |

 - 6.6 Test the click counter and the language switch and observe the lag

 - 6.7 Change to use a MultiBinding and a StringFormatConverter

```c#
/*
CounterBtn.Text = string.Format(AppStrings.BTN_CLICKED_N_TIMES, count);
*/
CounterBtn.SetBinding(
	Button.TextProperty,
	new MultiBinding
	{
		Bindings =
		{
			new Binding("BTN_CLICKED_N_TIMES", source: AppStrings.Instance),
			new Binding(".", source: count)
		},
		Converter = new StringFormatConverter(),
	});
```

 - 6.8 Change again to use compiled-bindings:

```c#
CounterBtn.SetBinding(
	Button.TextProperty,
	new MultiBinding
	{
		Bindings =
		{
			BindingBase.Create<AppStringsObj, string>(static t => t.BTN_CLICKED_N_TIMES, mode: BindingMode.OneWay, source: AppStrings.Instance),
			BindingBase.Create<int, int>(static t => t, mode: BindingMode.OneWay, source: count),
		},
		Converter = new StringFormatConverter(),
	});
```

# 7 Example project

See https://github.com/stephenquan/MauiResXDemo for a completed project.

# Contact me

# Contact Me

Feel free to leave me a comment either by:
 - Creating a discussion in https://github.com/stephenquan/MauiResXDemo/discussions
 - Raising an issue in https://github.com/stephenquan/MauiResXDemo/issues