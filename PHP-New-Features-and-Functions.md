```php
/**
 * Check if its a valid wb obj before actioning things (no error messages in log)
 * @param $wbObj
 * @return bool
 */
function wb_is_obj($wbObj);

/**
 * Set clipboard contents
 * @param $test
 * @return int
 */
function wb_set_clipboard($clip);

/**
 * Get clipboard contents
 * @return string
 */
function wb_get_clipboard();

/**
 * Empty clipboard contents
 * @return bool
 */
function wb_empty_clipboard();

/**
 * Get mouse cursor position as array x, y
 * @see: https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-getcursorpos
 *
 * $pwbo - Optional:
 * A handle to the (Winbinder) window whose client area will be used for the conversion.
 * @see: ScreenToClient: https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-screentoclients
 *
 * @param int $pwbo
 * @return array
 */
function wb_get_mouse_pos($pwbo = null)
{
}

/**
 * This function will capture the entire screen and either save it to a file (if save_to_file is TRUE) 
 * or return the HBITMAP handle of the captured image (if save_to_file is FALSE). 
 * You can then use this handle in other GD functions to manipulate the image as needed.
 * @param string $filename
 * @param true $save
 * @return void
 */
function wb_screenshot($filename = 'screenshot.bmp', $save = true){
}
```

* wb_exec now returns the PID of the forked process (if its not a phpw script) $pid = wb_exec('notepad.exe', 'open', true);
* Ability to set font colour on labels and Hyperlinks.
* Ability to set icons for TabControl tabs.
* wb_exec() function now returns the PID of the process (unless its a PHPW file extension)

