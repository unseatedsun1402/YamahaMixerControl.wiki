<pre>
+----------------------+
|     Web Browser      |
| PC / Tablet / Mobile |
+----------+-----------+
           |
           | HTTP
           v
+----------------------+
| Yamaha Mixer Control |
|   Java Application   |
+----------+-----------+
           |
           | Java MIDI API
           v
+----------------------+
| Operating System     |
| MIDI Subsystem       |
+----------+-----------+
           |
           | MIDI
           v
+----------------------+
| MIDI Interface       |
| USB / DIN / Network  |
+----------+-----------+
           |
           | Yamaha SysEx / MIDI NRPN
           v
+----------------------+
| Yamaha Mixer         |
| 01V96 / *LS9* / M7CL   |
+----------------------+
</pre>

<h2>Why Use the OS MIDI Layer?</h2>

Rather than requiring dedicated hardware, Yamaha Mixer Control uses the operating system's MIDI facilities.

Benefits include:

Support for inexpensive USB-MIDI adapters
Compatibility with professional multi-port MIDI interfaces
Cross-platform operation
Easier installation and maintenance
Integration with existing MIDI workflows

This approach allows the application to run on standard computers while using readily available MIDI hardware.