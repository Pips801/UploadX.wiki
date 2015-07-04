# Installing and configuring UploadX.


## Pre-requisite 
You should probably install ShareX first. [Get it here.](https://getsharex.com/)

## Configuration
* Open ShareX.

![](https://i.imgur.com/jCz32Ll.png)


* On the left menu, `Destinations` -> `Destination Settings...`

![](https://i.imgur.com/xgNrWzy.png)


* Scroll to the bottom and click `Custom uploaders`

![](https://i.imgur.com/eF0fJTH.png)


* Name your new custom uploader.

![](https://i.imgur.com/F1tlAlZ.png)


* Make sure your `Request type` is set to `POST`
* Set your `Request URL` to the location of the script. Do NOT forget to put `index.php`.
* Set `File from name` to `file`.

![](https://i.imgur.com/ZiaVcOG.png)


* Go to `Arguments`.
* Add the argument `name` as `key`
* Set the `value` to the key you received.
* Click `add`

![](https://i.imgur.com/d1tlfIW.png)


* Set `Response type` to `Redirection URL`.

![](https://i.imgur.com/agfvEoY.png)


* To test, go to the left, click the drop down and select your uploader.

Click `test`.

![](https://i.imgur.com/ZSDC1lI.png)


* If it worked, it should look like this.

![](https://i.imgur.com/eKSmXs0.png)


* This is what the whole page should look like

![](https://i.imgur.com/vgYeL6E.png)


Finally, go back to the main menu.

* On the right, click `Destinations`, then `Image uploader`. 
* Set this to `Custom image uploader`.
* Do this for all three, `Image uploader, text uploader, and File Uploader.`

![](https://i.imgur.com/9gAn9L7.png)


## You're done!

For more advanced users, copy this, and edit it.
<pre><code>
{
  "Name": "Your UploadX",
  "RequestType": "POST",
  "RequestURL": "http://yoursite.ext/pathtoscript/index.php",
  "FileFormName": "file",
  "Arguments": {
    "key": "<your key>"
  },
  "ResponseType": "RedirectionURL",
  "RegexList": [],
  "URL": "",
  "ThumbnailURL": "",
  "DeletionURL": ""
}
</code></pre>

then paste it in. 

![](https://i.imgur.com/wo4q5Q4.png)