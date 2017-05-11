# Get approval from the WRF Developer's committee

The WRF Developer's committee typically meets weekly on Friday mornings at 10AM Mountain Time. If you have proposed a change, be prepared to introduce this change to the committee at that time, either in person or by phone/google hangout. Details for attending the meeting remotely will be sent out in a weekly agenda email to the wrf-developers@ucar.edu mailing list. If you are not on this list, you should sign up at this page: http://mailman.ucar.edu/mailman/listinfo/wrf-developers

# After approval, go to the pull request page

The pull request page can be reached from https://github.com/wrf-model/WRF/pulls; click on your pull request and scroll to the bottom. 

![Screenshot of pull request page](http://www2.mmm.ucar.edu/wrf/users/wrfda/images/github/merging_pull_request/pr1.png)

Click the button labeled "Squash and Merge", but **DO NOT CLICK "CONFIRM"**

![Screenshot of bottom of pull request page](http://www2.mmm.ucar.edu/wrf/users/wrfda/images/github/merging_pull_request/pr2.png)


You should now see two text boxes, one small (which should already have some text in it) and one large, with a "Confirm squash and merge" button at the end. Again, DO NOT CLICK THIS BUTTON YET

![Screenshot after clicking "Squash and Merge"](http://www2.mmm.ucar.edu/wrf/users/wrfda/images/github/merging_pull_request/squash+merge1.png)

First, copy the title of your pull request, and paste it in the first text box. This will be the "title" of your commit to the master, which will show up in the `git log` as the first line in the log message

![Screenshot of copying pull request title](http://www2.mmm.ucar.edu/wrf/users/wrfda/images/github/merging_pull_request/copy1.png)

Second, copy the "text" of your pull request, which should have been created from the template found in WRF/tools/commit_form.txt. Paste all of that into the second text box.

![Screenshot of copying pull request text](http://www2.mmm.ucar.edu/wrf/users/wrfda/images/github/merging_pull_request/copy2.png)

Unfortunately the second text box is inconveniently small for reviewing your text to make sure it was copied correctly. You can expand it by dragging from the bottom right.

![Screenshot after pasting PR text](http://www2.mmm.ucar.edu/wrf/users/wrfda/images/github/merging_pull_request/squash+merge2.png)
![Screenshot after expanding text box](http://www2.mmm.ucar.edu/wrf/users/wrfda/images/github/merging_pull_request/squash+merge3.png)

Finally, once you are sure everything has been copied correctly, hit "Confirm squash and merge". The page should then update with a success message (a purple icon) saying your commit was merged.

![Screenshot after hitting "Confirm squash and merge"](http://www2.mmm.ucar.edu/wrf/users/wrfda/images/github/merging_pull_request/merged.png)
