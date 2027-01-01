# Changelog

### Version 1.7.1 – January 1, 2027

#### Bookmarks and collections

- Sort bookmarks by **Collection order**, including nested collections. Choose **Breadth first** or **Depth first**.
- Drag multiple selected bookmarks or collections together in Custom sort. The drag preview shows the selected items moving together.
- On the **Bookmarks** tab, open **Sort by** and **Group by** directly from the menu. Sort appears beside Search when space allows.

#### Menus

- Submenus open in place. Tap the submenu heading to return to the previous menu.

#### Fixes

- Fixed ordering for nested and smart collections.
- Improved the bookmark image picker.
- Fixed Greek text in HTML bookmark imports.

### Version 1.7.0 – December 30, 2026

#### Profiles

- Create independent profiles (e.g., Personal, Work, Study), each with its own bookmarks, collections, tags, notes, browser sessions, sync, and backups. Free includes Personal; Pro unlocks unlimited profiles.
- Choose which profile to save to when creating or sharing a bookmark, without switching the app.

#### Dashboard

- Add a web preview to your Dashboard and tap it to open the page.

#### Browser

- Fixed stuck download progress and browser bars that covered the bottom of some pages.
- Supported Open app links can launch an installed app.
- When a download link has expired or access is denied, the browser tells you to reopen the page for a fresh link.

#### Sync

- Sync keeps existing bookmark creation dates. Turning off Cloud Sync stops its background work.

#### Appearance

- The bottom bar shrinks as you scroll down and grows as you scroll up. Buttons and selection screens have a new look.
- The status bar now matches the main toolbar in light and dark mode.
- Bookmark, collection, note and tag lists use more consistent text. Bookmark titles stay regular by default, with Bold Titles still available.
- Notes have a subtle outline to make them easier to distinguish.
- Choose Auto, Compact or Expanded under Appearance → Navigation to control the bottom bar size.

### Version 1.6.11 – December 2, 2026

#### Backups

- Pro users can save scheduled and on-demand backups to a device folder, Google Drive, and Dropbox.
- **View Backups** lists copies from all three locations together, with a location icon on each row and filters for each location.
- **Keep Last N Backups** lets you choose how many copies to keep and where the limit applies. Older Drive copies go to Trash.
- Reopening the app keeps the scheduled backup time.

#### Bookmarks and browser

- Use **Cite page** in the browser to preview and copy an APA-style in-text citation or full web reference. Author and publication date fill in when the page provides them. From a bookmark, you can also save a reference as a note.
- **Save citation details** stores the title, author, date, and site on a saved bookmark. With **Drag links and citations** on, hold the handle on a citation to drag the full reference into another app.
- **Collections → Tools → Review duplicate collections** merges regular collections in the open folder that share a name, including names that differ only by a number. You choose which copy to keep. Its bookmarks and matching subfolders stay with that copy.
- **Keep original URL for these sites**, under **Settings → Bookmarks → Behavior**, keeps the address you saved for those domains while **Save resolved URLs** is on.
- **Settings → About** also lists **Smarter Budget** and **Smarter Agent**.
- Share or copy the current page directly from the browser menu. Browser home puts pinned bookmarks first, followed by the ones you open most.
- Close all open Bubbles from the Bubble menu.

#### Fixes

- Separate web highlights stay separate when a page changes. Undo single and bulk highlight deletions.
- Fixed a crash that could occur when closing the Pro screen while plans were loading.
- Fixed freezes when opening or editing Markdown notes. Pressing Enter after a bold line now starts a clean line.

### Version 1.6.10 – November 19, 2026

#### Cloud Sync

- Improved syncing for bookmarks, pins, and collections.
- Cloud Sync uses less memory and avoids some unnecessary uploads.
- Improved sync controls, progress, automatic retries, and Dropbox sign-in checks.

#### Smartie

- Improved bookmark lookups and Gemini error messages.

#### Bookmarks

- Improved bookmark saving and refresh.
- Reduced memory use when checking offline preview storage on Android 8 and later.

### Version 1.6.9 – November 9, 2026

#### New

- Use OpenRouter with Smartie and AI tasks. Add your OpenRouter API key under **AI features → AI setup → Providers → OpenRouter**, then choose OpenRouter for Smartie. AI tasks follow your Smartie model choice.
- Choose OpenRouter for bookmark summaries, AI Digest, and collection and tag suggestions.
- Search for a compatible OpenRouter model by name, or choose **Auto** to let OpenRouter pick a model for each request.
- Start a Smartie message with `/web` to search the web or read a page using OpenRouter.
- Use OpenRouter to find bookmarks by meaning. After saving your OpenRouter API key, choose **OpenRouter** as the index method, then index your bookmarks and enable **AI Search**.
- Search the latest Gemini and OpenAI models after adding your API key. The lists refresh when you open them.
- Open **Classification history** in the AI classification settings to review automatic collection and tag changes. Undo changes for one bookmark or a whole batch while keeping later edits.

#### Fixed

- Fixed the transparent background on the expanded Smartie sheet.

### Version 1.6.8 – October 24, 2026

#### New

- **Advanced** offers optional Quick Settings tiles to open a new bookmark draft, request cloud sync with your existing settings, or hide and show currently open floating bubbles.
- Optional keyboard shortcuts on the main screen: **Ctrl+F** searches, **Ctrl+N** opens the New bookmark dialog, and **Escape** goes back. Enable URL dropping to review one or more URLs before saving, or opt in to **Save dropped URLs immediately** using your existing quick-save settings.
- Optional **Predictive Back** previews navigation from the main screen and browser on supported devices.
- Experimental **Assistant bookmark search** lets compatible assistants search visible, unlocked bookmarks while your device is unlocked. Enable it under Advanced. Requires Android 16 or later and an assistant that supports this app; enabling the setting alone does not connect an assistant.

#### Improved

- Settings are easier to find: Automation & Tasker and Deep Refresh Gesture are in **Advanced**; import tuning and custom-image export options are grouped in **Database**.
- Permission help for Home screen shortcuts, widgets and floating bubbles, without extra prompts when access is already allowed.
- Clearer confirmation dialogs and quick choices, with polished bottom sheets for forms and longer content.
- Automatic page darkening remains the default. Use **Use original page colors** in the browser menu to remember an exception for an individual website. Private browsing choices stay within the private session.
- Home screen widgets use less memory for bookmark images and icons.

#### Fixed

- Sharing a single link keeps the bookmark Name field visible, even when batch mode was previously enabled.
- Fixed cloud sync failures with large libraries and when retrying a sync.
- Automatic cloud sync catches up on missed runs, retries temporary failures, and keeps its schedule when you reopen the app.
- Bookmark text no longer overlaps images in Home screen widgets.
- Web highlights use the page’s text and background colors for readability and update when the website switches between light and dark themes.

### Version 1.6.7 – October 17, 2026

#### New

- Continue AI task conversations in Smartie.
- Preview tag merges and cleanup.
- Merge collections and matching subcollections.

#### Improved

- Clearer AI settings and easier reminder and Digest controls.

#### Fixed

- Backup, restore, sync and shared-link issues.
- Privacy, translation and other bug fixes.

### Version 1.6.6 – October 1, 2026

#### New

- Filter bookmarks, collections, notes, tags and sources by date, with multiple date ranges and saved-search support.
- Find bookmarks by topic with AI Search, explore similar bookmarks, and discover topic groups and possible duplicates.
- Ask Smartie questions about your library with linked sources, and save prompts for reuse.
- Create AI tasks from Smartie or the tasks screen to research now or on a schedule, with reports in a chat or the task itself. Choose Read-only, or use Pro Agent access for supported changes with Auto, Interactive, or Smart interaction. Task notifications also require Pro Agent access.
- Get recurring research and Agent organization ideas from a sample of your visible library. Review your reading interests and edit each suggested prompt and schedule before saving. Agent ideas start with review before applying changes.
- Automatically organize new bookmarks with rules for collections and tags, including previews and action history.
- Manage tag aliases and groups, merge selected tags, and explore suggestions for related tags.
- Use OpenAI alongside Gemini, choose models per AI feature, and select Compact or Enhanced on-device models.

#### Improvements

- Clearer menus, AI settings, and Smartie actions make common options easier to find.
- Smartie can ask follow-up questions with choices or a written answer to clarify your request.
- Open AI tasks directly to their latest report, with details and previous runs available separately.
- Faster bookmark cleanup, with clearer progress and review controls.
- AI features shows AI setup and Index setup first, followed by a unified feature list. AI Search finds bookmarks by meaning with semantic search.
- Bookmark menus label suggestions as AI recommendations. Collection menus offer Suggest bookmarks directly.
- AI Search remembers your mode and preserves your query when switching modes. Press Enter to search, and follow indexing progress and recovery in settings.
- Recurring reminders follow calendar dates and preserve your selected local time. Optional precise timing helps bookmark reminders and expiry alerts arrive on time; Android may delay alerts without this access and scheduled AI tasks.

#### Fixed

- Gemini usage totals include all steps in a response, including tool calls.
- Offline categorization works when bookmark-based training is disabled.
- ZIP restore rebuilds pending reminder and expiry schedules. Startup also recovers missing reminder schedules while preserving working schedules and delivered occurrences.

### Version 1.6.5 – September 11, 2026

#### New

- Set a marker on a bookmark, collection, note, tag, or source, then return to it later with the surrounding items still visible.

#### Improvements

- Notes now support up to 100,000 characters, making it easier to keep long-form content together.

#### Fixed

- Markdown table text no longer overlaps when an expanded note is displayed in the Notes list.

### Version 1.6.4 – August 25, 2026

#### Fixed

- Bookmark descriptions, website names, and URLs no longer become invisible in collections and bookmark pickers after opening the app from a shortcut. Existing bookmark details were not lost.
- Creating a note tag no longer crashes older Android devices when the suggestions popup is closing.
- Updated Google sign-in components for improved reliability with newer Google Play services.

### Version 1.6.3 – August 16, 2026

#### New

- Add a Digest widget to your Dashboard to start today’s Digest or continue from where you left off.
- Copy individual or selected bookmarks and complete collection trees as Markdown.
- Choose how bookmarks open—in Smarter Bookmarks or a compatible installed app or browser—with bookmark preferences and domain rules taking priority over the default opening method.
- Apply an existing bookmark template to bookmarks matched by a Smart Collection’s existing rules, with clearer template settings and bounded updates for large libraries.

#### Improvements

- Check an individual bookmark’s health on demand, review redirects found by Bookmark Health Monitoring, and choose which destinations to repair.
- Collection popup actions are grouped into shorter, clearer menus for status, sharing, organization, home-screen access, and other actions.
- Markdown copying and collection exports use less memory and remain responsive with large bookmark libraries.
- A unified opening-method sheet replaces separate external/open-with routes across bookmark menus and browser surfaces. Choose once or remember a choice for the bookmark, website, or default; unavailable apps fall back safely to the next opening rule.

#### Fixed

- Digest link fallbacks show the saved URL instead of repeating the domain when richer bookmark details are unavailable.

### Version 1.6.2 – August 1, 2026

#### New

- Pin RSS and Google Drive sources, then arrange pinned sources with Move up and Move down.
- Archive sources you no longer need and restore them later from Archived Sources.
- Ask Smartie about source metadata, or use Agent mode to add, edit, organize, synchronize, archive, restore, and delete sources through the app’s validated workflows.
- Choose Gemini 3.6 Flash for Smartie conversations and Agent actions.

#### Improvements

- Source lists now provide clearer actions, sorting, empty states, and layouts across phones, foldables, and tablets.
- RSS source editing better explains website and feed URLs and validates changed URLs before reconnecting.
- Newer Gemini tool responses now preserve function-call identifiers for more reliable multi-step actions.

#### Fixed

- Newer Gemini selections no longer silently fall back to Gemini 2.5 Flash.
- Switching between Ask and Agent now refreshes Smartie’s available tools while keeping the conversation context.
- Stale RSS discovery callbacks no longer replace a newer URL or connection result.

### Version 1.6.1 – July 29, 2026

#### New

- Reorder pinned bookmarks, collections, bookmarks inside collections, and notes with Move up and Move down.
- Set up an empty dashboard in one tap with templates for essentials, library stats, or reminders.
- Paste a website address when adding an RSS source to discover its advertised RSS or Atom feed.

#### Improvements

- RSS feeds now synchronize more reliably with explicit timeouts for slow responses.
- A slow or unavailable feed no longer holds up unrelated feed downloads, and parser fallback no longer downloads the same feed twice.

#### Fixed

- Empty dashboards and list screens now keep the correct empty state and hide inapplicable secondary controls after navigation.
- Source type selection and navigation now display consistently across compact phones, foldables, and tablets.
- Reduced memory pressure during metadata refresh and browser tab use for better stability on memory-constrained devices.

### Version 1.6.0 – July 12, 2026

#### New

- Start Digest from regular and Smart Collections and review eligible bookmarks in Catch Up, Explore, and Rediscover.
- Choose whether a collection Digest also includes eligible bookmarks from nested collections.

#### Improvements

- Smoother scrolling in large bookmark libraries, especially with large page sizes and bookmark details visible.
- Monthly, Yearly, and Lifetime Pro plans now appear together with clearer billing terms and plan management.
- Database settings now explain the difference between portable exports and complete restoration backups.

#### Fixed

- Improved HTML and CSV imports from file managers, cloud providers, and browser exports.
- Preserved special characters and collection hierarchy during HTML export and import.
- Improved large-file import handling and complete-backup recovery reliability.

### Version 1.5.9 – July 7, 2026

#### New

- Tag filters in search: filter bookmarks and notes with visible tag chips, or type exact tag searches such as #Windows and #Inbox.

#### Security

- Search and Connect to PC now keep hidden bookmarks, hidden collection trees, and locked collection trees excluded from results.

#### Improvements

- Matching tag chips are highlighted in search results.
- Tag filters follow the existing AND / OR search mode.
- Search filters now behave more consistently across Bookmarks and Notes.

#### Stability

- Fixed several crashes when opening menus, dropdowns, floating bubbles, widgets, billing, and background sync.
- Improved widget refresh reliability when bookmark or collection data changes.
- Improved background job scheduling on devices with unusual permission states.
- In-app browser loading progress now appears sooner on slow networks.

### Version 1.5.8 – June 28, 2026

#### New

- Improved in-app browser: cleaner controls, a useful start page, browser tabs, search suggestions, and quicker access from shortcuts.
- Cleaner saved URLs: optionally remove tracking parameters from bookmark URLs when saving or editing bookmarks.

#### Improvements

- Tabbed browsing is out of beta and is now enabled by default.
- Browser search now includes provider suggestions and matching saved bookmarks.
- Search filters now better respect the fields and scope you choose, including bookmark fields and collection search chips.
- Bookmark detail images are easier to view, especially tall portrait images and bookmarks with multiple images.
- Bookmark lists can show longer titles, and bottom navigation can stay visible while scrolling.
- Browser settings now include controls for swipe-to-refresh and browser bar auto-hide.

#### Fixed

- Improved reliability when opening, saving, editing, sharing, and organizing bookmarks.
- Improved collection navigation, QR scanning, browser tabs, back navigation, and in-app browser stability.

### Version 1.5.7 – June 25, 2026

#### New

- Digest highlights: mark useful snippets directly inside Bookmark Digest while reviewing saved items.
- Digest listening: listen to Digest items with text-to-speech, read-along highlights, and auto-listen.
- Attach existing notes to bookmarks, and link unattached notes from the Notes screen.

#### Improvements

- Bookmark lists now show cleaner site names when available instead of raw domains.
- Bookmark Digest can show source icons and cleaner source rows, with quick access to open the original link and a setting to hide source labels.
- Popup menu icons are now shown by default.
- The in-app browser and reader mode can remember where you were reading and restore your position when reopening pages.
- Improved bookmark title detection on slow or unstable connections so failed page loads are less likely to replace titles with URLs.
- Floating bubbles feel smoother when dragging, snapping to edges, and dismissing.

#### Fixed

- Fixed highlight range selection so small highlights no longer jump upward or select from the top of the content.
- Fixed reminder actions from bookmark menus in Digest and related bookmark views.
- Fixed embedded video fullscreen handling in Bookmark Digest.
- Fixed several crashes that could happen when using browser views, bottom sheets, text-to-speech settings, and floating bubbles.

### Version 1.5.6 – June 13, 2026

#### New

- Bookmark Digest: revisit saved bookmarks across Catch Up, Explore, and Rediscover with summaries, AI digests, descriptions, comments, images, videos, and swipe navigation.

#### Improvements

- Bookmark lists and collection views can now show bookmark comments, with options to prefer comments, prefer descriptions, show both, and quote comment previews.
- Digest stays up to date while reading, including bookmark edits and deleted items.
- AI bookmark updates are more efficient and reliable.
- Bookmark Digest shows richer previews for saved videos and media links when available.
- Bookmark Digest keeps navigation controls in the bottom action area for a cleaner reading view.
- Sharing image cards that include a link can now create a bookmark and keep the shared image as its thumbnail.

#### Fixed

- Improved bookmark editing from the in-app browser menu.
- Fixed note editing with the keyboard open so tag entry and note controls stay reachable while typing.
- Fixed a crash when opening What’s New on older Android versions.

### Version 1.5.5 – May 30, 2026

#### New

- Browser Sync is out of beta, no longer requires Pro, and now syncs Android and Chrome bookmarks through Google Drive.
- Save, update, remove, and organize pages from the Chrome extension.

#### Browser Sync Improvements

- Android and Chrome bookmark changes stay aligned more reliably, including creates, edits, moves, and deletes.
- Chrome-synced bookmarks can bring richer page details and preview images when available.
- Browser Sync settings make setup, sync status, history, and reset options easier to follow.

#### Android Polish

- Lists and tree views feel smoother, with a better fast scroller and quicker selection, expand, collapse, and pin updates.

### Version 1.5.4 – May 20, 2026

- Fixed: Locked-collection privacy now cascades to child collections, so bookmarks inside child collections of a locked collection are hidden in the Bookmarks screen and search.
- Fixed: Trash previews for bookmarks, notes, tags, and other deleted items display correctly again instead of appearing empty.
- Improved: Optimized memory usage when pruning offline bookmark previews to prevent memory-related crashes.
- Fixed: Resolved a potential crash when loading icons if the app was closed or navigating away.
- Fixed: Improved URL stability for internal links between bookmarks.

### Version 1.5.3 – April 6, 2026

- Added: Gentler dark backgrounds for night use - pick one under Settings > Appearance > Dark background. This is separate from the optional pure-black AMOLED look.
- Added: In Settings > Collections you can turn off the colored bar along the folder you have open in tree view. The tree catches up as soon as you leave Settings.
- Added: Icon folder style - large tiles from your custom image or folder icon only, without bookmark collages.
- Added: App icon shortcuts - add bookmark, Bookmarks, Collections, and Notes from a long-press on the launcher icon; if a shortcut’s tab is hidden in settings, the app opens the dashboard tab when it is enabled, otherwise the first main tab.
- Added: Import from file - open backup and import files (ZIP, HTML, JSON, plain text, CSV) from file managers, downloads, or attachments; the app appears in Open with for supported types.
- Improved: Opening and closing folders in the collection tree keeps the selection highlight on the folder you expect.
- Improved: When you change what the list shows (bookmarks, collections, notes, tags, sources) from the menu at the top, the screen updates more reliably.
- Fixed: Some bookmark dates were wrong when the saved time zone looked like `+0200` without a colon between hours and minutes.
- Fixed: If you use the app in Finnish, Ukrainian, Danish, or Slovak, mixed-up wording in places is corrected throughout the app.
- Fixed: Automatic cloud backup reschedules reliably after failed runs and device restarts. See Settings > Cloud sync for background tips.

### Version 1.5.2 – April 3, 2026

- Pro: Connect to PC is out of beta with a redesigned experience on the app and in the browser, better reliability, and optional stable local address hints when your network supports them.
- Added: Automation improvements—save bookmarks to a chosen collection from Tasker or MacroDroid (see Settings > Automation & Tasker), plus a screen listing package name, exported activities, and intent extras you can copy to the clipboard.
- Improved: The app targets Android 16 (API 36)—updated for edge-to-edge layout, predictive back navigation, and behavior on tablets and large screens.
- Added: Bulk remove or replace the current tag on multiple selected bookmarks or notes when viewing a tag.
- Added: Duplicate a tag and keep the same linked bookmarks and notes under a new name.
- Added: Optional favorites-first sort for bookmarks (pinned items still stay at the top).
- Added: Copy an internal link for any bookmark and open it from notes or other apps.
- Added: Note editor slash command to link a bookmark, with picker and standard markdown link insertion.
- Improved: Markdown task check/uncheck in rendered notes persists back to note content.

### Version 1.5.1 – March 19, 2026

- Added: Bookmark images can be saved on your device for faster lists and offline use (on by default). In Settings you can download any missing images, clear saved files, and see progress while downloads run.
- Added: Add to collection when you multi-select bookmarks inside a collection (same as in Bookmarks and Tags).
- Fixed: HTML export for external browsers no longer shows the same bookmark in both root and a collection (duplicates).
- Fixed: Other bug fixes and performance improvements.

### Version 1.5.0 – March 7, 2026

- Added: Collection folder styles  -  display collections with Featured, Showcase, or Gallery image layouts (View options > Folder style)
- Added: Custom collection images  -  set a custom image per collection from your gallery or by pasting an image URL
- Added: Automatic image collages  -  collections without a custom image show bookmark images as dynamic collages
- Added: Bookmarks in locked collections are now hidden from the main list, search, and other views for enhanced privacy
- Added: Share as Card  -  generate a stylized image card with title, description, domain, and read time to share bookmarks on social media
- Fixed: Several crashes when using the app in the background or when opening links on some devices.
- Fixed: HTML import no longer drops a single top-level folder  -  bookmarks from files with one folder are now placed in the correct collection.

### Version 1.4.9 – February 20, 2026

- Smartie: Chat in threads, add context with @ (bookmarks, collections, tags), attach images or files, stop mid-reply, and watch answers stream in. Faster, more reliable AI that uses your quota better.
- Smartie: Choose how it behaves  -  Auto, Interactive, or Smart. Manage tags, notes, and collections without extra steps. Clearer quota and error messages.
- Smart collections: NOT on a group now works as intended, so results match the exclusion you set.
- App icon now follows your wallpaper theme on Android 13+ (themed icons).
- You can now set a different language for the app in Android system settings (per-app language).

### Version 1.4.8 – January 16, 2026

- UI: Added bottom navigation as an alternative to tabs, with a More option for accessing additional tabs
- Bookmarks: Added ability to remove bookmark images from the popup menu and edit screen
- Articles: Improved offline reading support - articles load faster and work better without internet
- UI: Improved search bar positioning and toolbar visibility
- Performance: Faster loading and smoother scrolling throughout the app
- Bookmarks: Added option to automatically save resolved URLs (final destination after following redirects)

### Version 1.4.7 – January 6, 2026

- Fixed: Navigation chips disappearing and collections becoming unclickable after refreshing bookmark metadata

### Version 1.4.6 – December 31, 2025

- Pro: Browser Sync - Sync your bookmarks between Chrome browser extension and your Android device
- Pro: Browser Sync - Changes sync automatically in both directions, keeping your bookmarks up to date everywhere
- Smart Collections: Faster loading when opening folders with multiple smart collections
- Settings: Added an option to reset the database with confirmation for safety
- Tags: Added color support for tags with customizable chip colors and outline preferences
- Bookmarks: Added comment field to store notes and additional information for each bookmark
- UI: Optimized bookmark and tag rendering performance, improved tag layout with selection overlays, enhanced collection view layouts, and faster image loading

### Version 1.4.5 – December 15, 2025

- Cloud Sync: Added cloud storage management feature to view current storage size and reset cloud data to speed up sync operations
- Cloud Sync: Fixed file handling issues on Android 16 (API 36) for improved reliability
- Cloud Sync: Optimized memory usage during backup and restore operations
- PDF Export: Export collections to PDF with hierarchical structure, Unicode support, and clickable bookmark URLs
- Export/Import: Fixed SQL export/import issue with URLs containing special characters (commas, parentheses, newlines) by using URL encoding

### Version 1.4.4 – December 11, 2025

- Collection Export: Added export functionality for collections with support for HTML, JSON, TXT, and CSV formats. Exports include all nested collections and can be shared or saved to a location
- Collection Export: Smart collections now export all matching bookmarks based on their rules when sharing or exporting
- Collection Export: Custom bookmark images are now included in HTML and JSON exports as base64 encoded strings
- Fixed SQL dump import issue where notes with SQL content containing trailing newlines failed to import correctly from ZIP exports

### Version 1.4.3 – December 2, 2025

- Smart Collections: Added OR logic, NOT conditions, and rule grouping for more powerful and flexible smart collection rules
- Collection Name Matching: New rule option to match collections by name or subcollection name, making smart collections resilient when collections are deleted and recreated
- Fixed grid mode freezing and performance issues in collections - grid view is now fluid and responsive
- In-App Browser: Added landscape orientation support for fullscreen videos and improved web page loading with better error handling and mixed content support

### Version 1.4.2 – November 22, 2025

- Bookmark Health Monitoring (Pro): Automatically check bookmark accessibility and detect broken links with visual status indicators, WiFi-only option, and configurable frequency
- Tabbed Browsing (Beta): Multiple tabs support in WebView for better navigation and browsing experience. (Enable this feature in Behavior Settings to get started.)
- Bookmark Templates: Create reusable templates with pre-filled tags, collections, and statuses for quick bookmark creation. (Enable this feature in Bookmark Settings to get started.)
- BROKEN Filter: Filter bookmarks by health status in Smart Collections and Search Filters, with health status preserved during export/import
- Performance improvements and stability enhancements

### Version 1.4.1 – November 13, 2025

- Trash: Improved performance and fixed crashes with large datasets, added pagination and loading indicators
- Fixed multiple URL sharing from other apps
- Improved app stability and performance

### Version 1.4.0 – November 9, 2025

- Regular Backups (Pro): Automatically backup your bookmarks at scheduled intervals with support for multiple formats (ZIP, JSON, HTML, Text, CSV) and configurable retention policies
- UI: All dialogs converted to modern bottom sheet components with swipe-to-dismiss functionality for a better mobile experience
- ZIP Backup/Restore: Fixed note formatting loss - newlines in note titles and bodies now preserved correctly
- Collection Icons: Added Material Symbols support for collection icons and organized Material Icons by category with expand/collapse options and preference persistence
- Collections: Collection names support configurable line display options (Brief, Short, Long) via menu settings
- Tags: Fixed tag preselection when editing bookmarks or notes
- Smart Collections: Fixed crash and missing collection name when editing rules with "Collection or subcollection" field
- Sources: Fixed Google Drive sync file download issue
- Share: Fixed share dialog mixing up title and URL content

### Version 1.3.7 – November 2, 2025

- Smart Collections: Enhanced filters with regex support, negation operators (not contains, not starts with, not ends with), and collection/subcollection matching
- Import/Export: Fixed JSON and HTML import issues, added ZIP database backup option for complete data restoration
- Collections: Added copy and paste functionality to duplicate collections without moving them
- Metadata Retrieval: Improved metadata extraction for some websites
- UI: Fixed expiration date action buttons being cut off on small screens

### Version 1.3.6 - October 17, 2025

- Smart Collections: Fixed editing issue where collection field shows blank instead of previously selected collection
- Smart Collections: Prevent creating smart collections inside other smart collections to avoid circular dependencies
- Smart Collections: Add smart collection rule for cross-linked bookmarks (incoming or outgoing links)
- Linked Bookmarks: Add nested relationships feature (Pro) to display unlimited relationship depth
- Search: Restore saved search terms in the search bar when loading saved searches
- Translations: Improved German and Japanese translations with 100+ corrections

### Version 1.3.5 - September 19, 2025

- Settings: Per-bookmark overrides for click action and browser selection
- Navigation: Optional "back twice to exit" to prevent accidental app closure
- Display: Support for display cutouts (notches) in landscape mode
- UI: Option to limit tree expansion to one item per level
- Settings: Reorganized with new Collections tab and improved categorization
- Support: New Support screen with optional donations via Google Play Billing
- Collections: Configurable deletion behavior with smart UI and bookmark counts

### Version 1.3.4 - August 31, 2025

- Pro: Page Bookmarks - Save specific positions within web pages for quick navigation and reference
- Enhanced Article Reader with font styles and sizes
- New AMOLED dark mode for true black backgrounds
- Improved UI consistency and interface elements

### Version 1.3.3 - August 5, 2025

- New: AI Assistant (Smartie) - Chat with AI to search, organize, and manage bookmarks naturally. Includes Ask and Agent (Pro) modes
- Improved App UI with refreshed icons, clearer empty state messages, and enhanced visual design
- Enhanced AI features with expanded model support (Gemini 2.0 Flash-Lite, 2.5 Flash-Lite, 2.5 Flash, 2.5 Pro), customizable summarization options, and usage statistics tracking

### Version 1.3.2 - July 25, 2025

- Fixed an issue where HTML exports had '0' as the title

### Version 1.3.1 - July 21, 2025

- New: Added custom sort
- New: Drag and drop to reorder items in custom sort mode
- New: Reset custom sort to any sort type with advanced options (Pro)
- Improved UI with menu improvements
- Fixed: Share and Copy action mode menu for bookmarks in the Collections tab

### Version 1.3.0 - July 10, 2025

- New: Added Dropbox as a cloud sync provider alongside Google Drive
- Fixed: Various bug fixes and performance improvements

### Version 1.2.9 - June 29, 2025

- Bug fixes and other improvements

### Version 1.2.8 - June 20, 2025

- Added linked bookmarks feature to create connections between related bookmarks
- Added more translations - Čeština, Dansk, Suomi, 한국어, Slovenčina, and Українська
- Added ability to select custom images when creating new bookmarks
- Fixed search in other bookmark views to allow filtering by tags and collections

### Version 1.2.7 - June 7, 2025

- Added ability to search within bookmark content with highlighted matches (Pro)
- Reorganized bookmark menu into logical groups for easier access
- Added a visual indicator to show when bookmarks have searchable content
- Improved bookmark metadata refresh performance and reliability
- Fixed bookmarks not showing the latest changes during cloud sync

### Version 1.2.6 - May 24, 2025

- Added option to replace duplicates when importing data
- Improved CSV import functionality

### Version 1.2.5 - May 11, 2025

- Bug fixes from the previous update, including issues with editing bookmarks and selecting a collection in the dropdown
- The collection dropdown menu is now searchable

### Version 1.2.4 - May 10, 2025

- Added full-text search and content search (Pro)
- Optimized data exports and imports
- Optimized app memory usage and responsiveness

### Version 1.2.3 - May 3, 2025

- Improved database import with progress updates, large file support, and clearer feedback

### Version 1.2.2 - May 1, 2025

- Pro: Added recurring bookmark reminders with improved reminder functionality
- Added a tool to clear expired bookmark reminders
- Updated Gemini AI model to 2.0 Flash
- Added option to suppress cloud sync toast notifications
- Added deep refresh functionality in behavior settings
- Other bug fixes and performance improvements

### Version 1.2.1 - April 28, 2025

- Added bookmark creation and random bookmark in the collections tab
- Fixed in-app browser jitter when scrolling
- Fixed collection label clipping when moving collections or adding bookmarks
- Other fixes and UI improvements

### Version 1.2.0 - April 19, 2025

- New: Added text highlighting and annotation capabilities in the in-app browser and article mode
- Added reader mode to the in-app browser to make articles easier to read by removing distractions and optimizing text layout
- Redesigned the app UI with improved navigation and visual hierarchy
- Added image resizing controls in the bookmarks tab for better visual customization

### Version 1.1.9 - April 7, 2025

- Added dedicated sections in Settings to showcase app and Pro features
- Added an onboarding experience to help new users get started
- Pro: Enhanced Connect to PC feature with a modern interface
- Fixed lag caused by recent updates
- Fixed various bugs and improved performance

### Version 1.1.8 - April 4, 2025

- Added custom image type for bookmarks: system default, top image, or favicon
- Fixed collection view's bookmarks to support bulk tag editing
- Fixed UI updates when view options change
- Fixed issue where HTML imports skipped dashboard widgets

### Version 1.1.7 - March 31, 2025

- Improved HTML database export for better compatibility with external browsers
- Added support for backing up app settings
- Tags can now be added in bulk
- Fixed metadata fetching issues for certain URLs
- Various bug fixes and UI improvements (tags, popup menus, and more)

### Version 1.1.6 - March 28, 2025

- Improved speed and usability for a smoother experience
- Faster performance when expanding and collapsing collection tree items

### Version 1.1.5 - March 24, 2025

- Added a new tree view for the Collections tab
- Fixed an issue where bookmarks added to hidden collections were not being hidden

### Version 1.1.4 - March 14, 2025

- Added a tool to manage inactive bookmarks and another to remove duplicates
- Added an option in Behavior settings to use an image for bookmark shortcuts instead of the favicon, if available
- Re-enabled automatic protection for enhanced security and privacy

### Version 1.1.3 - March 7, 2025

- Added a white background for collection shortcuts added to the home screen
- Fixed path not displaying correctly for collections opened via a shortcut
- Added a new Behavior setting to allow duplicate collection shortcuts

### Version 1.1.2 - February 21, 2025

- Added support for creating collection shortcuts on the home screen
- Introduced a smaller grid layout for collections to reduce icon size
- Various bug fixes and performance improvements

### Version 1.1.1 - February 13, 2025

- Introduced beta support for collections as Android home screen widgets (may have stability issues)
- Updated collection options to include 'Add to home screen' (Android 8+)

### Version 1.1.0 - January 28, 2025

- New: Added a Saved Search feature to save and reuse searches
- Pro: Updated Smart Collection rules with additional conditions for enhanced filtering

### Version 1.0.9 - January 20, 2025

- App updated to target Android 15 (SDK 35)

### Version 1.0.8 - January 10, 2025

- New: Added ability to capture and select multiple bookmark images
- Fixed: Resolved an issue with moving multiple collections
- Other bug fixes and enhancements

### Version 1.0.7 - December 24, 2024

- New: Added a new 'Share...' option for bookmarks to include not only the URL but also additional metadata
- New: Added support for selecting Filled Material Icons when creating or editing collections
- Optimized cloud sync process
- Other bug fixes and enhancements

### Version 1.0.6 - December 22, 2024

- New: Added support for selecting Material Icons when creating or editing collections
- Introduced an optional Staggered Grid View for displaying bookmarks
- Added an option in the Behavior setting to manage the export of custom images
- Fixed issues with tag lists displaying the wrong view type in the Compact layout
- Fixed bookmark search not working in the Collections tab

### Version 1.0.5 - November 30, 2024

- New: Added a Compact layout for collections, bookmarks, notes, and tags
- Updated the bookmark list view options to hide everything except the title
- Resolved issues with the collection view when moving bookmarks
- Addressed a bug where collection navigation always defaults to the root when the dashboard was disabled

### Version 1.0.4 - November 23, 2024

- New: Added Sources tab to sync bookmarks with Google Drive or RSS
- Pro: Implemented Trash feature
- New: Added backup and restore for TXT and CSV files
- Updated the bookmark and collection views

### Version 1.0.3 - October 22, 2024

- New: Added a Dashboard analytics widget to track app statistics and view expiring bookmarks (Pro)
- Updated the app to use the title of URLs (if available) when shared from external apps
- Added batch edit capabilities to bookmarks and options to clear or reset metadata
- Added more custom status colors
- Fixed a bug with custom statuses not being displayed in the UI
- Optimized card and grid layouts for collections, bookmarks, and notes especially on devices with large screens

### Version 1.0.2 - October 1, 2024

- New: Bookmarks can now be grouped by domain and date created
- Added AI reclassification for existing or imported bookmarks
- Added a search filter to search within a collection and its sub-collections

### Version 1.0.1 - September 19, 2024

- New: Updated the New bookmark dialog to scan QR codes

### Version 1.0.0 - September 17, 2024

- Pro: Added edit capabilities to the Connect to PC feature
- Removed the 20-year base period for the one-time purchase
- Updated the navigation bar color to match the app theme
- Added batch expiry to bookmarks

### Version 0.9.9 - August 25, 2024

- Added more translations - العربية, Bahasa Indonesia and Português
- Fixed issue with search filters when no query is entered
- Optimized WebViews and floating bubbles for better performance
- Optimized favicon loading implementation
- Bug fixes and other enhancements

### Version 0.9.8 - August 20, 2024

- Reorganized AI Classification as a subset of AI Features
- Added optional LLM model: Gemini 1.5 Flash. API keys are required to use this model
- You can now select an AI model, configure AI Classification, and set up AI Summarization
- Continued support for the inbuilt naive URL classifier

### Version 0.9.7 - August 16, 2024

- Added Chinese translation
- Added text-to-speech (TTS) for reading articles
- New option in Behaviour Settings to opt out of anonymous sharing of app usage statistics

### Version 0.9.6 - August 5, 2024

- Updated Collections UI
- Updated Appearance setting to display icons for the overflow menu options and popup menu items
- Added sort and view menu options when viewing bookmarks and notes attached to a tag
- Updated Bookmark default click action in Settings to include an option to copy to the clipboard
- Updated metadata fetch for x.com

### Version 0.9.5 - July 25, 2024

- Updated the New Bookmark dialog to set bookmark expiry
- Pro: Bookmark expiry notifications
- Updated the New Bookmark dialog to pin a bookmark to the top of the list
- Added a new option in Bookmark settings to update an existing bookmark if it already exists

### Version 0.9.4 - July 21, 2024

- Added advanced search operators (Exact Match, Exclude, Regex) to refine search results
- Added Boolean search filters (AND, OR) to specify relationships between search terms
- Launched a Telegram channel to gather feedback and support the project

### Version 0.9.3 - July 11, 2024
- Updated the New Bookmark dialog to remember its last state
- Added a separate bookmark sort options for the Collections tab
- Added an option in Bookmark settings to set custom date time format for the list of bookmarks
- Added an option in Appearance settings to show the total number of list items
### Version 0.9.2 - June 10, 2024
- Pro: Updated the rules for smart collections to filter bookmarks by tags, collection, status, note title, note content, opened count, and last opened date
- Added 'Opened count' and 'Last opened date' to the list of Bookmark sort options
- Updated bookmark items to have optional counters for the number of times opened, the count of notes attached to the bookmark, and other website metadata
- Bug fixes and other enhancements
### Version 0.9.1 - May 17, 2024
- Improved consistency of the bookmark views, dropdowns, and menus
### Version 0.9.0 - April 15, 2024
- Added more translations - Deutsch, Italiano, 日本語, Русский and Türkçe
### Version 0.8.13 - April 9, 2024
- Added ability to move collections and bookmarks in collections
- Added tools to remove empty collections and duplicate bookmarks from collections
- Added description to collections
### Version 0.8.12 - March 26, 2024
- Added option in Behavior settings to set active tabs and shared intent options
- Added more view options to the Collections tab list
- Updated Grid view for collections
### Version 0.8.11 - March 10, 2024
- Fixed bug with collections not displaying bookmarks when pagination is turned off
### Version 0.8.10 - March 6, 2024
- Added experimental pagination feature to limit fetched items to 1000 per page (enabled by default in Appearance settings)
- Pro: Custom pagination fetch size between 1 and 1000
- Added EXACT match search when the query is enclosed in double quotes
- Bug fixes and other enhancements
### Version 0.8.9 - March 3, 2024
- Pro: Added optional PIN lock option in addition to screen lock for collections (configurable in Security settings)
- Added incognito or private mode when using the in-app browser
- Added more search filters to search within a collection and to filter by bookmark title, URL, description, and domain
- Added a context menu to the Collections displayed in the Bookmarks list to perform certain operations when clicked
- Bug fixes and other enhancements
### Version 0.8.8 - February 19, 2024
- Added ability to copy favicon, domain, image, tags, and status from another bookmark
- Added an option in Bookmarks settings to show the title and description of bookmarks on a single line
- Fixed issue with import and export of huge JSON data causing crashes
- Fixed crashes that occur when editing bookmarks
### Version 0.8.7 - February 18, 2024
- Added one-time purchase for Pro
- Pro: Locked Collections
- Added ability to hide collections and bookmarks
### Version 0.8.6 - February 11, 2024
- New option to Save and open bookmark when shared from external apps
- Updated the look and feel of Collections UI
- Added ability to set collection color
- Added an option in Settings to remember the last selected UI tab
### Version 0.8.5 - January 25, 2024
- New: Added ability to set custom bookmark images
- New: Added color and undo/redo capabilities to notes
- New: Added option to define how bookmark metadata should be auto-refreshed
- Added optional divider to Bookmarks list view options
- Added an option in Settings to cancel cloud sync
- Bug fixes and other enhancements
### Version 0.8.4 - December 17, 2023
- New: Dynamic bookmarks that can be updated based on specified criteria
- Fixed issue with prefixed https:// when bookmarks with different URL schemes are edited
- Bug fixes and other enhancements
### Version 0.8.3 - December 9, 2023
- Updated search filters in the Bookmarks and Notes list to include 'Untagged' and 'Tagged'
- Added 'Random' to the list of sort options
- Added 'Usage' and 'Last used' to the list of Tag sort options
- Fixed crashes caused by changes to the foreground services on Android 14+
### Version 0.8.2 - November 6, 2023
- Added an option in Bookmark Settings to enable Article/Reader mode (if available)
- Updated AI auto-tagging to prioritize keywords from bookmark content
### Version 0.8.1 - November 3, 2023
- New option in Settings to automatically classify bookmarks using AI
- Updated the New bookmark dialog to use suggested collections or tags when metadata is fetched
- Added option to show collections in Bookmarks list 'View options' (Collections are now shown by default)
- Updated Dashboard search widget to include bookmark list when searching
- Bug fixes
### Version 0.8.0 - October 17, 2023
- New: Dashboard UI tab with widgets for a more enhanced personal experience
- Completed bookmark status feature
- Completed migration to Material Design 3 theme
- Bug fixes
### Version 0.7.7 - September 20, 2023
- Added bookmark status (Work in Progress)
- Pro: Custom Statuses (Work in Progress)
### Version 0.7.6 - August 29, 2023
- Updated bookmark options to include 'Open in browser'
- Added an option in Bookmark Settings to configure 'Open in browser'
### Version 0.7.5 - August 25, 2023
- New: Open bookmarks as floating bubbles (requires SYSTEM_ALERT_WINDOW permission)
- Bug fixes and other enhancements
### Version 0.7.4 - August 16, 2023
- Updated the New bookmark dialog to include a custom title
- Tags and batch mode in the New bookmark dialog are now optional
- Updated bookmark options to include 'Add to home screen'
### Version 0.7.3 - August 14, 2023
- Added option to use favicon as the image in Bookmarks list View options
- Added optional favicon to domain in Bookmarks list
- Bug fixes and other enhancements
### Version 0.7.2 - June 16, 2023
- Added Pro features to support continued development
- Pro: Connect to PC (Beta)
- Pro: Smart Collections
- Pro: Reminders
- Bug fixes and other enhancements
### Version 0.7.1 - February 23, 2023
- Added option in New Bookmark Dialog settings to remember last used tags
- Improved URL validation when saving from external apps
- Updated dialog UI for adding bookmarks to collection
- Bug fixes and other enhancements
### Version 0.7.0 - December 12, 2022
- New: You can now sync your data across multiple devices
### Version 0.6.9 - November 14, 2022
- New: Reorganized app settings
- Added support for other languages
- Added initial translation for French and Spanish
- Added French changelog
### Version 0.6.8 - November 4, 2022
- Improved bookmark image preview of some common files or MIME types
- Improved in-app Custom WebView performance
### Version 0.6.7 - October 22, 2022
- Improved search performance
- Updated bookmark options to include 'Refresh metadata'
- Fixes and performance improvements
### Version 0.6.6 - October 10, 2022
- New: Material Design 3 theme
- Added options in Settings to use Material You colors (Android 12+)
- UI enhancements and bug fixes
### Version 0.6.5 - October 8, 2022
- Added new card and grid layout for bookmarks list
- Added new grid layout for collections list
- Updated bookmarks and collections list view options
- Fixes and performance improvements
### Version 0.6.4 - September 28, 2022
- Added new chip layout for tags list
- Added new grid layout for notes list
- Added a button to expand/collapse note list contents
### Version 0.6.3 - September 24, 2022
- New: Updated notes to support markdown
- Added an option in Settings to change the behavior of bookmarks and notes
- Added an option in Settings to change the appearance of tags for bookmarks and notes
### Version 0.6.2 - September 19, 2022
- New: Bookmark tags
- New: UI tab to manage tags
- Updated search functionality
- Added menu option to duplicate note
- Fixes and performance improvements
### Version 0.6.1 - August 30, 2022
- Added range selection of items
- Bug fixes and other enhancements
### Version 0.6.0 - August 27, 2022
- Added support for multiple bookmarks and IP addresses
- Added support for bookmarks with various URL schemes
- Updated the New bookmark dialog to paste from clipboard
### Version 0.5.14 - July 5, 2022
- Added random bookmark
### Version 0.5.13 - June 16, 2022
- Bug fixes and other enhancements
### Version 0.5.12 - May 26, 2022
- New option to lock the app on startup using the device screen lock (if set)
- Added support to show confirmation when archiving or deleting items
- Added support to undo last action
### Version 0.5.11 - May 12, 2022
- Updated Bookmark default click action in Settings to include option to open with other apps
### Version 0.5.10 - May 6, 2022
- Bug fixes and other enhancements
### Version 0.5.9 - April 26, 2022
- Improved search functionality
- New option to mark as a favorite when adding a bookmark or collection
### Version 0.5.8 - March 26, 2022
- Bookmarks, collections and notes can now be pinned
- New option in Settings to specify default collection to save bookmarks
- Added change log
### Versions 0.5.0–0.5.7 - March 21, 2022
- Added an option in Settings to refresh metadata for bookmarks
- Added an option in Settings to use Chrome Custom Tab for in app preview (if available)
- Added an option to create new collection when adding a new bookmark
- Bug fixes and other enhancements
### Version 0.4.8 - March 14, 2022
- Bug fixes
### Versions 0.4.0–0.4.7 - March 9, 2022
- Added support for nested collections
- Updated notes UI
- Bug fixes
### Versions 0.3.2–0.3.10 - November 17, 2021
- Improved performance
- Added fast scroller
- Updated in-app browser
- Updated import of bookmarks from external sources
- Bug fixes
### Versions 0.2.7–0.3.1 - October 23, 2021
- Added notes and tags
- Updated import and export functionalities
### Versions 0.1.6–0.2.6 - October 2, 2021
- Initial release
### Versions 0.1.4–0.1.5 - September 27, 2021
- Initial beta release
