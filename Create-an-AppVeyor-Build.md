Since we're going to use CoolWhip to create an AppVeyor build configuration, we'll first need to connect AppVeyor to the CoolWhip.Test repo.  First make sure you have a (free) account on AppVeyor.  The easiest way is to just sign in with your GitHub credentials. 
Next I'll add a new project and select my CoolWhip.Test repo and press Add
 
Now I have a CI build setup for my project.
Installing the NuGet Package
Now that I've created this amazing tool, I'll want to share it.  To do that I add the CoolWhip NuGet package

    > Install-Package CoolWhip

Let's take a look at what it adds.

[[Prev | Installing CoolWhip]]              | [[Next | Installing the NuGet Package]]
