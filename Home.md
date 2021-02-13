Welcome to Kwick Browser! This document explains the basics of how to use Kwick, and some of the features available. If you have questions, feel free to <a href="https://github.com/CyberSafe-Labs/Kwick-Browser/issues/new">open an issue</a>. If you're interested in contributing to Kwick, see these instructions for <a href="https://github.com/CyberSafe-Labs/Kwick-Browser#developing">building Kwick</a> or <a href="https://github.com/CyberSafe-Labs/Kwick-Browser#adding-a-new-language">contributing translations</a>.

## The Tab Bar

In Kwick, the tabs and the search bar are combined into one row to save space. To open the search bar, click on the current tab.

![](https://user-images.githubusercontent.com/10314059/39079314-59f88b52-44dd-11e8-8be6-60b2f29c38bf.gif)

To close the tab, hover over the tab and click on the ![](https://user-images.githubusercontent.com/10314059/39079344-ee1d2e46-44dd-11e8-9604-36b344a2bbf9.png) icon. If you have a trackpad, you can also close the tab by hovering over it and swiping up.

### Private tabs

To create a private tab, open the application menu, and choose "File > New Private Tab". In private tabs, your history won't be saved, and each private tab creates a new session, separate from your regular tabs and all of your other private tabs.

## Search

The searchbar shows information from a few different sources:

* Your history and bookmarks.
  * This includes not only the title and URL of these pages, but also the text content of the page.
* Other tabs you currently have open.
* Search terms that are generated based on the page you are viewing.
  * These are generated entirely on your computer - we don't collect any of your browing data to do this.
* Websites that are included in your [hosts file](https://en.wikipedia.org/wiki/Hosts_(file)).

If you set DuckDuckGo as your search engine, you'll also see search suggestions and information from the [DuckDuckGo API](https://api.duckduckgo.com/api), such as summaries of Wikipedia articles.

### !bangs

If you use DuckDuckGo, the searchbar will also autocomplete [!bangs](https://duckduckgo.com/bang), which let you quickly search on various websites. Additionally, Kwick includes another set of shortcuts that let you quickly access things within the browser. You can see these in the list below; they'll always work regardless of what search engine you choose.

Action | Description | Examples
--- | --- | ---
`!settings`| Open the settings page | 
`!back` | Navigate backwards | 
`!forward` | Navigate forwards | 
`!screenshot` | Take a screenshot of the current tab | 
`!clearhistory` | Delete all history (excluding bookmarks) | 
`!task` | Switch to a task | `!task 1`, `!task shopping` | 
`!newtask` | Create a new task | `!newtask shopping` | 
`!closetask` | Closes a task | `!closetask shopping` | 
`!nametask` | Renames the current task |
`!movetotask` | Move the current tab to a task | `!movetotask 1`
`!bookmarks` | View or search bookmarks | `!bookmarks recipes`
`!importbookmarks` | Import bookmarks from HTML file |
`!exportbookmarks` | Export bookmarks to HTML file |
`!addbookmark` | Bookmark the current page (optionally with tags) | `!addbookmark tag1 tag2`
`!readinglist` | View the contents of the reading list | 
`!history` | View a list of the pages you have visited recently |
`!enableblocking` | Enable content blocking on this site |
`!disableblocking` | Disable content blocking on this site |

## Bookmarks

To access your bookmarks, click the menu button and choose "bookmarks" on Windows. Hovering over a bookmark will reveal a pencil icon, which you can click on to edit the bookmark.

![](https://user-images.githubusercontent.com/10314059/71755573-cecca180-2e50-11ea-983a-5ae7a4fff490.png)

Kwick uses tags to organize bookmarks instead of folders. Once you start adding tags to bookmarks, you'll see a bar at the top of the bookmarks list that lets you click on tags to filter by them. (You can also search for tags that aren't shown by typing # followed by the tag).

![](https://user-images.githubusercontent.com/10314059/71755648-2b2fc100-2e51-11ea-9322-28c0cedda8b6.png)

Once you select a tag, the bar will show other tags that are frequently used in combination with it, allowing you to quickly find a bookmark matching a given set of tags.

![](https://user-images.githubusercontent.com/10314059/71755671-531f2480-2e51-11ea-9075-8f5f00910b65.png)

### Importing bookmarks

To import your bookmarks, you'll first need to export them from your current browser as an HTML file. In Firefox, open the library, and choose bookmarks > show all bookmarks. Then click on the button with two up-and-down arrows, and choose "export bookmarks to HTML".

<img src="https://user-images.githubusercontent.com/10314059/71756036-24a24900-2e53-11ea-8467-5d9d3c6cf155.png" width="800"/>

For Chrome, open the menu, and select bookmarks > bookmark manager. Then click on the menu button in the upper-right corner, and choose "export bookmarks".

<img src="https://user-images.githubusercontent.com/10314059/71756072-53202400-2e53-11ea-9f68-5961e97bf7ac.png" width="800"/>

Once you have a bookmarks file, open the searchbar in Kwick, type `!importbookmarks` and press enter, and select the file you just created. Your bookmarks should appear in the bookmarks list within a few seconds.

## Tasks

The tasks feature lets you split your tabs into sets, similar to the Tab Groups feature from Firefox. To open the Tasks Overlay, click on the menu icon in the upper-right corner of the browser. From there, you can drag-and-drop to rearrange tabs or tasks, or create a new task from the bottom of the list.

## Password Management

Kwick integrates with password managers (currently Bitwarden and 1Password) to support autofilling credentials from within the browser. To connect a password manager, go to Preferences and select the password manager you want. You'll then be prompted to download a CLI tool for that manager, which you'll need to install. Once you've finished setting up the manager, you'll see a lock icon inside username or password fields, which you can click on to fill credentials for that site.

## Focus Mode

Focus mode helps keep you from getting distracted by disabling the ability to open new tabs. To turn on Focus Mode, open the application menu, and go to "View > Focus Mode". To leave focus mode, select the menu item a second time.

## Other settings

**Content Blocking** blocks trackers and ads using the rules from [EasyList and EasyPrivacy](https://easylist.to/). There are also options to block script files and images.

**Dark mode** makes the browser use a dark color scheme. If you enable this option, dark mode will be enabled at all times; otherwise, Kwick will automatically switch to dark mode between 10 PM and 6 AM.

## Keyboard Shortcuts

Use the Ctrl key on Windows.

Many of these shortcuts can be modified from the Kwick preferences.

Action | Shortcut Keys | Alternative/Notes
---|---|---
**Navigation** |
highlight location bar | `Ctrl` `l` | `Ctrl` `k`
autofill "www." & ".com" | `Ctrl` `enter` 
back | `Ctrl` `←` | swipe right
forward | `Ctrl` `→` | swipe left
**Tabs** |
new tab | `Ctrl` `t` 
new private tab | `Ctrl` `⇧` `p` 
reload  tab | `Ctrl` `r` | quickly press twice in succession: reloads all tabs
view next tab (right) | `Ctrl` `tab` | `Ctrl` `⇧` `PgDn`
view next tab (left) | `Ctrl` `⇧` `tab` | `Ctrl` `⇧` `PgUp`
view n<sup>th</sup> tab to right | `Ctrl` n | e.g. `Ctrl` `2`
view n<sup>th</sup> tab to left | `Ctrl` `⇧` n | e.g. `Ctrl` `⇧` `2`
open in new tab (in focus) | `⇧` click
open in new tab (background) | `Ctrl` click | middle click
close tab | `Ctrl` `w` | swipe up on tab heading
new window | `Ctrl` `n` | closes all other tabs
restore previously closed tab | `Ctrl` `⇧` `t`
**Tasks** 
new task | `Ctrl` `n` 
clear task  | `Ctrl` `⇧` `n` | clear all tabs in current task                    
open tasks overlay | `Ctrl` `⇧` `e` | swipe down on tab heading
select a tab from the overlay | `tab` |
switch to n<sup>th</sup> task | `Ctrl` `⇧` `alt` n
**Other** |
bookmark | `Ctrl` `d` 
search in page | `Ctrl` `f` 
zoom in/out | `Ctrl` scroll