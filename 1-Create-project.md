First of all lets check if you have a ruby installed on your computer. Open a terminal and type `ruby -v`. You might see something like that:

```console
ruby 2.2.2p95 (2015-04-13 revision 50295) [x86_64-darwin14]
```
If you have ruby 2.0 or older, please update it to the newest version.

Lets check whether you have `rails gem`  on your system. Type in the terminal window `rails -v`. 
Here is what I get:

```console
Rails 4.2.1
```

If you do not have `rails`, install it with a command `gem install rails`. 

By the way, `gem list --local` returns a list of all installed gems.

Go to your home directory or any other folder and create a new rails project with command `rails new PROJECT-NAME`.

For example:

```console
cd ~/
rails new bookshelf-rails
```

After installation you should get the following structure:

![Project structure](https://github.com/max-borisov/ihub-bookshelf/blob/master/md/project-structure.png)

Create git repository:

```console
git init
```

Add all files to the stage:

```console
git add .
```

Create first commit message:

```console
git ci -m 'Project init'
```

***
### Helpfull links

* Ruby - [Ruby lang](https://www.ruby-lang.org/en/), [rbenv](https://github.com/sstephenson/rbenv), [RVM](https://rvm.io/rvm/upgrading)
* Rails - [Guide](http://guides.rubyonrails.org/getting_started.html)
* GIT - [Git immersion](http://gitimmersion.com/), [Git cheatsheet](https://training.github.com/kit/downloads/github-git-cheat-sheet.pdf)

