# Installing the command line tools

We need to install the Command Line Tools before installing Jekyll using Terminal.

You can install the command line tools directly from Terminal.

First we need to do apple developer tool xcode.

`$ xcode-select --install`

# Installing Jekyll in Terminal

First we need to install the programming language Jekyll is written in: Ruby.

### 1. Install Ruby

Using brew we can install the most recent version of Ruby.

`$ brew install ruby`

### 2. Installing Jekyll with gem

Next up we need to install Jekyll using Ruby’s package manager, gem:

`$ gem install jekyll`

### To check ruby is installed

`which gem`

It should show: usr/local/bin/gem

### To see the jeykll is installed 

`jeykll -v`