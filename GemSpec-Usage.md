Versioneer can automatically manage the build version of a Ruby Gem.

## Features

* Modify, commit, and `rake install` Gem like normal
* Untagged VCS changes will automatically increment the Gem version and include alpha/beta notations
* No more "Bump version" or "Prepare for next release" VCS noise and hassle

**Sample Results**

| Project State | `rake build` Output |
| --- | --- |
| Start with released gem | `gem-0.1.0.gem` |
| Uncommitted changes | `gem-0.2.alpha1.gem` |
| Commit those changes | `gem-0.2.beta1.gem` |
| Modify/commit again | `gem-0.2.beta2.gem` |
| Tag commit as release | `gem-0.2.0.gem` |

## Adding Versioneer to your Gem

NOTE: **_TheGemName_** in snippets should be replaced with the [classifed](http://api.rubyonrails.org/classes/String.html#method-i-classify) name of the Gem you're building.

#### 1. Update your `gemspec` file

```
spec.version = TheGemName::VERSION      # should already be there
spec.files += ['version.lock']
spec.add_runtime_dependency 'versioneer'
```

Your `spec.version` should refer to a module constant by default.  
If it does not, try `bundle gem example` from a clean directory to generate a reference you can adapt in your project.

#### 2. Append to your `.gitignore` file

```
/version.lock
```

#### 3. Install/configure Versioneer Gem


    $ bundle install
    $ bundle binstubs versioneer
    $ ./bin/versioneer init


Edit `.versioneer.yml` to include
```
prereleases:
  - alpha
  - beta
```

Make sure everything is working

    $ ./bin/versioneer status

#### 4. Connect Versioneer to your Gem version

Edit `lib/the_gem_name/version.rb` to include

```
module TheGemName
  begin
    require 'versioneer'
    VERSION = ::Versioneer::Config.new(::File.expand_path('../../../', __FILE__))
  rescue LoadError
    VERSION = '0.0.0'
  end
end


```

#### 5. Append to your `Rakefile`

```
task :versioneer do
  system './bin/versioneer relock'
end

Rake::Task[:build].enhance [:versioneer] do
  system './bin/versioneer unlock -q'
end
```

#### Done - Next Steps

* Use `rake build` or `rake install` as normal to cut your gem.
* The Gem version will update automatically as you modify/commit changes to the source code.
* `versioneer status` will show you what the current build version is.
* Tag major/minor releases before building to cut production gems:
  * Patch-level releases can be tagged, **or alternatively...**
  * Use `ENV=production rake build` to cut a patch-level gem release without tagging