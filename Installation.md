Install OpenTechSchool website is easy but is possible you run into installation's issues. <br/>
Here you should be able to find helpful information on how to fix those issues if any is found.

If you encounter any that isn't documented here yet, would be awesome if you can share your solution with us.

## Requirements
to install and run the website you need to have **Ruby** installed on your machine.
If you don't have it, please check the [official documentation](https://www.ruby-lang.org/en/documentation/installation/)
 

## Steps to install: 
* [clone](https://help.github.com/articles/cloning-a-repository/) or [fork](https://help.github.com/articles/fork-a-repo/)  <br/>
(if you don't know how to work with github, we suggest you to take a look at [our github material](http://opentechschool.github.io/social-coding/) before start)
* enter into project folder `cd website-relaunch`
* `bundle install` (if you don't have bundler on your computer, please install it before run this command)
* build and run the website with `jekyll serve`
* open a browser and go to `http://localhost:4000/`



## Troubleshooting
In general is a good idea to read carefully what the error/warning message say in the console. <br/>
Most of the time just following what the message say, can fix the problem.

### Update bundler
if you get a warning message after running `bundle install` like:

``` Warning: the running version of Bundler is older than the version that created the lockfile. We suggest you upgrade to the latest version of Bundler by running `gem install bundler`. ```
run `gem install bundler`.

### Could not verify the SSL certificate for https://rubygems.org/
If after running `bundle install` you get an error like: <br/>

```Could not verify the SSL certificate for https://rubygems.org/.
There is a chance you are experiencing a man-in-the-middle attack, but most likely your
system doesn't have the CA certificates needed for verification. For information about
OpenSSL certificates, see bit.ly/ruby-ssl. To connect without using SSL, edit your
Gemfile sources and change 'https' to ‘http' ```

it means your computer has some issue with the OpenSSL certificates. Is also possible that in other project you find no problem to install bundler but here there are.
Here you will need some googoling since the solution is different from System Operator and version of your OS.
OS Sierra > 10.00 which make use of [rvm](https://rvm.io/), this command should do the trick:
`rvm osx-ssl-certs update`
It will ask to put your admin password, be sure to have it ready.

### Different Ruby version required to install package XXX
if after running `bundle install` you will get an error like:

```Error installing XXX: XXX requires Ruby version >= 2.2.2```

you will need to install that version of Ruby. To do so you need some kind of version management tool. 
A common one is [rvm](https://rvm.io/) otherwise another popular one is [rbenv](https://github.com/rbenv/rbenv)
To install Ruby to last stable version with rvm just run `rvm get stable`.


