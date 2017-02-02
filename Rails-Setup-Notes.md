Last login: Thu Feb  2 01:38:48 on ttys002
Jeffreys-MacBook-Pro:BuildUCLA jeffreyqiu$ ls -l
total 24
drwxr-xr-x  7 jeffreyqiu  staff    238 Feb  2 01:21 CC-ing
-rw-r--r--  1 jeffreyqiu  staff  11760 Feb  2 02:16 installing-rails.txt
Jeffreys-MacBook-Pro:BuildUCLA jeffreyqiu$ cd CC-ing
Jeffreys-MacBook-Pro:CC-ing jeffreyqiu$ ls -l
total 8
-rw-r--r--   1 jeffreyqiu  staff   207 Feb  2 00:52 README.md
drwxr-xr-x   5 jeffreyqiu  staff   170 Feb  2 01:21 ocr
drwxr-xr-x  31 jeffreyqiu  staff  1054 Feb  2 02:14 scribeAPI
Jeffreys-MacBook-Pro:CC-ing jeffreyqiu$ cd scribeAPI
Jeffreys-MacBook-Pro:scribeAPI jeffreyqiu$ ls -l
total 104
-rw-r--r--    1 jeffreyqiu  staff   318 Feb  2 01:21 Dockerfile
-rw-r--r--    1 jeffreyqiu  staff  1402 Feb  2 01:21 Gemfile
-rw-r--r--    1 jeffreyqiu  staff  8504 Feb  2 01:21 Gemfile.lock
-rw-r--r--    1 jeffreyqiu  staff  1105 Feb  2 01:21 LICENSE.md
-rw-r--r--    1 jeffreyqiu  staff  2185 Feb  2 01:21 README.md
-rw-r--r--    1 jeffreyqiu  staff   248 Feb  2 01:21 Rakefile
drwxr-xr-x    9 jeffreyqiu  staff   306 Feb  2 01:21 app
drwxr-xr-x    5 jeffreyqiu  staff   170 Feb  2 01:21 bin
drwxr-xr-x   13 jeffreyqiu  staff   442 Feb  2 01:21 config
-rw-r--r--    1 jeffreyqiu  staff   513 Feb  2 01:21 config.ru
drwxr-xr-x    3 jeffreyqiu  staff   102 Feb  2 01:21 db
-rw-r--r--    1 jeffreyqiu  staff   316 Feb  2 01:21 docker-compose.yml
drwxr-xr-x    5 jeffreyqiu  staff   170 Feb  2 01:21 features
drwxr-xr-x    5 jeffreyqiu  staff   170 Feb  2 01:21 lib
drwxr-xr-x    4 jeffreyqiu  staff   136 Feb  2 02:14 log
drwxr-xr-x  289 jeffreyqiu  staff  9826 Feb  2 02:07 node_modules
-rw-r--r--    1 jeffreyqiu  staff  1093 Feb  2 01:21 package.json
-rw-r--r--    1 jeffreyqiu  staff    30 Feb  2 01:21 procfile
drwxr-xr-x    5 jeffreyqiu  staff   170 Feb  2 01:21 project
drwxr-xr-x   13 jeffreyqiu  staff   442 Feb  2 01:21 public
drwxr-xr-x    3 jeffreyqiu  staff   102 Feb  2 01:21 script
drwxr-xr-x    7 jeffreyqiu  staff   238 Feb  2 01:21 spec
-rwxr-xr-x    1 jeffreyqiu  staff   160 Feb  2 01:21 start.sh
drwxr-xr-x    3 jeffreyqiu  staff   102 Feb  2 02:14 tmp
drwxr-xr-x    3 jeffreyqiu  staff   102 Feb  2 01:21 vendor
Jeffreys-MacBook-Pro:scribeAPI jeffreyqiu$ mongod
2017-02-02T02:17:38.707-0800 I CONTROL  [initandlisten] MongoDB starting : pid=11907 port=27017 dbpath=/data/db 64-bit host=Jeffreys-MacBook-Pro.local
2017-02-02T02:17:38.707-0800 I CONTROL  [initandlisten] db version v3.4.1
2017-02-02T02:17:38.707-0800 I CONTROL  [initandlisten] git version: 5e103c4f5583e2566a45d740225dc250baacfbd7
2017-02-02T02:17:38.707-0800 I CONTROL  [initandlisten] OpenSSL version: OpenSSL 1.0.2k  26 Jan 2017
2017-02-02T02:17:38.707-0800 I CONTROL  [initandlisten] allocator: system
2017-02-02T02:17:38.707-0800 I CONTROL  [initandlisten] modules: none
2017-02-02T02:17:38.707-0800 I CONTROL  [initandlisten] build environment:
2017-02-02T02:17:38.707-0800 I CONTROL  [initandlisten]     distarch: x86_64
2017-02-02T02:17:38.707-0800 I CONTROL  [initandlisten]     target_arch: x86_64
2017-02-02T02:17:38.707-0800 I CONTROL  [initandlisten] options: {}
2017-02-02T02:17:38.707-0800 I STORAGE  [initandlisten] exception in initAndListen: 98 Unable to lock file: /data/db/mongod.lock Resource temporarily unavailable. Is a mongod instance already running?, terminating
2017-02-02T02:17:38.708-0800 I NETWORK  [initandlisten] shutdown: going to close listening sockets...
2017-02-02T02:17:38.708-0800 I NETWORK  [initandlisten] shutdown: going to flush diaglog...
2017-02-02T02:17:38.708-0800 I CONTROL  [initandlisten] now exiting
2017-02-02T02:17:38.708-0800 I CONTROL  [initandlisten] shutting down with code:100
Jeffreys-MacBook-Pro:scribeAPI jeffreyqiu$ clear
















Jeffreys-MacBook-Pro:scribeAPI jeffreyqiu$ ps
  PID TTY           TIME CMD
81410 ttys000    0:00.79 -bash
85556 ttys000    0:06.32 mongod
11615 ttys001    0:01.40 npm  
11804 ttys001    0:01.93 ruby /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/bin/rake project:load[CC-ing]   
85562 ttys001    0:00.79 -bash
11469 ttys002    0:00.12 -bash
11806 ttys003    0:00.13 -bash
Jeffreys-MacBook-Pro:scribeAPI jeffreyqiu$ ps -9 85556
  PID TTY           TIME CMD
85556 ttys000    0:06.32 mongod
Jeffreys-MacBook-Pro:scribeAPI jeffreyqiu$ ls -l
total 104
-rw-r--r--    1 jeffreyqiu  staff   318 Feb  2 01:21 Dockerfile
-rw-r--r--    1 jeffreyqiu  staff  1402 Feb  2 01:21 Gemfile
-rw-r--r--    1 jeffreyqiu  staff  8504 Feb  2 01:21 Gemfile.lock
-rw-r--r--    1 jeffreyqiu  staff  1105 Feb  2 01:21 LICENSE.md
-rw-r--r--    1 jeffreyqiu  staff  2185 Feb  2 01:21 README.md
-rw-r--r--    1 jeffreyqiu  staff   248 Feb  2 01:21 Rakefile
drwxr-xr-x    9 jeffreyqiu  staff   306 Feb  2 01:21 app
drwxr-xr-x    5 jeffreyqiu  staff   170 Feb  2 01:21 bin
drwxr-xr-x   13 jeffreyqiu  staff   442 Feb  2 01:21 config
-rw-r--r--    1 jeffreyqiu  staff   513 Feb  2 01:21 config.ru
drwxr-xr-x    3 jeffreyqiu  staff   102 Feb  2 01:21 db
-rw-r--r--    1 jeffreyqiu  staff   316 Feb  2 01:21 docker-compose.yml
drwxr-xr-x    5 jeffreyqiu  staff   170 Feb  2 01:21 features
drwxr-xr-x    5 jeffreyqiu  staff   170 Feb  2 01:21 lib
drwxr-xr-x    4 jeffreyqiu  staff   136 Feb  2 02:14 log
drwxr-xr-x  289 jeffreyqiu  staff  9826 Feb  2 02:07 node_modules
-rw-r--r--    1 jeffreyqiu  staff  1093 Feb  2 01:21 package.json
-rw-r--r--    1 jeffreyqiu  staff    30 Feb  2 01:21 procfile
drwxr-xr-x    5 jeffreyqiu  staff   170 Feb  2 01:21 project
drwxr-xr-x   13 jeffreyqiu  staff   442 Feb  2 01:21 public
drwxr-xr-x    3 jeffreyqiu  staff   102 Feb  2 01:21 script
drwxr-xr-x    7 jeffreyqiu  staff   238 Feb  2 01:21 spec
-rwxr-xr-x    1 jeffreyqiu  staff   160 Feb  2 01:21 start.sh
drwxr-xr-x    3 jeffreyqiu  staff   102 Feb  2 02:14 tmp
drwxr-xr-x    3 jeffreyqiu  staff   102 Feb  2 01:21 vendor
Jeffreys-MacBook-Pro:scribeAPI jeffreyqiu$ ps 
  PID TTY           TIME CMD
81410 ttys000    0:00.79 -bash
85556 ttys000    0:06.32 mongod
11615 ttys001    0:01.40 npm  
11804 ttys001    0:01.93 ruby /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/bin/rake project:load[CC-ing]   
85562 ttys001    0:00.79 -bash
11469 ttys002    0:00.12 -bash
11806 ttys003    0:00.14 -bash
Jeffreys-MacBook-Pro:scribeAPI jeffreyqiu$ ps -kill 85556
ps: illegal option -- k
usage: ps [-AaCcEefhjlMmrSTvwXx] [-O fmt | -o fmt] [-G gid[,gid...]]
          [-g grp[,grp...]] [-u [uid,uid...]]
          [-p pid[,pid...]] [-t tty[,tty...]] [-U user[,user...]]
       ps [-L]
Jeffreys-MacBook-Pro:scribeAPI jeffreyqiu$ ps -k 85556
ps: illegal option -- k
usage: ps [-AaCcEefhjlMmrSTvwXx] [-O fmt | -o fmt] [-G gid[,gid...]]
          [-g grp[,grp...]] [-u [uid,uid...]]
          [-p pid[,pid...]] [-t tty[,tty...]] [-U user[,user...]]
       ps [-L]
Jeffreys-MacBook-Pro:scribeAPI jeffreyqiu$ ps -1 85556
  PID TTY           TIME CMD
    1 ??        47:47.82 /sbin/launchd
85556 ttys000    0:06.32 mongod
Jeffreys-MacBook-Pro:scribeAPI jeffreyqiu$ ls -l
total 104
-rw-r--r--    1 jeffreyqiu  staff   318 Feb  2 01:21 Dockerfile
-rw-r--r--    1 jeffreyqiu  staff  1402 Feb  2 01:21 Gemfile
-rw-r--r--    1 jeffreyqiu  staff  8504 Feb  2 01:21 Gemfile.lock
-rw-r--r--    1 jeffreyqiu  staff  1105 Feb  2 01:21 LICENSE.md
-rw-r--r--    1 jeffreyqiu  staff  2185 Feb  2 01:21 README.md
-rw-r--r--    1 jeffreyqiu  staff   248 Feb  2 01:21 Rakefile
drwxr-xr-x    9 jeffreyqiu  staff   306 Feb  2 01:21 app
drwxr-xr-x    5 jeffreyqiu  staff   170 Feb  2 01:21 bin
drwxr-xr-x   13 jeffreyqiu  staff   442 Feb  2 01:21 config
-rw-r--r--    1 jeffreyqiu  staff   513 Feb  2 01:21 config.ru
drwxr-xr-x    3 jeffreyqiu  staff   102 Feb  2 01:21 db
-rw-r--r--    1 jeffreyqiu  staff   316 Feb  2 01:21 docker-compose.yml
drwxr-xr-x    5 jeffreyqiu  staff   170 Feb  2 01:21 features
drwxr-xr-x    5 jeffreyqiu  staff   170 Feb  2 01:21 lib
drwxr-xr-x    4 jeffreyqiu  staff   136 Feb  2 02:14 log
drwxr-xr-x  289 jeffreyqiu  staff  9826 Feb  2 02:07 node_modules
-rw-r--r--    1 jeffreyqiu  staff  1093 Feb  2 01:21 package.json
-rw-r--r--    1 jeffreyqiu  staff    30 Feb  2 01:21 procfile
drwxr-xr-x    5 jeffreyqiu  staff   170 Feb  2 01:21 project
drwxr-xr-x   13 jeffreyqiu  staff   442 Feb  2 01:21 public
drwxr-xr-x    3 jeffreyqiu  staff   102 Feb  2 01:21 script
drwxr-xr-x    7 jeffreyqiu  staff   238 Feb  2 01:21 spec
-rwxr-xr-x    1 jeffreyqiu  staff   160 Feb  2 01:21 start.sh
drwxr-xr-x    3 jeffreyqiu  staff   102 Feb  2 02:14 tmp
drwxr-xr-x    3 jeffreyqiu  staff   102 Feb  2 01:21 vendor
Jeffreys-MacBook-Pro:scribeAPI jeffreyqiu$ ps
  PID TTY           TIME CMD
81410 ttys000    0:00.79 -bash
85556 ttys000    0:06.32 mongod
11615 ttys001    0:01.40 npm  
11804 ttys001    0:01.93 ruby /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/bin/rake project:load[CC-ing]   
85562 ttys001    0:00.79 -bash
11469 ttys002    0:00.12 -bash
11806 ttys003    0:00.15 -bash
Jeffreys-MacBook-Pro:scribeAPI jeffreyqiu$ clear

Jeffreys-MacBook-Pro:scribeAPI jeffreyqiu$ ls -l
total 104
-rw-r--r--    1 jeffreyqiu  staff   318 Feb  2 01:21 Dockerfile
-rw-r--r--    1 jeffreyqiu  staff  1402 Feb  2 01:21 Gemfile
-rw-r--r--    1 jeffreyqiu  staff  8504 Feb  2 01:21 Gemfile.lock
-rw-r--r--    1 jeffreyqiu  staff  1105 Feb  2 01:21 LICENSE.md
-rw-r--r--    1 jeffreyqiu  staff  2185 Feb  2 01:21 README.md
-rw-r--r--    1 jeffreyqiu  staff   248 Feb  2 01:21 Rakefile
drwxr-xr-x    9 jeffreyqiu  staff   306 Feb  2 01:21 app
drwxr-xr-x    5 jeffreyqiu  staff   170 Feb  2 01:21 bin
drwxr-xr-x   13 jeffreyqiu  staff   442 Feb  2 01:21 config
-rw-r--r--    1 jeffreyqiu  staff   513 Feb  2 01:21 config.ru
drwxr-xr-x    3 jeffreyqiu  staff   102 Feb  2 01:21 db
-rw-r--r--    1 jeffreyqiu  staff   316 Feb  2 01:21 docker-compose.yml
drwxr-xr-x    5 jeffreyqiu  staff   170 Feb  2 01:21 features
drwxr-xr-x    5 jeffreyqiu  staff   170 Feb  2 01:21 lib
drwxr-xr-x    4 jeffreyqiu  staff   136 Feb  2 02:14 log
drwxr-xr-x  289 jeffreyqiu  staff  9826 Feb  2 02:07 node_modules
-rw-r--r--    1 jeffreyqiu  staff  1093 Feb  2 01:21 package.json
-rw-r--r--    1 jeffreyqiu  staff    30 Feb  2 01:21 procfile
drwxr-xr-x    5 jeffreyqiu  staff   170 Feb  2 01:21 project
drwxr-xr-x   13 jeffreyqiu  staff   442 Feb  2 01:21 public
drwxr-xr-x    3 jeffreyqiu  staff   102 Feb  2 01:21 script
drwxr-xr-x    7 jeffreyqiu  staff   238 Feb  2 01:21 spec
-rwxr-xr-x    1 jeffreyqiu  staff   160 Feb  2 01:21 start.sh
drwxr-xr-x    3 jeffreyqiu  staff   102 Feb  2 02:14 tmp
drwxr-xr-x    3 jeffreyqiu  staff   102 Feb  2 01:21 vendor
Jeffreys-MacBook-Pro:scribeAPI jeffreyqiu$ rails s
=> Booting Puma
=> Rails 4.0.13 application starting in development on http://0.0.0.0:3000
=> Run `rails server -h` for more startup options
=> Ctrl-C to shutdown server
Init: OAUTH providers: []
Exiting
/Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/moped-2.0.4/lib/moped/cluster.rb:254:in `with_primary': Could not connect to a primary node for replica set #<Moped::Cluster:70139095805520 @seeds=[<Moped::Node resolved_address="127.0.0.1:27017">]> (Moped::Errors::ConnectionFailure)
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/moped-2.0.4/lib/moped/read_preference/primary.rb:55:in `block in with_node'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/moped-2.0.4/lib/moped/read_preference/selectable.rb:65:in `call'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/moped-2.0.4/lib/moped/read_preference/selectable.rb:65:in `with_retry'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/moped-2.0.4/lib/moped/read_preference/selectable.rb:71:in `rescue in with_retry'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/moped-2.0.4/lib/moped/read_preference/selectable.rb:64:in `with_retry'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/moped-2.0.4/lib/moped/read_preference/primary.rb:54:in `with_node'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/moped-2.0.4/lib/moped/query.rb:127:in `first'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/mongoid-4.0.2/lib/mongoid/query_cache.rb:191:in `block in first_with_cache'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/mongoid-4.0.2/lib/mongoid/query_cache.rb:135:in `with_cache'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/mongoid-4.0.2/lib/mongoid/query_cache.rb:190:in `first_with_cache'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/mongoid-4.0.2/lib/mongoid/contextual/mongo.rb:199:in `block (2 levels) in first'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/mongoid-4.0.2/lib/mongoid/contextual/mongo.rb:545:in `with_sorting'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/mongoid-4.0.2/lib/mongoid/contextual/mongo.rb:198:in `block in first'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/mongoid-4.0.2/lib/mongoid/contextual/mongo.rb:457:in `try_cache'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/mongoid-4.0.2/lib/mongoid/contextual/mongo.rb:197:in `first'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/mongoid-4.0.2/lib/mongoid/contextual.rb:20:in `first'
	from /Users/jeffreyqiu/Desktop/BuildUCLA/CC-ing/scribeAPI/app/models/project.rb:63:in `current'
	from /Users/jeffreyqiu/Desktop/BuildUCLA/CC-ing/scribeAPI/config/initializers/register_project_static_routes.rb:2:in `block in <top (required)>'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/railties-4.0.13/lib/rails/railtie/configurable.rb:24:in `class_eval'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/railties-4.0.13/lib/rails/railtie/configurable.rb:24:in `configure'
	from /Users/jeffreyqiu/Desktop/BuildUCLA/CC-ing/scribeAPI/config/initializers/register_project_static_routes.rb:1:in `<top (required)>'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/activesupport-4.0.13/lib/active_support/dependencies.rb:223:in `load'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/activesupport-4.0.13/lib/active_support/dependencies.rb:223:in `block in load'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/activesupport-4.0.13/lib/active_support/dependencies.rb:214:in `load_dependency'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/activesupport-4.0.13/lib/active_support/dependencies.rb:223:in `load'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/railties-4.0.13/lib/rails/engine.rb:609:in `block (2 levels) in <class:Engine>'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/railties-4.0.13/lib/rails/engine.rb:608:in `each'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/railties-4.0.13/lib/rails/engine.rb:608:in `block in <class:Engine>'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/railties-4.0.13/lib/rails/initializable.rb:30:in `instance_exec'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/railties-4.0.13/lib/rails/initializable.rb:30:in `run'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/railties-4.0.13/lib/rails/initializable.rb:55:in `block in run_initializers'
	from /Users/jeffreyqiu/.rvm/rubies/ruby-2.1.5/lib/ruby/2.1.0/tsort.rb:226:in `block in tsort_each'
	from /Users/jeffreyqiu/.rvm/rubies/ruby-2.1.5/lib/ruby/2.1.0/tsort.rb:348:in `block (2 levels) in each_strongly_connected_component'
	from /Users/jeffreyqiu/.rvm/rubies/ruby-2.1.5/lib/ruby/2.1.0/tsort.rb:418:in `block (2 levels) in each_strongly_connected_component_from'
	from /Users/jeffreyqiu/.rvm/rubies/ruby-2.1.5/lib/ruby/2.1.0/tsort.rb:427:in `each_strongly_connected_component_from'
	from /Users/jeffreyqiu/.rvm/rubies/ruby-2.1.5/lib/ruby/2.1.0/tsort.rb:417:in `block in each_strongly_connected_component_from'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/railties-4.0.13/lib/rails/initializable.rb:44:in `each'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/railties-4.0.13/lib/rails/initializable.rb:44:in `tsort_each_child'
	from /Users/jeffreyqiu/.rvm/rubies/ruby-2.1.5/lib/ruby/2.1.0/tsort.rb:411:in `call'
	from /Users/jeffreyqiu/.rvm/rubies/ruby-2.1.5/lib/ruby/2.1.0/tsort.rb:411:in `each_strongly_connected_component_from'
	from /Users/jeffreyqiu/.rvm/rubies/ruby-2.1.5/lib/ruby/2.1.0/tsort.rb:347:in `block in each_strongly_connected_component'
	from /Users/jeffreyqiu/.rvm/rubies/ruby-2.1.5/lib/ruby/2.1.0/tsort.rb:345:in `each'
	from /Users/jeffreyqiu/.rvm/rubies/ruby-2.1.5/lib/ruby/2.1.0/tsort.rb:345:in `call'
	from /Users/jeffreyqiu/.rvm/rubies/ruby-2.1.5/lib/ruby/2.1.0/tsort.rb:345:in `each_strongly_connected_component'
	from /Users/jeffreyqiu/.rvm/rubies/ruby-2.1.5/lib/ruby/2.1.0/tsort.rb:224:in `tsort_each'
	from /Users/jeffreyqiu/.rvm/rubies/ruby-2.1.5/lib/ruby/2.1.0/tsort.rb:205:in `tsort_each'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/railties-4.0.13/lib/rails/initializable.rb:54:in `run_initializers'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/railties-4.0.13/lib/rails/application.rb:215:in `initialize!'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/railties-4.0.13/lib/rails/railtie/configurable.rb:30:in `method_missing'
	from /Users/jeffreyqiu/Desktop/BuildUCLA/CC-ing/scribeAPI/config/environment.rb:5:in `<top (required)>'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/activesupport-4.0.13/lib/active_support/dependencies.rb:229:in `require'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/activesupport-4.0.13/lib/active_support/dependencies.rb:229:in `block in require'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/activesupport-4.0.13/lib/active_support/dependencies.rb:214:in `load_dependency'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/activesupport-4.0.13/lib/active_support/dependencies.rb:229:in `require'
	from /Users/jeffreyqiu/Desktop/BuildUCLA/CC-ing/scribeAPI/config.ru:10:in `block in <main>'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/rack-1.5.5/lib/rack/builder.rb:55:in `instance_eval'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/rack-1.5.5/lib/rack/builder.rb:55:in `initialize'
	from /Users/jeffreyqiu/Desktop/BuildUCLA/CC-ing/scribeAPI/config.ru:in `new'
	from /Users/jeffreyqiu/Desktop/BuildUCLA/CC-ing/scribeAPI/config.ru:in `<main>'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/rack-1.5.5/lib/rack/builder.rb:49:in `eval'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/rack-1.5.5/lib/rack/builder.rb:49:in `new_from_string'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/rack-1.5.5/lib/rack/builder.rb:40:in `parse_file'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/rack-1.5.5/lib/rack/server.rb:277:in `build_app_and_options_from_config'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/rack-1.5.5/lib/rack/server.rb:199:in `app'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/railties-4.0.13/lib/rails/commands/server.rb:48:in `app'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/rack-1.5.5/lib/rack/server.rb:314:in `wrapped_app'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/railties-4.0.13/lib/rails/commands/server.rb:75:in `start'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/railties-4.0.13/lib/rails/commands.rb:76:in `block in <top (required)>'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/railties-4.0.13/lib/rails/commands.rb:71:in `tap'
	from /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/railties-4.0.13/lib/rails/commands.rb:71:in `<top (required)>'
	from bin/rails:4:in `require'
	from bin/rails:4:in `<main>'
Jeffreys-MacBook-Pro:scribeAPI jeffreyqiu$ rails s
=> Booting Puma
=> Rails 4.0.13 application starting in development on http://0.0.0.0:3000
=> Run `rails server -h` for more startup options
=> Ctrl-C to shutdown server
Init: OAUTH providers: []
Puma 2.14.0 starting...
* Min threads: 0, max threads: 16
* Environment: development
* Listening on tcp://0.0.0.0:3000


Started GET "/" for 127.0.0.1 at 2017-02-02 02:20:26 -0800
Processing by HomeController#index as HTML
  Rendered home/index.html.erb within layouts/application (1.8ms)
  MOPED: 127.0.0.1:27017 COMMAND      database=admin command={:ismaster=>1} runtime: 0.5770ms
  MOPED: 127.0.0.1:27017 QUERY        database=scribe_api_development collection=projects selector={"$query"=>{"status"=>"active"}, "$orderby"=>{:_id=>1}} flags=[] limit=-1 skip=0 batch_size=nil fields=nil runtime: 0.2790ms
  MOPED: 127.0.0.1:27017 QUERY        database=scribe_api_development collection=projects selector={"$query"=>{"status"=>"active"}, "$orderby"=>{:_id=>1}} flags=[] limit=-1 skip=0 batch_size=nil fields=nil runtime: 3.7200ms
  MOPED: 127.0.0.1:27017 QUERY        database=scribe_api_development collection=projects selector={"$query"=>{"status"=>"active"}, "$orderby"=>{:_id=>1}} flags=[] limit=-1 skip=0 batch_size=nil fields=nil runtime: 0.3860ms
  MOPED: 127.0.0.1:27017 QUERY        database=scribe_api_development collection=projects selector={"$query"=>{"status"=>"active"}, "$orderby"=>{:_id=>1}} flags=[] limit=-1 skip=0 batch_size=nil fields=nil runtime: 0.5140ms
  MOPED: 127.0.0.1:27017 QUERY        database=scribe_api_development collection=projects selector={"$query"=>{"status"=>"active"}, "$orderby"=>{:_id=>1}} flags=[] limit=-1 skip=0 batch_size=nil fields=nil runtime: 0.2820ms
  MOPED: 127.0.0.1:27017 QUERY        database=scribe_api_development collection=projects selector={"$query"=>{"status"=>"active"}, "$orderby"=>{:_id=>1}} flags=[] limit=-1 skip=0 batch_size=nil fields=nil runtime: 0.2660ms
Completed 200 OK in 1290ms (Views: 1279.1ms)


Started GET "/css/styles.css" for 127.0.0.1 at 2017-02-02 02:20:27 -0800

ActionController::RoutingError (No route matches [GET] "/css/styles.css"):
  actionpack (4.0.13) lib/action_dispatch/middleware/debug_exceptions.rb:21:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  actionpack (4.0.13) lib/action_dispatch/middleware/show_exceptions.rb:30:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  railties (4.0.13) lib/rails/rack/logger.rb:38:in `call_app'
  railties (4.0.13) lib/rails/rack/logger.rb:20:in `block in call'
  activesupport (4.0.13) lib/active_support/tagged_logging.rb:68:in `block in tagged'
  activesupport (4.0.13) lib/active_support/tagged_logging.rb:26:in `tagged'
  activesupport (4.0.13) lib/active_support/tagged_logging.rb:68:in `tagged'
  railties (4.0.13) lib/rails/rack/logger.rb:20:in `call'
  quiet_assets (1.1.0) lib/quiet_assets.rb:27:in `call_with_quiet_assets'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  request_store (1.2.0) lib/request_store/middleware.rb:8:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  actionpack (4.0.13) lib/action_dispatch/middleware/request_id.rb:21:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/methodoverride.rb:21:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/runtime.rb:17:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  activesupport (4.0.13) lib/active_support/cache/strategy/local_cache.rb:83:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/lock.rb:17:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  actionpack (4.0.13) lib/action_dispatch/middleware/static.rb:84:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/sendfile.rb:112:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  railties (4.0.13) lib/rails/engine.rb:511:in `call'
  railties (4.0.13) lib/rails/application.rb:97:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/content_length.rb:14:in `call'
  puma (2.14.0) lib/puma/server.rb:541:in `handle_request'
  puma (2.14.0) lib/puma/server.rb:388:in `process_client'
  puma (2.14.0) lib/puma/server.rb:270:in `block in run'
  puma (2.14.0) lib/puma/thread_pool.rb:106:in `call'
  puma (2.14.0) lib/puma/thread_pool.rb:106:in `block in spawn_thread'


  Rendered /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/actionpack-4.0.13/lib/action_dispatch/middleware/templates/rescues/_trace.erb (1.0ms)
  Rendered /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/actionpack-4.0.13/lib/action_dispatch/middleware/templates/routes/_route.html.erb (7.1ms)
  Rendered /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/actionpack-4.0.13/lib/action_dispatch/middleware/templates/routes/_table.html.erb (5.9ms)
  Rendered /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/actionpack-4.0.13/lib/action_dispatch/middleware/templates/rescues/routing_error.erb within rescues/layout (65.8ms)


Started GET "/js/custom.js" for 127.0.0.1 at 2017-02-02 02:20:28 -0800

ActionController::RoutingError (No route matches [GET] "/js/custom.js"):
  actionpack (4.0.13) lib/action_dispatch/middleware/debug_exceptions.rb:21:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  actionpack (4.0.13) lib/action_dispatch/middleware/show_exceptions.rb:30:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  railties (4.0.13) lib/rails/rack/logger.rb:38:in `call_app'
  railties (4.0.13) lib/rails/rack/logger.rb:20:in `block in call'
  activesupport (4.0.13) lib/active_support/tagged_logging.rb:68:in `block in tagged'
  activesupport (4.0.13) lib/active_support/tagged_logging.rb:26:in `tagged'
  activesupport (4.0.13) lib/active_support/tagged_logging.rb:68:in `tagged'
  railties (4.0.13) lib/rails/rack/logger.rb:20:in `call'
  quiet_assets (1.1.0) lib/quiet_assets.rb:27:in `call_with_quiet_assets'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  request_store (1.2.0) lib/request_store/middleware.rb:8:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  actionpack (4.0.13) lib/action_dispatch/middleware/request_id.rb:21:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/methodoverride.rb:21:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/runtime.rb:17:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  activesupport (4.0.13) lib/active_support/cache/strategy/local_cache.rb:83:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/lock.rb:17:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  actionpack (4.0.13) lib/action_dispatch/middleware/static.rb:84:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/sendfile.rb:112:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  railties (4.0.13) lib/rails/engine.rb:511:in `call'
  railties (4.0.13) lib/rails/application.rb:97:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/content_length.rb:14:in `call'
  puma (2.14.0) lib/puma/server.rb:541:in `handle_request'
  puma (2.14.0) lib/puma/server.rb:388:in `process_client'
  puma (2.14.0) lib/puma/server.rb:270:in `block in run'
  puma (2.14.0) lib/puma/thread_pool.rb:106:in `call'
  puma (2.14.0) lib/puma/thread_pool.rb:106:in `block in spawn_thread'


  Rendered /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/actionpack-4.0.13/lib/action_dispatch/middleware/templates/rescues/_trace.erb (0.9ms)
  Rendered /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/actionpack-4.0.13/lib/action_dispatch/middleware/templates/routes/_route.html.erb (7.2ms)
  Rendered /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/actionpack-4.0.13/lib/action_dispatch/middleware/templates/routes/_table.html.erb (1.0ms)
  Rendered /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/actionpack-4.0.13/lib/action_dispatch/middleware/templates/rescues/routing_error.erb within rescues/layout (41.1ms)


Started GET "//projects" for 127.0.0.1 at 2017-02-02 02:20:28 -0800
Processing by ProjectsController#index as JSON
  Parameters: {"project"=>{}}
  MOPED: 127.0.0.1:27017 QUERY        database=scribe_api_development collection=projects selector={"$query"=>{"status"=>"active"}, "$orderby"=>{:_id=>1}} flags=[] limit=-1 skip=0 batch_size=nil fields=nil runtime: 0.3430ms
Completed 200 OK in 7ms (Views: 1.0ms)


Started GET "/" for 127.0.0.1 at 2017-02-02 02:21:37 -0800
Processing by HomeController#index as HTML
  Rendered home/index.html.erb within layouts/application (0.2ms)
  MOPED: 127.0.0.1:27017 COMMAND      database=admin command={:ismaster=>1} runtime: 0.3820ms
  MOPED: 127.0.0.1:27017 QUERY        database=scribe_api_development collection=projects selector={"$query"=>{"status"=>"active"}, "$orderby"=>{:_id=>1}} flags=[] limit=-1 skip=0 batch_size=nil fields=nil runtime: 0.2560ms
  MOPED: 127.0.0.1:27017 QUERY        database=scribe_api_development collection=projects selector={"$query"=>{"status"=>"active"}, "$orderby"=>{:_id=>1}} flags=[] limit=-1 skip=0 batch_size=nil fields=nil runtime: 0.2160ms
  MOPED: 127.0.0.1:27017 QUERY        database=scribe_api_development collection=projects selector={"$query"=>{"status"=>"active"}, "$orderby"=>{:_id=>1}} flags=[] limit=-1 skip=0 batch_size=nil fields=nil runtime: 0.2180ms
  MOPED: 127.0.0.1:27017 QUERY        database=scribe_api_development collection=projects selector={"$query"=>{"status"=>"active"}, "$orderby"=>{:_id=>1}} flags=[] limit=-1 skip=0 batch_size=nil fields=nil runtime: 0.2200ms
  MOPED: 127.0.0.1:27017 QUERY        database=scribe_api_development collection=projects selector={"$query"=>{"status"=>"active"}, "$orderby"=>{:_id=>1}} flags=[] limit=-1 skip=0 batch_size=nil fields=nil runtime: 0.2150ms
  MOPED: 127.0.0.1:27017 QUERY        database=scribe_api_development collection=projects selector={"$query"=>{"status"=>"active"}, "$orderby"=>{:_id=>1}} flags=[] limit=-1 skip=0 batch_size=nil fields=nil runtime: 0.2150ms
Completed 200 OK in 11ms (Views: 11.2ms)


Started GET "/css/styles.css" for 127.0.0.1 at 2017-02-02 02:21:37 -0800

ActionController::RoutingError (No route matches [GET] "/css/styles.css"):
  actionpack (4.0.13) lib/action_dispatch/middleware/debug_exceptions.rb:21:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  actionpack (4.0.13) lib/action_dispatch/middleware/show_exceptions.rb:30:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  railties (4.0.13) lib/rails/rack/logger.rb:38:in `call_app'
  railties (4.0.13) lib/rails/rack/logger.rb:20:in `block in call'
  activesupport (4.0.13) lib/active_support/tagged_logging.rb:68:in `block in tagged'
  activesupport (4.0.13) lib/active_support/tagged_logging.rb:26:in `tagged'
  activesupport (4.0.13) lib/active_support/tagged_logging.rb:68:in `tagged'
  railties (4.0.13) lib/rails/rack/logger.rb:20:in `call'
  quiet_assets (1.1.0) lib/quiet_assets.rb:27:in `call_with_quiet_assets'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  request_store (1.2.0) lib/request_store/middleware.rb:8:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  actionpack (4.0.13) lib/action_dispatch/middleware/request_id.rb:21:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/methodoverride.rb:21:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/runtime.rb:17:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  activesupport (4.0.13) lib/active_support/cache/strategy/local_cache.rb:83:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/lock.rb:17:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  actionpack (4.0.13) lib/action_dispatch/middleware/static.rb:84:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/sendfile.rb:112:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  railties (4.0.13) lib/rails/engine.rb:511:in `call'
  railties (4.0.13) lib/rails/application.rb:97:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/content_length.rb:14:in `call'
  puma (2.14.0) lib/puma/server.rb:541:in `handle_request'
  puma (2.14.0) lib/puma/server.rb:388:in `process_client'
  puma (2.14.0) lib/puma/server.rb:270:in `block in run'
  puma (2.14.0) lib/puma/thread_pool.rb:106:in `call'
  puma (2.14.0) lib/puma/thread_pool.rb:106:in `block in spawn_thread'


  Rendered /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/actionpack-4.0.13/lib/action_dispatch/middleware/templates/rescues/_trace.erb (1.0ms)
  Rendered /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/actionpack-4.0.13/lib/action_dispatch/middleware/templates/routes/_route.html.erb (7.9ms)
  Rendered /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/actionpack-4.0.13/lib/action_dispatch/middleware/templates/routes/_table.html.erb (1.1ms)
  Rendered /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/actionpack-4.0.13/lib/action_dispatch/middleware/templates/rescues/routing_error.erb within rescues/layout (80.5ms)


Started GET "/js/custom.js" for 127.0.0.1 at 2017-02-02 02:21:37 -0800

ActionController::RoutingError (No route matches [GET] "/js/custom.js"):
  actionpack (4.0.13) lib/action_dispatch/middleware/debug_exceptions.rb:21:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  actionpack (4.0.13) lib/action_dispatch/middleware/show_exceptions.rb:30:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  railties (4.0.13) lib/rails/rack/logger.rb:38:in `call_app'
  railties (4.0.13) lib/rails/rack/logger.rb:20:in `block in call'
  activesupport (4.0.13) lib/active_support/tagged_logging.rb:68:in `block in tagged'
  activesupport (4.0.13) lib/active_support/tagged_logging.rb:26:in `tagged'
  activesupport (4.0.13) lib/active_support/tagged_logging.rb:68:in `tagged'
  railties (4.0.13) lib/rails/rack/logger.rb:20:in `call'
  quiet_assets (1.1.0) lib/quiet_assets.rb:27:in `call_with_quiet_assets'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  request_store (1.2.0) lib/request_store/middleware.rb:8:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  actionpack (4.0.13) lib/action_dispatch/middleware/request_id.rb:21:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/methodoverride.rb:21:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/runtime.rb:17:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  activesupport (4.0.13) lib/active_support/cache/strategy/local_cache.rb:83:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/lock.rb:17:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  actionpack (4.0.13) lib/action_dispatch/middleware/static.rb:84:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/sendfile.rb:112:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  railties (4.0.13) lib/rails/engine.rb:511:in `call'
  railties (4.0.13) lib/rails/application.rb:97:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/content_length.rb:14:in `call'
  puma (2.14.0) lib/puma/server.rb:541:in `handle_request'
  puma (2.14.0) lib/puma/server.rb:388:in `process_client'
  puma (2.14.0) lib/puma/server.rb:270:in `block in run'
  puma (2.14.0) lib/puma/thread_pool.rb:106:in `call'
  puma (2.14.0) lib/puma/thread_pool.rb:106:in `block in spawn_thread'


  Rendered /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/actionpack-4.0.13/lib/action_dispatch/middleware/templates/rescues/_trace.erb (1.1ms)
  Rendered /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/actionpack-4.0.13/lib/action_dispatch/middleware/templates/routes/_route.html.erb (8.2ms)
  Rendered /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/actionpack-4.0.13/lib/action_dispatch/middleware/templates/routes/_table.html.erb (1.9ms)
  Rendered /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/actionpack-4.0.13/lib/action_dispatch/middleware/templates/rescues/routing_error.erb within rescues/layout (47.4ms)


Started GET "/js/custom.js" for 127.0.0.1 at 2017-02-02 02:21:37 -0800

ActionController::RoutingError (No route matches [GET] "/js/custom.js"):
  actionpack (4.0.13) lib/action_dispatch/middleware/debug_exceptions.rb:21:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  actionpack (4.0.13) lib/action_dispatch/middleware/show_exceptions.rb:30:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  railties (4.0.13) lib/rails/rack/logger.rb:38:in `call_app'
  railties (4.0.13) lib/rails/rack/logger.rb:20:in `block in call'
  activesupport (4.0.13) lib/active_support/tagged_logging.rb:68:in `block in tagged'
  activesupport (4.0.13) lib/active_support/tagged_logging.rb:26:in `tagged'
  activesupport (4.0.13) lib/active_support/tagged_logging.rb:68:in `tagged'
  railties (4.0.13) lib/rails/rack/logger.rb:20:in `call'
  quiet_assets (1.1.0) lib/quiet_assets.rb:27:in `call_with_quiet_assets'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  request_store (1.2.0) lib/request_store/middleware.rb:8:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  actionpack (4.0.13) lib/action_dispatch/middleware/request_id.rb:21:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/methodoverride.rb:21:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/runtime.rb:17:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  activesupport (4.0.13) lib/active_support/cache/strategy/local_cache.rb:83:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/lock.rb:17:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  actionpack (4.0.13) lib/action_dispatch/middleware/static.rb:84:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/sendfile.rb:112:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  railties (4.0.13) lib/rails/engine.rb:511:in `call'
  railties (4.0.13) lib/rails/application.rb:97:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/content_length.rb:14:in `call'
  puma (2.14.0) lib/puma/server.rb:541:in `handle_request'
  puma (2.14.0) lib/puma/server.rb:388:in `process_client'
  puma (2.14.0) lib/puma/server.rb:270:in `block in run'
  puma (2.14.0) lib/puma/thread_pool.rb:106:in `call'
  puma (2.14.0) lib/puma/thread_pool.rb:106:in `block in spawn_thread'


  Rendered /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/actionpack-4.0.13/lib/action_dispatch/middleware/templates/rescues/_trace.erb (1.0ms)
  Rendered /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/actionpack-4.0.13/lib/action_dispatch/middleware/templates/routes/_route.html.erb (8.0ms)
  Rendered /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/actionpack-4.0.13/lib/action_dispatch/middleware/templates/routes/_table.html.erb (0.9ms)
  Rendered /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/actionpack-4.0.13/lib/action_dispatch/middleware/templates/rescues/routing_error.erb within rescues/layout (43.8ms)


Started GET "//projects" for 127.0.0.1 at 2017-02-02 02:21:37 -0800
Processing by ProjectsController#index as JSON
  Parameters: {"project"=>{}}
  MOPED: 127.0.0.1:27017 COMMAND      database=admin command={:ismaster=>1} runtime: 0.4250ms
  MOPED: 127.0.0.1:27017 QUERY        database=scribe_api_development collection=projects selector={"$query"=>{"status"=>"active"}, "$orderby"=>{:_id=>1}} flags=[] limit=-1 skip=0 batch_size=nil fields=nil runtime: 0.4580ms
Completed 200 OK in 5ms (Views: 1.0ms)


Started GET "/" for 127.0.0.1 at 2017-02-02 02:32:06 -0800
Processing by HomeController#index as HTML
  Rendered home/index.html.erb within layouts/application (0.1ms)
  MOPED: 127.0.0.1:27017 COMMAND      database=admin command={:ismaster=>1} runtime: 0.4000ms
  MOPED: 127.0.0.1:27017 QUERY        database=scribe_api_development collection=projects selector={"$query"=>{"status"=>"active"}, "$orderby"=>{:_id=>1}} flags=[] limit=-1 skip=0 batch_size=nil fields=nil runtime: 0.2530ms
  MOPED: 127.0.0.1:27017 QUERY        database=scribe_api_development collection=projects selector={"$query"=>{"status"=>"active"}, "$orderby"=>{:_id=>1}} flags=[] limit=-1 skip=0 batch_size=nil fields=nil runtime: 0.2370ms
  MOPED: 127.0.0.1:27017 QUERY        database=scribe_api_development collection=projects selector={"$query"=>{"status"=>"active"}, "$orderby"=>{:_id=>1}} flags=[] limit=-1 skip=0 batch_size=nil fields=nil runtime: 0.2230ms
  MOPED: 127.0.0.1:27017 QUERY        database=scribe_api_development collection=projects selector={"$query"=>{"status"=>"active"}, "$orderby"=>{:_id=>1}} flags=[] limit=-1 skip=0 batch_size=nil fields=nil runtime: 0.2790ms
  MOPED: 127.0.0.1:27017 QUERY        database=scribe_api_development collection=projects selector={"$query"=>{"status"=>"active"}, "$orderby"=>{:_id=>1}} flags=[] limit=-1 skip=0 batch_size=nil fields=nil runtime: 0.2100ms
  MOPED: 127.0.0.1:27017 QUERY        database=scribe_api_development collection=projects selector={"$query"=>{"status"=>"active"}, "$orderby"=>{:_id=>1}} flags=[] limit=-1 skip=0 batch_size=nil fields=nil runtime: 0.2450ms
Completed 200 OK in 12ms (Views: 12.1ms)


Started GET "/css/styles.css" for 127.0.0.1 at 2017-02-02 02:32:06 -0800

ActionController::RoutingError (No route matches [GET] "/css/styles.css"):
  actionpack (4.0.13) lib/action_dispatch/middleware/debug_exceptions.rb:21:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  actionpack (4.0.13) lib/action_dispatch/middleware/show_exceptions.rb:30:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  railties (4.0.13) lib/rails/rack/logger.rb:38:in `call_app'
  railties (4.0.13) lib/rails/rack/logger.rb:20:in `block in call'
  activesupport (4.0.13) lib/active_support/tagged_logging.rb:68:in `block in tagged'
  activesupport (4.0.13) lib/active_support/tagged_logging.rb:26:in `tagged'
  activesupport (4.0.13) lib/active_support/tagged_logging.rb:68:in `tagged'
  railties (4.0.13) lib/rails/rack/logger.rb:20:in `call'
  quiet_assets (1.1.0) lib/quiet_assets.rb:27:in `call_with_quiet_assets'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  request_store (1.2.0) lib/request_store/middleware.rb:8:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  actionpack (4.0.13) lib/action_dispatch/middleware/request_id.rb:21:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/methodoverride.rb:21:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/runtime.rb:17:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  activesupport (4.0.13) lib/active_support/cache/strategy/local_cache.rb:83:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/lock.rb:17:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  actionpack (4.0.13) lib/action_dispatch/middleware/static.rb:84:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/sendfile.rb:112:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  railties (4.0.13) lib/rails/engine.rb:511:in `call'
  railties (4.0.13) lib/rails/application.rb:97:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/content_length.rb:14:in `call'
  puma (2.14.0) lib/puma/server.rb:541:in `handle_request'
  puma (2.14.0) lib/puma/server.rb:388:in `process_client'
  puma (2.14.0) lib/puma/server.rb:270:in `block in run'
  puma (2.14.0) lib/puma/thread_pool.rb:106:in `call'
  puma (2.14.0) lib/puma/thread_pool.rb:106:in `block in spawn_thread'


  Rendered /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/actionpack-4.0.13/lib/action_dispatch/middleware/templates/rescues/_trace.erb (1.0ms)
  Rendered /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/actionpack-4.0.13/lib/action_dispatch/middleware/templates/routes/_route.html.erb (10.7ms)
  Rendered /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/actionpack-4.0.13/lib/action_dispatch/middleware/templates/routes/_table.html.erb (1.5ms)
  Rendered /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/actionpack-4.0.13/lib/action_dispatch/middleware/templates/rescues/routing_error.erb within rescues/layout (47.5ms)


Started GET "/js/custom.js" for 127.0.0.1 at 2017-02-02 02:32:06 -0800

ActionController::RoutingError (No route matches [GET] "/js/custom.js"):
  actionpack (4.0.13) lib/action_dispatch/middleware/debug_exceptions.rb:21:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  actionpack (4.0.13) lib/action_dispatch/middleware/show_exceptions.rb:30:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  railties (4.0.13) lib/rails/rack/logger.rb:38:in `call_app'
  railties (4.0.13) lib/rails/rack/logger.rb:20:in `block in call'
  activesupport (4.0.13) lib/active_support/tagged_logging.rb:68:in `block in tagged'
  activesupport (4.0.13) lib/active_support/tagged_logging.rb:26:in `tagged'
  activesupport (4.0.13) lib/active_support/tagged_logging.rb:68:in `tagged'
  railties (4.0.13) lib/rails/rack/logger.rb:20:in `call'
  quiet_assets (1.1.0) lib/quiet_assets.rb:27:in `call_with_quiet_assets'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  request_store (1.2.0) lib/request_store/middleware.rb:8:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  actionpack (4.0.13) lib/action_dispatch/middleware/request_id.rb:21:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/methodoverride.rb:21:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/runtime.rb:17:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  activesupport (4.0.13) lib/active_support/cache/strategy/local_cache.rb:83:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/lock.rb:17:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  actionpack (4.0.13) lib/action_dispatch/middleware/static.rb:84:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/sendfile.rb:112:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  railties (4.0.13) lib/rails/engine.rb:511:in `call'
  railties (4.0.13) lib/rails/application.rb:97:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/content_length.rb:14:in `call'
  puma (2.14.0) lib/puma/server.rb:541:in `handle_request'
  puma (2.14.0) lib/puma/server.rb:388:in `process_client'
  puma (2.14.0) lib/puma/server.rb:270:in `block in run'
  puma (2.14.0) lib/puma/thread_pool.rb:106:in `call'
  puma (2.14.0) lib/puma/thread_pool.rb:106:in `block in spawn_thread'


  Rendered /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/actionpack-4.0.13/lib/action_dispatch/middleware/templates/rescues/_trace.erb (1.2ms)
  Rendered /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/actionpack-4.0.13/lib/action_dispatch/middleware/templates/routes/_route.html.erb (8.1ms)
  Rendered /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/actionpack-4.0.13/lib/action_dispatch/middleware/templates/routes/_table.html.erb (1.1ms)
  Rendered /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/actionpack-4.0.13/lib/action_dispatch/middleware/templates/rescues/routing_error.erb within rescues/layout (49.7ms)


Started GET "/js/custom.js" for 127.0.0.1 at 2017-02-02 02:32:06 -0800

ActionController::RoutingError (No route matches [GET] "/js/custom.js"):
  actionpack (4.0.13) lib/action_dispatch/middleware/debug_exceptions.rb:21:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  actionpack (4.0.13) lib/action_dispatch/middleware/show_exceptions.rb:30:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  railties (4.0.13) lib/rails/rack/logger.rb:38:in `call_app'
  railties (4.0.13) lib/rails/rack/logger.rb:20:in `block in call'
  activesupport (4.0.13) lib/active_support/tagged_logging.rb:68:in `block in tagged'
  activesupport (4.0.13) lib/active_support/tagged_logging.rb:26:in `tagged'
  activesupport (4.0.13) lib/active_support/tagged_logging.rb:68:in `tagged'
  railties (4.0.13) lib/rails/rack/logger.rb:20:in `call'
  quiet_assets (1.1.0) lib/quiet_assets.rb:27:in `call_with_quiet_assets'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  request_store (1.2.0) lib/request_store/middleware.rb:8:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  actionpack (4.0.13) lib/action_dispatch/middleware/request_id.rb:21:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/methodoverride.rb:21:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/runtime.rb:17:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  activesupport (4.0.13) lib/active_support/cache/strategy/local_cache.rb:83:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/lock.rb:17:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  actionpack (4.0.13) lib/action_dispatch/middleware/static.rb:84:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/sendfile.rb:112:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  railties (4.0.13) lib/rails/engine.rb:511:in `call'
  railties (4.0.13) lib/rails/application.rb:97:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/content_length.rb:14:in `call'
  puma (2.14.0) lib/puma/server.rb:541:in `handle_request'
  puma (2.14.0) lib/puma/server.rb:388:in `process_client'
  puma (2.14.0) lib/puma/server.rb:270:in `block in run'
  puma (2.14.0) lib/puma/thread_pool.rb:106:in `call'
  puma (2.14.0) lib/puma/thread_pool.rb:106:in `block in spawn_thread'


  Rendered /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/actionpack-4.0.13/lib/action_dispatch/middleware/templates/rescues/_trace.erb (1.1ms)
  Rendered /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/actionpack-4.0.13/lib/action_dispatch/middleware/templates/routes/_route.html.erb (7.1ms)
  Rendered /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/actionpack-4.0.13/lib/action_dispatch/middleware/templates/routes/_table.html.erb (1.0ms)
  Rendered /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/actionpack-4.0.13/lib/action_dispatch/middleware/templates/rescues/routing_error.erb within rescues/layout (41.1ms)


Started GET "//projects" for 127.0.0.1 at 2017-02-02 02:32:06 -0800
Processing by ProjectsController#index as JSON
  Parameters: {"project"=>{}}
  MOPED: 127.0.0.1:27017 COMMAND      database=admin command={:ismaster=>1} runtime: 0.4950ms
  MOPED: 127.0.0.1:27017 QUERY        database=scribe_api_development collection=projects selector={"$query"=>{"status"=>"active"}, "$orderby"=>{:_id=>1}} flags=[] limit=-1 skip=0 batch_size=nil fields=nil runtime: 0.2990ms
Completed 200 OK in 5ms (Views: 1.0ms)


Started GET "/js/custom.js" for 127.0.0.1 at 2017-02-02 02:32:25 -0800

ActionController::RoutingError (No route matches [GET] "/js/custom.js"):
  actionpack (4.0.13) lib/action_dispatch/middleware/debug_exceptions.rb:21:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  actionpack (4.0.13) lib/action_dispatch/middleware/show_exceptions.rb:30:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  railties (4.0.13) lib/rails/rack/logger.rb:38:in `call_app'
  railties (4.0.13) lib/rails/rack/logger.rb:20:in `block in call'
  activesupport (4.0.13) lib/active_support/tagged_logging.rb:68:in `block in tagged'
  activesupport (4.0.13) lib/active_support/tagged_logging.rb:26:in `tagged'
  activesupport (4.0.13) lib/active_support/tagged_logging.rb:68:in `tagged'
  railties (4.0.13) lib/rails/rack/logger.rb:20:in `call'
  quiet_assets (1.1.0) lib/quiet_assets.rb:27:in `call_with_quiet_assets'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  request_store (1.2.0) lib/request_store/middleware.rb:8:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  actionpack (4.0.13) lib/action_dispatch/middleware/request_id.rb:21:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/methodoverride.rb:21:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/runtime.rb:17:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  activesupport (4.0.13) lib/active_support/cache/strategy/local_cache.rb:83:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/lock.rb:17:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  actionpack (4.0.13) lib/action_dispatch/middleware/static.rb:84:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/sendfile.rb:112:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  railties (4.0.13) lib/rails/engine.rb:511:in `call'
  railties (4.0.13) lib/rails/application.rb:97:in `call'
  newrelic_rpm (3.13.2.302) lib/new_relic/agent/instrumentation/middleware_tracing.rb:67:in `call'
  rack (1.5.5) lib/rack/content_length.rb:14:in `call'
  puma (2.14.0) lib/puma/server.rb:541:in `handle_request'
  puma (2.14.0) lib/puma/server.rb:388:in `process_client'
  puma (2.14.0) lib/puma/server.rb:270:in `block in run'
  puma (2.14.0) lib/puma/thread_pool.rb:106:in `call'
  puma (2.14.0) lib/puma/thread_pool.rb:106:in `block in spawn_thread'


  Rendered /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/actionpack-4.0.13/lib/action_dispatch/middleware/templates/rescues/_trace.erb (1.0ms)
  Rendered /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/actionpack-4.0.13/lib/action_dispatch/middleware/templates/routes/_route.html.erb (7.6ms)
  Rendered /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/actionpack-4.0.13/lib/action_dispatch/middleware/templates/routes/_table.html.erb (1.2ms)
  Rendered /Users/jeffreyqiu/.rvm/gems/ruby-2.1.5@scribe/gems/actionpack-4.0.13/lib/action_dispatch/middleware/templates/rescues/routing_error.erb within rescues/layout (43.6ms)
ls -l
^Z
[1]+  Stopped                 rails s
Jeffreys-MacBook-Pro:scribeAPI jeffreyqiu$ clear

Jeffreys-MacBook-Pro:scribeAPI jeffreyqiu$ ls -l
total 104
-rw-r--r--    1 jeffreyqiu  staff   318 Feb  2 01:21 Dockerfile
-rw-r--r--    1 jeffreyqiu  staff  1402 Feb  2 01:21 Gemfile
-rw-r--r--    1 jeffreyqiu  staff  8504 Feb  2 01:21 Gemfile.lock
-rw-r--r--    1 jeffreyqiu  staff  1105 Feb  2 01:21 LICENSE.md
-rw-r--r--    1 jeffreyqiu  staff  2185 Feb  2 01:21 README.md
-rw-r--r--    1 jeffreyqiu  staff   248 Feb  2 01:21 Rakefile
drwxr-xr-x    9 jeffreyqiu  staff   306 Feb  2 01:21 app
drwxr-xr-x    5 jeffreyqiu  staff   170 Feb  2 01:21 bin
drwxr-xr-x   13 jeffreyqiu  staff   442 Feb  2 01:21 config
-rw-r--r--    1 jeffreyqiu  staff   513 Feb  2 01:21 config.ru
drwxr-xr-x    3 jeffreyqiu  staff   102 Feb  2 01:21 db
-rw-r--r--    1 jeffreyqiu  staff   316 Feb  2 01:21 docker-compose.yml
drwxr-xr-x    5 jeffreyqiu  staff   170 Feb  2 01:21 features
drwxr-xr-x    5 jeffreyqiu  staff   170 Feb  2 01:21 lib
drwxr-xr-x    4 jeffreyqiu  staff   136 Feb  2 02:14 log
drwxr-xr-x  289 jeffreyqiu  staff  9826 Feb  2 02:07 node_modules
-rw-r--r--    1 jeffreyqiu  staff  1093 Feb  2 01:21 package.json
-rw-r--r--    1 jeffreyqiu  staff    30 Feb  2 01:21 procfile
drwxr-xr-x    5 jeffreyqiu  staff   170 Feb  2 01:21 project
drwxr-xr-x   13 jeffreyqiu  staff   442 Feb  2 01:21 public
drwxr-xr-x    3 jeffreyqiu  staff   102 Feb  2 01:21 script
drwxr-xr-x    7 jeffreyqiu  staff   238 Feb  2 01:21 spec
-rwxr-xr-x    1 jeffreyqiu  staff   160 Feb  2 01:21 start.sh
drwxr-xr-x    7 jeffreyqiu  staff   238 Feb  2 02:19 tmp
drwxr-xr-x    3 jeffreyqiu  staff   102 Feb  2 01:21 vendor
[1]+  Killed: 9               rails s
Jeffreys-MacBook-Pro:scribeAPI jeffreyqiu$ cd ..
Jeffreys-MacBook-Pro:CC-ing jeffreyqiu$ ls -l
total 40
-rw-r--r--   1 jeffreyqiu  staff    207 Feb  2 00:52 README.md
-rw-r--r--   1 jeffreyqiu  staff  14741 Feb  2 02:29 installing-rails.txt
drwxr-xr-x   5 jeffreyqiu  staff    170 Feb  2 01:21 ocr
drwxr-xr-x  31 jeffreyqiu  staff   1054 Feb  2 02:14 scribeAPI
Jeffreys-MacBook-Pro:CC-ing jeffreyqiu$ vi installing-rails.txt




































For basic instructions and outline, refer to: https://github.com/zooniverse/scribeAPI/wiki/Setup-Mac-OSX

When on instruction #3, you may run into an error that looks something like this.

        Jeffreys-MacBook-Pro:~ jeffreyqiu$ rvm install 2.1.5
        Searching for binary rubies, this might take some time.
        Found remote file https://rubies.travis-ci.org/osx/10.12/x86_64/ruby-2.1.5.tar.bz2
        Checking requirements for osx.
        Installing requirements for osx.
        Updating system.....
        Installing required packages: openssl.
        Somehow it happened there is no executable 'openssl',
        run 'brew doctor' and make sure latest '' is installed properly.
        RVM autolibs is now configured with mode '4' =>
          'Allow RVM to use package manager if found, install missing dependencies, install package manager (only OS X).',
        please run `rvm autolibs enable` to let RVM do its job or run and read `rvm autolibs [help]`
        or visit https://rvm.io/rvm/autolibs for more information.
        Requirements installation failed with status: 12.

If so, the command "brew upgrade" should do the trick. The output is as follows:

        Jeffreys-MacBook-Pro:~ jeffreyqiu$ brew upgrade
        ==> Upgrading 2 outdated packages, with result:
        openssl 1.0.2k, unrar 5.4.5_1
        ==> Upgrading openssl
        ==> Downloading https://homebrew.bintray.com/bottles/openssl-1.0.2k.sierra.bottle.tar.gz
        ######################################################################## 100.0%
        ==> Pouring openssl-1.0.2k.sierra.bottle.tar.gz
        ==> Using the sandbox
        ==> Caveats
        A CA file has been bootstrapped using certificates from the SystemRoots
        keychain. To add additional certificates (e.g. the certificates added in
        the System keychain), place .pem files in
        /usr/local/etc/openssl/certs

        and run
        /usr/local/opt/openssl/bin/c_rehash

        This formula is keg-only, which means it was not symlinked into /usr/local.

        Apple has deprecated use of OpenSSL in favor of its own TLS and crypto libraries

        If you need to have this software first in your PATH run:
        echo 'export PATH="/usr/local/opt/openssl/bin:$PATH"' >> ~/.bash_profile

        For compilers to find this software you may need to set:
        LDFLAGS:  -L/usr/local/opt/openssl/lib
        CPPFLAGS: -I/usr/local/opt/openssl/include
        For pkg-config to find this software you may need to set:
        PKG_CONFIG_PATH: /usr/local/opt/openssl/lib/pkgconfig

        ==> Summary
        🍺  /usr/local/Cellar/openssl/1.0.2k: 1,696 files, 12M
        ==> Upgrading unrar
        ==> Downloading https://homebrew.bintray.com/bottles/unrar-5.4.5_1.sierra.bottle.tar.gz
        ######################################################################## 100.0%
        ==> Pouring unrar-5.4.5_1.sierra.bottle.tar.gz
        🍺  /usr/local/Cellar/unrar/5.4.5_1: 6 files, 499.1K

Now, when you run "rvm install ruby" it should work:
NOTE: the command "rvm install ruby" is essentially the same as "rvm install 2.1.5", as the latter
is simply installing a specific version of ruby. As of 2/1/2017 we run "rvm install 2.1.5", despite
2.1.5 not being the latest version, because we want to have everybody running the same version when
we are developing the CC-ing project.

        Searching for binary rubies, this might take some time.
        Found remote file https://rubies.travis-ci.org/osx/10.12/x86_64/ruby-2.3.3.tar.bz2
        Checking requirements for osx.
        Certificates in '/usr/local/etc/openssl/cert.pem' are already up to date.
        Requirements installation successful.
        ruby-2.3.3 - #configure
"installing-rails.txt" 272L, 14741C
