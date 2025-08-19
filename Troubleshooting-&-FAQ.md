# Troubleshooting & FAQ

Welcome to the StarryBio troubleshooting guide! If you've run into an issue, check this page for a solution. We've compiled a list of the most common problems and frequently asked questions to help you get your page working perfectly.

**Navigation:**
* **[Back to Wiki Home](https://github.com/nota9x/StarryBio/wiki)**
* **[Setup & Configuration Guide](https://github.com/nota9x/StarryBio/wiki/Setup-&-Configuration-Guide)**

---

## ❓ Frequently Asked Questions (FAQ)

#### How do I add a new link?
To add a new link, open `config.js` and go to the `links` section. Copy an entire link object (from the opening `{` to the closing `}`) and paste it into the list. Remember to add a comma after the closing brace of the preceding link. Then, just edit the details for your new link.

#### How do I reorder my links?
In the `config.js` file, simply cut and paste the entire link object to a new position in the `links` list. The order of the links in the file is the order they will appear on the page.

#### How do I find an SVG icon for a new link?
A great resource is [Simple Icons](https://simpleicons.org/).
1. Search for the brand you want.
2. Click on the icon.
3. You will see the SVG markup. Find the `d="..."` attribute inside the `<path>` tag.
4. Copy the long string of characters **inside the quotes** and paste it into the `iconSVGPath` property for your link in `config.js`.

#### How do I disable the announcement banner or status indicator?
In `config.js`, find the section for `announcement` or `statusIndicator`. Set the `enabled` property to `false`.
```javascript
"announcement": {
  "enabled": false, // This will hide the banner
  //...
},
````

-----

## 🐛 Common Problems & Solutions

If your page isn't working as expected, find the symptom below to diagnose the problem.

### **Visual & Display Issues**

#### My whole page is unstyled or the layout is broken.

This is the most common issue and almost always means the CSS is not loading.

  * **Cause:** The Tailwind CSS script is being blocked or failed to load.
  * **Solution:**
    1.  Check your internet connection. The script is loaded from a CDN, so you need to be online.
    2.  Open `index.html` and ensure this script tag is present in your `<head>`:
        ```html
        <script src="https://cdn.tailwindcss.com"></script>
        ```
    3.  Check your browser's developer console (press `F12`) for any errors related to Content Security Policy (CSP) or network failures.

#### My images (profile picture, icons) are not showing up.

  * **Cause 1:** The file path in `config.js` is incorrect.

  * **Solution 1:**

      * Open `config.js` and carefully check the value for `profileImage` or `iconImageURL`.
      * The path must be exact, including the folder name. Example: `"assets/images/my-photo.webp"`.
      * File paths are **case-sensitive**\! `My-Photo.webp` is different from `my-photo.webp`.

  * **Cause 2:** The image file is missing from the `assets/images` folder.

  * **Solution 2:** Make sure you have placed the image file inside the correct folder.

#### My custom fonts aren't working.

  * **Cause:** The font link in `index.html` is missing or the `font-family` name in `style.css` is incorrect.
  * **Solution:**
    1.  Follow the [Customization Guide](https://github.com/nota9x/StarryBio/wiki/Customization-Guide) to ensure you've copied the correct `<link>` tags from Google Fonts into your `index.html`.
    2.  Double-check the `font-family` name in your `style.css` file and make sure it exactly matches the one provided by Google Fonts.

-----

### **Functionality Issues**

#### The status indicator is showing the wrong status or time.

  * **Cause:** The times in your `schedule` are not in UTC or are in the wrong format.
  * **Solution:**
    1.  The schedule system works based on **UTC time** to be consistent for all visitors. You must convert your local times to UTC. You can use an online [UTC time converter](https://www.worldtimebuddy.com/).
    2.  All times must be in **24-hour format** (e.g., `17:00` for 5 PM).
    3.  Ensure the `status` key in your schedule (e.g., `"sleep"`) exactly matches a key in your `statuses` object.

#### The Discord "Copy" button doesn't work.

  * **Cause:** Modern browsers have security restrictions that prevent scripts from accessing the clipboard when a page is opened directly from your local file system (i.e., when the URL starts with `file:///`).
  * **Solution:** This feature will work correctly once you deploy your site to a live web server. For local testing, you can use a simple tool like the [Live Server extension for VS Code](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) to view your page on a local web server (`http://127.0.0.1/...`).

-----

### **Errors & Blank Pages**

#### The page is completely blank, or my browser's console shows an error.

  * **Cause:** This is almost always caused by a **syntax error** in your `config.js` file. A single missing comma or quote can prevent the entire script from running.
  * **Solution: Use the Developer Console to find the error.**
    1.  In your browser, press `F12` (or `Cmd+Opt+J` on Mac) to open the Developer Console.
    2.  Look for any errors highlighted in red. The error message will often tell you exactly what's wrong and on which line of `config.js`.
    3.  **Check for these common mistakes:**
          * **Missing comma:** Every line in an object needs a comma at the end, except the very last one.
            ```javascript
            // WRONG - Missing comma
            {
              "name": "My Name"
              "title": "My Title" 
            }

            // RIGHT
            {
              "name": "My Name",
              "title": "My Title" 
            }
            ```
        * **Extra comma:** Be careful not to leave a comma on the *last* item in a list or object.
        * **Mismatched quotes:** Make sure every string value starts and ends with a double quote (`"`).
        * **Mismatched brackets or braces:** Ensure every opening `{` or `[` has a matching closing `}` or `]`.

---

## 🆘 Still Stuck?

If you've gone through this guide and can't find a solution to your problem, the best way to get help is by [opening an issue on the StarryBio GitHub repository](https://github.com/nota9x/StarryBio/issues/new).

When you open an issue, please include the following information:

1.  **A clear description of the problem:** What did you expect to happen, and what happened instead?
2.  **Steps you've already taken:** Let us know what you've tried from this guide.
3.  **Your browser and operating system:** For example, "Chrome on Windows 11."
4.  **Screenshots or a link:** A screenshot of the problem or a link to your live (or broken) site is extremely helpful!

Providing these details will make it easier for the community to help you resolve your issue quickly.