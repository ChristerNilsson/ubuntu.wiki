* Ville ej boota från hårddisken
* Jag lyckades boota KDE från USB-sticka
* Använde partitionmanager för att skapa ext4

Efter några försök hamnade jag här:

```
/dev/sda2 fat32 /boot/efi 513MB
/dev/sda3 ext4  /         232GB 
```

* Kvarvarande fel: failed to set xfermode ata2
* När jag väljer *shutdown* stängs systemet ej av.
* Uppstart 66 sekunder
