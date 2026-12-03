# Serial Console - SomeTerm

SomeTerm is a terminal program for capturing and sending data through serial ports (and TCP in the desktop version). The purpose is similar to that of TeraTerm or PuTTY or GTKTerm or Serial Monitor (Arduino), but it is far more feature-rich, similar to RealTerm.

It runs in Chrome or Edge at [https://r-panicker.github.io/SomeTerm/](https://r-panicker.github.io/SomeTerm/), with nothing to install. A [desktop version](https://github.com/r-panicker/SomeTerm/releases/latest) for Windows, macOS and Linux is also available.

If you are using FPGA locally, select **Serial**, choose the board's port (**Choose a port** → **Add port…** in the browser; the lowest numbered among the multiple ports corresponding to the board), and set the baud‐rate (**115200**) in the **Port** tab. Click **Connect**. If you see strange-looking characters on your console, your baud rate setting is likely wrong.

![](4_Serial_Console/someterm_setting1.png)

Note: Ensure that the port you are trying to connect to in SomeTerm is not selected in Vitis.

The screenshots below use the **Loopback** connection, which echoes back what is sent. It is useful for trying things out without a board.

## Few notes on the usage of SomeTerm

Sending bytes using SomeTerm: In the **Send** tab, type a number and click **Send Numbers/Send ASCII**. If you input, say 20 there and press Send Numbers, it will send 0x14. You can also enter directly as hexadecimal 0x14 and press Send Numbers.

If you enter 20 press Send ASCII, it will send two characters 0x32 and 0x30. If you enter 0x14 and press Send ASCII, it will send 4 characters 0x30, 0x78, 0x31, 0x34 :).

You can also use escape sequences (special characters) such as \\r, \\n etc. The **+CR**/**+LF** checkboxes append \\r/\\n.

![](4_Serial_Console/someterm_setting2.png)

Sending text file contents using SomeTerm: In the **Send** tab, click **Choose file…** and then **Send file** (with **Raw** selected).

![](4_Serial_Console/someterm_sendfile.png)

Capturing data into a file using SomeTerm: In the **Logging** tab, select **Raw bytes** as the format and click **Start logging**, and specify the file where you want the output to be saved. The Text and Hex formats add timestamps.

![](4_Serial_Console/someterm_logging.png)

**Explore the various features of SomeTerm** and be familiar with it.

The data can be displayed in a number of different formats, selectable from the **Display** tab.

![](4_Serial_Console/someterm_setting3.png)

You can also click on the terminal area to send what you type, similar to how it is in TeraTerm/PuTTY etc. You can enable **Local echo** in the Display tab if you like to see what you send out.

You can enable **Control characters** in the Display tab if you wish to see formatting characters such as \\n instead of having them work as intended - SomeTerm then displays \\n as [LF] (linefeed) and \\r as [CR] (carriage return).

![](4_Serial_Console/someterm_ctrlchars.png)

An editor such as Notepad++ can show you all characters in a file you are planning to send from SomeTerm, including non-printable characters such as \\r (CR-carriage return) and \\n (LF-linefeed). You can view it by going to View>Show Symbol>Show All Characters in Notepad++. When sending using the 'Send ASCII' option in SomeTerm, make sure you append \\r or \\n.
