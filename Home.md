About resync:

The only difference caused by `--resync` in code is the following:

```
	if (resync || logout) {
		log.vlog("Deleting the saved status ...");
		safeRemove(cfg.databaseFilePath);
		safeRemove(cfg.deltaLinkFilePath);
		safeRemove(cfg.uploadStateFilePath);
		if (logout) {
			safeRemove(cfg.refreshTokenFilePath);
		}
	}
```
The database and sync state are removed before sync. (Program state will be rebuilt).

What's the impact of files when you resync with local directory unchaned.
1. If you don't change any setting/configs. `--resync` is no difference with normal sync. 

2. If you change the setting, like add new skip file pattern, or add new sync file pattern. 
   The original files of unchanged part will be incremental synced. 
* Skip some items already in local. The local ones will be kept untouched.
* Skip some itmes not in local. No copy from remote to local.
* Add new items that does not exist in local. New items will be sync to local.
* Add new items that does exists in local already, depends on the last modified time of both local and remote, the latest one should win.