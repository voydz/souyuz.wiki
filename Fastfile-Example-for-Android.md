A `fastfile` for Android could look something like this:

```ruby
# Customise this file, documentation can be found here:
# https://github.com/KrauseFx/fastlane/tree/master/docs
# vi: ft=ruby

platform :android do

  desc 'Sets the target application version or displays the current one'
  lane :version do |options|    
    # modify app version using souyuz
    app_version(options)
  end

  desc 'Deploys the app to playstore alpha track'
  lane :beta do |options|
    build(
      build_configuration: 'Distribution',
    )

    supply(
      track: 'alpha' # upload to alpha, we can promote it later
    )
  end

  desc 'Deploys the app to playstore production track'
  lane :store do |options|
    build(
      build_configuration: 'Distribution',
    )

    supply(
      track: 'production'
    )
  end

  desc 'Compiles the project'
  lane :build do |options|
    options[:build_target] ||= []
    options[:build_target] << 'Build'
 
    # this basically invokes the core souyuz build engine
    souyuz(options)
  end

end
```