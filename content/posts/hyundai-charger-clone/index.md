---
title: "Cloning a Hyundai Wall Charger Card With an Android Phone"
description: "How I inspected and copied the access token from a Hyundai EV wall charger card using an Android phone and spare Mifare Ultralight tags."
date: 2025-06-27
tags: ["ev", "hack", "nfc", "hardware"]
---

Two years into EV ownership, I still have no complaints about the car. Hyundai made charging easy by including a home wall charger and a physical NFC card.

The card was also a single point of failure. My toddler decided it made an excellent teething toy, so I wanted a spare. I tried to apply the 3-2-1 backup rule to my physical charger keys.

## A card with no useful label

The card is plain white and has a barcode, but no technical specifications. Instead of paying the dealer for a replacement, I tried to clone it with an Android phone and a few off-the-shelf tags.

![card](./hyundai-charger-clone-0.webp)

[NFC Tools](https://play.google.com/store/apps/details?id=com.wakdev.wdnfc&hl=en) identified the chip as a `Mifare Ultralight` tag. That was a mixed result. The tag is common and inexpensive, but page locking or basic encryption can make simple cloning difficult.

NFC Tools can read basic NDEF records. To inspect the raw hex, I switched to [MTools](https://play.google.com/store/apps/details?id=tk.toolkeys.mtools&hl=en-US). A Flipper Zero or Proxmark3 is the professional choice, but a phone with a good NFC antenna can read Mifare Ultralight memory just fine.

![carddata](./hyundai-charger-clone-1.webp)

## Finding the part that matters

Copying a Mifare Classic card is usually straightforward: read the data, save it, and write it to a new card. Mifare Ultralight is not that simple, and the standard has many variations.

The dump was sparse. It used only 11 pages, with 4 bytes per page. A card with 20 writable pages in EEPROM can hold it.

I bought several [`Mifare Ultralight EV1`](https://www.rfidcard.com/wp-content/uploads/2025/04/RFID-Card-NXP-MIFARE-Ultralight-EV1-datasheet-AZC-ULEV1-CR80.pdf) and [`Mifare Ultralight C`](https://www.rfidcard.com/wp-content/uploads/2025/05/RFID-Card-NXP-MIFARE-Ultralight-C-datasheet-AZC-ULC-CR80.pdf) cards without advanced security features. The card contains little data, so a more expensive tag seemed unnecessary. These cards support the `RC522` specifications used by the Hyundai card.

My first attempt was a full byte-for-byte copy. It failed on both cards. I then tried several combinations of partial copies. The charger rejected all of them.

I read the hex dumps again. The charger likely was not checking for a specific card ID. It was checking an authentication token stored in user memory. Pages 0-2 hold the card's unique ID, and copying that section caused consistency errors. Instead, I kept the new card's original UID in pages 0-2 and copied only page 8 from the original card. That reproduced the key the charger expected.

![carddata-excluded](./hyundai-charger-clone-2.webp)

Only the relevant page was copied.

![carddata-cloned](./hyundai-charger-clone-3.webp)

Each new card kept its own `NTAG` identifier in the first three pages, while page 8 matched the original. This assumed that the wall charger does not use two-way encryption. If the test failed, the next step would be to work out the encryption method.

## The test

Then I tested the copy.

{{< video src="hyundai-charger-clone-4.webm" >}}
