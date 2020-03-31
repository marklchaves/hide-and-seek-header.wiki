![Hide and Seek Header Plugin Logo](https://marklchaves.files.wordpress.com/2020/03/hide-and-seek-header-logo-black-1280w.png)

# Welcome to the hide-and-seek-header wiki!

## Roadmap

Here's the running wish list starting from 13 March 2020.

<pre>Updated 31 March 2020</pre>

1. Create an admin options page. UPDATE: Created page on 27 March 2020. 
2. Make option settings for scroll down only, scroll up only, or both. 27 March 2020: back burner this one.
3. Add option setting for disabling plugin on mobile devices. The current (hardcoded) default is 800px. This means the header will start "hiding" on scroll when the device is 800px wide or more. UPDATE: Added on 27 March 2020.
4. Add option settings for disabling animation (maybe offer different animations and slow/moderate/fast speed options in the future). UPDATE: Added on 27 March 2020.
5. After the above is done, submit the plugin to WordPress.org. UPDATE: Submitted on 28 March 2020. **Approved and published on 31 March 2020.**
6. Add support for other themes.
7. Instructions for dropping the code into a child theme's functions.php in case someone wants to bypass the plugin install. Done but **deprecated** for release 1.0.0.
8. Add **hook** for specifying a specific page (or array of pages) for _Landing Page_ mode.

---

## Plugin Approval Status

**APPROVED**

The plugin was submitted for review on 28 March. It was **approved** on 31 March. 

All code and README all posted to the WordPress SVN repo. Hide and Seek Header v 1.0 now available for download. Please report issues here on the GitHub repo or on the plugin's official (forum)[https://wordpress.org/support/plugin/hide-and-seek-header/].

---

## Hand Drop Instructions

**DANGER ZONE**

**Deprecated in v 1.0.0**

Please do this only when absolutely necessary.

- Add lines [18-47](https://github.com/marklchaves/hide-and-seek-header/blob/e9d74dcbb89c0824b32bf428902d200cb4e31cfd/hide-and-seek-header.php#L18) from the `hide-and-seek-header.php` file to your child theme's `functions.php` file.
- Replace [line 32](https://github.com/marklchaves/hide-and-seek-header/blob/e9d74dcbb89c0824b32bf428902d200cb4e31cfd/hide-and-seek-header.php#L32) with
```php
        get_stylesheet_directory_uri() . '/' . PLUGIN_NAME . '.css',
```
- Replace [line 40](https://github.com/marklchaves/hide-and-seek-header/blob/e9d74dcbb89c0824b32bf428902d200cb4e31cfd/hide-and-seek-header.php#L40) with
```php
        get_stylesheet_directory_uri() . '/' . PLUGIN_NAME . '.js',
```
- Copy `css/hide-and-seek-header.css` and `js/hide-and-seek-header.js` your child theme's folder.
- Deactivate the Hide and Seek Header plugin. 
- Reload your page.
- Test.
- Delete the Hide and Seek Header plugin.
- Reload your page.
- Test.

You can also view your page source and look for the following lines to confirm the stylesheet and JavaScript were enqueued properly.

![Style Sheet](https://github.com/marklchaves/hide-and-seek-header/raw/master/screen-grabs/Screen%20Shot%202020-03-18%20at%202.48.08%20PM.png)

![JavaScript](https://github.com/marklchaves/hide-and-seek-header/raw/master/screen-grabs/Screen%20Shot%202020-03-18%20at%202.49.54%20PM.png)

---

Thanks for reading!
