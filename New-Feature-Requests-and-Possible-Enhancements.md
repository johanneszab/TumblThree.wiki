## Ideas to include/enhance the application ##

* Parse Options from the commandline and add non-UI mode.

* ~~Use the posts creation time as file creation time.~~

* Maybe add 500px, instagram, flickr, pinterest or other tumblr similar pages?

* ~Download only original content from a Tumblr blog, no reblogs.~~

* Redesign the UI layout and the controls.

* Re-download of a blog.

* File rename function. Multiple possible implementation variants:
  * Freely defined pattern based on user input.
  * After posts name.
  * Add a leading number indicating the blogs post order.

* Implement a filesystem watcher that reads .txt files from a user-definable folder with new instructions. E.g. download blog X with tags Y now.

* Theme support.

* Move the blog index (i.e. .tumblr) files to a separate, user definable folder?

* Linux (G)UI

## Code Enhancements ##

* ~~Create a top to bottom async/await implementation. At some points there are still I/O bound methods wrapped in Task.Run() which starts a additional thread on the threadpool which is most likely unnecessary. I've started a [new async branch](https://github.com/johanneszab/TumblThree/tree/async) where I've added an AsyncDelegateCommand so that everything except the url grabber and downloader thread should be converted to async/await I guess.~~
* Use more events for database/UI updates instead of methods.
* We could combine all the WebRequest code including a resumable FileDownload method etc in one class and add nice events which update the UI and provide the current downloadspeed in kb/s or update other statistics.
* Redesign and clean up the database structures.
* Repository pattern.
* Unit tests, probably to late :/ and probably my task.
* Documentation (probably my task).
* ~~Make writes async. Right now every open file uses a thread from the threadpool~~
* ~~In the Downloader.cs class, clear the statisticsBag after stats have been processed to free memory for downloads of large blogs. The grabber should be way faster than the downloader.~~
* In the AbstractDownloader.cs class, remove a Task from the trackedTasks list after a file download was successfully completed to free memory for downloads of large blogs.
* Use composition instead of inheritance for the Crawler classes as it's already messy?
* Use HttpClient instead of HttpWebRequests for downloading.
* More general code refactoring ..
* ..

## How to add new website crawler ##

It should be quite straight forward now to add new sites like 500px, instagram, or twitter.
The downloader and most of the UI should be able to take different websites.

You can check [this commit](https://github.com/johanneszab/TumblThree/commit/efc9d903f49864ef1424b5496fabce0f0780a68d) for my addition of the  Tumblr tag search downloader for the most recent example. Older examples include the [Tumblr liked-by downloader](https://github.com/johanneszab/TumblThree/commit/d11375407f462e32ac3ccacb03e7b0861bbaaa39), the [Tumblr downloader for private blogs](https://github.com/johanneszab/TumblThree/commit/8ed1e11efc7c110931b29147460acfe814d4dc84) and the [Tumblr search downloader](https://github.com/johanneszab/TumblThree/commit/cd6383749d28151c49cb3b59f16434f76bf84bfb). 

In essence, you have to do:

* Implement the [ICrawler interface](https://github.com/johanneszab/TumblThree/blob/master/src/TumblThree/TumblThree.Applications/Crawler/ICrawler.cs) and override the Crawl method to start the crawler and a DownloadBlogAsync task from the IDownloader interface. [See here](https://github.com/johanneszab/TumblThree/blob/master/src/TumblThree/TumblThree.Applications/Crawler/TumblrTagSearchCrawler.cs#L31) for an example implementation in the TumblrTagSearchCrawler.
* The [url validator](https://github.com/johanneszab/TumblThree/blob/master/src/TumblThree/TumblThree.Domain/Models/Validator.cs) needs adjustments to detect proper urls.
* Add your [BlogType](https://github.com/johanneszab/TumblThree/blob/master/src/TumblThree/TumblThree.Domain/Models/BlogTypes.cs).
* Add your Crawler to the [CrawlerFactory](https://github.com/johanneszab/TumblThree/blob/master/src/TumblThree/TumblThree.Applications/Crawler/CrawlerFactory.cs).
* Add your BlogType to the [BlogFactory](https://github.com/johanneszab/TumblThree/blob/master/src/TumblThree/TumblThree.Domain/Models/BlogFactory.cs).
* Update the [CanAdd() method](https://github.com/johanneszab/TumblThree/blob/master/src/TumblThree/TumblThree.Applications/Controllers/ManagerController.cs#L258) in the ManagerController.cs.
* You might want to add a new DetailsView.cs if you want different checkboxes or statistics.