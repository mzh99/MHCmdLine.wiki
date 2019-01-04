MHCmdLine is a C# Class Library for processing and parsing command-line arguments.

Notes:
* Assumes a space-delimited (Windows) style command line.
* Assumes convention of dashes or similar for switches followed immediately by the associated parameter  
  ex) `/fc:\temp\OutputFolder`
* To pass spaces in an argument (long file names, for example), the entire argument must be enclosed in quotes.
* Flags are case-sensitive. (-f vs -F)
* Flags (from the command line) that don't match the accepted list are ignored.

See MHCmdLine.Tests for an example usage.

Currently targets .Net Standard 2.0 and .Net Framework 4.6.1.
To use the NuGet package, refer to: [OCSS.Util.CmdLine](https://www.nuget.org/packages/OCSS.Util.CmdLine/)