Settings inclusion chain. Subsequent settings always override prior settings.

```
|-- mediathread.settings or mediathread.settings_staging or mediathread.settings_production  
|   |-- mediathread.settings_shared
|   |-- ccnmtlsettings.production.common
|   |-- mediathread.deploy_specific.settings
|   |-- mediathread.local_settings
```