### Application Usage: ###

* Usage
  * extract the .zip file and run the application by double clicking TumblThree.exe. The application now comes as a zip file as some parts of it are modular .dll files like internationalization support.
  * To use the application, simply copy the url of any tumblr.com blog you want to download the pictures from into the textbox at the bottom. Afterwards, click on 'Add Blog' on the right of it.
  * To start the crawl process, click on 'Crawl'. The application will regularly check for (new) blogs in the queue and start processing them, until you stop the application by pressing 'Stop'. So, you can either add blogs to the queue via 'Add to Queue' first and then click 'Crawl', or you start the crawl process first and add blogs to the queue afterwards.
  * A green bar left to the blog in the queue indicates a actively crawled blog.
  * You can set up more than one parallel download in the 'Settings'. Also, it is possible to change the download location and the sizes of the pictures to download there.

* Tags

  * You can also download only tagged images by adding tags in a comma separated list in the tag column of the blog list in the top. For example: great big car,bears would search for images that are tagged for either a great big car or bears or both.

* Speed

  * If the download stalls after a period of time and just finishes incompletely, you might have to lower the Number of parallel image downloads for all blogs in the settings panel. Most likely the application has opened too many connections to the tumblr network which were timed out and got closed by the servers. The application waits for 30 second per opened connection until it continues and skips the download. Try to recrawl with lower values. The applications restarts where it left off.
  * Otherwise, if the download speeds are not satisfied, you may increase the value.

* Key Mappings

  * Currently mapped keys are: 
    * space -- start crawl
    * ctrl-space -- pause crawl
    * shift-space -- stop crawl
    * del -- remove blog from queuelist
    * shift-del -- remove blog from blogmanager.

* Saved Settings

  * Application settings are stored in _C:\Users\"Username"\AppData\Local\TumblThree_. For each blog there is also an index file in the download location (default: in the Blogs\ folder relative to the executable) named after the _blogname_.tumblr. Here are blog relative information stored.