# Bookmark rules

[Documentation home](../README.md) · [User guide library](../GUIDES.md) · [Function index](../FEATURES.md)

Bookmark rules file a new bookmark into a collection and add tags when you save it. This walkthrough uses a domain rule named **Portfolio reading**: `web.dev` pages go into **Build a portfolio site**. The rule runs on bookmarks you save on that device, after the title and description are available. Bookmarks you already have stay as they are. No AI call is made. You can save up to 20 rules.

## Create a rule

1. Open **Bookmarks**, then the toolbar menu, then **Organize**, then **Bookmark rules**.
2. Tap **New rule**.
3. Enter the name **Portfolio reading**.
4. Turn on **Enable rule**. A new rule stays off until you do, so it will not run if you leave the switch off.
5. Under **When**, leave **Match type** as **Domain matches (including subdomains)**. Enter `web.dev` in **Text to match**.
6. Under **Then**, choose **Build a portfolio site** in **Add to collection**. This example does not add a tag. A rule can add tags as well, or tags alone.
7. Under **Test rule**, enter `https://web.dev/learn/css/` as the example URL and **Learn CSS** as the example title. Tap **Test rule**. A match tells you the example matches, and that saving the rule leaves existing bookmarks unchanged.
8. Tap **Save**.

<img src="../assets/guides/bookmark-rules/new-rule.png" alt="New rule sheet with Enable rule on, domain web.dev, collection Build a portfolio site, and a matching test for Learn CSS" width="300"/>

*The test matches. Saving still leaves bookmarks you already have unchanged.* [View full-size image](../assets/guides/bookmark-rules/new-rule.png).

The list should show **Portfolio reading**, switched on, with **Domain: web.dev** and a **Build a portfolio site** chip.

<img src="../assets/guides/bookmark-rules/rule-saved.png" alt="Bookmark rules list with Portfolio reading enabled for the web.dev domain and the Build a portfolio site collection" width="300"/>

*The saved rule is on, so the next matching bookmark can be filed.* [View full-size image](../assets/guides/bookmark-rules/rule-saved.png).

A domain matches that site and its subdomains, so `web.dev` also matches `www.web.dev`. Enter a domain such as `example.com`, not a full page address.

To match words instead of a site, set **Match type** to **Title, description or URL contains** and enter the phrase. Capitalization does not matter. When metadata download is on, the rule waits until the title and description have been fetched, so the phrase can match the page title.

A rule needs a collection, at least one tag, or both. It adds them on top of collections and tags the bookmark already has.

## Save a bookmark the rule can file

On **New bookmark**, enter `https://web.dev/learn/html/`. Leave **Collection** as **- None**. Tap **Create**.

<img src="../assets/guides/bookmark-rules/new-bookmark.png" alt="New bookmark sheet with the Learn HTML URL and Collection set to None" width="300"/>

*No collection is selected here. The rule supplies Build a portfolio site after you create the bookmark.* [View full-size image](../assets/guides/bookmark-rules/new-bookmark.png).

Open **Bookmarks**. **Learn HTML** should show the **Build a portfolio site** chip. The rule runs once for that bookmark. Every enabled rule that matches is applied.

<img src="../assets/guides/bookmark-rules/assigned.png" alt="Bookmarks list with Learn HTML, saved moments ago, showing the Build a portfolio site chip" width="300"/>

*The new bookmark is in the collection the rule chose.* [View full-size image](../assets/guides/bookmark-rules/assigned.png).

Edits, imports, sync, and restored bookmarks stay as they are. Saving or editing the rule does not reorganize the library you already have.

## Turn a rule off, change it, or read History

The switch on the list turns that rule off and keeps its definition. Open the rule to change the match or the collection and tags, then tap **Save**. **Delete** asks you to confirm before the rule is removed.

Open the toolbar menu and choose **Rule history** to see what ran. History names the rule, the bookmark, and what was added. When the bookmark was already in that collection and already had those tags, History says it was already organized. When the collection is hidden, locked, archived, a Smart Collection, or no longer there, the run fails and History says the collection was not available. **Clear history** removes that record from this device. The rules, bookmarks, collections, and tags stay.

## Bookmark rules and Smart Collections

A bookmark rule puts a newly saved bookmark into a regular collection and can add tags. A [Smart Collection](SMART.md) is a saved query: matching bookmarks appear in that list, and the collection has no manual members.

**Related:** [Bookmarks and collections](BOOKMARKS.md) · [Organize with collections and tags](ORGANIZE.md) · [Smart Collections](SMART.md)
