# Versioneer Command-line

Command line tools are available for build automation, version pinning, etc.

They work out-of-the-box (without configuration) in any Git project, but will use a project's configuration file if present to control VCS and version bumping semantics.

## Installation

    $ gem install versioneer

## Commands

Commands reflect the current directory's VCS (Git) state.

Help is also available with `versioneer --help`

### Project Version Summary
 
```
$ versioneer
---------------------------------------------------
                              VERSIONEER GEM v0.3.6
---------------------------------------------------
Versioneer has calculated the following versions...
* Edit '.versioneer.yml' to modify project settings
* Try the --help option for additional commands
---------------------------------------------------
DEVELOPMENT -> 1.8.beta17    
 PRODUCTION -> 1.7.17    
```

### Print only the versions

```
$ versioneer print
1.8.beta17
$ ENV=production versioneer print
1.8.17
```

_Also works for `VERSIONEER_ENV`, `RAILS_ENV`, and `RACK_ENV`._

### Locking to a version

By locking your project to a specific version the file `version.lock` is created, which will prevent any queries to your VCS (Git), as well as ignoring environment selection. This is **extremely** important for deployment scenarios where your final build does not include your `.git` directory, as well as a performance boost.

```
$ ENV=production versioneer lock
+ version.lock
Version: 1.7.17

$ versioneer
DEVELOPMENT -> 1.7.17    * LOCKED
 PRODUCTION -> 1.7.17    * LOCKED

$ versioneer lock 2.0    # manually set
+ version.lock
Version: 2.0

$ versioneer unlock
- version.lock
```

It's recommended you include `versioneer lock` as part of your build process. Here's a **Docker** example:

```
RUN bundle install && bundle exec versioneer lock
ADD version.lock
```

Thus even though your final Docker image does not include your `.git` repo, your application will still have its version number. The `::Versioneer::Config(base_dir)` setup shown in the help guides knows to automatically look for `version.lock` in the same base directory used as the the VCS root.
