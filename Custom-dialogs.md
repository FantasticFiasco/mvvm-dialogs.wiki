== UNDER CONSTRUCTION ==

Being a framework that provides the service of opening dialogs, 


t seems that mvvm-dialogs only supports standard Window or inherited class.
We use telerik wpf controls, in which there's a window-like control named "RadWindow", it's not inherited from Window class, mvvm-dialogs can't handle it.
IMO, mvvm-dialogs should abstract the "window", you just need it to show(RadWindow also has Show/ShowDialog methods).