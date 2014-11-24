## Is GIT installed on the JLab QCD Interactive Nodes?

A1: Yes. It is in /usr/bin/git on both qcd12kmi and qcdgpu. Be aware that other versions may exist.

## How Do I clone the master version of the repository?

A2: Typically you can clone software module module with the command:

> git clone --recursive git@github.com:JeffersonLab/chroma.git

This should create a working directory called project in your current directory. This project directory contains a fully fledged clone of the directory on the github.com server, with all the history etc. 

## How do I check out the devel branch of chroma?

A3: You should clone the repository as normal:

> git clone --recursive git@github.com:JeffersonLab/chroma.git
> cd chroma

The development branch is called _remotes/origin/devel_

To switch to this branch, the best way is to create a local branch
_tracks_ this development branch. You can do this with the command:

> git checkout --track -b devel remotes/origin/devel 

Git will create a local branch called _devel_ which 
	     trakcs the remote branch _remotes/origin/devel_. It 
	     will also switch you over to that branch. You can check this
	     by typing<

> git branch

And _git_ should respond with:

>* devel
> master

to indicate you are now on the _devel_ branch.

In this sense, _tracking_ means that when you do 

> git pull

git should automatically try to pull its updates from the _devel_ branch. The same should be true for _git push_

# Q4: I am working with person X. S/He's made changes in his repository. I can access his/her repository. How do I get his/her changes?

A: The best way to do this is probably to create a branch
in your own code, pull the changes into that branch, and perform a merge with your working branch. You can pull into your working branch directly, but then it may be slightly trickier to unwind changes.

## A4-1: Clone the repository of person X

If you don't yet have a working directory. You can clone the repo of person X

Let us assume for the sake of argument that person X is user _bjoo_
who has a chroma repository in
	    _/home/bjoo/Devel/QCD/jlab-standard-chroma-build/chroma/chroma_
in his home directory on _qcd7ni01_ and that this directory is _readable_ by members of the _lattice_ group.</p>

Let us also assume that user Y is called _fred_ and that he is also a
member of the group _lattice_ on qcd7ni01. Then on _qcd7ni01_ (or
_qcd7ni02_) user fred can access the directory. In particular he can
_clone_ from there using

>		git clone file:///home/bjoo/Devel/QCD/jlab-standard-chroma-build/chroma/chroma_

locally.

Cloning remotely (eg to a laptop) on the same network may need access via SSH. Passwords may or may not be needed depending on whether person Y is using an agent with a suitable key:</p>

> git clone ssh://qcd7ni01/home/bjoo/Devel/QCD/jlab-standard-chroma-build/chroma/chroma

For offsite access one may need to set up a SSH tunnel and clone through that

# A4-2: Using remotes and git pull

If user Person Y (fred) already has a working directory on his machine, and just wants to pull in changes from Person X (bjoo). That can be done in the following steps:
  <ul>
    <li>Create a 'remote' (remote repository) to pull from</li>
    <li>Pull from the remote, possibly into a new branch for safety</li>
    <li>Merge this new branch with the current working branch</li>
</ul>

Let us take things in turn:

  A 'remote' in git, is basically an alias for a(n) URL to a repository.
One can add one of these to an existing repository by using the command

>  _git remote add remote_name remote_url_

Typically the source of the first clone is kept as _origin_. 
So, for example, to add the repo of person X (bjoo) from the previous example
as a remote in his/her own repo, person Y can do

> git remote add bjoo-ssh ssh://qcd7ni01/home/bjoo/Devel/QCD/jlab-standard-chroma-build/chroma/chroma

One can see it the addition was successful, by typing _git remote_

> bjoo@bertie:~/chroma$ git remote
> bjoo-ssh
> origin

one can observe that there is now a remote called _bjoo-ssh_ there. One can get more details by adding the _-v_ flag to the _git remote_ command.

> bjoo@bertie:~/chroma$ git remote -v
> bjoo-ssh	ssh://qcd7ni01/home/bjoo/Devel/QCD/jlab-standard-chroma-build/chroma/chroma (fetch)
> bjoo-ssh	ssh://qcd7ni01/home/bjoo/Devel/QCD/jlab-standard-chroma-build/chroma/chroma (push)
> origin	git://git.jlab.org/pub/lattice/usqcd/chroma.git (fetch)<br/>
> origin	git://git.jlab.org/pub/lattice/usqcd/chroma.git (push)<br/>

Now that we have a remote, we can pull or fetch updates from it. To avoid
making mistakes it may be a good idea to pull or fetch onto a different branch. We can create and switch to the new branch with:

> git branch fromBalint<br/>
> git checkout fromBalint<br/>

Now we can pull in the changes from the remote

> git pull bjoo-ssh

Now we can merge the changes into our own master branch. First we switch back to our master branch (or whichever branch we were working on):

> git checkout master 

(use the appropriate branchname instead of _master_ here if originally you were not working on the master branch). Now we perform the merge:</p>

> git merge fromBalint

This means: merge the branch _fromBalint_ onto my current branch. Assuming that the merge is successful, or that any conflicts are suitably resolved, one can delete the branch that the changes were pulled into. It no longer serves a purpose:

> git branch -d fromBalint

NB: One does not need to split off a new branch to pull changes into. One can pull it directly into one's current copy. A pull is a _git fetch_ followed by a _git merge_. One can execute these steps separately if one is unsure that the merge will go smoothly.

# Q5: How do I move things between my laptop and qcd7ni01?

A5: This question is essentially addressed in Q4, with person X being the remote repository on qcd7ni01 and person Y being the repository on the laptop</p>

# Q6: Can I have more than 1 remote?

A6: Yes. For example if you want to work in a group of say 3 people, each of the three can add remotes for each others repos to pull from. Alternatively a single repo can be set up to which all 3 have write access.

# Q7: How do I write to remote repositories?

A7  : To write to a repository you need to have SSH access to the machine, and local file access permissions to the repository area. If this situation is satisfied you should be able to move your changes to the remote repository using the command

> git push

However, <b>one should have a care:</b> pushing onto a repository which has a checked out working directory may not update that working directory (unless appropriate hooks are set up) and this can cause confusion. _It will look to the pusher that the push succeeded, but this will not be reflected on the state of files for the local user._ This situation can be circumvented in two ways:
<ul>
<li>If working with a collaborator: push to a new branch. Then the local user can merge those into his working branch</li>
<li>Push to a bare repository. Most server based repositories should be bare. The repositories on _git.jlab.org/pub/lattice/usqcd_ are bare repositories.
</ul>
<p>
Let us address these in turn:</p>
<h4>A7-1: Push to a new branch</h4>
<p> Assume I am working on my laptop and want to push onto _qcd7ni01_ where my repository is at _/home/bjoo/Devel/QCD/jlab-standard-chroma-build/chroma/chroma_. On my laptop I am in my _master_ branch and have committed my changes, and my local laptop repository is clean.</p>
<p>
If I have not yet, I should set up a remote to the _qcd7ni01_ repo:</p>
<blockquote>_
git remote add qcd7ni01 \<br/>
&nbsp;&nbsp;ssh://qcd7ni01/Devel/QCD/jlab/standard-chroma-build/chroma/chroma
_</blockquote>
<p>(NB: I assume I can reach qcd7ni01 via SSH. From offsite, I need to use a tunnel. Likewise, the path starts from my homedirectory because it is my account)</p>
<p>Once the remote is set up I can push to a new branch on it:
<blockquote>
_
git push qcd7ni01 master:upstream
_
</blockquote>
<p>
This will push my _master_ branch, to a branch called _upstream_ on the _qcd7ni01_ remote. I know there is no upstream branch there, so this should create one.<p>
<p>
Then on the _qcd7ni01_ machine I can get the changes by merging the 
_upstream_ branch with my master.</p>
<blockquote>
_
  qcd7ni01$ cd Devel/QCD/jlab-standard-chroma-build/chroma/chroma<br/>
  qcd7ni01$ git merge upstream<br/>
_
</blockquote>
<p>The complexity of the merge depends on how much my laptop diverged from 
the qcd7ni01 repo. It may be a simple case of a _fast forward_
merge - where I have just linearly continued on my laptop from the last 
commit on qcd7ni01, and there are no conflicts. This is the best situation</p>
<h4>A7-2: How about writing to git.jlab.org repos?</h4>
<p>
If one needs to write to _git.jlab.org_ we can set that up. email _bjoo AT jlab.org_</p>
<p> 
You probably would want to write to _git.jlab.org_ if you are a code maintainer, e.g.: Someone who wants to use _git_ to maintain a project that was hitherto in _CVS_...(Hint Hint!) or want to 
make changes that you want to publish to the big bad world.</p>
<p>
However, you should consider. Do you really want to write to _git.jlab.org_? Recall, that 
while CVS was a central repository and everyone needed to be able to write to it, _git_ is 
a distributed repository. Once you've cloned the repository, its like having your own. Think of
it like your own little CVS. If you are working with a group of 3-4 people, you can perhaps
share a file based or SSH based repo as in Q4, Q5 and Q6. If you want to publish some code
say once every 2 months, perhaps its easier to get someone else to do the push to git.jlab.org for you?
They can either pull from your own repository, merge and publish or you can send them 
a patch set generated by git. One of the reasons for using git was to reduce the number
of contributors that have to have accounts at the Jlab.</p>
<p>
All that having been said, if you need to make changes frequently and have them published worldwide,
on an ongoing basis, then write access is appropriate. In this case please contact Balint Joo
at _bjoo AT jlab.org_</p>

<a name="Q8">
<h3>Q8: What is a bare repository? What repository is not bare? Can I make a bare repository out of a not-bare repository?</h3></a>
<p>A-8: A bare repository is the part of your repository that lives in the _.git_ subdirectory of your not-bare repository. Or to put it another way, when you have a repository with a working directory, the repository is really just the _.git_ subdirectory, and the rest of the files are loosely speaking the result of a _git checkout_. Put yet another way, a bare repository is a repository without its working directory and files around it.</p>
<p>By convention, a bare repository ends in the file extension _.git_. Hence remote repositories, which are usually bare repositories end in the extension _.git_ for example
<blockquote>_
git://git.jlab.org/pub/lattice/usqcd/qdp++.git
_</blockquote>
For reasons of consistency it is generally not a good idea to push into the checked out branch of a not-bare repository. One would update its .git subdirectory,
but not necessarily the working files and this can lead to confusion. 
<p>
The remote repositories on the _git.jlab.org/pub/lattice/usqcd_ are all
bare repositories</p>
<p>
To extract a bare repository from a non-bare repository is straightforward. Assume I am in a working repository of chroma. I want to extract the bare repository. I come up out of the chroma directory:</p>
<blockquote>_
cd .. 
_</blockquote>
<p>so the working directory _chroma_ is now a subdirectory. I can then clone it with the _--bare_ option:</p>
<blockquote>_
git clone --bare chroma
_</blockquote>
<p>
This should create a directory called _chroma.git_ which can then be cloned, pushed to, pulled from etc as normal.</p>
<p>
If you'd like to share a project, especially one where you want others to push to it may be a good idea
to make a shared clone of it, and then re-clone that and work from there.</p>

<a name="Q9"> 
<h3>Q9: Help! I got the message: "remote end hung up unexpectedly" Now what?</h3></a>
<p>
A-9: Typically this error message is the result of trying to do something that is not 
permitted (e.g. pushing onto a repo via the _git://_ protocol, or not having
write access to a directory during a push with the _ssh://_ protocol.</p>
<p>Check the remote you are trying to push to. You can use the command:</p>
<blockquote>
_
git remote status -v
_
</blockquote>
<p>
If you do not give a remote to _git push_ it will try to push to
either _origin_ or, if you are on a tracking branch, it will try to push
to whichever remote that branch is tracking.</p>
<p>
Currently the _git protocol_ (URLs starting with _git://_) can 
only be used for reading, not writing. If you have cloned, using the _git protocol_
you need to add a remote via the _SSH protocol_ (URLs starting with _ssh://_).
</p>
<p>If you are trying to push via the _SSH protocol_ and seem to get halfway through
a write and then get an error of the sort:</p>
<blockquote>_
Delta compression using up to 8 threads.<br/>
Compressing objects: 100% (3/3), done.<br/>
Writing objects: 100% (3/3), 291 bytes, done.<br/>
Total 3 (delta 2), reused 0 (delta 0)<br/>
error: insufficient permission for adding an object to repository database ./objects<br/>
<br/>
fatal: failed to write object<br/>
error: unpack failed: unpack-objects abnormal exit<br/>
To ssh://git.jlab.org/pub/lattice/usqcd/qdp++.git<br/>
 ! [remote rejected] master -> master (n/a (unpacker error))<br/>
error: failed to push some refs to 'ssh://git.jlab.org/pub/lattice/usqcd/qdp++.git' <br/>
_
</blockquote>
this means that you have access to the remote, but some local file
(eg: group write) permission is messed up. This should be rare. If
this happens when pushing onto _git.jlab.org_ and you have
already set up access, and things ought to otherwise be working,
please contact _bjoo AT jlab.org_
</p>

<a name="Q10">
<h3>Q10: Help! My merge failed. What do I do now?</h3></a>
<p>A 10: A merge may fail due to conflicts. These need to be resolved</p>
<p>You will be able to find conflicts in files surrounded by chevrons ( &lt;&lt&lt;&lt;&lt;
and &gt;&gt;&gt;&gt;&gt; symbols) like in CVS, SVN etc. Simply keep the correct
branch of code. Once you've done editing the files you'll need to do a </p>
<blockquote>_
git add
_</blockquote>
<p>
on the modified files, and once all the merges are done, you will need
to do a </p> 
<blockquote>
_
git commit
_
</blockquote>
<p>or alternatively you may be able to get away with one big</p>
<blockquote>_
git commit -a 
_</blockquote>
<p>
The files which do not conflict get added into the _GIT Staging
Area_, but won't be committed (until your final commit). If you
get confused and want to go back to the state prior to starting the
merge you should be able to do that with the command</p>
<blockquote>_
git reset --hard
_</blockquote>
<p>which should blow away the staging area and all the conflicting files. At this
point you can try again...</p>

<a name="Q11">
<h3>Q11: What are submodules? Why Submodules?</h3></a>
<p>A11: Submodules are evil things. In this case, they are basically other git projects
that need to be pasted into the source code of the current project, for the current project
to compile.</p>
<p>In one sense they arise naturally due to the modular nature of scidac software. Each software
'product' is an independent module. To assemble a concrete version, you need to pull these
together. In our work we tend to put these sub-modules into the _other_libs/_ subdirectory
of a module.</p>
<p>CVS supported this submodule like behaviour by allowing 'module alieases'. By pasting in the
source code of another module into the source of the current module it made it easy to bundle packages
so the user would only have to do one checkout and one build. The alternative would have been to
individually checkout and build and install all the submodules (QDP++ has 4, one of which is recursive)
chroma has also got 4 or so.) We considered this second option more tedious than the module aliasing.</p>
<p>Module aliasing lead to other problems tho. When people broke a submodule, it would break
the build of the parent module too. SVN and git both avoid this by recording the version of the
submodule (SVN remote) and linking it to the version of the superproject in some way.</p>

<p>A purist may say that we should probably not have any submodules
(currently a _source code issue_) but flatten everything out
and install the other little modules up front and just link against
them thus making this _a build system issue_. Until we settle on a build
system that makes this easy and comfortable for both the developers and the users alike
we probably will stick with the existing setup. </p>


<a name="Q12">
<h3>Q12: I need to change one of the submodules. How do I do that?</h3></a>
<p>A12: Submodules managed by git are so called 'headless' repos. No one version
is checked out. It is not really expected that you should change them.
If you need to change a submodule, first of all you have to change them from headless
repo to a checked out repo. You can do this with the command (in the submodule directory):
</p>
<blockquote>
_
git checkout master
_
</blockquote>
<p>
which will check out the _master_ branch of the submodule. You can make
edits, commmits and pushes in the submodule directory now. When finished, do a
_git push_ to publish the changes.</p>
<p>
However, this is not enough, because while we have now changed the submodule, its
parent project still has the previous submodule version wired into it. Unlike CVS, 
(and much like an SVN remote) a parent keeps track of the concrete version of
its submodule. To pick up the changes in the parent, we have to go to the parent 
project and do a _git add_ and a _git commit_ on the _subdirectory
of the submodule_</p>

<h4>Example: Changing the _cpp_wilson_dslash_ submodule in chroma</h4>
<p>
We start off in the top _chroma_ directory. We go to the submodule:</p>
<blockquote>_
cd other_libs/cpp_wilson_dslash_
</blockquote>
<p>
At this point _cpp_wilson_dslash_ is headless. It is at the last version
which we recorded in the superproject. Let us get the _master_ branch, pull
down any updates, work, commit and push etc:</p>
<blockquote>_
git checkout master<br/>
git pull<br/>
_</blockquote>
<p>where the second line consulted the canonical _origin_ repo for 
any updates before our own edits. We now edit the file and finish with a
commit and a push</p>
<blockquote>_
git commit -a -m "Updated submodule"<br/>
git push
_</blockquote>
<p>
We can now go back up to the superproject (chroma) dir:</p>
<blockquote>_
cd ../..  
_</blockquote>
<p>We can see that our submodules are now out of sync by looking at
the output of _git submodule status_:</p>
<blockquote>_
$ git submodule status<br/>
&nbsp;ee28205d665fefbdc36b38174b4c023870baa972 other_libs/cg-dwf (chroma3-30-4)<br/>
+048828c508d48bfeed8617c7fe0d803b784da0c4 other_libs/cpp_wilson_dslash (chroma3-36-1-2-g048828c)<br/>
&nbsp;3b87aa5c7ab0becb23807b3beb67a7f94bd2edcf other_libs/qdp-lapack (chroma3-36-1-4-g3b87aa5)<br/>
&nbsp;bbebb315b3a84c1b78da34ac208028bcd1813abf other_libs/sse_wilson_dslash (chroma3-36-1-1-gbbebb31)<br/>
_</blockquote>
<p>
observe the "+" sign in front of the second line corresponding to _cpp_wilson_dslash_. It means
that the source in the submodule subdirectory is ahead of what is recorded in the _chroma_ repo.
This should be because, we've made changes to the submodule (inlcuding pulling in updates) etc.</p>
<p>
To tell chroma to use the new updated version, we need to </p>
<blockquote>_
bjoo@bertie:~/chroma$ git add other_libs/cpp_wilson_dslash<br/>
bjoo@bertie:~/chroma$ git commit -m "Updated cpp_wilson_dslash"<br/>
_</blockquote>
<p>Now if we type _git submodule status_ we get:</p>
<blockquote>_
&nbsp;ee28205d665fefbdc36b38174b4c023870baa972 other_libs/cg-dwf (chroma3-30-4)<br/>
&nbsp;048828c508d48bfeed8617c7fe0d803b784da0c4 other_libs/cpp_wilson_dslash (chroma3-36-1-2-g048828c)<br/>
&nbsp;3b87aa5c7ab0becb23807b3beb67a7f94bd2edcf other_libs/qdp-lapack (chroma3-36-1-4-g3b87aa5)<br/>
&nbsp;bbebb315b3a84c1b78da34ac208028bcd1813abf other_libs/sse_wilson_dslash (chroma3-36-1-1-gbbebb31)<br/>
_</blockquote>
<p>and we see that the "+" sign is gone. At this point, if we are committers, we can do a _git push_
and push the changes up to the repo.</p>

<a name="Q13">
<h3>Q13: Where can I find out more about Git?</h3></a>
<p>
A13: Check out the <a href="http://git-scm.com">Git home page</a> and the references in their
<a href="http://git-scm.com/documentation">documentation, including their online books</a>
like <a href="http://progit.org/">ProGit</a></p>

<a name="Q14">
<h3>Q14: Do I need to _git init_ to start working in a cloned repository??</h3></a>

<p> A14: No! Please don't do this. You'll shoot yourself in the foot. The command _git init_
prepares a non-git directory for usa as a git repository. When you clone from _git.jlab.org_
the cloning process automatically includes an invocation of _git init_ as part of the cloning 
process. Loosely speaking _git clone URL_ is a compound of _git init ; git remote add origin URL ; git pull origin master_. So in other words _git init_ has already been doen for you by the _clone_ and a second invocation reinitialize the already initialized git repository. <b>Simply: don't do it. The _git clone_ takes care of it</b>.</p>
<p>
Do use _git init_ if you are starting a brand new project in a directory where there is not
a git repository in existence.</p>

<a name="Q15">
<h3>Q15: How do I find out what has changed in my repo since I've cloned it?</h3></a>
<p>A15: There are various ways of inspecting your history. You can always type</p>
<blockquote>_
git status
_</blockquote>
<p>this is a useful command that can give you a lot of information. For example
on a _tracking branch_ it will tell you if you are ahead of the branch
which you are tracking. The _master_ branch of a clone is always
a tracking branch. So if you make a commit in the _master_ branch
and type _git status_ you should get back something like:</p>
<blockquote>_
 git status<br/>
# On branch master<br/>
# Your branch is ahead of 'origin/master' by 1 commit.<br/>
#<br/>
nothing to commit (working directory clean)<br/>
_</blockquote>
<p> so you know you've advaced by one commit since your
last update (pull) of your master branch. To find out
what you've changed since your last update recall that 
you are tracking a branch called _remotes/origin/master_
(or just _origin/master_) with your own _master_
branch. When you've done your last pull, the state of the _origin/master_
was recorded locally. You can list the log since that pull with</p>
<blockquote>_
git log remotes/origin/master..
_</blockquote>
<p>and only the log entries since your last pull will be shown.
The _.._ notation should really be _from..to_
where _from_ and _to_ are branch tags. You can
leave off the _to_ like we do above. That implies that
_to_ is the current state.</p>
<p>
Note that all your commits are tagged by a SHA key. Your commit
log will show these:</p>
<blockquote>_
bjoo@bertie:~/chroma$ git log origin/devel..devel<br/>
commit ae2eb37a5844836ae8fa084c1c17a828495fbdb3<br/>
Author: Balint Joo &lt;bjoo@jlab.org&gt;<br/>
Date:   Mon Nov 30 14:37:18 2009 -0500<br/>
<br/>
&nbsp;&nbsp;&nbsp;Updated cpp_wilson_dslash<br/>
_</blockquote>
<p>The long string of numbers: _ae2eb37a5844836ae8fa084c1c17a828495fbdb3_
is the commit ID. Unlike CVS and SVN, the commit is not per file, but labels
the state of your entire repository. In fact, branchnames, and tags are simply
just pointers to commit IDs.</p>
<p>It is worth noting, that _git log_ is very versatile
and can produce many interesting output formats. See <a href="http://progit.org/book/ch2-3.html">
the appropriate chapter of ProGit</a> for details.</p>
<h4>Using _gitk_</h4>
<p>Also, there are many _git browsers_ that let you look at the
_git repository and its history_. One such viewer is 
called _gitk_ and it comes as part of git. To run it, type</p>
<blockquote>_
gitk
_</blockquote>
<p>in your working directory.</p>

<a name="Q16">
<h3>Q16: How do I find out what has changed in a remote repo since I've cloned it?</h3></a>
<p>A16: A really good tool for browsing the history of the repositories
on _git.jlab.org_ is the <a href="http://git.jlab.org/cgi-bin/gitweb/gitweb.cgi">the gitweb</a> interface. You can find out about changes, both
recent and older, browse the commit diffs, the commit logs as well as the
source.</p>

<p>To find changes since your last pull, is a little less easy. First
you need to find the commit ID of the commit you've last pulled.  Then
you can correlate this with the history in the remote repository in several ways.
First and foremost find the commit id of when you last pulled:</p>
<blockquote>_
git log -1 origin/master
_</blockquote>
<p>(if you are working in the master branch). You'll get something like this:
<blockquote>_
commit 2d9c6d05d999006a178b6d0f9a52fab6ab40cb30<br/>
Author: ...<br/>
Date: Wed Nov 25 13:26:50 2009 -0500<br/>
<br/>
    added pt colorvec<br/>
<br/>
_</blockquote>

<h4>Using _gitweb_</h4>
<p>You can now see what has changed in the remote branch since this
date/log message combination by looking online
at <a href="http://git.jlab.org/cgi-bin/gitweb/gitweb.cgi">the
gitweb</a> interface. Click on the _chroma.git_ project. Scroll
down to he section heading of
_heads_ and click _master_ (or _devel_ if you're
working there). Here you can find the log messages, with their dates.
if you click the _log_ link. </p>

<p>The <a href="http://git.jlab.org/cgi-bin/gitweb/gitweb.cgi">gitweb interface
</a> is generally useful for browsing the history of the repository on the
_git.jlab.org_ server.</p>

<h4>Using git fetch</h4>
<p>An alternative method is to use the</p>
<blockquote>_
git fetch
_</blockquote> 
<p>command. If you are on the _master_ branch, this will
update the local _origin/master_ branch, but unlike the
when using _git pull_ it will not try to merge the _origin/master_
branch onto your _master_ branch. The differences will
appear in terms of changed (but not yet committed) files (modified/added)
when you check_
<blockquote>_
git status
_</blockquote>
<p>you can of course also inspect these with any good local repository 
browsing tool such as _gitweb_. If you don't want to merge 
these changes, you can blow them away with</p>
<blockquote>_
git reset --hard
_</blockquote>

          </tr>

        </tbody>
      </table>

      </td>

    </tr>

  </tbody>
</table>

<!-- begin footer table -->
<table width="100%">

  <tbody>

    <tr>

      <td>
      <table border="0" cellpadding="15" cellspacing="0" width="100%">

        <tbody>

          <tr>

            <td align="left"><font size="1"><a href="mailto:webmaster@usqcd.org">webmaster@usqcd.org</a>
            </font></td>

            <td align="right"><br>

            </td>

          </tr>

        </tbody>
      </table>

      </td>

    </tr>

  </tbody>
</table>

</body>
</html>
