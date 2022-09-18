# Jago: Original Documentation

This area holds the documentation for the [original Jago software][jago-home] that is hosted on Sourceforge, just in case the page goes down in future.

[jago-home]: http://jagoclient.sourceforge.net/

---

# JagoClient, Version 6

JagoClient is an a SGF (Smart Go Format) and XML go game viewer to edit and store Go games, an IGS client to play on any IGS compatible Go server, a point to point go player to play against other players without any server, a GMP (Go Modem Protocol) client to play against computer Go programs.

The program has been written in Java, which means it is available on all modern platforms. JagoClient has been translated into a lot of languages. Your local language will be used automatically.

- [Features](http://jagoclient.sourceforge.net/features.html)
- [Installation](http://jagoclient.sourceforge.net/Installation.html)
- [Preview](http://jagoclient.sourceforge.net/Preview.html)
- [Documentation](http://jagoclient.sourceforge.net/Documentation/index.html)

JagoClient is freeware and open source.

The Windows version of JagoClient includes a Windows binary of GnuGo, the Go playing program. See [their webpage](http://www.gnu.org/) for more information, the source and the license.

In case of bugs or comments, contact me via my home page.


[R. Grothmann, Eichstätt, Germany](http://www.rene-grothmann.de/)

---

# Installation

### Requirements
You need a Java Runtime Environment (JRE) to use JagoClient. Furthermore, you need the JagoClient program itself.

### License
JagoClient can be used without restrictions. The program can be distributed on other web sites or software collections as long as there is a clear link to the home page of JagoClient at Sourceforge. To prevent the download of old versions, links to the Sourceforge pages should be preferred. The most recent version of JagoClient can be included in distributions of Linux or other systems.

JagoClient is open source, but taking parts of the source code in other projects requires a permission of the author. The source can be extended or modified for public projects only with the permission of the author, which will usually be granted. A modified version can only be distributed with the consent of the author. In any case, a link to the original source must be provided.

### Installation on Windows
This version contains all available languages and a GnuGo compilation for Windows. So you can start playing Go immediately. [GnuGo](http://www.gnu.org/software/gnugo/) is a an open software under GPL.

1. Download and install Java, if necessary.
2. Download and install the [self installing JagoClient version](https://sourceforge.net/projects/jagoclient/).
3. You can now start JagoClient using the icon in your start menu.

### Smallest Download

This is the Installation for Linux and other Unix systems. It also the way to go for Apple computers. HTML-Documentation is not contained here. You need a working version of Java on your computer.

Download the [Jago archive](http://jagoclient.sourceforge.net/jago.jar) (less than 2 MB)

Do not unpack this file. On Windows and on other systems, like Apple computers, you can then start Jago by double clicking jago.jar. If this does not work, you can try one of the following command lines

```
java -jar jago.jar
java -cp jago.jar Go
```

If you want to use a local viewer only, you can replace "Go" by "LocalGo".

You can use some command line arguments.

- If you want to get a dump file add -d as a parameter.
- If you want to get a log to the terminal, add -t.
- You can set the home directory for Java (where it will write go.cfg) with the -h parameter followed by a valid directory. By default, the home directory is the user home directory.
- You can set the local language for menus etc. to something else than your default using -l followed by a valid locale. E.g., to use English instead of your local language enter "-l en".
 - **en** for English
 - **de** for German
 - **it** for Italian
 - **ru** for Russian
 - **ja** for Japanese
 - **pl** for Polish
 - Each other **parameter** is interpreted as a game to load.

### Sources

The [Sources](https://sourceforge.net/projects/jagoclient/) are available under the above license. You will find a rough documentation for the source [here](http://jagoclient.sourceforge.net/Documentation/sourcedoc.html).

### Local Language Support
First of all, you can send local characters to the server. Java keeps the characters internally as UNICODE, and will send them using your local encoding. To view these characters properly, you will have to enter your local encoding in the server edit dialog. By default, your local encoding is used here. However, you can change this to 8859_1, which is a good default.

Masamitsu Junji took the effort to rewrite JagoClient to support international menus and dialogs. He also prepared a Japanese version.

All versions appear in the local language, if that language is available. The default language will be English. I maintain the German translation. Other translations are Russian, Chinese, Japanese, Polish, and Italian. However, some enhancements may not be translated yet, and will appear in English.

If the automatic display does not work, you will see only squares instead of letters. In this case, open the first menu in the first window of JagoClient, and select the last entry. You may have to do this without being able to read the menu entries. In the dialog box, enter "en". Close JagoClient and restart. You will then get an English JagoClient, which should work on all computers. In case you want to try to fix your font problem, search for the file "font.properties" in the Java directory. You may try to copy any other file "font*.properties" in this directory and overwrite "font.properties". For Windows 2000 and XP on Chinese systems, you may have to go through this procedure. It is easy to determine the right properties file by the file name.

### Translate JagoClient

To prepare your own local version, you need to do the following

1. Download the jago.jar archive (see above) and unzip it You can use any unzip program that handles long filenames.
2. Copy JagoResource.properties into JagoResource_lg.properties, where lg is your language (de for German, en for English). If you are not sure about the correct letters for your language, run JagoClient with the -dump parameter and look into the dump file.
3. Rename the help files in the same way.
4. Copy the renamed resource file and the help files into your JagoClient directory.
5. Translate the resource file and the help files.
6. The HELP_SUFFIX resource into JagoResource_lg.properties must have the value _lg (your language).
7. Send the resource to me.

---