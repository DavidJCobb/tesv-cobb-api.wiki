**Last updated:** Nov 29 2018

***

CobbAPIString: "natural sort" methods should have the abDescending parameter on the end of the argument list, so it can be omitted no matter what kind of natural sort you're running.

***

Test the descending string sorts, and test the batch move/spawn/set-motion-type tasks now that they consistently use refr_ptr.

***

Create easy-to-navigate documentation. That entails writing the documentation as XML, finishing a system to "bake" static HTML pages from that XML using JS, and then actually doing that.

***

Modify our internal MCM test suite to be more suitable for end users, and get the stuff we use to generate it up onto Github. The test suite would make for a good demo.

***

Consider adding (drafts of) some features to CobbPos that use CobbAPI, so we can have something like a real-world test before we ship. Main concept is an editor for interior cell lighting and ambience.