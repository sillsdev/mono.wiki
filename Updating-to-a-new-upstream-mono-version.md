(See [[Providing Patches to Mono]] for a general explanation of our custom mono. This document assumes the setup described on that page)

This document explains the workflow when updating to a new upstream mono version. We don't want to create a new branch for our custom mono, so we have to merge the upstream branch into our `develop` branch, replacing it completely. Afterwards we have to re-apply the patches that are not included in the upstream branch yet.

1. Fetch upstream and origin repos

        git fetch upstream
        git fetch origin

2. Create a new branch based on the desired upstream version version. This should be the release tag.

        git checkout -b feature/mono-3.4 mono-3.4.0

3. Merge with `develop`, ignoring all commits from `develop`.

        git merge -s ours develop

More to be done here...

https://docs.google.com/a/sil.org/spreadsheet/ccc?key=0At1DviyNgumNdFU4RGEzUTM4QnQ1N0RPQ3o4cUI1S3c&usp=sharing