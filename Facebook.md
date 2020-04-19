_**This feature is fiddly to use.**_

This feature compares the members of a private Facebook group with the data in SCM.
It reports on members of the Facebook group that are not club members, or associated with club members (e.g., parent).

# File interface
There is a file based interface, in which you download the Facebook page to a file.
The file is then processed.  To use this mode use need to use a web browser.
## Google Chrome
1. Open chrome, and navigate to the Facebook group members page
2. Scroll down and keep scrolling to you can see all members.
3. Right click a select “inspect element”
4. Select the `body` element of the HTML and right click to `copy / copy element`.
5. Open a file an paste the text in.   It will look a mess, but thats OK!
6. Save to a file in the SCM config directory.
7. Add the filename to `config.yaml` in the Facebook section

_**NB.  Using save page as html DOES NOT work, as it omits the scrolled data.**_

# Usage
## Windows GUI
Select the `Analyse Facebook` option for the `Reports` menu.
## Command Line
```
scm --facebook
```

## Other browsers
May be easier, not sure!
## Facebook API
This capability used to be simple, but the Facebook API withdrew the feature in light of the Cambridge Analytica Scandal.  Thanks!
# Any ideas...
Any suggestions on how to make this easier most welcome.
(I don't want to go down the `selenium` route if I can avoid it!)


