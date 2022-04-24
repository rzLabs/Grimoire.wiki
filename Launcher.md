# About

Introduced in version 5 the launcher tab vastly simplifies many actions that can also be performed independently by other tabs *(such as the Data, RDB and Hasher tabs)* Below you can find a more detailed explanation of this tabs features.

# Quick Launching

The `Quick Launch` group of controls has replaced the clumsy `New:` drop-down that version 4 of this software used. It works as you might think by allowing you to launch tab'(s) with a single click. However some of these buttons also enable `Drag-N-Drop` functionalities.

## Data

If clicked a new `Data Utility Tab` will be created. However, if a folder containing a client *(data.000-008)* is dropped onto this button, not only will a new data tab be created but the client will be automatically loaded.

## RDB

*(coming soon...)*

## Hasher

If click a new `Hasher Utility Tab` will be created. However, if a folder containing files *(such as updates)* is dropped onto this button, not only will a new hash tab be created but the files in the provided folder will be processed according to the settings relevant to this tab.

# Quick Actions

With the ability to easily launch new tabs via `Quick Launch` comes the ability to commit several complex actions in one or two clicks. Below you will find a detailed description of the capabilities of the `Quick Actions` pads.

## Data

### New Client

When clicked this button will check the `DumpDirectory` setting of your `Config.json` if it is not blank it will assume this is your preferred directory and attempt to begin building a client from this location.

> **Note:** if the `DumpDirectory` is blank, the tool will ask you to provide a location to your desired client dump.

Otherwise, you can simply find your client dump via `Windows Explorer` and drag-n-drop the folder onto the button itself and the build process will automatically begin.

> **Note:** clients will be created in the `BuildDirectory`

### Dump Client

When clicked this button will ask the user to provide a **Rappelz** client directory. *(containing data.000-008)*

Otherwise, you can simply find your client folder via `Windows Explorer` and drag-n-drop it onto this button and the dump process will automatically begin.

> **Note:** client dumps will be created in the `BuildDirectory`

## Hasher

This pad is very simple. `Drag-N-Drop` a collection of files or a folder *(containing files)* onto it and like magic the files/folder contents will be processed according to settings relevant to the hasher.

## RDB

### To SQL

> **Note:** This functionality requires the user to have configured a `StructLink` for every rdb file you intend to save to the database!

`Drag-N-Drop` a folder *(of `.rdb` files)* or a collection of them onto the pad and like magic watch your `rdb` get exported to your database in a single click!

### To RDB

Click the button and select the `rdb` you wish to save to `.rdb`
