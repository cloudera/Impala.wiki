## What is Gerrit?

The Impala project uses [[Gerrit|https://code.google.com/p/gerrit/]] for all our code reviews. Gerrit is a [[git|http://en.wikipedia.org/wiki/Git_%28software%29]]-based code review tool. The Impala project Gerrit server is [[here|http://gerrit.cloudera.org:8080]]. 

## Logging in

To authenticate with Impala's Gerrit server, you'll need a [[Github|http://www.github.com]] account. Once you have one, logging in to Gerrit is as easy as clicking 'Github Sign-in' in the top-right corner. 

You will need to authorize Gerrit to access some details of your Github account, and then you should be brought back to the Gerrit homepage. Unfortunately, there's a bug in the Gerrit OAuth plugin that will send you to a page that gives a 404 error. You'll need to manually go back to [[http://gerrit.cloudera.org:8080]], and at that point you should be signed in as 'Anonymous Coward (X)'.

## Add your public SSH key

Once you are logged in, click your user name in the top-right corner, and go to 'Settings'. Under 'SSH Public Keys' you'll need to paste in your public key:

    cat ~/.ssh/id_\{r or d\}sa.pub

While you're in the settings page, please make sure to update your profile with your name, and your e-mail address!

## Configuring Gerrit as a Git remote

Gerrit works by keeping a Git repository for all the projects it maintains, including Impala. In actual fact, this repository is in some sense the 'source of truth' for the Impala project, as all other repositories, including Impala's Github repository, are mirrors replicated from Gerrit. 

Submitting a patch to Gerrit is therefore exactly the same as 'pushing' a sequence of commits to a remote Git repository:

    git push gerrit HEAD:refs/for/cdh5-trunk

To set up Gerrit as a git remote for your Impala repository, do the following:

    cd ${IMPALA_HOME}
    git remote add gerrit ssh://<your-github-username>@gerrit.cloudera.org:29418/Impala

## Submitting a patch

### Install the Gerrit pre-commit hook

Gerrit keeps track of different patches by generating a unique `Change-Id` that is constant over all iterations of a patch (obviously the Git hash won't do, since that changes every time the patch changes). That `Change-Id` is appended to every commit message:

    IMPALA-1726: Move JNI / Thrift utilities to separate header

    To avoid pulling in jni.h in the codegen module (where it does not
    compile), this patch moves the methods that depend on both Thrift and
    JNI to a separate header where it can be included more precisely.

    Change-Id: I4d97f1816b24149d9163dce59f31b2afe2642b11

Gerrit provides a "pre-commit hook" that automates `Change-Id` generation. Installing it is very easy:

    cd ${IMPALA_HOME}
    curl -o .git/hooks/commit-msg http://gerrit.cloudera.org:8080/tools/hooks/commit-msg
    chmod u+x .git/hooks/commit-msg

After the hook is installed, every commit you make will get its own `Change-Id`. Without it, Gerrit will reject all patches.

### Submitting a patch

To submit a patch for review, you should push it to a Gerrit-specific 'branch' on the Gerrit remote. That branch has the form `refs/for/<branch-name>`. For the vast majority of patches the target branch will be `cdh5-trunk`, which is where all mainline development happens. During releases, Cloudera engineers may push commits to a specific release branch, however most new development will happen on trunk.

One thing to note is that Gerrit will submit **all** patches between the `HEAD` of the target branch and your current branch's `HEAD` for review. So:

    git push gerrit HEAD:refs/for/cdh5-trunk

... will push all commits between `gerrit/cdh5-trunk` and your `HEAD`. Please therefore make _certain_ that you are only pushing the commits you want reviewed: every separate commit translates to an e-mail in everyone's inbox!

## Git and Gerrit etiquette

### Contribution guidelines

Before you submit a patch, please make sure that you've read the [[contribution guidelines|https://github.com/cloudera/Impala/wiki/Contributing-to-Impala]]. 

### Squash your commits

As described above, Gerrit generates one review request per new commit. It's much easier to review everything related to a patch together in one single commit, so please make sure to squash all your related commits together before submitting. If you don't, your review requests will probably get forcibly removed.