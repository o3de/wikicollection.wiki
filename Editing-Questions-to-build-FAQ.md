Go ahead and edit / paste questions below along with the channel it was posted in:

```
Channel: General
Q: how do you set the asset processor to only do a certain amount of jobs?

A: The file with the minimum number of jobs and maximum number of jobs for the AssetProcessor is located at:
<engine-root>/Registry/AssetProcessorPlatformConfig.setreg

We can also override it by placing that json section in your own *.setreg file as follows

{
    "Amazon": {
        "AssetProcessor": {
            "Settings": {
                "Jobs": {
                    "minJobs": 1,
                    "maxJobs": <Change This Value>
                }
            }
        }
    }
}

Q: Is O3DE the open-source version of Lumberyard?
A: No. It's a complete rewrite with a focus on modularity - though it brings along many of the best features of Lumberyard.

Q: Why release a new engine when there's already Godot or another open source engine?
A: O3DE was built from the ground-up to be familiar to AAA developers and creatives in other industries looking to leverage a modular engine with cloud infrastructure plug-ins as part of their development workflows. The type of complete rewrite needed to achieve those goals would have been extremely disruptive to another open source project. In the end, the more open source - the better for all of us.

Q: Is XYZ feature supported?
A: You can check out the full user guide here: https://o3de.org/docs/user-guide/
If you don't see your feature listed, open up an RFC on Github to get the discussion started!

Channel: sig-platform

Q: Why is there no Linux version if O3DE is part of the Linux Foundation?
A: There is a Linux version, but we need your help to get it running on as many systems as possible. While the focus has been primarily on the O3DE Linux Server, the O3DE roadmap includes a checklist of vital Linux functionality.

Channel: sig-release

Q: Which target platforms (PS, Xbox, Switch, Mac, Linux etc.) are supported?
A: The current release is a Developer Preview and is focused on Windows PC. Future platform information will be released at a later date.

Channel: General

Q: Is there large world support in O3DE?

A: Several foundational pieces needed are available such as asset streaming and build time processing of prefabs, but out of the box there's no functionality available that ties these pieces together to support large worlds yet. 

Channel: General

Q:  Is there work going on towards large world support?

It's a feature that has been requested and on the AWS side there are several groups eager to work on parts of this such as large scale terrain, so there are definitely plans. Whether those plans will be worked on in the near future is something that the community will now drive though.

```