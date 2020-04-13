This feature is experimental.  Improvements are planned.

This feature compares the members of a private Facebook group with the data in SCM.
It reports on members of the Facebook group that are not club members, or associated with club members (e.g., parent).
See [facebook](Facebook) for details of the configuration requirements.

# File interface
There is a file based interface, in which you download the Facebook page to a file.
The file is then processed.  To use this mode use need to use a web browser.
## Google Chrome
1. Open chrome, and navigate to the group members page
2. Scroll down and keep scrolling to you can see all members.
3. Right click a select “inspect element”
4. Select the HTML and right click to copy.
5. Save to a file.
6. Add the filename to `config.yaml` in the Facebook section
7. Run `SCM —-facebook`
NB.  Using save page as html DOES NOT work, as it omits the scrolled data.
## Other browsers
May be easier, not sure!
# Screen Scrape
Coming soon(ish).
# API
This capability used to be simple, but the Facebook API withdrew the feature in light of the Cambridge Analytica Scandal.  Thanks!


