# How Notion Backlinks Creator works

Let's assume you have a collection of 2 pages: PageA and PageB. 


PageA has link to PageB, but PageB is unaware of PageA.


When you run Notion Backlinks Creator for this collection, it will automatically:
- determine that PageA have link to PageB (or any other pages pair)
- find if there is no backlink from PageB to PageA (or any other missing backlinks, even if you delete them)
- add backlink from PageB to PageA in the #Backlinks section (will create it if not exist)



