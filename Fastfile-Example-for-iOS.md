A `fastfile` for iOS could look something like this:

```ruby
# Customise this file, documentation can be found here:
# https://github.com/KrauseFx/fastlane/tree/master/docs
# vi: ft=ruby

platform :ios do 

  desc 'Sets the target application version or displays the current one'
  lane :version do |options|
    # modify app version using souyuz
    app_version(options)
  end

  desc 'Deploys the app to testflight'
  lane :beta do |options|
    options[:changelog] ||= '../CHANGELOG.md'

    provision(
      type: 'appstore'
    )

    build(
      build_configuration: 'Distribution', 
      build_platform: 'iPhone'
    )

    pilot(
      skip_waiting_for_build_processing: true,
      changelog: File.read(options[:changelog]), # read changelog
    )
  end

  desc 'Deploys the app to the appstore'
  lane :store do |options|
    provision(
      type: 'appstore'
    )

    build(
      build_configuration: 'Distribution', 
      build_platform: 'iPhone'
    )

    deliver
  end

  desc 'Compiles the project'
  lane :build do |options|
    options[:build_target] ||= []
    options[:build_target] << 'Build'

    # this basically invokes the core souyuz build engine
    souyuz(options)
  end

  desc 'Install provisioning profiles using match'
  lane :provision do |options|
    if Helper.is_ci?
      # CI should not do stuff in ADP
      options[:readonly] = true
    end

    # update provisioning profiles
    match(options)
  end
end
```