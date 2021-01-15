## Who this page is for

If you are a developer and contribute code to the WRF repository, this wiki page is for you.

## Purpose of this page

There are a few branches that the WRF team keeps under tight control: `master`, `develop`, and anything that starts with the string `release-v`. Any changes to those repositories require use of a github pull request (PR). When a PR is submitted, a background process conducts a suite of fixed tests on the proposed source code, with the purpose being to try to catch any unintended side effects that may be caused by the suggested code modification. Part of the process of the testing involves sending the individual (who has proposed the code change) an email detailing the results of the  regression testing. If you are not automatically receiving emails regarding testing, this page describes the github settings that are required to enable receipt of the testing notifications.

## Step 1: Get to the right account

Go to your personal github account for the WRF model. Do not attempt this from the `wrf-model` github organization. In this case, note that I am using the `davegill` github account.

![account](https://www2.mmm.ucar.edu/people/gill/files/wiki/01_account.png)

## Step 2: Make your email setting public

There are two places on github that deal with settings. In the upper right hand corner is either a small circular picture that you have chosen, or alternatively there is a 5x5 pixel identicon. Click that button. 

![icon](https://www2.mmm.ucar.edu/people/gill/files/wiki/02_icon.png)

From the list, select `Settings`. 

![](https://www2.mmm.ucar.edu/people/gill/files/wiki/02b_settings.png)

On the left hand side of this `Public Profile` page is a table of options for your `Personal settings`. Select `Emails`.

![personal](https://www2.mmm.ucar.edu/people/gill/files/wiki/03_personal.png)

Scroll down until you see `Keep my email addresses private`, and make sure that this is not checked.

![private](https://www2.mmm.ucar.edu/people/gill/files/wiki/04_private.png)

Next on this page, select `Receive all emails, except for those I unsubscribe from`.

![receive](https://www2.mmm.ucar.edu/people/gill/files/wiki/05_receive.png)

Finally, click `Save email preferences` at the bottom of this page.




