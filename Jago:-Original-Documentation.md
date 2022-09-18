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
# Main Features

### IGS Client

- Configurable automatic login using name and password.
- Graphical user interface for game lists and user lists.
- Game status, peek (includes all moves), and observer windows.
- Game variants can be edited while observing or playing.

### Game Viewer and Editor

It can read and write the [Smart Go Format](http://jagoclient.sourceforge.net/Documentation/SGF.html) (SGF), as well as games stored in the [XML format](http://jagoclient.sourceforge.net/Documentation/xml.html).

- Hierarchical game tree with variants.
- Marks, letters and removals of stones.
- A big comment window.
- True color wooden board and shiny stones with shadows available, completely resizable.

### Point to Point Player

JagoClient has a point to point Go protocol using a TCP/IP connection allowing to play games without any server.

- Chat window.
- Accurate Timings of moves.
- Store and reload games, when the connection breaks down.
- You can create a local network of available players.

### Internationalization

JagoClient can use code pages to send local characters to the server, as well as international menus and help texts (thanks to Masamitsu Junji). Current languages are German, English, Russian, Japanese, Chinese, Korean,Polish and Italian.

### Play against a Program

JagoClient can play against programs, which support the [Go Modem Protocol](http://jagoclient.sourceforge.net/Documentation/GnuGo.html), such as GnuGo under Linux or Windows. A version of GnuGo is installed with the Windows version of Jago.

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

# Documentation

This is an overview on the JagoClient program.

JagoClient is

- an IGS/NNGS client,
- a SGF / XML game viewer, locally and as a Web applet,
- and a point to point go player (using the Internet).

Features are:

- Available on all platforms.
- On-line help.
- Game tree with variants, even for on-line games.
- Variations can be generated and entered with the mouse.
- Nice, but resizable board.
- For true color screens a wooden board with anti-aliased stones, still resizable.
- Configurable board and stone colors.
- Coordinates on request, and dynamic coordinate display.
- Big comment window.
- Sound on request, hear your opponent make a move, get a message warning.
- SGF read and write.
- XML read and write.
- Mailing games in SGF format.
- Chinese and Japanese counts.
- Automatic login to server.
- Multiple connections to IGS/NNGS servers.
- Channel chat window.
- Configurable message, information and error filters.
- Auto Reply while you are away.
- Programmable function keys, sending text to the server.
- Send fields with history.
- Connection to a go partner over the Internet.
- Possibility to build up a partner network, which publishes open partners among themselves.
- Chat window with the partner.
- Partner games with accurate timings.
- Freeware.

### The User Interface, Localization

First of all, all menu entries and dialogs are available in several languages. Most probably, Java will choose your locale automatically. If it does not, or if you want to use a different language, you can enter your locale string into the "Set Language" entry of the "Action" menu in the main window. If you cannot read this menu, select "Close and Use English". Then restart JagoClient.

If you want to translate JagoClient into your language, please contact me, unless you know enough details about Java localization.

In case, you want to fix a problem with the character display in your language, try to look for "font.properties" in the Java directory. Then copy the proper "font_XX.properties" for you locale to "font.properties" (save the file first!). Use the locale with the name XX for JagoClient. Of course, you will have to install all fonts, which are mentioned in the "font.properties" file and used by JagoClient.

JagoClient keeps the sizes and positions of the windows in a file named GO.CFG. It tries to write the file into the user directory. So you need write access to this directory. In multi-user environments, you should set up a local JagoClient directory for each user with an installation script. Then a script can start JagoClient from this directory. You need to pass the JagoClient directory as -home parameter to gain access to the help texts in this case.

Most systems allow cut and paste from text fields. In Windows, use CONTROL-C to copy text from anywhere to the clipboard and CONTROL-V to paste it into a JagoClient input field. The terminal window has a pop-up menu for cut and paste, which is accessible with the right mouse button.

The input fields, which send commands to the server, have a history. To reenter old commands press cursor up or down.

### The Main Window

The startup window is the first window you see, when you start JagoClient the normal way. It displays the go servers, your partners and some buttons. Switch between the server panel and the partners panel with the corresponding buttons.

In this window you can either connect to a go server, or connect to a partner, or open a local board. If you wish to connect to a server, you will have to edit the connection parameters (see below) and press the Connect button. The same applies to partner games. To open a local board, choose the corresponding menu item.

To setup your server connection, press the Edit or Add button. A dialog appears, where you have to enter the following items:

- Connection name: This is the name, that should appear in the connections list.
- Server: The internet name of the server. Right now, there are two server available (see below).
- Port: The port the server is watching (see below).
- User name: The name your are using on the server. If you want a guest account follow the instructions of your server. On NNGS, you will have to choose a weird name, unlikely to exist already. On IGS, choose guest.
- Password: Your login password for the server. If you leave this open, you will be prompted for the password every time. You may enter a space for guest accounts.
- Move mode: Do not choose anything else than move, unless you know what you are doing.
- Encoding: This will display your local character encoding. If your server uses the same encoding, leave it as it is. You will then be able to send and receive local characters (Kanji and such) from your server. Java uses Unicode internally and has to know, how to translate this to the outside world. My setting is 8859_1 or Cp1252. If you encounter problems (loosing connection with exception message), try adding a ! before the code page, or try using ASCII or !ASCII.

Here are the internet names (addresses) and the ports of several servers.

- `igs.joyjoy.net 6969`
- `nngs.cosmic.org 9696`
- `wing.gr.jp 1515`
- `lgs.hinet.net 9696`

There may be more servers already configured in JagoClient. To setup your partner connection, press the Edit or Add button in the lower half. You will have to enter

- Your partners internet address.
- Your partners port (should be 6970)
- The state of the partner connection (silent, private, local or public)

Your partner needs to _start the server_ with the corresponding menu item. To connect, press the Connect button in the lower half. Enjoy your chat and game! A started server waits for request on the specific port. Do not change the port from the default 6970. You can do so, but need an agreement with your partners, who want to connect with you.

You need to set you server port, but should use 6970. Furthermore, you should give your server a unique name, which describes yourself to others, maybe including your playing strength.

If you start a public server, JagoClient will publish this to all your partner connections, which have a state other than "silent". These servers will again push your server start to other connected servers, unless they have a state "private". A "local" state means that the partners may publish your server start to connected servers, but these may not further publish it. This is the meaning of the partners state flag.

Furthermore, any server which has received your server start will send back a list of open servers known to him. He will of obey the rules of privacy mentioned above.

Using this feature, you can build up a smaller or larger network of open servers.

The main window is also used to set some options. You can e.g.

- choose weather you want a special send field to send comments to your opponent, or Kibitz,
- turn on sound,
- edit the filter for messages, information and errors,
- edit the function key texts.
- edit the fonts.

These options are explained in the on-line help.

### Connecting through a Telnet Session

Sometimes a firewall allows you to do telnet to a machine outside the firewall. If this is the case, you can use a telnet session to connect to the internet go servers.

To do this, enter port 23 (Telnet port), and the machines name in the "add connection" dialog. This allows you to connect to your machine via a primitive telnet session. You can then use a telnet command on that machine to connect to the internet go server, such as "telnet igs.nuri.net 6969". Local encoding is not available in this case.

### The Terminal Window

This window pops up for each connection. You could open multiple connections, if this makes you happy. The windows displays a large text area for server output, a command line for the input and some buttons.

The internet Go servers are located on some remote machine. Each client or telnet connection talks to this server via an internet port. The conversation is asynchronous. So you can send commands while the server is sending data.

In this client, received output is printed to the terminal window after it has been filtered. You will not see moves of your opponent in this window. Rather these moves are sent directly to your game board. Some messages even display in a separate window to catch your attention. You can switch this behavior off with a menu entry, or you can filter certain messages or warnings from popping up.

On the other hand, all input goes to the server almost un-filtered. Some commands are filtered to avoid strange behavior. However, for these commands you should use the buttons in the terminal window or in the games window.

If you are _playing a game_, moves will be sent to the server from the game board directly. You can also talk to your opponent or kibitz from the game board. However, this can also be done by typing into the input line of the terminal window or the extra send line in the board window.

You can save all information in the output window to a file with the corresponding menu entry.

Finally, closing this window will abort your IGS or partner connection and close all playing boards.

### Partner Connections

With this window, you are connected to a go partner somewhere in the world. To send chat to him, enter the text in the text field below the output window.

To start a game, press game and enter the parameters, then press the Request button. If your partner accepts the game, a board will show up and you can enter moves.

Playing the game is similar to playing over the IGS/NNGS. But timings are more accurate, since only the time is counted while you were thinking. Also, there is no sever to count the result for you. So you have to end the game with the corresponding menu item, remove all prisoners and use the menu entry to count the result. Again, the result will obey the Chinese rules. To convert to Japanese rules is easy. You will have to subtract the handicap stones minus one from the black score, and add an additional point to the white score, if black did the last move. Furthermore, some Seki positions are treated differently.

Note, that your partner has to agree upon the end of the game.

You can request and undo of your partner. This will undo your partner's move and your own and will add 30 seconds of extra time to your partner. The partner can decline the undo.

### Board Window

This window contains the following elements:

- the menu
- the board itself
- an information label
- a label displaying the field coordinates under the cursor
- the undo button
- the movement buttons
- variation buttons
- a send button, if it is not a local board
- a comment window
- an optional extra send field to send commands to the server
- an optional timer field, if the timer is not in the window title bar
- an optional big timer with color warnings for low time

### The Menu

The file menu lets you empty the board, save it to disk or load a game form disk. Emptying and loading are enabled only for local boards. The same applies to changing the board size, which is done automatically for internet games. The format to store games is the Smart Go Format (SGF), which is also accepted by many other programs.

The settings menu lets you choose, if you play, who is to play, or if you do special things. You can set marks to empty places and stones, or set the letters a,b,c... You can even remove stones from the board. Setting up a handicap is done by placing black stones to the board and choosing the "White to play" button. There is also an option to remove all marks. Note that handicaps are automatically done from the IGS server, if white enters the handicap command.

Note, that while playing a game over the internet, the server controls the move. So your move is not valid until it is confirmed by the server. This only applies to the main variation. In side variations, you can do whatever you want.

The score command is used to finish the game. Refer to the help about playing a game for more information.

### The Board

The board displays the current situation. Marks are displayed in blue and letters in yellow. The last move is emphasized by a white rectangle. Variations are marked by green dots (refer to the help about variations).

You may use a nice looking wooden board and computer created stones, which are anti-aliased to look smoother. If you do so, you will experience some delay, when changing the board size. But from my viewpoint it is worth the waiting.

Below the board, you see a label, displaying information about the expected action. It will also show, if you are in the main variation by a star (*), and if you are at the end of the main variation by a double star (**). Beside it, you see the coordinates under your mouse cursor.

### The Buttons

The undo button works differently over the net and locally. Over the net and at the end of the main variation, it will send the undo command. This command is used to undo the move of the opponent and may only be used, if it is your turn. Elsewhere, this button removes the last move.

The direction buttons are used to go up and down in the variation. The variation buttons are used to switch between variations. The V button will go upwards to the first move of the current variation. The * button will go upwards to the main variation and the ** button will jump to the end of the main variation.

The send button is used on non-local board to send commands to the server quickly. Furthermore, it has abbreviations to talk to your opponent (via the say command) and to kibitz to the game.

### Comment Window

This text area lets you add comments to your game. Some comments are added by the server automatically.

Note that comments are reformatted before display. They are stored in paragraphs separated by a single empty line.

### Keyboard Shortcuts

You can use keyboard shortcuts to edit the board. You will find a list on-line. Note, that the board must have the keyboard focus to be able to read the keyboard. The board will get the keyboard focus, every time you click into or closely beside it.

### The Game Tree

Games are stored as trees. Each node of the tree can have many children. Going down from the root node and taking the first child every time is the main variation. All other variations are considered side variations.

You create a variation to the current move by clicking to an alternative position for this move while holding down the SHIFT key. This kind of variation can be seen easily on the board by the green dots. You can switch to any of these variation by clicking on it and holding down the CONTROL key.

The numbering starts with one in each variation.

On non-local boards, some actions may be blocked for the main variation, because it is assumed to be controlled by the server. Moves at the end of the main variations may be sent to the server instead of the board. The server sets the move later.

### Playing Games

To play a game, you simply click on the current board position. If you are playing over the internet, the move will first be sent to the server until it appears on your board.

Setting the handicap is done in different ways for local and non-local games. In local games, you set the black stones and choose "White to play" to start the game. In internet games, you use the handicap command. Send

```
handicap 6
```

to the server for a six stone handicap. The server will set the handicap stones on your board.

You can use the pass command in local and non-local games.

During the game, you may create and inspect variations (see the section about variations). Use the ** button to get back to the current game position.

Finishing the game is different for local and non-local games again.

To finish a local game use the "Remove groups" menu item to remove prisoners and then the "Score" item to get the final score. This score will use the Chinese rules. To convert to Japanese rules is easy. You will have to subtract the handicap stones minus one from the black score, and add an additional point to the white score, if black did the last move. Furthermore, some seki positions are treated differently.

To finish a non-local game, pass. If your opponent passes two, you will get a message from the server. Choose "Remove groups" from the menu and remove all dead groups. These removals will be sent to the server. After removing all dead stones, choose "Score". This will score locally, and send the done command to the server. The server will do its own scoring and notify you of the result.

### Teaching Games

You can use the teach command either to start a teaching game of your own, or to replay a stored game. Enter

```
help teach
```

to get information on this command. If you replay a saved game with this command, you can tell the server to send the next move with the second icon from the left (or send ">" on the command line). Both types of games will be adjourned, whenever you close the game window.

### Using Sound

You can switch on sound, if you like. This will send a message to you, when

- You have switched messages off, but a message comes in.
- You are investigating a variation and your opponent sets a stone.
- You place a stone, which is not yet confirmed by the server.

You have two sets of sound. The Beeps Only menu entry gives you shorter sounds.

There have been reports about problems with sound. I experience problems myself sometimes. Since the sound interface for applications is not documented, I cannot fix these problems.

### GnuGo

You can use JagoClient to play against any program, which supports the Go Modem Protocol (GMP).

You use the GMP menu entry in the main window to play against a computer. Enter the path to the executable of the go playing program followed by other parameters the program needs. See below for details about GnuGo. Then try to establish a connection.

If the path contains blanks, you have to enclose it into double quotes "".

An example is the free GnuGo program. For detailed information, see the [homepage of GnuGo development](http://www.gnu.org/software/gnugo/devel.html). You can find the sources to this project there, as well as other useful information. GnuGo is under the GPL. Please refer to the development site for details about this license.

On Windows, JagoClient installs with a version of GnuGo and you can start to play immediately.