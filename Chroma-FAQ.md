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




	    <p>
	      To switch to this branch, the best way is to create a local branch
	      which <em>tracks</em> this development branch. You can do this with the command:</p>
	    <blockquote>
	      <tt>
		git checkout --track -b devel remotes/origin/devel 
	      </tt>
	    </blockquote>
           <p>
	     Git will create a local branch called <tt>devel</tt> which 
	     trakcs the remote branch <tt>remotes/origin/devel</tt>. It 
	     will also switch you over to that branch. You can check this
	     by typing</p>
	     <blockquote>
	       <tt>
		 git branch
	       </tt>
	     </blockquote>
	     <p> 
	       And <em>git</em> should respond with:</p>
	       <blockquote>
		 <tt>
		* devel<br/>
		&nbsp;&nbsp;master<br/>
		</tt>
	       </blockquote>
	       <p>
	       to indicate you are now on the <tt>devel</tt> branch.</p>
	    <p>
	     In this sense, <em>tracking</em> means that when you do 
           </p>
	    <blockquote><tt>
	      git pull
	    </tt></blockquote>
	    <p>
	    git should automatically try to pull its updates from the <tt>devel</tt> branch. The same should be true for <tt>git push</tt></p>

	    <a name="Q4">
	    <h3>Q4: I am working with person X. S/He's made changes in his repository. I can access his/her repository. How do I get his/her changes?</h3></a>
	    <p>A: The best way to do this is probably to create a branch
in your own code, pull the changes into that branch, and perform a merge with your working branch. You can pull into your working branch directly, but then it may be slightly trickier to unwind changes.</p>
	    <h4>A4-1: Clone the repository of person X</h4>
	    <p>If you don't yet have a working directory. You can clone the repo of person X</p>
	    <p>
	      Let us assume for the sake of argument that person X is user <em>bjoo</em> who has a chroma repository in <tt>/home/bjoo/Devel/QCD/jlab-standard-chroma-build/chroma/chroma</tt> in his homedirectory on <tt>qcd7ni01</tt> and that this directory is <em>readable</em> by members of the <tt>lattice</tt> group.</p>
	    <p>
	      Let us also assume that user Y is called <tt>fred</tt> and that he is also a member of the group <tt>lattice</tt> on qcd7ni01. Then on <tt>qcd7ni01</tt> (or <tt>qcd7ni02</tt>) user fred can access the directory. In particular he can <em>clone</em> from there using</p>
	    <blockquote><tt>
		git clone file:///home/bjoo/Devel/QCD/jlab-standard-chroma-build/chroma/chroma</tt>
	    </blockquote>
<p>locally.</p>

<p> Cloning remotely (eg to a laptop) on the same network may need access via SSH. Passwords may or may not be needed depending on whether person Y is using an agent with a suitable key:</p>
<blockquote>
  <tt>
    git clone ssh://qcd7ni01/home/bjoo/Devel/QCD/jlab-standard-chroma-build/chroma/chroma
  </tt>
</blockquote>
<p>For offsite access one may need to set up a SSH tunnel and clone through that</p>

<h4>A4-2: Using remotes and git pull</h4>
<p>
  If user Person Y (fred) already has a working directory on his machine, and just wants to pull in changes from Person X (bjoo). That can be done in the following steps:</p>
  <ul>
    <li>Create a 'remote' (remote repository) to pull from</li>
    <li>Pull from the remote, possibly into a new branch for safety</li>
    <li>Merge this new branch with the current working branch</li>
</ul>
<p>
Let us take things in turn:
<p>
  A 'remote' in git, is basically an alias for a(n) URL to a repository.
One can add one of these to an existing repository by using the command</p>
<blockquote>
  <tt>git remote add remote_name remote_url</tt>
</blockquote>
<p>Typically the source of the first clone is kept as <tt>origin</tt>. 
So, for example, to add the repo of person X (bjoo) from the previous example
as a remote in his/her own repo, person Y can do</p>
<blockquote><tt>
git remote add bjoo-ssh \<br/>
&nbsp;&nbsp; ssh://qcd7ni01/home/bjoo/Devel/QCD/jlab-standard-chroma-build/chroma/chroma
</tt></blockquote>
<p>One can see it the addition was successful, by typing <tt>git remote</tt></p>
<blockquote>
<tt>
bjoo@bertie:~/chroma$ git remote<br/>
bjoo-ssh<br/>
origin<br/>
</tt>
</blockquote>
<p>one can observe that there is now a remote called <tt>bjoo-ssh</tt> there. One can get more details by adding the <tt>-v</tt> flag to the <tt>git remote</tt> command.</p>
<blockquote>
<tt>
bjoo@bertie:~/chroma$ git remote -v<br/>
bjoo-ssh	ssh://qcd7ni01/home/bjoo/Devel/QCD/jlab-standard-chroma-build/chroma/chroma (fetch)<br/>
bjoo-ssh	ssh://qcd7ni01/home/bjoo/Devel/QCD/jlab-standard-chroma-build/chroma/chroma (push)<br/>
origin	git://git.jlab.org/pub/lattice/usqcd/chroma.git (fetch)<br/>
origin	git://git.jlab.org/pub/lattice/usqcd/chroma.git (push)<br/>
</tt>
</blockquote>
<p>
Now that we have a remote, we can pull or fetch updates from it. To avoid
making mistakes it may be a good idea to pull or fetch onto a different branch. We can create and switch to the new branch with:
</p>
<blockquote>
<tt>
git branch fromBalint<br/>
git checkout fromBalint<br/>
</tt>
</blockquote>
<p>Now we can pull in the changes from the remote</p>
<blockquote>
<tt>
git pull bjoo-ssh
</tt>
</blockquote>
<p>Now we can merge the changes into our own master branch. First we switch back to our master branch (or whichever branch we were working on):</p>
<blockquote><tt>
git checkout master 
</tt></blockquote>
<p>(use the appropriate branchname instead of <tt>master</tt> here if originally you were not working on the master branch). Now we perform the merge:</p>
<blockquote><tt>
git merge fromBalint
</tt></blockquote>
<p>This means: merge the branch <tt>fromBalint</tt> onto my current branch. Assuming that the merge is successful, or that any conflicts are suitably resolved, one can delete the branch that the changes were pulled into. It no longer serves a purpose:
<blockquote><tt>
git branch -d fromBalint
</tt></blockquote>
<p>NB: One does not need to split off a new branch to pull changes into. One can pull it directly into one's current copy. A pull is a <tt>git fetch</tt> followed by a <tt>git merge</tt>. One can execute these steps separately if one is unsure that the merge will go smoothly.</p>

<a name="Q5"
<h3>Q5: How do I move things between my laptop and qcd7ni01?</h3></a>
<p>A5: This question is essentially addressed in Q4, with person X being the remote repository on qcd7ni01 and person Y being the repository on the laptop</p>

<a name="Q6">
<h3>Q6: Can I have more than 1 remote?</h3></a>
<p>A6: Yes. For example if you want to work in a group of say 3 people, each of the three can add remotes for each others repos to pull from. Alternatively a single repo can be set up to which all 3 have write access.</p>

<a name="Q7">
<h3>Q7: How do I write to remote repositories?</h3></a>
<p>A7  : To write to a repository you need to have SSH access to the machine, and local file access permissions to the repository area. If this situation is satisfied you should be able to move your changes to the remote repository using the command</p>
<blockquote><tt>
git push
</tt></blockquote>
<p>
However, <b>one should have a care:</b> pushing onto a repository which has a checked out working directory may not update that working directory (unless appropriate hooks are set up) and this can cause confusion. <em>It will look to the pusher that the push succeeded, but this will not be reflected on the state of files for the local user.</em> This situation can be circumvented in two ways:</p>
<ul>
<li>If working with a collaborator: push to a new branch. Then the local user can merge those into his working branch</li>
<li>Push to a bare repository. Most server based repositories should be bare. The repositories on <tt>git.jlab.org/pub/lattice/usqcd</tt> are bare repositories.
</ul>
<p>
Let us address these in turn:</p>
<h4>A7-1: Push to a new branch</h4>
<p> Assume I am working on my laptop and want to push onto <tt>qcd7ni01</tt> where my repository is at <tt>/home/bjoo/Devel/QCD/jlab-standard-chroma-build/chroma/chroma</tt>. On my laptop I am in my <tt>master</tt> branch and have committed my changes, and my local laptop repository is clean.</p>
<p>
If I have not yet, I should set up a remote to the <tt>qcd7ni01</tt> repo:</p>
<blockquote><tt>
git remote add qcd7ni01 \<br/>
&nbsp;&nbsp;ssh://qcd7ni01/Devel/QCD/jlab/standard-chroma-build/chroma/chroma
</tt></blockquote>
<p>(NB: I assume I can reach qcd7ni01 via SSH. From offsite, I need to use a tunnel. Likewise, the path starts from my homedirectory because it is my account)</p>
<p>Once the remote is set up I can push to a new branch on it:
<blockquote>
<tt>
git push qcd7ni01 master:upstream
</tt>
</blockquote>
<p>
This will push my <tt>master</tt> branch, to a branch called <tt>upstream</tt> on the <tt>qcd7ni01</tt> remote. I know there is no upstream branch there, so this should create one.<p>
<p>
Then on the <tt>qcd7ni01</tt> machine I can get the changes by merging the 
<tt>upstream</tt> branch with my master.</p>
<blockquote>
<tt>
  qcd7ni01$ cd Devel/QCD/jlab-standard-chroma-build/chroma/chroma<br/>
  qcd7ni01$ git merge upstream<br/>
</tt>
</blockquote>
<p>The complexity of the merge depends on how much my laptop diverged from 
the qcd7ni01 repo. It may be a simple case of a <em>fast forward</em>
merge - where I have just linearly continued on my laptop from the last 
commit on qcd7ni01, and there are no conflicts. This is the best situation</p>
<h4>A7-2: How about writing to git.jlab.org repos?</h4>
<p>
If one needs to write to <tt>git.jlab.org</tt> we can set that up. email <tt>bjoo AT jlab.org</tt></p>
<p> 
You probably would want to write to <tt>git.jlab.org</tt> if you are a code maintainer, e.g.: Someone who wants to use <em>git</em> to maintain a project that was hitherto in <em>CVS</em>...(Hint Hint!) or want to 
make changes that you want to publish to the big bad world.</p>
<p>
However, you should consider. Do you really want to write to <tt>git.jlab.org</tt>? Recall, that 
while CVS was a central repository and everyone needed to be able to write to it, <em>git</em> is 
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
at <tt>bjoo AT jlab.org</tt></p>

<a name="Q8">
<h3>Q8: What is a bare repository? What repository is not bare? Can I make a bare repository out of a not-bare repository?</h3></a>
<p>A-8: A bare repository is the part of your repository that lives in the <tt>.git</tt> subdirectory of your not-bare repository. Or to put it another way, when you have a repository with a working directory, the repository is really just the <tt>.git</tt> subdirectory, and the rest of the files are loosely speaking the result of a <tt>git checkout</tt>. Put yet another way, a bare repository is a repository without its working directory and files around it.</p>
<p>By convention, a bare repository ends in the file extension <tt>.git</tt>. Hence remote repositories, which are usually bare repositories end in the extension <tt>.git</tt> for example
<blockquote><tt>
git://git.jlab.org/pub/lattice/usqcd/qdp++.git
</tt></blockquote>
For reasons of consistency it is generally not a good idea to push into the checked out branch of a not-bare repository. One would update its .git subdirectory,
but not necessarily the working files and this can lead to confusion. 
<p>
The remote repositories on the <tt>git.jlab.org/pub/lattice/usqcd</tt> are all
bare repositories</p>
<p>
To extract a bare repository from a non-bare repository is straightforward. Assume I am in a working repository of chroma. I want to extract the bare repository. I come up out of the chroma directory:</p>
<blockquote><tt>
cd .. 
</tt></blockquote>
<p>so the working directory <tt>chroma</tt> is now a subdirectory. I can then clone it with the <tt>--bare</tt> option:</p>
<blockquote><tt>
git clone --bare chroma
</tt></blockquote>
<p>
This should create a directory called <tt>chroma.git</tt> which can then be cloned, pushed to, pulled from etc as normal.</p>
<p>
If you'd like to share a project, especially one where you want others to push to it may be a good idea
to make a shared clone of it, and then re-clone that and work from there.</p>

<a name="Q9"> 
<h3>Q9: Help! I got the message: "remote end hung up unexpectedly" Now what?</h3></a>
<p>
A-9: Typically this error message is the result of trying to do something that is not 
permitted (e.g. pushing onto a repo via the <tt>git://</tt> protocol, or not having
write access to a directory during a push with the <tt>ssh://</tt> protocol.</p>
<p>Check the remote you are trying to push to. You can use the command:</p>
<blockquote>
<tt>
git remote status -v
</tt>
</blockquote>
<p>
If you do not give a remote to <tt>git push</tt> it will try to push to
either <tt>origin</tt> or, if you are on a tracking branch, it will try to push
to whichever remote that branch is tracking.</p>
<p>
Currently the <em>git protocol</em> (URLs starting with <tt>git://</tt>) can 
only be used for reading, not writing. If you have cloned, using the <em>git protocol</em>
you need to add a remote via the <em>SSH protocol</em> (URLs starting with <tt>ssh://</tt>).
</p>
<p>If you are trying to push via the <em>SSH protocol</em> and seem to get halfway through
a write and then get an error of the sort:</p>
<blockquote><tt>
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
</tt>
</blockquote>
this means that you have access to the remote, but some local file
(eg: group write) permission is messed up. This should be rare. If
this happens when pushing onto <tt>git.jlab.org</tt> and you have
already set up access, and things ought to otherwise be working,
please contact <tt>bjoo AT jlab.org</tt>
</p>

<a name="Q10">
<h3>Q10: Help! My merge failed. What do I do now?</h3></a>
<p>A 10: A merge may fail due to conflicts. These need to be resolved</p>
<p>You will be able to find conflicts in files surrounded by chevrons ( &lt;&lt&lt;&lt;&lt;
and &gt;&gt;&gt;&gt;&gt; symbols) like in CVS, SVN etc. Simply keep the correct
branch of code. Once you've done editing the files you'll need to do a </p>
<blockquote><tt>
git add
</tt></blockquote>
<p>
on the modified files, and once all the merges are done, you will need
to do a </p> 
<blockquote>
<tt>
git commit
</tt>
</blockquote>
<p>or alternatively you may be able to get away with one big</p>
<blockquote><tt>
git commit -a 
</tt></blockquote>
<p>
The files which do not conflict get added into the <em>GIT Staging
Area</em>, but won't be committed (until your final commit). If you
get confused and want to go back to the state prior to starting the
merge you should be able to do that with the command</p>
<blockquote><tt>
git reset --hard
</tt></blockquote>
<p>which should blow away the staging area and all the conflicting files. At this
point you can try again...</p>

<a name="Q11">
<h3>Q11: What are submodules? Why Submodules?</h3></a>
<p>A11: Submodules are evil things. In this case, they are basically other git projects
that need to be pasted into the source code of the current project, for the current project
to compile.</p>
<p>In one sense they arise naturally due to the modular nature of scidac software. Each software
'product' is an independent module. To assemble a concrete version, you need to pull these
together. In our work we tend to put these sub-modules into the <tt>other_libs/</tt> subdirectory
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
(currently a <em>source code issue</em>) but flatten everything out
and install the other little modules up front and just link against
them thus making this <em>a build system issue</em>. Until we settle on a build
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
<tt>
git checkout master
</tt>
</blockquote>
<p>
which will check out the <tt>master</tt> branch of the submodule. You can make
edits, commmits and pushes in the submodule directory now. When finished, do a
<tt>git push</tt> to publish the changes.</p>
<p>
However, this is not enough, because while we have now changed the submodule, its
parent project still has the previous submodule version wired into it. Unlike CVS, 
(and much like an SVN remote) a parent keeps track of the concrete version of
its submodule. To pick up the changes in the parent, we have to go to the parent 
project and do a <tt>git add</tt> and a <tt>git commit</tt> on the <em>subdirectory
of the submodule</em></p>

<h4>Example: Changing the <tt>cpp_wilson_dslash</tt> submodule in chroma</h4>
<p>
We start off in the top <tt>chroma</tt> directory. We go to the submodule:</p>
<blockquote><tt>
cd other_libs/cpp_wilson_dslash</tt>
</blockquote>
<p>
At this point <tt>cpp_wilson_dslash</tt> is headless. It is at the last version
which we recorded in the superproject. Let us get the <tt>master</tt> branch, pull
down any updates, work, commit and push etc:</p>
<blockquote><tt>
git checkout master<br/>
git pull<br/>
</tt></blockquote>
<p>where the second line consulted the canonical <tt>origin</tt> repo for 
any updates before our own edits. We now edit the file and finish with a
commit and a push</p>
<blockquote><tt>
git commit -a -m "Updated submodule"<br/>
git push
</tt></blockquote>
<p>
We can now go back up to the superproject (chroma) dir:</p>
<blockquote><tt>
cd ../..  
</tt></blockquote>
<p>We can see that our submodules are now out of sync by looking at
the output of <tt>git submodule status</tt>:</p>
<blockquote><tt>
$ git submodule status<br/>
&nbsp;ee28205d665fefbdc36b38174b4c023870baa972 other_libs/cg-dwf (chroma3-30-4)<br/>
+048828c508d48bfeed8617c7fe0d803b784da0c4 other_libs/cpp_wilson_dslash (chroma3-36-1-2-g048828c)<br/>
&nbsp;3b87aa5c7ab0becb23807b3beb67a7f94bd2edcf other_libs/qdp-lapack (chroma3-36-1-4-g3b87aa5)<br/>
&nbsp;bbebb315b3a84c1b78da34ac208028bcd1813abf other_libs/sse_wilson_dslash (chroma3-36-1-1-gbbebb31)<br/>
</tt></blockquote>
<p>
observe the "+" sign in front of the second line corresponding to <tt>cpp_wilson_dslash</tt>. It means
that the source in the submodule subdirectory is ahead of what is recorded in the <tt>chroma</tt> repo.
This should be because, we've made changes to the submodule (inlcuding pulling in updates) etc.</p>
<p>
To tell chroma to use the new updated version, we need to </p>
<blockquote><tt>
bjoo@bertie:~/chroma$ git add other_libs/cpp_wilson_dslash<br/>
bjoo@bertie:~/chroma$ git commit -m "Updated cpp_wilson_dslash"<br/>
</tt></blockquote>
<p>Now if we type <tt>git submodule status</tt> we get:</p>
<blockquote><tt>
&nbsp;ee28205d665fefbdc36b38174b4c023870baa972 other_libs/cg-dwf (chroma3-30-4)<br/>
&nbsp;048828c508d48bfeed8617c7fe0d803b784da0c4 other_libs/cpp_wilson_dslash (chroma3-36-1-2-g048828c)<br/>
&nbsp;3b87aa5c7ab0becb23807b3beb67a7f94bd2edcf other_libs/qdp-lapack (chroma3-36-1-4-g3b87aa5)<br/>
&nbsp;bbebb315b3a84c1b78da34ac208028bcd1813abf other_libs/sse_wilson_dslash (chroma3-36-1-1-gbbebb31)<br/>
</tt></blockquote>
<p>and we see that the "+" sign is gone. At this point, if we are committers, we can do a <tt>git push</tt>
and push the changes up to the repo.</p>

<a name="Q13">
<h3>Q13: Where can I find out more about Git?</h3></a>
<p>
A13: Check out the <a href="http://git-scm.com">Git home page</a> and the references in their
<a href="http://git-scm.com/documentation">documentation, including their online books</a>
like <a href="http://progit.org/">ProGit</a></p>

<a name="Q14">
<h3>Q14: Do I need to <tt>git init</tt> to start working in a cloned repository??</h3></a>

<p> A14: No! Please don't do this. You'll shoot yourself in the foot. The command <tt>git init</tt>
prepares a non-git directory for usa as a git repository. When you clone from <tt>git.jlab.org</tt>
the cloning process automatically includes an invocation of <tt>git init</tt> as part of the cloning 
process. Loosely speaking <tt>git clone URL</tt> is a compound of <tt>git init ; git remote add origin URL ; git pull origin master</tt>. So in other words <tt>git init</tt> has already been doen for you by the <tt>clone</tt> and a second invocation reinitialize the already initialized git repository. <b>Simply: don't do it. The <tt>git clone</tt> takes care of it</b>.</p>
<p>
Do use <tt>git init</tt> if you are starting a brand new project in a directory where there is not
a git repository in existence.</p>

<a name="Q15">
<h3>Q15: How do I find out what has changed in my repo since I've cloned it?</h3></a>
<p>A15: There are various ways of inspecting your history. You can always type</p>
<blockquote><tt>
git status
</tt></blockquote>
<p>this is a useful command that can give you a lot of information. For example
on a <em>tracking branch</em> it will tell you if you are ahead of the branch
which you are tracking. The <tt>master</tt> branch of a clone is always
a tracking branch. So if you make a commit in the <tt>master</tt> branch
and type <tt>git status</tt> you should get back something like:</p>
<blockquote><tt>
 git status<br/>
# On branch master<br/>
# Your branch is ahead of 'origin/master' by 1 commit.<br/>
#<br/>
nothing to commit (working directory clean)<br/>
</tt></blockquote>
<p> so you know you've advaced by one commit since your
last update (pull) of your master branch. To find out
what you've changed since your last update recall that 
you are tracking a branch called <tt>remotes/origin/master</tt>
(or just <tt>origin/master</tt>) with your own <tt>master</tt>
branch. When you've done your last pull, the state of the <tt>origin/master</tt>
was recorded locally. You can list the log since that pull with</p>
<blockquote><tt>
git log remotes/origin/master..
</tt></blockquote>
<p>and only the log entries since your last pull will be shown.
The <tt>..</tt> notation should really be <tt>from..to</tt>
where <tt>from</tt> and <tt>to</tt> are branch tags. You can
leave off the <tt>to</tt> like we do above. That implies that
<tt>to</tt> is the current state.</p>
<p>
Note that all your commits are tagged by a SHA key. Your commit
log will show these:</p>
<blockquote><tt>
bjoo@bertie:~/chroma$ git log origin/devel..devel<br/>
commit ae2eb37a5844836ae8fa084c1c17a828495fbdb3<br/>
Author: Balint Joo &lt;bjoo@jlab.org&gt;<br/>
Date:   Mon Nov 30 14:37:18 2009 -0500<br/>
<br/>
&nbsp;&nbsp;&nbsp;Updated cpp_wilson_dslash<br/>
</tt></blockquote>
<p>The long string of numbers: <tt>ae2eb37a5844836ae8fa084c1c17a828495fbdb3</tt>
is the commit ID. Unlike CVS and SVN, the commit is not per file, but labels
the state of your entire repository. In fact, branchnames, and tags are simply
just pointers to commit IDs.</p>
<p>It is worth noting, that <tt>git log</tt> is very versatile
and can produce many interesting output formats. See <a href="http://progit.org/book/ch2-3.html">
the appropriate chapter of ProGit</a> for details.</p>
<h4>Using <tt>gitk</tt></h4>
<p>Also, there are many <em>git browsers</em> that let you look at the
<em>git repository and its history</em>. One such viewer is 
called <tt>gitk</tt> and it comes as part of git. To run it, type</p>
<blockquote><tt>
gitk
</tt></blockquote>
<p>in your working directory.</p>

<a name="Q16">
<h3>Q16: How do I find out what has changed in a remote repo since I've cloned it?</h3></a>
<p>A16: A really good tool for browsing the history of the repositories
on <tt>git.jlab.org</tt> is the <a href="http://git.jlab.org/cgi-bin/gitweb/gitweb.cgi">the gitweb</a> interface. You can find out about changes, both
recent and older, browse the commit diffs, the commit logs as well as the
source.</p>

<p>To find changes since your last pull, is a little less easy. First
you need to find the commit ID of the commit you've last pulled.  Then
you can correlate this with the history in the remote repository in several ways.
First and foremost find the commit id of when you last pulled:</p>
<blockquote><tt>
git log -1 origin/master
</tt></blockquote>
<p>(if you are working in the master branch). You'll get something like this:
<blockquote><tt>
commit 2d9c6d05d999006a178b6d0f9a52fab6ab40cb30<br/>
Author: ...<br/>
Date: Wed Nov 25 13:26:50 2009 -0500<br/>
<br/>
    added pt colorvec<br/>
<br/>
</tt></blockquote>

<h4>Using <em>gitweb</em></h4>
<p>You can now see what has changed in the remote branch since this
date/log message combination by looking online
at <a href="http://git.jlab.org/cgi-bin/gitweb/gitweb.cgi">the
gitweb</a> interface. Click on the <tt>chroma.git</tt> project. Scroll
down to he section heading of
<tt>heads</tt> and click <tt>master</tt> (or <tt>devel</tt> if you're
working there). Here you can find the log messages, with their dates.
if you click the <tt>log</tt> link. </p>

<p>The <a href="http://git.jlab.org/cgi-bin/gitweb/gitweb.cgi">gitweb interface
</a> is generally useful for browsing the history of the repository on the
<tt>git.jlab.org</tt> server.</p>

<h4>Using git fetch</h4>
<p>An alternative method is to use the</p>
<blockquote><tt>
git fetch
</tt></blockquote> 
<p>command. If you are on the <tt>master</tt> branch, this will
update the local <tt>origin/master</tt> branch, but unlike the
when using <tt>git pull</tt> it will not try to merge the <tt>origin/master</tt>
branch onto your <tt>master</tt> branch. The differences will
appear in terms of changed (but not yet committed) files (modified/added)
when you check</tt>
<blockquote><tt>
git status
</tt></blockquote>
<p>you can of course also inspect these with any good local repository 
browsing tool such as <tt>gitweb</tt>. If you don't want to merge 
these changes, you can blow them away with</p>
<blockquote><tt>
git reset --hard
</tt></blockquote>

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
