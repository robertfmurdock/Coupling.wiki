Welcome to the Coupling wiki!

First few thoughts:

Currently, this project is intended to be a 'check in your node_modules' project in order to avoid problems related to dependency variation.
A reference to the logic behind:
http://www.futurealoof.com/posts/nodemodules-in-git.html

I investigated using 'npm shrinkwrap', and it appears it is a viable alternative. It does require the modules to continue to exist on someone else's server as-in, though, so I see no reason to switch to this model yet.