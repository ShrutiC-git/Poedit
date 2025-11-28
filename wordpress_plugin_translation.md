# **Translating WordPress Themes and Plugins with Poedit Pro(Guide)**

- [**Translating WordPress Themes and Plugins with Poedit Pro(Guide)**](#translating-wordpress-themes-and-plugins-with-poedit-proguide)
  - [**Overview**](#overview)
  - [**How Poedit translates Wordpress plugins and themes**](#how-poedit-translates-wordpress-plugins-and-themes)
  - [**Prerequisites**](#prerequisites)
  - [**Begin Translating**](#begin-translating)
    - [**Step 1: Select the Poedit Pro WordPress option**](#step-1-select-the-poedit-pro-wordpress-option)
    - [**Step 2: Connect to your plugin/theme through SFTP or locally**](#step-2-connect-to-your-plugintheme-through-sftp-or-locally)
      - [Connect to WordPress server via SFTP](#connect-to-wordpress-server-via-sftp)
      - [Work with a local plugin/theme](#work-with-a-local-plugintheme)
    - [**Step 2.5: Let Poedit find all translatable strings**](#step-25-let-poedit-find-all-translatable-strings)
    - [**Step 3: Add the translations**](#step-3-add-the-translations)
    - [**Step 4: Validate your translations for deployment**](#step-4-validate-your-translations-for-deployment)
    - [**Step 5: Saving and applying translations**](#step-5-saving-and-applying-translations)
      - [Apply translations to the WordPress site](#apply-translations-to-the-wordpress-site)
      - [Save translations locally](#save-translations-locally)
    - [**Step 6: Verify your translations are working (optional)**](#step-6-verify-your-translations-are-working-optional)
  - [**Troubleshooting**](#troubleshooting)
    - [Issue 1: File name doesn’t match the text domain](#issue-1-file-name-doesnt-match-the-text-domain)
    - [Issue 2: Files are in the wrong folder](#issue-2-files-are-in-the-wrong-folder)
    - [Issue 3: The WordPress site language is different](#issue-3-the-wordpress-site-language-is-different)
    - [Issue 4: Incorrect or missing placeholders](#issue-4-incorrect-or-missing-placeholders)
    - [Issue 5: Plugin/theme is not localization-ready](#issue-5-plugintheme-is-not-localization-ready)

***

## **Overview**
Your WordPress plugins and themes may include text that users interact with. Buttons, form labels, navigation menus, settings, and block-editor UI are some examples. Beyond translating your site’s content, you may also want to make these interface elements translatable so users can experience your plugin or theme fully in their own language.

Poedit Pro enables you to easily translate your WordPress plugins and themes. It reads your plugin or theme, finds all translatable strings (PHP i18n functions, JavaScript/Gutenberg strings, and block metadata), and generates the `.po`, `.mo`, and `.json` files WordPress needs to load your translations correctly. [Here](https://poedit.net/wordpress) you can find out more about Poedit Pro.

In this how-to guide, we'll go through how you can translate your WordPress plugins and themes with Poedit Pro.

***

## **How Poedit translates Wordpress plugins and themes**

Before we begin the guide, we will take a brief look at how Poedit handles translation for WordPress plugins and themes.

1. Poedit connects to your WordPress site over SFTP to find all installed plugins/themes (or alternatively, it can also connect your local plugins/themes).
2. Poedit scans the project for all translatable text, including:
   - PHP strings wrapped in `__()`, `_e()`, `_n()`  
   - Gutenberg JavaScript strings using `@wordpress/i18n`  
   - Text defined in `block.json` (block titles, descriptions, labels)
3. Poedit lists every translatable string for you to translate. 
   > [!TIP]
   > You may utilize Poedit Pro's `Suggestions` and `Pre-translation` for easier and quicker translation.
4. Upon saving, Poedit generates the files WordPress needs:
   - `.po` and `.mo` for PHP-based strings 
   - JSON files for Gutenberg blocks/Javascript strings 
   
   These files are either uploaded automatically (when using SFTP) or saved locally inside the `languages/` folder of your plugin or theme.

***

## **Prerequisites**
A few essentials to check before you start working with your WordPress plugin or theme in Poedit Pro.

1. **Poedit installed** with **Poedit Pro license**.
> [!NOTE]
> You can use the free version of Poedit to translate WordPress plugins and themes stored locally on your computer, especially if they only use PHP translation functions.  
>
> However, Poedit Pro is required for several WordPress-specific features:  
> - Connecting to a WordPress site over SFTP. 
> - Generating Gutenberg/JavaScript JSON translation files.  
> - Reading `block.json` metadata.
>
> If your plugin or theme includes block editor components or JavaScript-based strings, or if you want Poedit to upload translations directly to your site, Poedit Pro will be necessary. Please visit [here](https://poedit.net/wordpress) to read about Poedit Pro for WordPress.

2. **A localization-ready plugin or theme**
> [!NOTE]
> The project must use WordPress translation functions (such as `__()` in PHP or `@wordpress/i18n` in JavaScript); Poedit can only extract text that has been prepared for translation.  
>
> You can load the project into Poedit either by connecting to your WordPress site over SFTP or by opening the plugin/theme folder stored locally.

3. **FTP Credentials** (optional)
> [!NOTE]
> Required only if you want Poedit to connect directly to your WordPress site. You'll need: 
> - Hostname/Server
> - Username
> - Password
> - Port (usually 22 for SFTP)

***

## **Begin Translating**

Follow the steps to translate your WordPress plugins and themes with Poedit Pro.

### **Step 1: Select the Poedit Pro WordPress option**
1. Open Poedit
2. From the main screen, select `Translate WordPress theme or plugin`. 
    ![Selecting Translate WordPress theme or plugin on Poedit](images/select_wordpress.png)

---

### **Step 2: Connect to your plugin/theme through SFTP or locally**
There are 2 ways to connect your plugin/theme to Poedit:

1. [Connect to WordPress server over SFTP](#connect-to-wordpress-server-via-sftp).
2. [Choose a local plugin/theme folder on your computer](#work-with-a-local-plugintheme). 

You can choose either way that matches your setup.

> [!NOTE]
> To prevent translation conflicts, WordPress isolates translations per plugin using text domains so translations cannot be shared or reused. Therefore, you must translate each plugin or theme separately.

---

#### Connect to WordPress server via SFTP
> [!TIP]
> Use this if your plugin or theme is already installed on a WordPress site.

- Switch to the `Connect to server` tab in Poedit.
- Choose your desired protocol. Available options are `FTP with SSL`, `FTP (Insecure)`, `SFTP`.
- Enter your WordPress server, username, and password. The default ports will be selected for you.
- Click on `Connect`. After clicking `Connect`, Poedit will connect to your WordPress server.
- After Poedit connects to WordPress, it will show you a dropdown of all plugins and themes installed on your site. From the dropdown, select the one you want to translate. 
- From the `Language` dropdown, choose the language you want to create translations for.

  ![Connect to Server Workflow](images/connect_to_server.png)

---

#### Work with a local plugin/theme
> [!TIP]
> Use this if your plugin or theme is on your computer (e.g., a downloaded ZIP, a development copy, or a Git repo).

- Switch to the `On this computer` tab in Poedit.
- Click `Choose folder...` and select your local plugin/theme.  
- Poedit will then offer two options:
  - `Create a new translation`  
    Select this when your plugin or theme already has a template (a `.pot` file) or when Poedit can extract strings directly from the source code. This lets you create a translation for a specific language.

  - `Create a POT`    
    Use this if your theme or plugin doesn’t have a template yet. Poedit will scan the code and generate a template `.pot` file. This template can then be used to create translations in any language.

  ![On This Computer Workflow](images/on_this_computer.png)

> [!TIP]
> **Choosing between `Create a new translation` and `Create a POT`**
>
> | Option | Use When |
> |--------|----------|
> | **Create a new translation** | A `.pot` file already exists OR Poedit can extract strings directly. |
> | **Create a POT** | No template exists and you want Poedit to generate one. |

---

### **Step 2.5: Let Poedit find all translatable strings**
Once you select how you want Poedit to connect to your plugin/theme, Poedit Pro automatically scans the project for all text that WordPress has marked for translation. This includes:

- PHP translation calls (`__()`, `_e()`, `_n()`, etc.)
- JavaScript/Gutenberg code using `@wordpress/i18n`
- Block metadata in `block.json` files
- Any existing `.po` or `.pot` templates
  
> [!NOTE]
> Poedit can also work with translation formats beyond WordPress’ standard files. It can import formats such as `.resx`(Microsoft .NET), `.qt`, and `.xliff` files. You can check examples [here](https://github.com/vslavik/poedit/tree/master/tests).

Poedit will then present a list of all translatable strings.

---

### **Step 3: Add the translations**
Click any source string in the list to begin translating it. You can type your translation manually in the `Translation` box or alternatively, you can use the following Poedit Pro’s tools to speed things up:

- **Pre-translate**  
  Automatically fills in translations using translation memory and machine translation of your choice (available options: Google translate or Microsoft translate)

- **Suggestions**  
  Offers alternative translations you can review and accept.

![List of all untranslated strings](images/list_all.png)
![Pre translate in Poedit](images/pre-translate.png)

If you are working on a translation, however, you want to refine it further, you can also mark your translation as `Needs Work`. This allows you to edit/update the translation before it is deployed. 

Similarly, Poedit may also mark the generated translations as `Needs Work`. You can edit these in the `Translation` box. Once you are happy with the translation, you can toggle the `Needs Work` flag off.  

![Needs Work](images/pre-translate-needs-work.png)

---

### **Step 4: Validate your translations for deployment**

Once your translations are drafted, click `Validate` to let Poedit run a series of checks that ensure they are correct and safe to use in WordPress. Any issues are flagged so you can edit them immediately.

![Applying Validation](images/validation_issue.png)

Poedit validates:

- **Placeholders**  
  Highlights placeholders such as `%s`, `%d`, or `%1$s` and warns you if they’re missing, altered, or in the wrong order.

- **Plural forms**  
  Displays all plural forms required by the target language and ensures that each one is properly completed.

- **HTML entities**  
  Preserves entities like `&nbsp;`, `&ldquo;`, and similar, and alerts you if any structure becomes invalid.

- **Developer notes**  
  Shows extra context from the plugin/theme author to help you translate correctly.

- **Text domain consistency**  
  Checks that the translation matches the correct WordPress text domain so WordPress can load it properly.

- **Structural checks**  
  Flags issues such as mismatched punctuation, missing tags, or formatting problems that could break rendering or logic.

These checks help catch errors early and ensure your final translations are reliable when deployed.

![Validation successful](images/validation_complete.png)

---

### **Step 5: Saving and applying translations**
Once you have finished translating and validating the translations, depending on the workflow you chose in [Step 2](#step-2-connect-to-your-plugintheme-through-sftp-or-locally), Poedit can either apply the translations directly to your WordPress site, or save the translation files locally inside your plugin/theme's `languages/` folder.

#### Apply translations to the WordPress site
If you connected Poedit Pro to your WordPress site via SFTP:

1. Click `Upload` or `Save` in Poedit. Either option will save the translation files on your WordPress server.
   ![upload to server](images/save_on_server.png)
2. Poedit will automatically:
   - generate the `.po` and `.mo` files. [Here](https://github.com/vslavik/poedit/blob/master/locales/fr.po) is an example `.po` file generated for a French translation. 
   - generate the necessary JSON translation files for Gutenberg. Below is an example of a `.json` generated by Poedit:
     ```json
     {"translation-revision-date": "2025-11-26 14:05+0530", "generator": "Poedit 3.8", "source": "assets/client/admin/chunks/analytics-report-customers.js", "domain": "messages", "locale_data": {"messages": {"": {"domain": "messages", "lang": "hi_IN", "plural-forms": "nplurals=2; plural=(n==0 || n==1);"}, "/coupons": ["/कूपन"], "/customers": ["/ग्राहक"]}}}
     ```
   - upload all files to the WordPress server at the correct WordPress location:
     ```
     wp-content/languages/plugins/
     wp-content/languages/themes/
     ```

Your translations will become active immediately! You can refresh your site to see them.

#### Save translations locally
If you worked with a local plugin or theme, Poedit saves the translation files (`.po`, `.mo`, and any generated JSON files) into your project’s `languages/` directory. Poedit handles both naming and placement automatically. 

To save your translations, go to `File` and select `Save`.

> [!NOTE]
> 1. Poedit will name the files using WordPress conventions in the format `<textdomain>-<locale>.<ext>`. Below is an example of Poedit's naming convention for translations in Hindi-India.
>    ```
>    woocommerce-hi_IN.po
>    woocommerce-hi_IN.mo
>    woocommerce-hi_IN-<hash>.json
>    ```
> 2. By default, Poedit saves all translation files into your project’s `languages/` folder.
>
> If the name or location doesn’t match WordPress conventions, WordPress will not load the translation, even if the file is valid.

You can then upload these files manually to your WordPress site or bundle them with your plugin/theme for distribution.

### **Step 6: Verify your translations are working (optional)** 

After saving your translations, you can confirm that WordPress is loading them correctly.

To verify:

- **Check the frontend or admin screen**  
  Visit the part of WordPress where the translated text appears. Refresh the page after saving.

- **Ensure the site language matches your translation**  
  Go to **Settings → General → Site Language** and select the language you translated into (e.g., Hindi, French).

> [!IMPORTANT]
> We are at the end of this guide. By following these steps, you will be able to translate any internationalization-ready WordPress plugin or theme seamlessly using Poedit Pro.

***

## **Troubleshooting**

If your translations aren’t appearing in WordPress, here are the most common issues to check:

### Issue 1: File name doesn’t match the text domain
WordPress loads translations only when the file name follows:
```
<textdomain>-<locale>.mo
```
For example:
```
woocommerce-hi_IN.mo
```
If the text domain or locale is incorrect, WordPress will not load the file.

### Issue 2: Files are in the wrong folder
Translation files must be placed in:
```
wp-content/languages/plugins/
```
or
```
wp-content/languages/themes/
```
Files stored inside the plugin/theme folder may be ignored unless the code explicitly loads them.

### Issue 3: The WordPress site language is different
Go to:
**Settings → General → Site Language**  
Ensure the selected language matches the locale of your translation file.

### Issue 4: Incorrect or missing placeholders
If placeholders like `%s`, `%d`, or `%1$s` are removed or altered, WordPress will skip the translation.  
> Use Poedit’s **Validate** feature to catch these errors.

### Issue 5: Plugin/theme is not localization-ready
If the code does not wrap strings in WordPress i18n functions—such as `__()`, `_e()`, `_n()`, or `@wordpress/i18n`—Poedit cannot extract or translate them.
