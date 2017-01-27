## What we're doing
This year, we have decided to run vision tracking on our robot in an effort to score more goals with less user error. We are doing it on a Raspberry Pi in order to lessen the processing load on the RoboRIO. Currently, our camera is an Axis M1013 camera.
## Python
You need python for this, therefore you need python on your development computer. I use a Macbook Pro, running OS X 10.11.6. To install python, I used homebrew. You don't have to do that, but it allows you to manage things nicely. I already had homebrew because I used it for something else once (I think it was a Ruby project but don't quote me on that). Most people do not have homebrew because it is something that only computer nerds use. If you are on this page, you are a computer nerd, so you can install homebrew. This is how you do that.
### Homebrew
This is a Mac thing.

Type this into your terminal.

`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

Now you have homebrew.

Use homebrew to install python like this. You want python 3. Trust me.

`brew install python3`

This can take some minutes. Patience is good for you.