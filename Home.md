# Interface Builder vs programmatic building of iOS UI for Xamarin

## The Taster
Wouldn’t it be nice if you could auto layout an iOS app just like this?

            var Details = ProfileBorder.AddContainer ("Details", UIColor.White);
            var Photo = ProfileBorder.AddContainer ("Photo", UIColor.White);
            ProfileBorder.AddConstraint ("V:|-[Details]-|");
            ProfileBorder.AddConstraint ("V:|-[Photo]-(>=8)-|");
            ProfileBorder.AddConstraint ("H:|-[Details]-(>=8)-[Photo]-|");  

No clutter - just the views and the constraints
## The Why

These are the two approaches to building the iOS visual components of a cross platform Xamarin Android and Touch (iOS) application.

For the Android visuals the path is clear – the axml files are:
* 	easily editable
* 	human readable
* 	easy to review changes made by team members in SourceTree and Stash
* 	easy to merge in Tortoise Git 
* 	easy to add mvxbind directives in a very readable way

However for iOS the seemingly equivalent xib (pronounced nib) files are:
* 	not editable
* 	not human readable
* 	not easy to review changes
* 	not easy to merge
* 	not easy to review autolayout constraints
* 	not easy to add mvvmcross bindings
* 	not easy to debug – and that’s an understatement.  
* 	Inability to debug does lead to massive developer downtime.

Given this many teams (including Telstra 24*7) forbid the use of xib and story board files in iOS projects, insisting only building iOS UI using the programmatic approach.

With the introduction of the many different forma factors of device running iOS the use of Auto Layout instead of fixed layout is a must.

This AutoLayout library provides enormous productivity gains in developing programmatic Xamarin iOS User interfaces that support AutoLayout and optionally MVVMcross.  

This library does this by hiding the complex ugly bulky AutoLayout syntax provided by Apple, leaving you the developer with beautiful clean code that is easy to code, review, merge and debug.  Typical development times are cut by as much as 80% for the same UI.  

This code was developed for the Xamarin platform, but I foresee it being ported to Swift and/or Objective-C for use in pure Xcode projects.

## The How – a tutorial

Autolayout is all about constraints.  That is providing enough constraints such that each component knows where to place itself on the screen.  The visual components can reside inside a static container, a scroll view or a row of a list view.

This library hides the complexity and code noise associated with managing the names and references of the constraints.



## Layout of items
This allows us very simple syntax to layout items.   

Here we create the Root container which has two panels arranged horizontally such that one is anchored left and the other anchored right.

        var Root = AutoLayoutContentView.CreateRoot ("Root", UIColor.DarkGray, "Helvetica-Bold");`
        var Details = Root.AddContainer ("Details", UIColor.White);`
        var Photo = Root.AddContainer ("Photo", UIColor.White);`
        Root.AddConstraint ("V:|-[Details]-|");`
        Root.AddConstraint ("V:|-[Photo]-(>=8)-|");`
        Root.AddConstraint ("H:|-[Details]-(>=8)-[Photo]-|");`

Now we will add an image to one of the containers and specify its dimensions.  These dimensions can be either static or dynamic.

        Photo.AddImageCenteredX ("Picture", "Alex.jpg");`
        Photo.AddConstraint ("H:|[Picture(48)]|");`
        Photo.AddConstraint ("V:|[Picture(64)]|");`

Next we will add some labels left aligned stacked vertically.

        Details.AddLabelLeft ("Name", "Alex Eadie", UIColor.Black, 12);
        Details.AddLabelLeft ("Phone", "0456 234 154", UIColor.Blue, 12);
        Details.AddLabelLeft ("Email", "alex.eadie@themail.com", UIColor.Blue, 12);
        Details.AddConstraint ("V:|[Name]-[Phone]-[Email]-(>=8)-|");

## Scroll Views
This is easy

        var Root = AutoLayoutContentView.CreateRoot ("Root", UIColor.DarkGray, "Helvetica-Bold");
        var ScrollView = Root.AddScrollView ("ScrollView", UIColor.DarkGray);
        var button1 = ScrollView.AddButton ("Button1", "Simple Example", 
                                            UIColor.Green, UIColor.White, 6);  
        ScrollView.AddConstraint ("V:|[Button1]-(>=8)-|");
        ScrollView.AddConstraint ("H:|-4-[Button1]-(>=8)-|");

## List View 
This is supported - please see the ListExampleView.

## MvvmCross binding
The MvvmCross binding for Touch/iOS allows us to bind most properties to ViewModel attributes, the default property does not require the .From() syntax and is shown here:

        var Binding = this.CreateBindingSet<ContactView, ContactViewModel> ();
        Binding.Bind (name).To (vm => vm.Name);
        Binding.Bind (phone).To (vm => vm.Phone);
        Binding.Bind (email).To (vm => vm.Email);

## More complex Mvvmcross binding
We can wire up a callback on click/tap.

        Set.Bind (SurfingTab).For ("Tap").To (vm => vm.TabCommand).WithConversion ("CommandParameter", "Surfing");

We can change other attributes for example the background color:

        Set.Bind (SkiingTab).For (field => field.BackgroundColor).To (vm => vm.SkiingTabBackgroundColor).WithConversion ("RGBA");


# Further Reading
The Reader should be aware of the Apple documentation
[https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/AutolayoutPG/VisualFormatLanguage.html](https://developer.apple.com/library/ios/documentation/UserExperience/Conceptual/AutolayoutPG/VisualFormatLanguage.html)

Good idea to watch the WWDC AutoLayout Videos:

WWDC 2013 Session 232 Auto Layout by Example

https://www.youtube.com/watch?v=z0oA4ryCvHU

WWDC 2013 Session 228 Best Practices for Mastering Auto Layout

https://www.youtube.com/watch?v=T-jnFTBZM2g

WWDC 2013 Session 202 Introduction to Auto Layout for iOS and OS X

https://www.youtube.com/watch?v=efAV8xnH864

Tyler Fox - Adaptive Auto Layout

https://www.youtube.com/watch?v=taWaW2GzfCI

WWDC 2015 - Mysteries of Auto Layout, Part 1

https://developer.apple.com/videos/wwdc/2015/?id=218

WWDC 2015 - Mysteries of Auto Layout, Part 2

https://developer.apple.com/videos/wwdc/2015/?id=219
