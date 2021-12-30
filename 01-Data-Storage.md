## Semi-Permanent Storage Principle
My laptop, like many other recent laptops in the market, is only equipped with a Solid-State-Drive (SSD). There is no Hard-Disk-Drive (HDD) for permanent storage of data. Unlike an HDD, an SSD can only endure a limited number of [write/erase cycles](https://www.pcmag.com/encyclopedia/term/ssd-write-cycle) also known as [program/erase (P/E) cycle](https://www.compuram.de/blog/en/the-life-span-of-a-ssd-how-long-does-it-last-and-what-can-be-done-to-take-care/). This is because the oxide layer that traps electrons in a NAND flash memory cell will [deteriorate](https://ieeexplore.ieee.org/document/5436048/metrics#metrics) when a P/E cycle is completed. In other words, the SSD will eventually become unreliable - it will wear out and ultimately lose its ability to write data, even though there are mechanisms to prevent unsuccessful read after the SSD gone completely worn out. A few implications to ML tasks.

* SSD in general offers faster access to large-volume data compared to HDD. This is a big plus. 
* SSD is also more shock-resistant compare to a spinning disk drive. Good for a laptop to be used on a bumpy road.
* However, we should not frequently update (erase and write) data/model into an SSD. We should reduce the number of P/E cycles. If we observe this rule, we have a nice almost-permanent storage.

## Creating Temporary Storage

Wait. I have a habit of downloading programs and arxiv papers with nice graphics and making slides for conference and hundreds of revisions of manuscript. My storage demand grows linearly. How to deal with this? A solution is buy oneself a thumb drive 500 GB and make all temporary storage there. This include many default directories

* Web browser [Edge](https://support.microsoft.com/en-us/microsoft-edge/change-the-downloads-folder-location-in-microsoft-edge-4049e93b-0ef6-e44f-aca0-7d5f37a39294), including Downloads, Cookies, etc
* Email [Outlook](https://support.microsoft.com/en-us/topic/by-default-a-new-outlook-data-file-pst-is-created-in-outlook-2010-when-you-add-a-new-pop3-account-fd4c0153-bdaf-471e-0fc9-a26af6ff5f2a), including Downloads, Cache, Search results, etc
* Office [Microsoft Office](https://support.microsoft.com/en-us/office/change-save-frequency-and-where-word-autorecovery-files-are-stored-ddd81816-39ff-48f4-989e-8bf1db78b2d9#:~:text=Under%20Personal%20Settings%2C%20select%20File,then%20select%20Open%20or%20Choose.), including word/powerpoint autosave location
* [Telegram](https://www.wikihow.com/Enable-the-%22Ask-Download-Path-for-Each-File%22-Feature-on-Telegram-for-PC) Download direrctory
* Academia
* * [Pymol](https://pymolwiki.org/index.php/PYMOL_PATH), including the very huge structure you downloaded by "fetch" last night! 
* * [Zotero](https://forums.zotero.org/discussion/70081/moving-zotero-data-directory), including the data directory storing pdfs.

A nice tiny thumb drive (pinky drive!) will be [SanDisk 512GB Ultra Fit USB 3.1 Flash Drive - SDCZ430-512G-G46](https://amzn.to/3yhNuBL). This can be plugged into the USB slot 24/7. You should expect this drive to die anytime, so never store anything important there.

How about documents, slides, etc? These has to be stored somewhere safer, right? I would suggest Microsoft's cloud drive.

## Creating Symbolic Link
I also realise in Win 10, we can create [symbolic link](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/mklink). This makes life easier as we no longer need to edit pointers. 