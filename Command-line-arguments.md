# Command line arguments

## \*.ini

This argument **MUST BE** first argument if you plan to use it.

When start, type setting file name after `prefetch.exe` to load different settings.  
If no ini provided, default is `prefetch.ini`.  
All ini should place at same folder with `prefetch.exe` see details below:

```
>prefetch.exe iexplore.ini

new QSettings(QCoreApplication::applicationDirPath() + "/" + <your value goes here>, QSettings::IniFormat);
```

Good example:

```
// Skip statup but do not change ini
>prefetch.exe -skipStartup
```

```
// Skip statup and change ini
>prefetch.exe iexplore.ini -skipStartup
```

Bad example:

```
// *.ini is not the first argument
>prefetch.exe -skipStartup iexplore.ini
```

```
// *.ini is not place at same folder with prefetch.exe
// Or called try to use path instead of file name
>prefetch.exe C:\OtherFolder\iexplore.ini
>prefetch.exe ..\OtherFolder\iexplore.ini
```

## -rocketLaunch

Start prefetch, run startup item, exit.

According to [this research](https://github.com/mhtvsSFrpHdE/prefetch/wiki/FAQ_01_Frequently-asked-questions#why-prefetch-may-accelerate-software-startup-even-at-first-time-on-cold-boot), some use case won't require to keep a background service.

## -skipStartup

Do not run startup item.

Internal command of [expiresc](https://github.com/mhtvsSFrpHdE/prefetch/wiki/Command-interface#expiresc).  
No guarantee of permanent support.

## -showMainWindow

Show main window no matter how [StartToTray](https://github.com/mhtvsSFrpHdE/prefetch/wiki/prefetch.ini#starttotray---bool) is set.

Internal command of [expiresc](https://github.com/mhtvsSFrpHdE/prefetch/wiki/Command-interface#expiresc).  
No guarantee of permanent support.

## -scanOnly

While debug and optimize scan results, it's not necessary to actually read files.
When `-scanOnly`, skip read but run regex only.

Notice that `-scanOnly` still try to open the file,  
so you can know if a file is not accessible.  
A simple test show `file.open()` without read indeed read less MB from disk than scan and read.