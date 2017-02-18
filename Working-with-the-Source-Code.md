# Introduction

The C# projects available here are currently being developed mainly on Xubuntu 16.04, based on [Mono](http://www.mono-project.com/) and using the [MonoDevelop](http://www.monodevelop.com/) IDE. Nevertheless, they can also be opened and built on Windows using Visual Studio and the .NET framework (tested recently with Visual Studio 2012 on Windows 7). As an exception, the frontend part using Gtk# 3 hasn't been tested on Windows so far (needs Gtk3 installed).

For creating the UI views' XML description files, [Glade](https://glade.gnome.org/) is recommended.

Some diagrams are being created with [Dia](http://live.gnome.org/Dia) (optional).

For all products mentioned so far, the versions from the repository of Xubuntu 16.04 are sufficient. Installing the packages monodevelop, monodevelop-nunit, monodevelop-versioncontrol, monodevelop-database, monodoc-browser, glade, and dia is recommended. The versions used here are as follows:

* Mono 4.2.1 (can be obtained with `mono --version` or `mcs --version`. More details on [Mono versioning](http://www.mono-project.com/docs/about-mono/versioning/).
* MonoDevelop 5.10
* Glade 3.18

The VHDL projects are currently being developed using Xilinx ISE 11.1 on Xubuntu 16.04 as well but Xilinx ISE 11.1 is also available for Windows.

# Dependencies

3rd party components used within the C# projects are installed from NuGet. They will be downloaded automatically as soon as you open a solution for the first time (thus, loading takes a bit longer then). These dependencies are:

* StructureMap
* SpecsFor (including NUnit, Moq, ExpectedObjects, and Should), only for unit test projects
* GtkSharp, only for the project containing the frontend views

