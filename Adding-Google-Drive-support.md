Installation
===

Google Drive is not enabled by default. To make it work, you'll need to create a Google Api key.

* Go to https://code.google.com/apis/console/
* Create a new project, fill in the form
* In _Services_, enable _Drive API_

Now, you need to edit Google Drive settings in the webos. Edit the file [`/usr/etc/google-api/api-access.json`](https://github.com/symbiose/symbiose/blob/master/usr/etc/google-api/api-access.json) and replace `clientId` and `apiKey` by yours (this information is displayed in _API Access_ on Google's website).

Then, you're set ! ;-)