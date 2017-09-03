Create a collection:

![collection](https://github.com/yangxikun/monitor-man/raw/master/public/images/collection.png)

Click `Collection` on the navigate bar, will go to collection create page.

There you can upload collection, data file, environment exported from postman, and set an interval, and maybe associated with a handler for failure.

Many of input options is relate to [newman.run options](https://github.com/postmanlabs/newman#newmanrunoptions-object--callback-function--run-eventemitter)

Additional options:
* tag: you can tagging your collection, use comma to separate multi tag
* reserved date: monitor-man will keep collection running result for a time
* handler: custom handling failures
* handler params: json string will be passed to handler