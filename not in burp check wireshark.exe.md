```html

PS C:\Users\Acer> adb shell "rm /data/local/tmp/capture.pcap"
PS C:\Users\Acer> adb shell "/system/bin/tcpdump -i any -s 0 port 443 or port 80 -w /data/local/tmp/capture.pcap"
tcpdump: data link type LINUX_SLL2
PS C:\Users\Acer> adb pull /data/local/tmp/capture.pcap .
tcpdump: listening on any, link-type LINUX_SLL2 (Linux cooked v2), snapshot length 262144 bytes
PS C:\Users\Acer> & "C:\Program Files\Wireshark\Wireshark.exe" capture.pcap

```
