Welcome to the xbuild-jar wiki!

# Install

<pre>
pip install https://github.com/xbuild-jar/xbuild-jar/releases/latest/download/xbuild-jar.zip
</pre>

# Use

Usage:

xbuild.jar [url] [branch] [number] [commit] [scripts...]

1. url the url of the remote git repository, e.g., git@github.com:xbuild-jar/xbuild-jar.git

Example:

<pre>
% xbuild.jar 
xbuild master-190-860ebf3
export XBUILD_BRANCH="master"
export XBUILD="master-190-860ebf3"
export XBUILD_NUMBER="190"
export XBUILD_COMMIT="860ebf3304cba0ea57eaee0faf622650353ac994"
export XBUILD_COMMITTIME="2019-10-04T12:58:05Z"
export XBUILD_DATETIME="2019-10-04T12:58:05Z"
</pre>

# Contribute