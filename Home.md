CoolWhip is a NuGet package aimed at making and deploying other NuGet packages easier.  

Once you've installed CoolWhip into your project it will create a nuspec file and AppVeyor configuration file.  These will work together to package your project and automatically upload it to NuGet.org.  Once setup, all you need to do to update your package on NuGet.org is create a release in GitHub.  CoolWhip will pull the version information directly from the release name and kick off a build in AppVeyor.  You have complete control over versioning your application.

[[Next | Installing CoolWhip]]
