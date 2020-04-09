SUPER BASICS:
If you are on Windows, download Bash on Ubuntu on Windows, or run linux in a VM
Install Git and add the ssh key for your machine to github

Install Docker CE
> $ `docker -v` \
> `Docker version 19.03.8, build afacb8b`

Install Nodejs
> $ `node -v` \
> `v12.16.0`

Install Golang
> $ `go version` \
> `go version go1.13.1 darwin/amd64`

In your Bashrc (or equivalent) be sure to add the following. Note the paths might be different for you
> export  PATH=$PATH:/usr/local/go/bin:$GOBIN \
> export GOROOT=/usr/local/opt/go/libexec \
> export  PATH=$PATH:$GOROOT/bin

Clone the pennant repo to anywhere BUT your GOPATH.
> $ `echo "${GOPATH}"` \
> `/Users/bryansandoval/projects/go`

I personally created a directory called "split-notes" in my "projects" directory, and then cloned Pennant right there

Install necessary go packages
> $ `go get -u github.com/golang/mock/mockgen@latest` \
> $ `go get -u github.com/golang/protobuf/protoc-gen-go`

Install the Pennant cli tool
> $ `cd pennant-location-on-drive` \
> $ `go mod download` \
> $ `go install`

Assuming everything went well up until now, let's onboard you.
> $ `pennant onboard`

What will the onboarding do? Splitnote is a collection of submodules. onboard will download all the submodules for you. It will then comb through the submodules and download dependencies for you. If the module is golang, it will run 'go mod download'. If the module is node-based, it will run 'npm install'.

Now that your dependencies are setup, you should be able to launch the containers.
> $ `pennant start`

If you aren't currently working and want to save the processing, stop the containers
> $ `pennant stop`


