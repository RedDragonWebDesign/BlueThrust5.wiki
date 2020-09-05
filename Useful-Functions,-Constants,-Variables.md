## Functions

- `Basic->get_info_filtered()` - sanitizes HTML, similar to `htmlspecialchars()`

## Constants

## Variables

- $MAIN_ROOT - Folder that contains the website on the web. Good for using in HTML links. Example: `echo '<a href="'.$MAIN_ROOT.'members/index.php">My Account</a>';`
- $BASE_DIRECTORY - Absolute path that is required when including files. Example: `require_once($BASE_DIRECTORY.'members/index.php');`
- $dbprefix - SQL table prefix, if used.