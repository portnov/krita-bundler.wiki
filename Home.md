# Bundle format

This section contains information about format of *.bundle files that I discovered by reverse-engineering bundle files created by Krita. The format is not officially documented, basically it is "defined by implementation".

So, bundle file is a (renamed) ZIP archive, with the following contents:

* `mimetype' file. This file should contain a string "application/x-krita-resourcebundle", without trailing newline character.
* `meta.xml' file. This file contains metainformation about bundle author, description and so on. See description below.
* `preview.png' file. Preview to show in Krita's "manage resources" dialog.
* `manifest.xml' file under META-INF/ directory. This file contains a list of bundle contents. See description below.
* Directories `brushes', 'paintoppresets', 'patterns', all optional. Each directory contains resource files of corresponding type, as in usual ~/.kde/share/apps/krita/ hierarchy. Theoretically, directory names can be different, as reference to resource file from manifest.xml contains type of resource and full path to it. But I didn't try to use other directory names yet.

## Meta.xml file

This file is, for some reason, not a valid XML file in those bundles which I tried, since it does not contain proper reference for "meta" namespace alias.

