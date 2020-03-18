![Hide and Seek Header Plugin Logo](https://marklchaves.files.wordpress.com/2020/03/hide-and-seek-header-logo-black-1280w.png)

# Welcome to the hide-and-seek-header wiki!

## Roadmap

Here's what's on the to-do list as of 13 March 2020.

<pre>Updated 16 March 2020</pre>

1. Create an admin options page.
2. Make option settings for scroll down only, scroll up only, or both.
3. Add option setting for the mobile breakpoint. E.g. 0px would effectively disable the plugin. 1800px or more would enable for all devices. The current default is 800px for mobile first design. Which means the header will start disappearing on scroll when the device is 800px wide or more.
4. Add option settings for disabling animation (maybe offer different animations and slow/moderate/fast speed options in the future).
5. After the above is done, submit the plugin to WordPress.org.
6. Add support for other themes.
7. Instructions for dropping the code into a child theme's functions.php in case someone wants to bypass the plugin install.

---

## Hand Drop Instructions

**DANGER ZONE**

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
