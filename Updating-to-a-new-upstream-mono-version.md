(See [[Providing Patches to Mono]] for a general explanation of our custom mono. This document assumes the setup described on that page)

This document explains the workflow when updating to a new upstream mono version. We don't want to create a new branch for our custom mono, so we have to merge the upstream branch into our `develop` branch, replacing it completely. Afterwards we have to re-apply the patches that are not included in the upstream branch yet.

1. Preparation: make sure that all commits in `develop` are listed in the [_Mono Patches_ spreadsheet](https://docs.google.com/a/sil.org/spreadsheet/ccc?key=0At1DviyNgumNdFU4RGEzUTM4QnQ1N0RPQ3o4cUI1S3c&usp=sharing). Add all missing commits together with pull request number and Xamarin/Novell bug number. Go through the ones listed as having open pull requests and compare with the [list of open pull requests](https://github.com/mono/mono/pulls). Update where necessary (filling in Merged into/Merge date columns and changing background color).

2. Fetch upstream and origin repos

        git fetch upstream
        git fetch origin

3. Create a new branch based on the desired upstream version version. This should be the release tag.

        git checkout -b feature/mono-3.4 mono-3.4.0

4. Merge with `develop`, ignoring all commits from `develop`.

        git merge -s ours develop

5. In the Google Spreadsheet copy the sheet for the previous version into a new sheet, e.g. Mono 3.4.

6. Work through all rows in that spreadsheet (you did the update in step #1, right!?). For the commits that got merged (i.e. the white rows) check that they are included in the new version, otherwise cherry-pick them. Cherry-pick all commits where the pull request is still open (i.e. yellow or orange rows). Order the commits so that all white ones are at the top, followed by the yellow ones and finally the orange ones.

7. Build mono and verify that it works

8. Update the commit sha1's in the new sheet

        git log --format="'%h" 90b2fcd..HEAD | tac - > /tmp/commits

   (replacing `90b2fcd` with the commit sha1 of the merge commit) then open `/tmp/commits` in an editor and copy the contents to the clipboard, then paste it in the first column of the spreadsheet.

## Getting commits into the spreadsheet

To get the commit sha's and commit subjects into the spreadsheet one can do the following steps:

    git log --format="%h,%s" -10 develop | tac -

(instead of `-10 develop` provide the desired range, e.g. develop..feature/mono-3.4)

Then copy the output to the clipboard and paste into LibreOffice Calc. This offers to import the text and allows separation by comma (or fixed width if you use the standard oneline log output).

From LibreOffice you can copy/paste into the Google Spreadsheet.

More to be done here...

https://docs.google.com/a/sil.org/spreadsheet/ccc?key=0At1DviyNgumNdFU4RGEzUTM4QnQ1N0RPQ3o4cUI1S3c&usp=sharing