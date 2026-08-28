# **Advanced Plugin Development for MyBB**

This tutorial teaches advanced techniques in MyBB plugin development. You should already have solid knowledge of **PHP** and **MySQL**.

Table of Contents

[Advanced Plugin Development for MyBB	1](#advanced-plugin-development-for-mybb)

[How to Use This Guide	2](#how-to-use-this-guide)

[AI Assistance Disclosure	3](#ai-assistance-disclosure)

[Chapter 1\. Plugin Architecture	4](#chapter-1.-plugin-architecture)

[Chapter 2: Using $mybb-\>get\_input	12](#chapter-2:-using-$mybb-\>get_input)

[Chapter 3: PHP 8 Considerations	17](#chapter-3:-php-8-considerations)

[Chapter 4: Permissions	23](#chapter-4:-permissions)

[Chapter 5: Database Schema & Migrations (db.php)	33](#chapter-5:-database-schema-&-migrations-\(db.php\))

[Chapter 6: Optimizations	41](#chapter-6:-optimizations)

[Chapter 7: New Setting Types in MyBB 1.8	47](#chapter-7:-new-setting-types-in-mybb-1.8)

[Chapter 8: Pagination	52](#chapter-8:-pagination)

[Chapter 9: Keyset Pagination (Primary Key Pagination)	53](#chapter-9:-keyset-pagination-\(primary-key-pagination\))

[Chapter 10: Creating a Custom Page	55](#chapter-10:-creating-a-custom-page)

[Chapter 11: Custom Online Locations	61](#chapter-11:-custom-online-locations)

[Chapter 12: Creating a New Admin Module	67](#chapter-12:-creating-a-new-admin-module)

[Chapter 13: Admin Tables	75](#chapter-13:-admin-tables)

[Chapter 14: Admin Forms	82](#chapter-14:-admin-forms)

[Chapter 15: Admin Log Entries	89](#chapter-15:-admin-log-entries)

[Chapter 16: Checking Whether a Plugin Is Installed	96](#chapter-16:-checking-whether-a-plugin-is-installed)

## 

# **How to Use This Guide**

## This guide is designed as a practical, comprehensive reference for advanced MyBB plugin development. It assumes you already have solid experience with PHP, MySQL, and basic MyBB plugin structure. Each chapter focuses on a specific subsystem or technique, allowing you to read the guide linearly or jump directly to the topics relevant to your current project.

### **Structure of the Guide**

* ## **Chapters are organized by major development areas**, such as plugin architecture, input handling, permissions, database migrations, and ACP module creation.

* ## **Each chapter is self‑contained**, with examples, best practices, and explanations that do not require reading previous chapters.

* ## **Page breaks separate major sections**, making navigation easier in both Google Docs and exported PDF formats.

* ## **Code blocks follow MyBB 1.8 conventions**, including modern patterns used in production‑quality plugins.

### **Who This Guide Is For**

* ## Developers building complex or modular MyBB plugins

* ## Developers updating older plugins for PHP 8 compatibility

* ## Anyone wanting to follow modern MyBB development patterns

* ## Developers who want a reference they can revisit during future projects

# **AI Assistance Disclosure**

Parts of this guide were drafted or refined with the assistance of AI.

However, the technical accuracy, architectural decisions, examples, and corrections throughout this document were provided and verified by [**Mark Janssen**](https://community.mybb.com/user-24419.html) , a reputable and experienced developer of MyBB extensions.

AI was used strictly as a writing aid — not as a source of authoritative information.

All plugin patterns, best practices, and implementation details reflect real MyBB development experience and have been manually reviewed for correctness, consistency, and alignment with modern MyBB standards.

## 

# **Chapter 1\. Plugin Architecture**

A MyBB plugin is a modular package consisting of PHP code, templates, settings, language files, and optional database schema changes. Understanding plugin architecture is essential before learning any advanced techniques, because every other part of plugin development builds on this foundation.

This section explains the structure, lifecycle, and components of a modern MyBB plugin, using the **Recent Threads on Index** plugin as the reference model.

## **1\. Plugin File Structure**

Every plugin begins with a single PHP file placed in:

Code

inc/plugins/

Example:

Code

inc/plugins/recentthread.php

This main file contains:

* plugin metadata  
* install / activate / deactivate / uninstall routines  
* `is_installed()`  
* hook registration  
* bootstrap logic (loads `hooks.php` when installed)

More complex plugins include additional files inside a dedicated plugin directory.

### **Modern Example: Recent Threads on Index**

Code

inc/languages/english/recentthreads.lang.php

inc/languages/english/admin/recentthreads.lang.php

inc/plugins/recentthread.php

    \- main plugin file

    \- contains install, activate, is\_installed, deactivate, uninstall

    \- loads hooks.php if installed

inc/plugins/recentthreads/db.php

    \- database changes

inc/plugins/recentthreads/fetcher.php

    \- helper class that retrieves threads and returns an array

inc/plugins/recentthreads/hooks.php

    \- runs hooks with minimal logic

inc/plugins/recentthreads/permissions.php

    \- helper class for permissions

inc/plugins/recentthreads/settings.json

inc/plugins/recentthreads/settings.php

    \- JSON consumed and inserted into database

inc/plugins/recentthreads/templates.json

inc/plugins/recentthreads/templates.php

    \- JSON consumed and inserted into database

### **What Each File Does**

* **recentthread.php** Main plugin file. Contains:  
  * metadata  
  * install / activate / deactivate / uninstall  
  * `is_installed()`  
  * loads `hooks.php` when installed  
* **db.php** Database schema changes (create/drop tables, indexes, etc.).  
* **fetcher.php** Thread retrieval logic. Returns raw thread arrays for rendering.  
* **hooks.php** All hook handlers. Minimal logic — delegates to fetcher/permissions/etc.  
* **permissions.php** Helper class that determines which forums the user can view.  
* **settings.json / settings.php** JSON file defines settings. PHP file imports them into the database.  
* **templates.json / templates.php** JSON file defines templates. PHP file imports them into the database.  
* **language files** Front‑end and ACP language strings.

This structure is modular, maintainable, and reflects modern MyBB plugin architecture.

## **2\. Required Plugin Metadata**

Every plugin must define an `*_info()` function:

Code

function recentthread\_info()

{

    return \[

        "name"          \=\> "Recent Threads on Index",

        "description"   \=\> "Displays recent threads on the forum index.",

        "website"       \=\> "https://example.com",

        "author"        \=\> "Mark",

        "authorsite"    \=\> "https://example.com",

        "version"       \=\> "1.0",

        "compatibility" \=\> "18\*",

       "codename"      \=\> "recentthreads"

    \];

}

This metadata appears in the ACP under **Plugins**. Codename must be unique from any other projects on the community extensions site and are used to determine if an update is available.

## **3\. Activation, Deactivation, Installation, Uninstallation**

Your main plugin file defines:

* `recentthread_install()`  
* `recentthread_is_installed()`  
* `recentthread_activate()`  
* `recentthread_deactivate()`  
* `recentthread_uninstall()`

### **Install**

Used for:

* creating database tables  
* inserting settings  
* inserting templates

### **Activate**

Used for:

* enabling hooks  
* enabling features  
* loading templates/settings into MyBB runtime

### **Deactivate**

Used for:

* disabling hooks  
* disabling features  
* removing runtime changes

### **Uninstall**

Used for:

* dropping tables  
* removing settings  
* removing templates  
* cleaning up persistent data

## **4\. Hook Registration**

Plugins extend MyBB by registering hooks:

Code

$plugins-\>add\_hook("index\_start", "recentthreads\_index\_start");

Hook handlers live in `hooks.php` and contain minimal logic:

Code

function recentthreads\_index\_start()

{

    global $recentthreads;

    $recentthreads \= recentthreads\_fetcher::get\_threads();

}

This keeps the main plugin file clean and maintains separation of concerns.

## **5\. Plugin Lifecycle Overview**

### **Installed**

Plugin file exists and `install()` has run.

### **Activated**

`activate()` has run and hooks are registered.

### **Running**

Hooks execute and plugin logic is active.

### **Deactivated**

Hooks removed, plugin inactive.

### **Uninstalled**

Tables, settings, templates removed.

## **6\. Common Plugin Components**

### **1\. Settings**

Defined in `settings.json`, inserted via `settings.php`.

### **2\. Templates**

Defined in `templates.json`, inserted via `templates.php`.

### **3\. Language Files**

Placed in:

Code

inc/languages/english/recentthreads.lang.php

inc/languages/english/admin/recentthreads.lang.php

### **4\. Database Tables**

Created in `db.php`.

### **5\. Permissions**

Handled in `permissions.php`.

### **6\. Fetcher**

Thread retrieval logic in `fetcher.php`.

### **7\. Hooks**

Minimal logic in `hooks.php`.

## **7\. Best Practices**

### **1\. Prefix Everything**

Tables, settings, templates, and functions should use a prefix:

Code

recentthreads\_cache

recentthreads\_settings

recentthreads\_fetcher::get\_threads()

### **2\. Keep the main plugin file clean**

Only metadata \+ lifecycle \+ hook registration.

### **3\. Use JSON for templates and settings**

Modern, portable, easy to maintain.

### **4\. Always Validate Input**

Use `$mybb->get_input()`.

### **5\. Always Escape Output**

Use `htmlspecialchars_uni()`.

### **6\. Always Typecast IDs**

Use `(int)`.

### **7\. Always Provide Uninstall Routines**

Admins expect clean removal.

## **8\. Summary**

A modern MyBB plugin consists of:

* a main file in `inc/plugins/`  
* metadata  
* install / activate / deactivate / uninstall routines  
* hook registration  
* modular logic files  
* JSON‑based templates and settings  
* language files  
* optional database schema changes  
* optional permission helpers  
* optional fetcher classes

Using the Recent Threads plugin structure as the model provides a clean, maintainable, and modern architecture.

# **Chapter 2: Using `$mybb->get_input`**

The `$mybb->get_input()` method is the recommended way to retrieve user‑supplied input in MyBB 1.8. It provides automatic typecasting, prevents undefined index warnings, and protects against accidental array injection. It should be used instead of accessing `$mybb->input` directly.

## **Why `$mybb->get_input` Is Preferred**

Directly accessing `$mybb->input['field']` has several problems:

* It triggers undefined index warnings in PHP 7 and PHP 8 when the field is missing.  
* It does **not** typecast values, which can lead to:  
  * SQL injection risks  
  * incorrect comparisons  
  * unexpected behavior  
* It does not protect against **array injection**, where a user submits `field[]=value` and breaks your logic.

`$mybb->get_input()` solves all of these issues by:

* safely checking if the parameter exists  
* returning a default value when missing  
* typecasting the value to the expected type  
* preventing array injection unless explicitly allowed

## **Method Signature**

### **Code Block — Apply Black Background \+ White Monospace Text**

Code

$mybb-\>get\_input(string $field, int $type \= MyBB::INPUT\_STRING)

## **Supported Types**

* `MyBB::INPUT_STRING`  
* `MyBB::INPUT_INT`  
* `MyBB::INPUT_FLOAT`  
* `MyBB::INPUT_ARRAY`  
* `MyBB::INPUT_BOOL`

If no type is specified, the value defaults to **string**.

## **Basic Examples**

### **Integer Input**

Code

$uid \= $mybb-\>get\_input('uid', MyBB::INPUT\_INT);

### **String Input**

Code

$username \= $mybb-\>get\_input('username', MyBB::INPUT\_STRING);

### **Array Input**

Code

$items \= $mybb-\>get\_input('items', MyBB::INPUT\_ARRAY);

### **Boolean Input**

Code

$is\_enabled \= $mybb-\>get\_input('enabled', MyBB::INPUT\_BOOL);

## **Preventing Array Injection**

If a user submits:

Code

parameter\[\]=x

and your code does:

Code

$db-\>escape\_string($mybb-\>input\['parameter'\]);

PHP will throw:

> Warning: Array to string conversion

Using:

Code

$mybb-\>get\_input('parameter', MyBB::INPUT\_STRING)

prevents this by rejecting arrays unless you explicitly request them.

## **Input Validation Best Practices**

Typecasting is **not** validation. After retrieving input, you should still validate it.

### **Range Validation**

Code

$page \= $mybb-\>get\_input('page', MyBB::INPUT\_INT);

if ($page \< 1\) {

    $page \= 1;

}

### **Whitelist Validation**

Code

$sort \= $mybb-\>get\_input('sort', MyBB::INPUT\_STRING);

$allowed \= \['asc', 'desc'\];

if (\!in\_array($sort, $allowed, true)) {

    $sort \= 'asc';

}

### **Array Validation**

Code

$ids \= $mybb-\>get\_input('ids', MyBB::INPUT\_ARRAY);

$ids \= array\_map('intval', $ids);

## **Security Considerations**

Even after using `$mybb->get_input()`:

* Never trust user input.  
* Always sanitize values before using them in SQL queries.  
* Always validate values before using them in logic.  
* Always escape values before inserting into templates.

### **Example**

Code

$username \= $mybb-\>get\_input('username', MyBB::INPUT\_STRING);

$un \= $db-\>escape\_string($username);

$query \= $db-\>simple\_select('users', '\*', "username={$un}");

## **Common Mistakes to Avoid**

### **❌ Using `$mybb->input` directly**

Leads to warnings and unsafe values.

### **❌ Forgetting to specify the type**

Defaults to string, which may break numeric logic.

### **❌ Assuming typecasting \= validation**

You must still validate ranges, formats, and allowed values.

### **❌ Allowing arrays unintentionally**

Always specify `MyBB::INPUT_STRING` unless you expect an array.

## **Summary**

`$mybb->get_input()` is the safest and most reliable way to retrieve user input in MyBB plugins. It prevents warnings, enforces typecasting, blocks array injection, and improves compatibility with PHP 7 and PHP 8\. Always validate and sanitize input after retrieving it.

# **Chapter 3: PHP 8 Considerations**

PHP 8 introduced stricter error handling, deprecations, and behavioral changes that directly impact MyBB plugin development. Many plugins written for older PHP versions will produce warnings or errors unless updated. This section explains the most common issues and how to avoid them.

## **1\. Undefined Variable and Undefined Index Warnings**

PHP 8 treats undefined variables and undefined array indexes as **warnings**, not notices. This affects MyBB templates and plugin logic.

### **Common Problem**

Code  
if ($condition) {  
    $output \= "Hello";  
}  
echo $output;   // Warning: Undefined variable $output

### **Correct Approach**

Always initialize variables before use:

Code  
$output \= "";

if ($condition) {  
    $output \= "Hello";  
}

### **Template Variables**

Any variable used inside a template **must be initialized**, even if empty:

Code  
$myvar \= "";  
eval("\\$page \= \\"".$templates-\>get("my\_template")."\\";");

If you forget this, PHP 8 will throw warnings when evaluating templates.

## **2\. Undefined Array Index**

Accessing an array key that does not exist now produces a warning:

### **Problem**

Code  
$value \= $mybb-\>input\['missing\_key'\];   // Warning

### **Correct Approach**

Use `$mybb->get_input()`:

Code  
$value \= $mybb-\>get\_input('missing\_key', MyBB::INPUT\_STRING);

This avoids warnings and ensures safe typecasting.

## **3\. Dynamic Property Deprecation (PHP 8.2)**

This is one of the **most important** changes for MyBB plugin developers.

PHP 8.2 deprecates creating class properties dynamically:

### **Problem**

Code  
class Storyboard {  
    public function run() {  
        $this-\>chapter \= 5;   // Deprecated: dynamic property  
    }  
}

### **Correct Approach**

Declare all properties explicitly:

Code  
class Storyboard {  
    public int $chapter \= 0;

    public function run() {  
        $this-\>chapter \= 5;  
    }  
}

### **Why This Matters**

Many older MyBB plugins use dynamic properties without declaring them. Under PHP 8.2+, this produces warnings and will become **fatal errors** in future PHP versions.

## **4\. Changes to String to Number Comparisons**

PHP 8 changed how strings are compared to numbers.

### **Problem**

Code  
if ("abc" \== 0\) { ... }   // True in older PHP, false in PHP 8

### **Correct Approach**

Always typecast input:

Code  
$uid \= (int)$mybb-\>get\_input('uid', MyBB::INPUT\_INT);

This prevents unexpected behavior in comparisons.

## **5\. Changes to `implode()` Argument Order**

PHP 8 warns if you use the old argument order:

### **Problem**

Code  
implode($array, ",");   // Deprecated order

### **Correct Approach**

Code  
implode(",", $array);

## **6\. Changes to `count()` on Non‑Countable Types**

PHP 8 throws a warning if you call `count()` on something that isn’t countable.

### **Problem**

Code  
$count \= count($value);   // Warning if $value is null or string

### **Correct Approach**

Code  
$count \= is\_array($value) ? count($value) : 0;

## **7\. Template Eval Strictness**

MyBB templates are evaluated using `eval()`. PHP 8 is stricter about:

* undefined variables  
* invalid string interpolation  
* malformed template syntax

### **Best Practice**

Initialize **every** variable used in a template:

Code  
$header \= "";  
$body \= "";  
$footer \= "";

eval("\\$page \= \\"".$templates-\>get("my\_template")."\\";");

## **8\. Switch Statements Require Default Cases**

PHP 8 is stricter about unhandled cases.

### **Problem**

Code  
switch ($action) {  
    case "add":  
        ...  
        break;  
}

If `$action` is anything else, PHP may produce warnings depending on context.

### **Correct Approach**

Code  
switch ($action) {  
    case "add":  
        ...  
        break;

    default:  
        // fallback behavior  
        break;  
}

## **9\. Using `isset()` vs `empty()`**

PHP 8 treats these differently in more situations.

### **Best Practice**

Use `isset()` when checking existence:

Code  
if (isset($mybb-\>input\['value'\])) { ... }

Use `empty()` when checking truthiness:

Code  
if (empty($mybb-\>input\['value'\])) { ... }

But prefer `$mybb->get_input()` whenever possible.

## **10\. Summary of PHP 8 Best Practices**

* Always initialize variables before use.  
* Always initialize template variables.  
* Always use `$mybb->get_input()` instead of `$mybb->input`.  
* Always declare class properties (no dynamic properties).  
* Always typecast numeric input.  
* Always validate input after typecasting.  
* Always sanitize values before SQL queries.  
* Always escape values before inserting into templates.  
* Always include default cases in switch statements.  
* Always check countability before calling `count()`.

# **Chapter 4: Permissions**

Permissions determine what content a user can see and what actions they can perform. MyBB has two distinct permission systems:

1. **Front‑end permissions** — forum visibility, thread visibility, and usergroup capabilities  
2. **Admin Control Panel permissions** — access to ACP modules and administrative tools

Your plugin uses a dedicated `permissions.php` helper class to centralize front‑end permission logic, while ACP permissions are handled automatically by the MyBB core once registered.

This section explains both systems clearly and correctly.

## **1\. Why Permissions Matter**

Permissions ensure:

* users only see content they are allowed to see  
* threads from hidden or password‑protected forums never leak  
* plugin features behave consistently with MyBB’s permission model  
* ACP modules are only accessible to authorized administrators

Your Recent Threads plugin uses permissions to:

* filter out forums the user cannot view  
* avoid showing threads from password‑protected forums  
* respect “can view threads” and “can view others’ threads”  
* ensure ACP access is restricted to admins with the correct permission

## 2\. Front‑End Permission Sources

Front‑end permissions come from three places.

### 1\. Usergroup Permissions

Loaded into:

Code

$mybb-\>usergroup

These determine:

* can view board  
* can search  
* can use private messages  
* moderation capabilities  
* general user privileges

### 2\. Forum Permissions

Loaded via:

Code

forum\_permissions($fid)

These determine:

* can view forum  
* can view threads  
* can view others’ threads  
* can post replies  
* can post threads  
* can search forum

### 3\. Forum Metadata

From `mybb_forums`:

* active/inactive  
* password protection  
* visibility  
* parent/child relationships

### 4\. Permission Helper Class (permissions.php)

Your plugin uses a dedicated helper class to centralize permission logic. This is the correct modern approach.

### 5\. Example Structure

Code

class recentthreads\_permissions

{

    public static function can\_view\_forum($fid)

    {

        $permissions \= forum\_permissions($fid);

        if ($permissions\['canview'\] \!= 1\)

        {

            return false;

        }

        if ($permissions\['canviewthreads'\] \!= 1\)

        {

            return false;

        }

        return true;

    }

    public static function filter\_forums(array $fids)

    {

        $allowed \= \[\];

        foreach ($fids as $fid)

        {

            if (self::can\_view\_forum($fid))

            {

                $allowed\[\] \= $fid;

            }

        }

        return $allowed;

    }

}

### 6\. Why this class is essential

* keeps permission logic out of hooks  
* keeps permission logic out of fetcher  
* ensures consistent behavior  
* prevents accidental leaks of restricted content  
* makes the plugin easier to maintain

## **4\. Checking Forum Permissions**

To check whether a user can view a forum:

Code

$permissions \= forum\_permissions($fid);

if ($permissions\['canview'\] \!= 1\)

{

    // User cannot view this forum

}

To check whether a user can view threads:

Code

if ($permissions\['canviewthreads'\] \!= 1\)

{

    // User cannot view threads in this forum

}

To check whether a user can view others’ threads:

Code

if ($permissions\['canviewothers'\] \!= 1\)

{

    // User can only view their own threads

}

## **5\. Password‑Protected Forums**

MyBB stores forum passwords in:

Code

mybb\_forums.password

Users who have entered the password have a cookie:

Code

forumpass\[fid\]

To check:

Code

if ($forum\['password'\] \!= '' && \!isset($mybb-\>cookies\['forumpass'\]\[$fid\]))

{

    // User has not unlocked this forum

}

Your permission helper should handle this automatically.

## **6\. Filtering Forums Before Fetching Threads**

Your fetcher should **never** query threads from forums the user cannot view.

Correct pattern:

Code

$forums \= recentthreads\_permissions::filter\_forums($all\_forums);

$threads \= recentthreads\_fetcher::get\_threads($forums);

This ensures:

* no restricted threads appear  
* no SQL queries hit restricted forums  
* no accidental data leaks occur

## **7\. Admin Control Panel Permissions**

ACP permissions work differently from front‑end permissions.

### **Key rule:**

Once your plugin registers its ACP permission key, **MyBB’s core automatically enforces access.**

You do **not** manually check permissions inside your ACP module.

## **Registering ACP Permissions**

Use the hook:

Code

admin\_config\_permissions

Correct implementation:

Code

$plugins-\>add\_hook("admin\_config\_permissions", "recentthreads\_admin\_permissions");

function recentthreads\_admin\_permissions(&$admin\_permissions)

{

    $admin\_permissions\['recentthreads'\] \= "Can manage Recent Threads settings";

}

This adds a checkbox in:

**ACP → Users & Groups → Admin Permissions → Your Admin Group**

### **After this:**

* MyBB automatically blocks unauthorized admins  
* Your ACP module is only accessible to admins with the permission  
* You do not write any manual permission checks

This is the correct modern behavior.

## 8\. Best Practices

### **1\. Centralize permission logic**

Use a helper class (`permissions.php`).

### **2\. Filter forums before fetching threads**

Never fetch threads from restricted forums.

### **3\. Respect password‑protected forums**

Check for `forumpass[fid]`.

### **4\. Never check ACP permissions manually**

The core handles it once registered.

### **5\. Always sanitize forum IDs**

Use `(int)$fid`.

### **6\. Never trust GET/POST values**

Even in ACP.

### **7\. Keep templates free of permission logic**

Templates should only display data.

## 9\. Summary

Permissions determine what content users can see and what actions they can perform. Your plugin uses a dedicated `permissions.php` helper class to ensure:

* consistent permission checks  
* safe thread retrieval  
* no data leaks  
* correct ACP access control

Front‑end permissions must be checked manually. ACP permissions are enforced automatically by MyBB once registered.

This is the correct modern architecture for MyBB plugins.

### **In `forumselect`, the value `-1` means “All Forums”.**

I’ll produce a polished, Google‑Docs‑ready version with properly separated code blocks.

Here is the **fully rewritten, expanded, modernized, and Google‑Docs‑ready** **Database Schema & Migrations (db.php)** section — built specifically around your plugin architecture and the way MyBB’s database layer actually works.

This section is complete, accurate, and structured to match the rest of your guide.

# **Chapter 5: Database Schema & Migrations (db.php)**

Many plugins need to store persistent data — cached results, logs, configuration, or plugin‑specific records. MyBB provides a database abstraction layer that works across MySQL, MySQLi, and PostgreSQL. Your plugin uses a dedicated `db.php` file to handle all schema creation, updates, and removal.

This section explains how to design, create, migrate, and remove database tables safely and correctly.

## 1\. Why Use a Dedicated db.php File

Your plugin architecture separates database logic into:

Code

inc/plugins/recentthreads/db.php

This file is responsible for:

* creating tables during installation  
* updating tables during upgrades  
* dropping tables during uninstall  
* handling schema versioning  
* ensuring compatibility across database engines

### **Benefits of this approach**

* keeps install/activate functions clean  
* centralizes schema logic  
* makes migrations easier  
* avoids duplication  
* improves maintainability  
* ensures consistent behavior across plugin versions

## 2\. MyBB’s Database Abstraction Layer

MyBB exposes the database through:

Code

global $db;

The `$db` object provides:

* `create_table()`  
* `drop_table()`  
* `add_column()`  
* `drop_column()`  
* `add_index()`  
* `drop_index()`  
* `table_exists()`  
* `write_query()`  
* `simple_select()`  
* `insert_query()`  
* `update_query()`  
* `delete_query()`

Your plugin should **never** write raw SQL unless absolutely necessary.

## 3\. Creating Tables

Tables are created during installation using `$db->write_query()` or `$db->create_table()`.

### **Example: Creating a Cache Table**

Code

function recentthreads\_create\_tables()

{

    global $db;

    if (\!$db-\>table\_exists("recentthreads\_cache"))

    {

        $db-\>write\_query("

            CREATE TABLE \`" . TABLE\_PREFIX . "recentthreads\_cache\` (

                \`id\` int unsigned NOT NULL AUTO\_INCREMENT,

                \`cache\_key\` varchar(64) NOT NULL,

                \`cache\_value\` text NOT NULL,

                \`updated\_at\` int unsigned NOT NULL,

                PRIMARY KEY (\`id\`),

                KEY \`cache\_key\` (\`cache\_key\`)

            ) ENGINE=InnoDB " . $db-\>build\_create\_table\_collation() . ";

        ");

    }

}

### **Notes**

* Always check `table_exists()` before creating.  
* Always use `TABLE_PREFIX`.  
* Always specify indexes.  
* Always specify a collation using `build_create_table_collation()`.  
* Always use `ENGINE=InnoDB` for modern MySQL.

## 4\. Dropping Tables

Tables are dropped during uninstall:

Code

function recentthreads\_drop\_tables()

{

    global $db;

    if ($db-\>table\_exists("recentthreads\_cache"))

    {

        $db-\>drop\_table("recentthreads\_cache");

    }

}

### **Notes**

* Never drop tables during deactivate.  
* Only drop tables during uninstall.  
* Always check `table_exists()` first.

## 5\. Adding Columns (Migrations)

When updating your plugin, you may need to add columns.

Code

function recentthreads\_add\_column()

{

    global $db;

    if ($db-\>table\_exists("recentthreads\_cache"))

    {

        if (\!$db-\>field\_exists("expires\_at", "recentthreads\_cache"))

        {

            $db-\>add\_column("recentthreads\_cache", "expires\_at", "int unsigned NOT NULL DEFAULT 0");

        }

    }

}

### **Notes**

* Always check `field_exists()` before adding.  
* Never assume the column exists.  
* This prevents fatal errors during upgrades.

## 6\. Dropping Columns

Code

function recentthreads\_drop\_column()

{

    global $db;

    if ($db-\>table\_exists("recentthreads\_cache"))

    {

        if ($db-\>field\_exists("expires\_at", "recentthreads\_cache"))

        {

            $db-\>drop\_column("recentthreads\_cache", "expires\_at");

        }

    }

}

## 7\. Adding Indexes

Indexes dramatically improve performance for large forums.

Code

$db-\>add\_index("recentthreads\_cache", "cache\_key", "cache\_key");

### **Notes**

* Index names must be unique.  
* Indexes should match your query patterns.  
* Always check if the index exists before adding.

## 8\. Dropping Indexes

Code

$db-\>drop\_index("recentthreads\_cache", "cache\_key");

## 9\. Schema Versioning

Your plugin should store a schema version in settings or a dedicated table.

Example:

Code

$schema\_version \= (int)$mybb-\>settings\['recentthreads\_schema\_version'\];

During installation or upgrade:

Code

if ($schema\_version \< 2\)

{

    recentthreads\_add\_column();

    recentthreads\_update\_schema\_version(2);

}

### **Why schema versioning matters**

* prevents repeated migrations  
* ensures upgrades are safe  
* allows incremental changes  
* avoids breaking existing installations

## 10\. Safe Migrations

Safe migrations follow these rules:

* **never** assume a column exists  
* **never** assume a table exists  
* **always** check before modifying  
* **always** wrap migrations in version checks  
* **never** drop user data during upgrades  
* **always** drop tables only during uninstall

## 11\. Best Practices

### **1\. Prefix everything**

Tables should always use your codename:

Code

recentthreads\_cache

recentthreads\_log

recentthreads\_settings

### **2\. Use InnoDB**

MyBB defaults to InnoDB; match it.

### **3\. Always specify collation**

Use:

Code

$db-\>build\_create\_table\_collation()

### **4\. Never store serialized PHP**

Use JSON instead.

### **5\. Never store large blobs**

Use text fields or separate tables.

### **6\. Always index frequently queried columns**

Especially foreign keys and lookup keys.

### **7\. Keep db.php focused**

Only schema logic belongs here.

## 12\. Summary

Your `db.php` file is responsible for:

* creating tables  
* dropping tables  
* adding columns  
* dropping columns  
* adding indexes  
* dropping indexes  
* schema versioning  
* safe migrations

This modular approach keeps your plugin maintainable, predictable, and compatible with MyBB’s database abstraction layer.

# **Chapter 6: Optimizations**

Optimizations ensure your plugin performs well on forums of all sizes — from small communities to large boards with millions of posts. MyBB’s plugin system is flexible, but it does not protect developers from writing slow code. This section provides practical, targeted optimization techniques that apply directly to modern plugin architecture.

## **1\. Minimize SQL Queries**

MyBB’s biggest performance bottleneck is excessive queries.

### **Best Practices**

* Combine queries whenever possible  
* Avoid querying inside loops  
* Use `IN (...)` instead of multiple single‑row queries  
* Only select the columns you need  
* Always index columns used in `WHERE` or `ORDER BY`

### **Example (Bad)**

Code

foreach ($thread\_ids as $tid)

{

    $db-\>simple\_select("threads", "\*", "tid={$tid}");

}

### **Example (Good)**

Code

$db-\>simple\_select("threads", "tid, subject, uid", "tid IN (" . implode(",", $thread\_ids) . ")");

## **2\. Use Caching for Expensive Operations**

Your plugin already includes a dedicated `cache.php` file — use it.

### **Cache candidates**

* thread lists  
* permission‑filtered forum lists  
* computed settings  
* expensive joins  
* repeated lookups

### **Rules**

* cache results that don’t change every request  
* invalidate cache when data changes  
* never cache user‑specific data globally

## **3\. Avoid Heavy Logic in Hooks**

Hooks run frequently — sometimes on every page load.

### **Best Practices**

* keep hook functions minimal  
* delegate logic to fetcher/permissions/cache classes  
* avoid complex loops inside hook handlers  
* avoid SQL queries inside hook handlers

Your architecture already follows this pattern (`hooks.php` is minimal).

## **4\. Pre‑Filter Forums Before Fetching Threads**

Permissions checks are expensive. Filtering forums *before* running thread queries reduces load dramatically.

### **Correct Pattern**

Code

$forums \= recentthreads\_permissions::filter\_forums($all\_forums);

$threads \= recentthreads\_fetcher::get\_threads($forums);

### **Why this matters**

* reduces SQL workload  
* avoids scanning restricted forums  
* prevents unnecessary joins

## **5\. Index Your Tables**

Indexes are essential for performance on large forums.

### **Index candidates**

* foreign keys (`fid`, `tid`, `uid`)  
* lookup keys (`cache_key`)  
* sorting keys (`updated_at`)

### **Rule**

If you query a column frequently, index it.

## **6\. Avoid Repeated Permission Checks**

Permission checks are expensive because they involve:

* forum metadata  
* usergroup permissions  
* password protection  
* nested forum inheritance

### **Optimization**

Cache permission results inside your permission helper:

Code

static $cache \= \[\];

if (isset($cache\[$fid\]))

{

    return $cache\[$fid\];

}

$cache\[$fid\] \= $result;

return $result;

This prevents repeated calls to `forum_permissions()`.

## **7\. Use Lightweight Data Structures**

When returning data from your fetcher:

* avoid returning full thread rows  
* return only the fields you need  
* normalize data into small arrays

### **Example**

Code

\[

    'tid' \=\> 123,

    'subject' \=\> 'Hello World',

    'username' \=\> 'Mark',

    'lastpost' \=\> 1690000000

\]

This reduces memory usage and speeds up template rendering.

## **8\. Avoid Logic in Templates**

Templates should only display data.

### **Why**

* logic in templates is slower  
* logic in templates is harder to maintain  
* logic in templates breaks caching  
* logic in templates increases rendering time

Your architecture already avoids this by using fetcher \+ permissions \+ cache.

## **9\. Use JSON for Settings and Templates**

JSON is faster to parse and easier to maintain than XML.

Your plugin already uses:

Code

settings.json

templates.json

This is a modern optimization that improves:

* readability  
* maintainability  
* import performance  
* version control diffs

## Summary

Optimizations ensure your plugin performs well on forums of all sizes. The most important techniques are:

* minimize SQL queries  
* use caching  
* keep hooks lightweight  
* pre‑filter forums  
* index frequently queried columns  
* avoid repeated permission checks  
* return lightweight data structures  
* avoid logic in templates  
* use JSON for settings and templates

Your plugin architecture already supports all of these optimizations, making it a strong model for modern MyBB development.

# **Chapter 7: New Setting Types in MyBB 1.8**

MyBB 1.8 introduced several new ACP setting types that allow plugin developers to create more flexible and user‑friendly configuration options. These types are especially useful when you need to let administrators choose forums, usergroups, or numeric values without manually entering IDs.

The three major new types are:

* **forumselect**  
* **groupselect**  
* **numeric**

Each type behaves differently and stores values in a specific format.

## **1\. `forumselect`**

The `forumselect` type creates a multi‑select list of all forums in the ACP. Administrators can choose one or more forums, or select special values such as **None** or **All**.

### **Stored Values**

* A comma‑separated list of forum IDs  
* `-1` means **All forums**  
* `0` means **None selected**

### **Example Setting Definition**

Code

array(

    "name" \=\> "myplugin\_forums",

    "title" \=\> "Forums to Apply",

    "description" \=\> "Select which forums this plugin should operate on.",

    "optionscode" \=\> "forumselect",

    "value" \=\> "-1"

)

### **Retrieving the Value**

Code

$forums \= $mybb-\>settings\['myplugin\_forums'\];

### **Handling Special Values**

Code

if ($forums \== "-1") {

    // All forums

} elseif ($forums \== "0" || $forums \=== "") {

    // None selected

} else {

    // Specific forums

    $forum\_ids \= explode(",", $forums);

}

### **Important Notes**

* The list is automatically generated from the forum structure.  
* Multi‑select is supported.  
* Always check for `-1` before exploding the list.

## **2\. `groupselect`**

The `groupselect` type creates a multi‑select list of usergroups. This is useful when your plugin needs to restrict features to certain groups.

### **Stored Values**

* A comma‑separated list of group IDs  
* `0` means **None selected**

### **Example Setting Definition**

Code

array(

    "name" \=\> "myplugin\_groups",

    "title" \=\> "Allowed Usergroups",

    "description" \=\> "Select which usergroups may use this feature.",

    "optionscode" \=\> "groupselect",

    "value" \=\> "3,4"   // Example: Mods and Super Mods

)

### **Retrieving the Value**

Code

$groups \= $mybb-\>settings\['myplugin\_groups'\];

$group\_ids \= explode(",", $groups);

### **Usage Example**

Code

if (in\_array($mybb-\>user\['usergroup'\], $group\_ids)) {

    // User is allowed

}

## **3\. `numeric`**

The `numeric` type ensures the setting is always stored as an integer. This is useful for:

* limits  
* counters  
* thresholds  
* time intervals  
* pagination values  
* feature toggles that require numeric input

### **Example Setting Definition**

Code

array(

    "name" \=\> "myplugin\_limit",

    "title" \=\> "Item Limit",

    "description" \=\> "Maximum number of items to display.",

    "optionscode" \=\> "numeric",

    "value" \=\> "10"

)

### **Retrieving the Value**

Code

$limit \= (int)$mybb-\>settings\['myplugin\_limit'\];

### **Best Practice**

Always cast numeric settings to integers when using them:

Code

$limit \= (int)$mybb-\>settings\['myplugin\_limit'\];

## Best Practices for New Setting Types

### **1\. Always Validate Settings**

Even though MyBB enforces types, you should still validate values before using them.

### **2\. Always Handle Special Values**

Especially for `forumselect`:

* `-1` → All forums  
* `0` → None

### **3\. Always Cast Numeric Settings**

Never trust raw string values.

### **4\. Always Document Setting Behavior**

Admins should know what “All” or “None” means.

### **5\. Always Use Meaningful Setting Names**

Avoid generic names like `setting1`.

# **Chapter 8: Pagination**

### **1\. Count total items**

Code  
$query \= $db-\>simple\_select("sometable", "COUNT(primarykey) AS total", "conditions");  
$total \= $db-\>fetch\_field($query, "total");

### **2\. Determine items per page**

Code  
if ($mybb-\>settings\['ppp'\]) {  
    $perpage \= (int)$mybb-\>settings\['ppp'\];  
} else {  
    $perpage \= 10;  
}  
$pages \= ceil($total / $perpage);

### **3\. Determine current page**

Code  
$page \= $mybb-\>get\_input("page", MyBB::INPUT\_INT);  
if ($page \< 1\) { $page \= 1; }  
if ($page \> $pages) { $page \= $pages; }

### **4\. Build base URL**

Code  
$url \= $mybb-\>settings\['bburl'\] . "/somepage.php?parameter1=$x";

### **5\. Generate pagination**

Code  
$pagination \= multipage($total, $perpage, $page, $url);

# **Chapter 9: Keyset Pagination (Primary Key Pagination)**

### ***(Advanced Performance Technique)***

Offset‑based pagination (`LIMIT offset, perpage`) becomes slow on large tables because MySQL must scan and discard rows up to the offset.

### **Why OFFSET Pagination Is O(n)**

* Page 1 → fast  
* Page 50 → discards 49 × perpage rows  
* Page 500 → discards 499 × perpage rows

The cost grows linearly with the offset → **O(n)**.

### **Keyset Pagination Example**

#### **First page:**

Code  
$query \= $db-\>query("  
    SELECT \*  
    FROM sometable  
    ORDER BY id  
    LIMIT {$perpage}  
");

#### **Subsequent pages:**

Code  
$last\_id \= $mybb-\>get\_input('lastid', MyBB::INPUT\_INT);

$query \= $db-\>query("  
    SELECT \*  
    FROM sometable  
    WHERE id \> {$last\_id}  
    ORDER BY id  
    LIMIT {$perpage}  
");

### **Why Keyset Pagination Is O(1)**

* `WHERE id > X` uses the primary key index  
* MySQL jumps directly to the correct row  
* No discarded rows  
* Fetch cost is only **O(perpage)**

### **When to Use Keyset Pagination**

* Large tables  
* Numeric primary keys  
* Next/previous navigation  
* High‑performance plugins

MyBB 1.8 does not use this internally, but plugin developers *can and should* use it for performance‑critical features.

# **Chapter 10: Creating a Custom Page**

Custom pages allow you to add new front‑end functionality to MyBB without modifying core files. A properly built custom page should:

* define required constants  
* initialize template variables  
* load global MyBB context  
* enforce permissions  
* load templates efficiently  
* avoid unnecessary queries  
* output content using `output_page()`

This section explains the correct structure and best practices for building custom pages in MyBB 1.8.

## **1\. Required Constants**

Every custom page must define `IN_MYBB` before loading `global.php`. Optional constants allow you to disable plugins or hide the page from Who’s Online.

### **Code Block**

Code  
define("IN\_MYBB", 1);

// Optional: disable plugins on this page  
define("NO\_PLUGINS", 1);

// Optional: hide this page from Who's Online  
define("NO\_ONLINE", 1);

## **2\. Template Preloading (`$templatelist`)**

MyBB loads templates on demand. If you do not preload them, **each template used will trigger an extra database query**.

To avoid this, define `$templatelist` **before** including `global.php`.

### **Code Block**

Code  
$templatelist \= "my\_template1,my\_template2,my\_template3,";  
require\_once "global.php";

### **Best Practice**

Always preload templates when building custom pages.

## **3\. Permission Enforcement**

You can restrict access using:

* built‑in usergroup permissions  
* custom usergroup fields  
* specific usergroup IDs  
* combinations of primary \+ additional groups

### **Using Built‑In Permissions**

Code  
if (\!$mybb-\>usergroup\['canview'\]) {  
    error\_no\_permission();  
}

### **Restricting to Specific Usergroups**

Code  
$allowed \= \[3, 4, 6\]; // Example: Moderators

$usergroups \= $mybb-\>user\['usergroup'\];

if ($mybb-\>user\['additionalgroups'\]) {  
    $usergroups .= "," . $mybb-\>user\['additionalgroups'\];  
}

$usergroups \= explode(",", $usergroups);

if (\!array\_intersect($usergroups, $allowed)) {  
    error\_no\_permission();  
}

## **4\. Initializing Template Variables**

PHP 8 requires **all variables used inside templates to be initialized**, even if empty.

### **Code Block**

Code  
$header \= "";  
$body \= "";  
$footer \= "";

If you forget this, PHP 8 will throw warnings during `eval()`.

## **5\. Using Templates**

MyBB templates are loaded using `$templates->get()` and evaluated with `eval()`.

### **Code Block**

Code  
eval("\\$content \= \\"".$templates-\>get("my\_template1")."\\";");

### **Best Practices**

* Always escape user‑generated content before inserting into templates.  
* Always initialize variables used inside templates.  
* Keep template logic minimal — do logic in PHP, not in templates.

## **6\. Using Caches**

If your page uses data that rarely changes, use MyBB’s cache system to reduce database queries.

### **Code Block**

Code  
$usergroups \= $cache-\>read("usergroups");

### **When to Use Caching**

* usergroup lists  
* settings  
* plugin configuration  
* static lookup tables

### **When NOT to Use Caching**

* dynamic content  
* user‑specific content  
* frequently changing data

## **7\. Outputting the Page**

All custom pages must end with `output_page()`. This ensures:

* proper header/footer rendering  
* debug information (if enabled)  
* correct MyBB layout

### **Code Block**

Code  
output\_page($content);

## **8\. Recommended Page Structure**

Below is a clean, modern structure for a custom page.

### **Code Block**

Code  
define("IN\_MYBB", 1);  
define("NO\_PLUGINS", 1);  
define("NO\_ONLINE", 1);

$templatelist \= "my\_template1,my\_template2,";  
require\_once "global.php";

// Permission check  
if (\!$mybb-\>usergroup\['canview'\]) {  
    error\_no\_permission();  
}

// Initialize template variables  
$header \= "";  
$body \= "";  
$footer \= "";

// Load cache if needed  
$usergroups \= $cache-\>read("usergroups");

// Page logic here  
$body \= "Hello World\!";

// Load template  
eval("\\$page \= \\"".$templates-\>get("my\_template1")."\\";");

// Output page  
output\_page($page);

## **9\. Security Considerations**

Custom pages must follow MyBB security practices:

### **1\. Escape Output**

Always escape user input before inserting into templates:

Code  
$username \= htmlspecialchars\_uni($mybb-\>user\['username'\]);

### **2\. Validate Input**

Never trust GET/POST values:

Code  
$id \= $mybb-\>get\_input('id', MyBB::INPUT\_INT);

### **3\. Avoid Direct SQL Injection**

Always use `$db->escape_string()` or typecasting:

Code  
$id \= (int)$id;

### **4\. Avoid Exposing Sensitive Data**

Do not output:

* raw usergroup permissions  
* internal IDs  
* admin‑only fields

### **5\. Avoid Using `NO_PLUGINS` Unless Necessary**

Disabling plugins removes:

* security hooks  
* logging hooks  
* permission hooks

Use only when required.

## **10\. Optional Enhancements**

### **Breadcrumb Navigation**

Code  
add\_breadcrumb("My Page", "my\_page.php");

### **Page‑Specific Stylesheet**

Code  
$headerinclude .= "\<link rel=\\"stylesheet\\" href=\\"css/mypage.css\\" /\>";

### **Language File Usage**

Code  
$lang-\>load("myplugin");  
$title \= $lang-\>myplugin\_title;

# **Chapter 11: Custom Online Locations**

MyBB’s Who’s Online system shows what each user is currently doing on the forum. Plugins can extend this system by defining **custom online locations** for new pages or actions.

To add custom locations, you must use two hooks:

1. `fetch_wol_activity_end` Determines *what the user is doing* based on the URL.  
2. `build_friendly_wol_location_end` Converts the activity code into a *human‑readable description*.

This section explains how to implement both hooks correctly and efficiently.

## **1\. Understanding How MyBB Tracks Online Activity**

MyBB determines a user’s activity by examining:

* the script name (e.g., `my_page.php`)  
* GET parameters (e.g., `id=5`)  
* plugin‑defined activity codes

Your plugin must:

1. Detect when a user is on your custom page  
2. Assign a meaningful activity code  
3. Optionally store parameters (e.g., item IDs)  
4. Convert the activity code into a readable string

## **2\. Hook: `fetch_wol_activity_end`**

This hook receives the user’s current location and allows you to assign a custom activity code.

### **Basic Example**

Code  
function myplugin\_fetch\_wol\_activity($user\_activity)  
{  
    global $parameters;

    if (strpos($user\_activity\['location'\], "my\_page.php") \!== false)  
    {  
        $user\_activity\['activity'\] \= "myplugin\_my\_page";

        // Optional: capture parameters  
        if (isset($parameters\['id'\])) {  
            $user\_activity\['id'\] \= (int)$parameters\['id'\];  
        }  
    }

    return $user\_activity;  
}

### **Key Points**

* Always use `strpos()` or `basename()` to detect the script.  
* Store parameters only if needed.  
* Always typecast numeric parameters.  
* Return the modified `$user_activity` array.

## **3\. Hook: `build_friendly_wol_location_end`**

This hook converts your activity code into a readable description.

### **Basic Example**

Code  
function myplugin\_build\_friendly\_wol\_location($array)  
{  
    global $db, $cache;

    if ($array\['user\_activity'\]\['activity'\] \== "myplugin\_my\_page")  
    {  
        $array\['location\_name'\] \= "Viewing My Custom Page";  
    }

    return $array;  
}

### **Key Points**

* Always check the `activity` value.  
* Set `location_name` to a readable string.  
* You may include links in the location name.  
* You may query the database or use caches if needed.

## **4\. Handling Parameters (Advanced)**

If your page includes parameters (e.g., viewing a specific item), you can display them in the location.

### **Example: Displaying an Item Title**

Code  
if ($array\['user\_activity'\]\['activity'\] \== "myplugin\_view\_item")  
{  
    $item\_id \= (int)$array\['user\_activity'\]\['id'\];

    $item \= $db-\>fetch\_array(  
        $db-\>simple\_select("myplugin\_items", "title", "id={$item\_id}")  
    );

    $title \= htmlspecialchars\_uni($item\['title'\]);

    $array\['location\_name'\] \= "Viewing Item: {$title}";  
}

### **Best Practices**

* Always sanitize output with `htmlspecialchars_uni()`.  
* Always typecast IDs.  
* Use caches if the data is static.

## **5\. Using Cached Data for Performance**

If your plugin stores data in MyBB’s cache system, you can avoid database queries.

### **Example**

Code  
$items \= $cache-\>read("myplugin\_items");

if (isset($items\[$item\_id\])) {  
    $title \= htmlspecialchars\_uni($items\[$item\_id\]\['title'\]);  
    $array\['location\_name'\] \= "Viewing Item: {$title}";  
}

### **When to Use Caching**

* Titles  
* Categories  
* Static metadata  
* Frequently accessed lookup tables

### **When NOT to Use Caching**

* User‑specific data  
* Frequently changing data  
* Permissions

## **6\. Friendly Naming Tips**

Your location names should be:

* short  
* descriptive  
* consistent  
* user‑friendly

### **Examples**

* “Viewing Storyboard Arc: Pridelands Arc”  
* “Reading Chapter 12: The Dawn of Kion”  
* “Managing Theme Variables”  
* “Viewing Custom Page: My Plugin Dashboard”

Avoid technical names like:

* “myplugin\_page”  
* “activity=xyz”  
* “module handler”

## **7\. Full Example: Custom Page With Parameters**

Below is a complete example showing both hooks working together.

### **Code Block**

Code  
function myplugin\_fetch\_wol\_activity($user\_activity)  
{  
    global $parameters;

    if (strpos($user\_activity\['location'\], "storyboard.php") \!== false)  
    {  
        $user\_activity\['activity'\] \= "storyboard\_view\_arc";

        if (isset($parameters\['arcId'\])) {  
            $user\_activity\['arcId'\] \= (int)$parameters\['arcId'\];  
        }  
    }

    return $user\_activity;  
}

function myplugin\_build\_friendly\_wol\_location($array)  
{  
    global $cache;

    if ($array\['user\_activity'\]\['activity'\] \== "storyboard\_view\_arc")  
    {  
        $arcId \= (int)$array\['user\_activity'\]\['arcId'\];

        $arcs \= $cache-\>read("arcs");

        if (isset($arcs\[$arcId\])) {  
            $title \= htmlspecialchars\_uni($arcs\[$arcId\]\['title'\]);  
            $array\['location\_name'\] \= "Viewing Arc: {$title}";  
        } else {  
            $array\['location\_name'\] \= "Viewing Arc";  
        }  
    }

    return $array;  
}

## **8\. Common Mistakes to Avoid**

### **❌ Not typecasting parameters**

Always cast IDs to integers.

### **❌ Not sanitizing output**

Always use `htmlspecialchars_uni()`.

### **❌ Using database queries when cached data exists**

Cache whenever possible.

### **❌ Using vague activity names**

Use descriptive names.

### **❌ Forgetting to return the modified array**

Both hooks must return their arrays.

## **9\. Summary**

To add custom online locations:

1. Use `fetch_wol_activity_end` to detect the page and assign an activity code.  
2. Use `build_friendly_wol_location_end` to convert the activity code into a readable description.  
3. Typecast all parameters.  
4. Sanitize all output.  
5. Use caching for performance.  
6. Keep location names user‑friendly.

# **Chapter 12: Creating a New Admin Module**

Admin Modules allow plugins to add new pages to the MyBB Admin Control Panel. They are the backbone of any plugin that needs configuration screens, management tools, or administrative interfaces.

MyBB loads admin modules differently from front‑end pages, so it’s important to follow the correct structure and hook usage.

This section explains how to:

* add a new module to an existing ACP category  
* create a standalone ACP module folder  
* register menu items  
* register action handlers  
* register permissions  
* build ACP pages using tables and forms

## 1\. Adding a Module Under an Existing ACP Category

If your plugin needs to add pages under an existing ACP category (e.g., Templates & Style, Tools & Maintenance, Users & Groups), you must use three hooks:

* `admin_base-module_menu`  
* `admin_base-module_action_handler`  
* `admin_base-module_permissions` *(optional)*

Where **module** is the ACP category name.

### **Example: Adding a Page Under “Templates & Style”**

### **Code Block**

Code  
$plugins-\>add\_hook("admin\_style\_menu", "myplugin\_admin\_style\_menu");  
$plugins-\>add\_hook("admin\_style\_action\_handler", "myplugin\_admin\_style\_action\_handler");  
$plugins-\>add\_hook("admin\_style\_permissions", "myplugin\_admin\_style\_permissions");

function myplugin\_admin\_style\_menu(&$sub\_menu)  
{  
    $sub\_menu\[\] \= \[  
        "id"    \=\> "myplugin",  
        "title" \=\> "MyPlugin Manager",  
        "link"  \=\> "index.php?module=style-myplugin"  
    \];  
}

function myplugin\_admin\_style\_action\_handler(&$actions)  
{  
    $actions\['myplugin'\] \= \[  
        "active" \=\> "myplugin",  
        "file"   \=\> "myplugin.php"  
    \];  
}

function myplugin\_admin\_style\_permissions(&$admin\_permissions)  
{  
    $admin\_permissions\['myplugin'\] \= "Can Manage MyPlugin";  
}

### **What This Does**

* Adds a menu item under Templates & Style  
* Registers an action handler so MyBB knows which file to load  
* Registers a permission so admins can restrict access

## 2\. Creating a Standalone ACP Module Folder

If your plugin needs its own top‑level ACP category, you must:

1. Create a folder under `/admin/modules/`  
2. Add a `module_meta.php` file  
3. Add one or more module files (e.g., `index.php`, `settings.php`, etc.)

### **Example Folder Structure**

Code  
admin/  
└── modules/  
    └── myplugin/  
        ├── module\_meta.php  
        ├── index.php  
        └── settings.php

## 3\. `module_meta.php` Structure

This file defines the sidebar menu items for your module.

### **Code Block**

Code  
\<?php

if (\!defined('IN\_MYBB')) {  
    die('Direct access not permitted.');  
}

$sub\_menu \= \[  
    10 \=\> \[  
        "id"    \=\> "overview",  
        "title" \=\> "Overview",  
        "link"  \=\> "index.php?module=myplugin-overview"  
    \],  
    20 \=\> \[  
        "id"    \=\> "settings",  
        "title" \=\> "Settings",  
        "link"  \=\> "index.php?module=myplugin-settings"  
    \],  
\];

### **Important Notes**

* No `$module` array is used — ACP modules do **not** use plugin metadata.  
* The folder name determines the module name.  
* The file names determine the action names.

## 4\. Building an ACP Page

Every ACP module file must:

1. Define `IN_MYBB`  
2. Load `global.php`  
3. Check permissions  
4. Add breadcrumbs  
5. Build tables or forms  
6. Output the page

### **Basic ACP Page Structure**

### **Code Block**

Code  
define("IN\_MYBB", 1);  
require\_once "./global.php";

// Permission check  
if (\!isset($mybb-\>input\['action'\])) {  
    $mybb-\>input\['action'\] \= '';  
}

$page-\>add\_breadcrumb\_item("MyPlugin", "index.php?module=myplugin-overview");

if (\!isset($mybb-\>usergroup\['myplugin'\])) {  
    flash\_message("You do not have permission to access this module.", "error");  
    admin\_redirect("index.php");  
}

// Page header  
$page-\>output\_header("MyPlugin Overview");

// Table example  
$table \= new Table;  
$table-\>construct\_header("Name");  
$table-\>construct\_header("Value");

$table-\>construct\_cell("Example");  
$table-\>construct\_cell("123");  
$table-\>construct\_row();

$table-\>output("Example Table");

// Footer  
$page-\>output\_footer();

## 5\. Using the Table Class

The ACP `Table` class makes it easy to build consistent admin tables.

### **Common Methods**

* `construct_header($title, $options = [])`  
* `construct_cell($content, $options = [])`  
* `construct_row()`  
* `output($title)`

### **Example: Table With Actions**

### **Code Block**

Code  
$table \= new Table;

$table-\>construct\_header("Item");  
$table-\>construct\_header("Actions");

foreach ($items as $item) {  
    $table-\>construct\_cell(htmlspecialchars\_uni($item\['name'\]));  
    $table-\>construct\_cell(  
        "\<a href=\\"index.php?module=myplugin-edit\&id={$item\['id'\]}\\"\>Edit\</a\>"  
    );  
    $table-\>construct\_row();  
}

$table-\>output("Item List");

## 6\. Using the Form Classes

MyBB ACP forms use two classes:

* `DefaultForm` — generates form fields  
* `FormContainer` — outputs the HTML structure

### **Example: Form With Textbox and Yes/No Radio**

### **Code Block**

Code  
$form \= new DefaultForm("index.php?module=myplugin-settings", "post");  
$form\_container \= new FormContainer("MyPlugin Settings");

$form\_container-\>output\_row(  
    "Title",  
    "Enter a title.",  
    $form-\>generate\_text\_box("title", $mybb-\>settings\['myplugin\_title'\])  
);

$form\_container-\>output\_row(  
    "Enable Feature",  
    "Turn the feature on or off.",  
    $form-\>generate\_yes\_no\_radio("enabled", $mybb-\>settings\['myplugin\_enabled'\])  
);

$form\_container-\>end();

$form-\>output\_submit\_wrapper(\[  
    $form-\>generate\_submit\_button("Save Settings")  
\]);

$form-\>end();

### **Notes**

* ACP automatically handles CSRF protection.  
* Always sanitize values before saving to the database.

## 7\. Admin Permissions

Admin permissions allow you to restrict access to your module.

### **Registering Permissions**

Code  
function myplugin\_admin\_permissions(&$admin\_permissions)  
{  
    $admin\_permissions\['myplugin'\] \= "Can Manage MyPlugin";  
}

## 8\. Security Considerations

### **1\. Always check permissions**

Never assume the admin has access.

### **2\. Always sanitize input**

Even in ACP:

Code  
$id \= (int)$mybb-\>get\_input('id', MyBB::INPUT\_INT);

### **3\. Always escape output**

Code  
$name \= htmlspecialchars\_uni($item\['name'\]);

### **4\. Never trust GET/POST values**

ACP pages are still user‑accessible.

### **5\. Avoid direct SQL without escaping**

Code  
$db-\>delete\_query("myplugin\_items", "id={$id}");

## 9\. Full Working Example: ACP Module File

### **Code Block**

Code  
define("IN\_MYBB", 1);  
require\_once "./global.php";

$page-\>add\_breadcrumb\_item("MyPlugin", "index.php?module=myplugin-overview");

if (\!isset($mybb-\>usergroup\['myplugin'\])) {  
    flash\_message("No permission.", "error");  
    admin\_redirect("index.php");  
}

$page-\>output\_header("MyPlugin Overview");

$table \= new Table;  
$table-\>construct\_header("Name");  
$table-\>construct\_header("Value");

$table-\>construct\_cell("Example");  
$table-\>construct\_cell("123");  
$table-\>construct\_row();

$table-\>output("Overview");

$page-\>output\_footer();

# **Chapter 13: Admin Tables**

Admin tables are used throughout the MyBB ACP to display lists of items, settings, logs, and management interfaces. MyBB provides a built‑in `Table` class that ensures consistent styling and layout across all ACP modules.

This section explains how to build tables correctly, including headers, rows, actions, checkboxes, and pagination.

## 1\. Basic Table Structure

Every ACP table follows this structure:

1. Create a `Table` object  
2. Add headers  
3. Add rows  
4. Output the table

### **Code Block**

Code  
$table \= new Table;

$table-\>construct\_header("Name");  
$table-\>construct\_header("Value");

$table-\>construct\_cell("Example");  
$table-\>construct\_cell("123");  
$table-\>construct\_row();

$table-\>output("Example Table");

## 2\. Adding Table Headers

Headers define the columns. You can optionally specify width or alignment.

### **Basic Header**

Code  
$table-\>construct\_header("Title");

### **Header With Width**

Code  
$table-\>construct\_header("Actions", \["width" \=\> "20%"\]);

### **Header With Alignment**

Code  
$table-\>construct\_header("Count", \["class" \=\> "align\_center"\]);

## 3\. Adding Rows and Cells

Each row is created by:

1. Adding cells  
2. Calling `construct_row()`

### **Code Block**

Code  
$table-\>construct\_cell("Item Name");  
$table-\>construct\_cell("42");  
$table-\>construct\_row();

### **Cell Options**

You can specify:

* alignment  
* width  
* custom HTML  
* CSS classes

### **Example**

Code  
$table-\>construct\_cell(  
    "\<strong\>{$name}\</strong\>",  
    \["class" \=\> "align\_center"\]  
);

## 4\. Action Columns

Action columns are common in ACP tables (Edit, Delete, View, etc.).

### **Code Block**

Code  
$edit\_link \= "index.php?module=myplugin-edit\&id={$item\['id'\]}";  
$delete\_link \= "index.php?module=myplugin-delete\&id={$item\['id'\]}";

$actions \= "  
    \<a href=\\"{$edit\_link}\\"\>Edit\</a\> |  
    \<a href=\\"{$delete\_link}\\"\>Delete\</a\>  
";

$table-\>construct\_cell($actions);

### **Best Practice**

Always escape values used in URLs:

Code  
$id \= (int)$item\['id'\];

## 5\. Checkbox Columns

Checkboxes are used for bulk actions (delete multiple items, mass update, etc.).

### **Header**

Code  
$table-\>construct\_header($form-\>generate\_check\_box("checkall", 1, "", false, \["class" \=\> "checkall"\]));

### **Row Checkbox**

Code  
$table-\>construct\_cell(  
    $form-\>generate\_check\_box("items\[\]", $item\['id'\], "", false),  
    \["class" \=\> "align\_center"\]  
);

### **Notes**

* MyBB ACP automatically handles “check all” behavior.  
* Always use `items[]` for multi‑select arrays.

## 6\. Sortable Columns (Manual)

MyBB does not provide automatic sorting, but you can implement it manually.

### **Header With Sort Links**

Code  
$sort \= $mybb-\>get\_input('sort', MyBB::INPUT\_STRING);

$table-\>construct\_header(  
    "\<a href=\\"index.php?module=myplugin-list\&sort=name\\"\>Name\</a\>"  
);

### **Sorting Logic**

Code  
switch ($sort) {  
    case "name":  
        $order\_by \= "name ASC";  
        break;

    case "count":  
        $order\_by \= "count DESC";  
        break;

    default:  
        $order\_by \= "id ASC";  
        break;  
}

## 7\. Row Styling

You can apply custom CSS classes to rows.

### **Example**

Code  
$table-\>construct\_row(\["class" \=\> "alt\_row"\]);

### **Common Styles**

* `alt_row` — alternating background  
* `align_center` — center text  
* `align_right` — right‑aligned text

## 8\. Pagination Integration

Admin tables often need pagination.

### **Step 1: Count Items**

Code  
$query \= $db-\>simple\_select("myplugin\_items", "COUNT(id) AS total");  
$total \= $db-\>fetch\_field($query, "total");

### **Step 2: Determine Page**

Code  
$page \= $mybb-\>get\_input('page', MyBB::INPUT\_INT);  
if ($page \< 1\) { $page \= 1; }

### **Step 3: Build Pagination**

Code  
$perpage \= 20;  
$pagination \= draw\_admin\_pagination($page, $perpage, $total, "index.php?module=myplugin-list");

### **Step 4: Output Pagination**

Code  
echo $pagination;

## 9\. Full Example: Item List Table

### **Code Block**

Code  
$table \= new Table;

$table-\>construct\_header("Name");  
$table-\>construct\_header("Count", \["class" \=\> "align\_center"\]);  
$table-\>construct\_header("Actions", \["width" \=\> "20%"\]);

foreach ($items as $item)  
{  
    $name \= htmlspecialchars\_uni($item\['name'\]);  
    $count \= (int)$item\['count'\];  
    $id \= (int)$item\['id'\];

    $edit \= "index.php?module=myplugin-edit\&id={$id}";  
    $delete \= "index.php?module=myplugin-delete\&id={$id}";

    $table-\>construct\_cell($name);  
    $table-\>construct\_cell($count, \["class" \=\> "align\_center"\]);  
    $table-\>construct\_cell(  
        "\<a href=\\"{$edit}\\"\>Edit\</a\> |  
         \<a href=\\"{$delete}\\"\>Delete\</a\>"  
    );

    $table-\>construct\_row();  
}

$table-\>output("Item List");

## 10\. Security Considerations

### **1\. Always escape output**

Code  
$name \= htmlspecialchars\_uni($item\['name'\]);

### **2\. Always typecast IDs**

Code  
$id \= (int)$item\['id'\];

### **3\. Never trust GET/POST values**

Even in ACP.

### **4\. Avoid inline SQL without escaping**

Code  
$db-\>delete\_query("myplugin\_items", "id={$id}");

### **5\. Avoid exposing sensitive data**

Do not output raw permissions or internal IDs unless necessary.

## 11\. Summary

Admin tables in MyBB use the `Table` class to ensure consistent ACP styling. Best practices include:

* escaping all output  
* typecasting all IDs  
* using action columns  
* using checkbox columns for bulk actions  
* integrating pagination  
* keeping table layout consistent with MyBB’s UI

# **Chapter 14: Admin Forms**

Admin forms allow plugins to create configuration screens, management tools, and data entry interfaces inside the MyBB Admin Control Panel. MyBB provides two classes for building forms:

* `DefaultForm` — generates form elements  
* `FormContainer` — wraps form rows and handles layout

Understanding these two classes is essential for building clean, consistent ACP pages.

## 1\. Basic Form Structure

Every ACP form follows this structure:

1. Create a `DefaultForm`  
2. Create a `FormContainer`  
3. Add rows (fields)  
4. Close the container  
5. Add submit buttons  
6. Close the form

### **Code Block**

Code  
$form \= new DefaultForm("index.php?module=myplugin-settings", "post");  
$form\_container \= new FormContainer("MyPlugin Settings");

$form\_container-\>output\_row(  
    "Setting Name",  
    "Description of the setting.",  
    $form-\>generate\_text\_box("setting\_name", $current\_value)  
);

$form\_container-\>end();

$form-\>output\_submit\_wrapper(\[  
    $form-\>generate\_submit\_button("Save Settings")  
\]);

$form-\>end();

## 2\. Common Field Types

MyBB provides a variety of form field generators. Below are the most commonly used ones.

## **Text Box**

Code  
$form-\>generate\_text\_box("title", $value);

## **Text Area**

Code  
$form-\>generate\_text\_area("description", $value);

## **Password Box**

Code  
$form-\>generate\_password\_box("password", "");

## **Yes/No Radio**

Code  
$form-\>generate\_yes\_no\_radio("enabled", $value);

## **On/Off Radio**

Code  
$form-\>generate\_on\_off\_radio("active", $value);

## **Select Box**

Code  
$options \= \[  
    "asc"  \=\> "Ascending",  
    "desc" \=\> "Descending"  
\];

$form-\>generate\_select\_box("sort\_order", $options, $value);

## **Multi‑Select Box**

Code  
$options \= \[  
    1 \=\> "Option A",  
    2 \=\> "Option B",  
    3 \=\> "Option C"  
\];

$form-\>generate\_select\_box("choices\[\]", $options, $selected\_values, true);

## **Checkbox**

Code  
$form-\>generate\_check\_box("enabled", 1, "Enable Feature", $value \== 1);

## **Radio Buttons**

Code  
$form-\>generate\_radio\_button("mode", "simple", "Simple Mode", $value \== "simple");  
$form-\>generate\_radio\_button("mode", "advanced", "Advanced Mode", $value \== "advanced");

## **Hidden Field**

Code  
$form-\>generate\_hidden\_field("id", $id);

## 3\. Adding Help Text and Descriptions

Each form row supports:

* a **title**  
* a **description**  
* the **field element**  
* an optional **ID** for styling or JS hooks

### **Code Block**

Code  
$form\_container-\>output\_row(  
    "Title",  
    "This text appears under the field.",  
    $form-\>generate\_text\_box("title", $value),  
    "title\_field"  
);

## 4\. Handling Form Submission

ACP forms automatically include CSRF protection. You only need to check for the POST request and validate input.

### **Code Block**

Code  
if ($mybb-\>request\_method \== "post")  
{  
    $title \= $db-\>escape\_string($mybb-\>get\_input('title'));  
    $enabled \= (int)$mybb-\>get\_input('enabled');

    $db-\>update\_query("myplugin\_settings", \[  
        "title"   \=\> $title,  
        "enabled" \=\> $enabled  
    \]);

    flash\_message("Settings saved successfully.", "success");  
    admin\_redirect("index.php?module=myplugin-settings");  
}

## 5\. Validation Best Practices

### **1\. Always typecast numeric values**

Code  
$limit \= (int)$mybb-\>get\_input('limit');

### **2\. Always escape strings before SQL**

Code  
$title \= $db-\>escape\_string($mybb-\>get\_input('title'));

### **3\. Always validate arrays**

Code  
$ids \= $mybb-\>get\_input('ids', MyBB::INPUT\_ARRAY);  
$ids \= array\_map('intval', $ids);

### **4\. Always validate select box values**

Code  
$allowed \= \["asc", "desc"\];  
if (\!in\_array($sort, $allowed, true)) {  
    $sort \= "asc";  
}

## 6\. Full Example: Settings Form

### **Code Block**

Code  
define("IN\_MYBB", 1);  
require\_once "./global.php";

$page-\>add\_breadcrumb\_item("MyPlugin Settings", "index.php?module=myplugin-settings");

$page-\>output\_header("MyPlugin Settings");

if ($mybb-\>request\_method \== "post")  
{  
    $title \= $db-\>escape\_string($mybb-\>get\_input('title'));  
    $enabled \= (int)$mybb-\>get\_input('enabled');

    $db-\>update\_query("myplugin\_settings", \[  
        "title"   \=\> $title,  
        "enabled" \=\> $enabled  
    \]);

    flash\_message("Settings saved.", "success");  
    admin\_redirect("index.php?module=myplugin-settings");  
}

$form \= new DefaultForm("index.php?module=myplugin-settings", "post");  
$form\_container \= new FormContainer("Settings");

$form\_container-\>output\_row(  
    "Title",  
    "Enter a title.",  
    $form-\>generate\_text\_box("title", $mybb-\>settings\['myplugin\_title'\])  
);

$form\_container-\>output\_row(  
    "Enable Feature",  
    "Turn the feature on or off.",  
    $form-\>generate\_yes\_no\_radio("enabled", $mybb-\>settings\['myplugin\_enabled'\])  
);

$form\_container-\>end();

$form-\>output\_submit\_wrapper(\[  
    $form-\>generate\_submit\_button("Save Settings")  
\]);

$form-\>end();

$page-\>output\_footer();

## 7\. Security Considerations

### **1\. ACP CSRF protection is automatic**

You do not need to add tokens manually.

### **2\. Always escape SQL input**

Even in ACP, never trust raw input.

### **3\. Always sanitize output**

Code  
$name \= htmlspecialchars\_uni($item\['name'\]);

### **4\. Always check permissions**

Code  
if (\!isset($mybb-\>usergroup\['myplugin'\])) {  
    flash\_message("No permission.", "error");  
    admin\_redirect("index.php");  
}

### **5\. Never trust GET/POST values**

ACP pages are still user‑accessible.

## 8\. Summary

Admin forms in MyBB use two classes:

* `DefaultForm` — generates fields  
* `FormContainer` — structures the form

Best practices include:

* validating all input  
* escaping all SQL values  
* sanitizing all output  
* checking permissions  
* using correct field types  
* keeping ACP pages consistent with MyBB’s UI

# **Chapter 15: Admin Log Entries**

Admin log entries allow plugins to record administrative actions inside the MyBB ACP. These logs appear under **Tools → Admin Log** and help administrators track changes, diagnose issues, and audit plugin activity.

MyBB’s admin log system is built around:

1. **Action handlers**  
2. **Language strings**  
3. `log_admin_action()` **calls**

This section explains how to implement all three correctly.

## 1\. How MyBB Admin Logging Works

When you call:

Code  
log\_admin\_action($param1, $param2, ...);

MyBB:

1. Determines the **current ACP module**  
2. Determines the **current action**  
3. Looks up a **language string** named:

Code  
admin\_log\_\<module\>\_\<action\>

4. Inserts your parameters into placeholders `{1}`, `{2}`, `{3}`, etc.  
5. Writes the final message into the admin log table.

This means:

* You **do not** pass the log message directly  
* You **must** define the correct language string  
* You **must** register the action handler so MyBB knows which action is being logged

## 2\. Registering Admin Log Actions

You must use the hook:

Code  
admin\_tools\_get\_admin\_log\_action

This hook maps your module’s actions to language strings.

### **Code Block**

Code  
$plugins-\>add\_hook(  
    "admin\_tools\_get\_admin\_log\_action",  
    "myplugin\_admin\_log\_action"  
);

function myplugin\_admin\_log\_action(&$plugin\_array)  
{  
    if ($plugin\_array\['logitem'\]\['module'\] \== "myplugin")  
    {  
        switch ($plugin\_array\['logitem'\]\['action'\])  
        {  
            case "add\_item":  
                $plugin\_array\['lang\_string'\] \=  
                    "admin\_log\_myplugin\_add\_item";  
                break;

            case "edit\_item":  
                $plugin\_array\['lang\_string'\] \=  
                    "admin\_log\_myplugin\_edit\_item";  
                break;

            case "delete\_item":  
                $plugin\_array\['lang\_string'\] \=  
                    "admin\_log\_myplugin\_delete\_item";  
                break;  
        }  
    }  
}

### **Key Points**

* `module` must match your ACP module name  
* `action` must match the action you pass to `log_admin_action()`  
* `lang_string` must match a language key

## 3\. Creating Language Strings

Language strings must be placed in:

Code  
inc/languages/english/admin/myplugin.lang.php

### **Code Block**

Code  
$l\['admin\_log\_myplugin\_add\_item'\] \=  
    "Added item '{1}' (ID: {2})";

$l\['admin\_log\_myplugin\_edit\_item'\] \=  
    "Edited item '{1}' (ID: {2})";

$l\['admin\_log\_myplugin\_delete\_item'\] \=  
    "Deleted item '{1}' (ID: {2})";

### **Placeholder Rules**

* `{1}` \= first parameter passed to `log_admin_action()`  
* `{2}` \= second parameter  
* `{3}` \= third parameter  
* and so on

You can include as many placeholders as needed.

## 4\. Logging Actions

Inside your ACP module file, call `log_admin_action()` **after** the action is completed.

### **Example: Adding an Item**

Code  
log\_admin\_action($item\_name, $item\_id);

### **Example: Editing an Item**

Code  
log\_admin\_action($item\_name, $item\_id);

### **Example: Deleting an Item**

Code  
log\_admin\_action($item\_name, $item\_id);

### **Important**

The **action name** is determined by the ACP module’s `$action` value.

Example:

Code  
$action \= "add\_item";

MyBB automatically uses this action name when writing the log.

## 5\. Full Example: Add/Edit/Delete Logging

### **Code Block**

Code  
if ($mybb-\>request\_method \== "post")  
{  
    $name \= $db-\>escape\_string($mybb-\>get\_input('name'));  
    $id   \= (int)$mybb-\>get\_input('id');

    if ($action \== "add\_item")  
    {  
        $db-\>insert\_query("myplugin\_items", \["name" \=\> $name\]);  
        $new\_id \= $db-\>insert\_id();

        log\_admin\_action($name, $new\_id);

        flash\_message("Item added.", "success");  
        admin\_redirect("index.php?module=myplugin-items");  
    }

    if ($action \== "edit\_item")  
    {  
        $db-\>update\_query("myplugin\_items", \["name" \=\> $name\], "id={$id}");

        log\_admin\_action($name, $id);

        flash\_message("Item updated.", "success");  
        admin\_redirect("index.php?module=myplugin-items");  
    }

    if ($action \== "delete\_item")  
    {  
        $db-\>delete\_query("myplugin\_items", "id={$id}");

        log\_admin\_action($name, $id);

        flash\_message("Item deleted.", "success");  
        admin\_redirect("index.php?module=myplugin-items");  
    }  
}

## 6\. Best Practices

### **1\. Always escape strings**

Code  
$name \= $db-\>escape\_string($name);

### **2\. Always typecast IDs**

Code  
$id \= (int)$id;

### **3\. Always log AFTER the action succeeds**

Never log before performing the action.

### **4\. Always include meaningful parameters**

Good:

Code  
log\_admin\_action($chapter\_title, $chapter\_id, $book\_id);

Bad:

Code  
log\_admin\_action();

### **5\. Keep language strings human‑readable**

Admin logs should be clear and descriptive.

### **6\. Group all log strings in one language file**

This keeps your plugin organized.

## 7\. Common Mistakes to Avoid

### **❌ Using the wrong module name**

The module name must match the ACP module folder or handler.

### **❌ Forgetting to register the action handler**

If you skip the hook, logs will show “Unknown Action”.

### **❌ Forgetting to create language strings**

MyBB will show blank log entries.

### **❌ Passing too many parameters**

Keep logs readable.

### **❌ Logging before escaping input**

Always sanitize first.

## 8\. Summary

To implement admin log entries:

1. Register log actions using `admin_tools_get_admin_log_action`.  
2. Create language strings with placeholders.  
3. Call `log_admin_action()` after completing an action.  
4. Escape and typecast all parameters.  
5. Keep log messages clear and readable.

This ensures your plugin integrates seamlessly with MyBB’s ACP logging system.

# **Chapter 16: Checking Whether a Plugin Is Installed**

Sometimes your plugin needs to know whether another plugin is installed or active. MyBB provides a simple and efficient way to check this using the `$cache->read("plugins")` array.

This method is safe **only** for plugins that do not create database tables or settings. For plugins that modify the database, you must use a different approach.

This section explains how to check plugin installation status correctly and safely.

## 1\. How MyBB Stores Installed Plugins

MyBB stores plugin activation status in the `plugins` cache:

Code

$cache-\>read("plugins")

This returns an array with two keys:

* `active` — plugins currently activated  
* `inactive` — plugins installed but not activated

Each key contains an array of plugin filenames (without `.php`).

### **Example Structure**

Code

\[

    "active" \=\> \[

        "hello",

        "myplugin",

        "akismet"

    \],

    "inactive" \=\> \[

        "oldplugin"

    \]

\]

## 2\. Checking If a Plugin Is Installed

To check whether a plugin is installed (active or inactive):

### **Code Block**

Code

$plugins\_cache \= $cache-\>read("plugins");

if (isset($plugins\_cache\['active'\]\['myplugin'\])

 || isset($plugins\_cache\['inactive'\]\['myplugin'\]))

{

    // Plugin is installed

}

### **Notes**

* The key is the plugin’s filename (e.g., `myplugin.php` → `myplugin`).  
* This does **not** check whether the plugin created database tables.  
* This does **not** check whether the plugin is functioning correctly.

## 3\. Checking If a Plugin Is Active

To check whether a plugin is currently activated:

### **Code Block**

Code

$plugins\_cache \= $cache-\>read("plugins");

if (isset($plugins\_cache\['active'\]\['myplugin'\]))

{

    // Plugin is active

}

## 4\. When This Method Is Safe to Use

This method is safe when:

* the plugin does **not** create database tables  
* the plugin does **not** create settings  
* the plugin does **not** modify templates  
* the plugin does **not** rely on schema changes  
* you only need to know whether the plugin is *present*

### **Examples of Safe Use**

* Checking if a plugin that adds hooks is installed  
* Checking if a plugin that adds simple functionality is installed  
* Checking if a plugin that adds custom pages is installed

## 5\. When This Method Is NOT Safe to Use

This method is **not** safe when:

* the plugin creates database tables  
* the plugin adds settings  
* the plugin adds templates  
* the plugin modifies schema  
* the plugin stores configuration in the database

### **Why?**

Because a plugin may:

* be installed but not activated  
* be activated but missing tables  
* be partially installed  
* have been uninstalled incorrectly  
* have had its tables manually deleted

### **Examples of Unsafe Use**

* Checking if a plugin that creates tables (e.g., “myplugin\_items”) is installed  
* Checking if a plugin that adds settings is installed  
* Checking if a plugin that adds ACP modules is installed

In these cases, you must check the database directly.

## 6\. Safe Alternative: Checking Database Tables

If the plugin creates tables, check for the table instead:

### **Code Block**

Code

if ($db-\>table\_exists("myplugin\_items"))

{

    // Plugin is installed correctly

}

### **Checking Settings**

Code

if (isset($mybb-\>settings\['myplugin\_enabled'\]))

{

    // Plugin settings exist

}

### **Checking Templates**

Code

if ($db-\>fetch\_field(

        $db-\>simple\_select("templates", "COUNT(\*) AS count",

                           "title='myplugin\_template'"),

        "count"

    ) \> 0\)

{

    // Template exists

}

## 7\. Full Example: Safe Plugin Check

### **Code Block**

Code

$plugins\_cache \= $cache-\>read("plugins");

$installed \= (

    isset($plugins\_cache\['active'\]\['myplugin'\])

 || isset($plugins\_cache\['inactive'\]\['myplugin'\])

);

$tables\_exist \= $db-\>table\_exists("myplugin\_items");

if ($installed && $tables\_exist)

{

    // Plugin is installed AND database schema exists

}

## 8\. Best Practices

### **1\. Never rely solely on the plugins cache**

It only tells you whether the plugin file exists.

### **2\. Always check database tables for schema‑based plugins**

Tables are the real indicator of installation.

### **3\. Always check settings for configuration‑based plugins**

Settings indicate proper installation.

### **4\. Always check templates for template‑based plugins**

Templates indicate full installation.

### **5\. Always typecast and sanitize values**

Even when checking plugin status.

## 9\. Summary

To check whether a plugin is installed:

* Use `$cache->read("plugins")` for simple plugins  
* Use `$db->table_exists()` for schema‑based plugins  
* Use `$mybb->settings` for configuration‑based plugins  
* Use template queries for template‑based plugins

This ensures your plugin behaves correctly and avoids errors caused by partially installed or improperly removed plugins.