# prefetch.cache.ini

See [Basic](https://github.com/mhtvsSFrpHdE/prefetch/wiki/prefetch.ini#basic) to know config syntax.

## ScanFolder - Array

Cached scan file result save at here.

- File path is split by `/`
- Key name must be continuous integer and start from `0`

Good example:
```
0=C:/Folder/1.log
1="C:/Folder/I have space in file name.ico"
2=C:/Folder/3.dll
```

Bad example:
```
// Key name is not integer
FirefoxDll1=C:/Firefox/xul.dll
```

```
// Key name is not start from 0
// Key name is not continuous
2=C:/Folder/1.log
4="C:/Folder/I have space in file name.ico"
6=C:/Folder/3.dll
```

## MetaData

### Size - Int

Array size of `ScanFolder`, notice a count is start from `1`,  
so if last file have a key as `18`, size will be `19`.