<p align="center">
  <a href="https://payalsutariya.github.io/wordpress-plugin-analyzer/"><img src="https://api.iconify.design/mdi/puzzle-check.svg?color=%232250c8" width="112" height="112" alt="WordPress Plugin Analyzer logo"></a>
</p>

<h1 align="center">WordPress Plugin Analyzer</h1>

> [!WARNING]
> Automated checks can miss problems or flag safe code, so review the results yourself. A clean result does not guarantee that a plugin is secure or that WordPress.org will accept it. This is an independent tool, not affiliated with WordPress.org.

<p align="center">
  <b>Check any WordPress plugin for security problems, errors and WordPress.org rules, right in your browser.</b>
</p>

<p align="center">
  <a href="https://rudreshmodi.github.io/wordpress-plugin-analyzer/" target="_blank" rel="noopener noreferrer">
  <img src="https://img.shields.io/badge/Open_the_Live_Tool-2250C8?style=for-the-badge&logo=rocket&logoColor=white" alt="Open the Live Tool">
</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/WordPress-7.1_%7C_7.2-21759B?style=flat-square&logo=wordpress&logoColor=white" alt="WordPress 7.1 and 7.2">
  <img src="https://img.shields.io/badge/Checks-PHP-777BB4?style=flat-square&logo=php&logoColor=white" alt="Checks PHP">
  <img src="https://img.shields.io/badge/Checks-JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=F7DF1E" alt="Checks JavaScript">
  <img src="https://img.shields.io/badge/Checks-CSS-663399?style=flat-square&logo=css&logoColor=white" alt="Checks CSS">
  <img src="https://img.shields.io/badge/Checks-WooCommerce_HPOS-96588A?style=flat-square&logo=woocommerce&logoColor=white" alt="Checks WooCommerce HPOS">
  <img src="https://img.shields.io/badge/Works-offline-13743F?style=flat-square" alt="Works offline">
  <img src="https://img.shields.io/badge/Your_files-not_uploaded-13743F?style=flat-square" alt="No upload">
</p>

## <img src="https://api.iconify.design/mdi/rocket-launch.svg?color=%232250c8" width="28" height="28" align="center" alt=""> How to use it

1. Open the **[live tool](https://payalsutariya.github.io/wordpress-plugin-analyzer/)**. There is nothing to install and no account to create.
2. Drop in a plugin **ZIP**, a plugin **folder** or a **readme.txt** file.
3. Read the result. Start with the issues at the top, because the most serious ones come first.
4. Download the report as a **PDF** or **HTML** file if you want to share it.

## <img src="https://api.iconify.design/mdi/account-group.svg?color=%231391a8" width="28" height="28" align="center" alt=""> Who it is for

| &nbsp; | If you | The tool helps you |
| :---: | --- | --- |
| <img src="https://api.iconify.design/mdi/account.svg?color=%231391a8" width="28" height="28" align="center" alt=""> | **use&nbsp;WordPress** | See whether a plugin has warning signs before you install it. Send the report to its developer if you have questions. |
| <img src="https://api.iconify.design/mdi/code-braces.svg?color=%238a63e0" width="28" height="28" align="center" alt=""> | **develop&nbsp;plugins** | Find security problems and errors early, with the file, the line and a suggested fix. |
| <img src="https://api.iconify.design/mdi/clipboard-check.svg?color=%231f9d57" width="28" height="28" align="center" alt=""> | **submit&nbsp;to&nbsp;WordPress.org** | Fix what could block your plugin before the review. |

## <img src="https://api.iconify.design/mdi/star-circle.svg?color=%23b98000" width="28" height="28" align="center" alt=""> Features

| &nbsp; | Feature | What it does |
| :---: | --- | --- |
| <img src="https://api.iconify.design/mdi/shield-bug.svg?color=%23d6304a" width="28" height="28" align="center" alt=""> | **Vulnerability&nbsp;search** | Follows data from a visitor through your variables and functions to the place where it can do harm |
| <img src="https://api.iconify.design/mdi/lock-check.svg?color=%23b4142d" width="28" height="28" align="center" alt=""> | **Access&nbsp;control** | Finds missing nonce and permission checks, and public actions that change important data |
| <img src="https://api.iconify.design/mdi/package-variant-remove.svg?color=%23d9621a" width="28" height="28" align="center" alt=""> | **Old&nbsp;libraries** | Recognizes bundled versions of jQuery, Bootstrap, PHPMailer and others with known security problems |
| <img src="https://api.iconify.design/mdi/code-tags-check.svg?color=%238a63e0" width="28" height="28" align="center" alt=""> | **Errors&nbsp;and&nbsp;code&nbsp;quality** | Finds syntax errors, missing files, functions and classes, and code that newer PHP versions removed |
| <img src="https://api.iconify.design/mdi/clipboard-check.svg?color=%231f9d57" width="28" height="28" align="center" alt=""> | **WordPress.org&nbsp;rules** | Shows what must be fixed before you submit the plugin |
| <img src="https://api.iconify.design/mdi/text-box-check.svg?color=%231391a8" width="28" height="28" align="center" alt=""> | **readme.txt&nbsp;check** | Checks each header line and section, and gives you corrected lines to copy |
| <img src="https://api.iconify.design/mdi/file-search.svg?color=%232250c8" width="28" height="28" align="center" alt=""> | **Files&nbsp;and&nbsp;lines** | Shows every file with the problems marked in the code |
| <img src="https://api.iconify.design/mdi/speedometer.svg?color=%233a9a3f" width="28" height="28" align="center" alt=""> | **Score&nbsp;and&nbsp;fixes** | Gives a score out of 100, and explains why each issue matters and how to fix it |
| <img src="https://api.iconify.design/mdi/file-download.svg?color=%23d13a6e" width="28" height="28" align="center" alt=""> | **Reports** | Saves the result as a PDF or HTML file |
| <img src="https://api.iconify.design/mdi/history.svg?color=%23b98000" width="28" height="28" align="center" alt=""> | **History** | Keeps your last 20 checks in your browser |

## <img src="https://api.iconify.design/mdi/shield-bug.svg?color=%23d6304a" width="28" height="28" align="center" alt=""> Security problems it looks for

| Type | Examples |
| --- | --- |
| **Cross-site scripting (XSS)** | Unescaped output, shortcode and block attributes, page address data used as HTML in JavaScript |
| **SQL injection** | Request data in a query without `$wpdb->prepare()` |
| **Code and command execution** | Request data in `eval()`, `call_user_func()` or a server command, and `unserialize()` on request data |
| **File access** | Request data that chooses a file to load, read, write or delete |
| **Unsafe uploads** | Missing file type checks, or PHP files allowed as uploads |
| **Account takeover** | Request data that sets a user role, a site option or the user who is logged in |
| **Missing protection** | No nonce check, no permission check, or a REST route open to everyone |
| **Server requests and redirects** | Request data that chooses the address to contact (SSRF) or to redirect to |
| **Secrets and hidden code** | API keys in files, values that can be guessed, encoded code, administrators with a fixed password |

## <img src="https://api.iconify.design/mdi/help-circle.svg?color=%236b7fa8" width="28" height="28" align="center" alt=""> How to read the result

| Label | Meaning |
| --- | --- |
| **Critical**, **High**, **Medium**, **Low** | How serious the problem is if it is real |
| **Confirmed** | The rule is clearly broken |
| **Possible** | It looks wrong, so check the code |
| **Not sure** | The tool could not decide, often because it found a check nearby |

<details>
<summary><b>For developers: how the check works</b></summary>

<br>

- PHP and JavaScript are parsed into a syntax tree, so comments and text do not cause false matches.
- Request data is followed through variables, class properties, function calls and REST, AJAX, shortcode and block callbacks.
- The tool knows which function makes a value safe for which use. For example, `sanitize_text_field()` is not accepted as protection for SQL or file paths.
- If it finds a permission check or a fixed list of allowed values, it lowers the severity and says so.
- It reads the code but never runs it. It cannot see problems that only appear while the plugin runs, such as faults in your business rules.
- The list of libraries with known problems is built in. The tool does not look up new security reports online.
- A ZIP or folder can have up to 20,000 files and 100 MB of content.

</details>

## <img src="https://api.iconify.design/mdi/lock.svg?color=%236b7fa8" width="28" height="28" align="center" alt=""> Privacy

The check runs in your browser. Your plugin is not uploaded, and the history stays on your device.

## <img src="https://api.iconify.design/mdi/link-variant.svg?color=%232250c8" width="28" height="28" align="center" alt=""> Useful links

- [WordPress plugin security handbook](https://developer.wordpress.org/plugins/security/)
- [WordPress.org plugin guidelines](https://developer.wordpress.org/plugins/wordpress-org/detailed-plugin-guidelines/)
- [How readme.txt works](https://developer.wordpress.org/plugins/wordpress-org/how-your-readme-txt-works/)
- [Plugin Check, the official WordPress.org tool](https://wordpress.org/plugins/plugin-check/)
