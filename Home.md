Welcome to the xbuild wiki!

Xbuild is a cli tool that helps to achieve ci/cd.

1. makes it easy for humans and machines to get a monotonically increasing build number
2. makes it easy for humans and machines to build with a build number

The xbuild number is effectively ```git rev-list <branch> --count --first-parent```.

Xbuild is conducive toward manual human builds and automatic machine builds (ci/cd).

# Install

use pip:

<pre>
pip install https://github.com/xbuild-source/xbuild/releases/latest/download/xbuild-jar.zip
</pre>

didn't work? try using pip3:

<pre>
pip3 install https://github.com/xbuild-source/xbuild/releases/latest/download/xbuild-jar.zip
</pre>

try not to use sudo

MacOs: missing pip? sudo easy_install pip

# Use

When xbuild is run it determines the build information of the build given by a combination of [url, branch, number, commit] and then outputs the build information in the form of XBUILD_ environment variables.

If a script provided then xbuild (a) archives the build, (b) runs the ```xbuildfile``` file and (c) runs the given script

Usage:

<pre>
xbuild.jar [url] [branch] [number] [commit] [scripts...]
</pre>

1. url the url of the remote git repository, e.g., ```git@github.com:xbuild-source/xbuild.git```
1. branch the branch to run xbuild.jar, e.g., ```master```
1. number the xbuild number to run, e.g., ```234```
1. commit the commit to run, e.g., ```860ebf3```
1. scripts... the scripts to run, e.g., ```deploy-prod```

Notes:

1. if url is not provided then the local git repo is used
1. if branch is not provided then the default branch is used (e.g., ```master```)
1. if number is provided then the number is used.. else if commit is provided then the commit is used.. else the latest number and commit is used
1. if scripts are provided then the scripts are run

Example:

<pre>
% xbuild.jar 
export XBUILD_BRANCH="master"
export XBUILD="master-190-860ebf3"
export XBUILD_NUMBER="190"
export XBUILD_COMMIT="860ebf3304cba0ea57eaee0faf622650353ac994"
export XBUILD_COMMITTIME="2019-10-04T12:58:05Z"
export XBUILD_DATETIME="2019-10-04T12:58:05Z"
</pre>

> Note- XBUILD_DATETIME is legacy/deprecated.. use XBUILD_COMMITTIME

# Contribute

Feel free to raise issues and/or submit pull requests!
