Here's an example of the format of the ISAMBARD settings file, you can copy this, put it in your home directory and modify the paths for your system.

```json
{
    "buff":{
        "default_force_field":"bude_2016v1"
    },
    "dssp":{
        "path":"/home/user/dssp/dssp-2.0.4"
    },
    "naccess":{
        "path":""
    },
    "profit":{
        "path":""
    },
    "reduce":{
        "folder":"",
        "path":""
    },
    "scwrl":{
        "path":"/home/user/scwrl4/Scwrl4",
        "rigid_rotamer_model":true
    }
}
```

Remember that you can create this file automatically by running `isambard.settings.configure()` or running `configure.py` in the ISAMBARD module folder.