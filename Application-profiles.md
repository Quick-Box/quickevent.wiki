# Application profiles

Quickbox allows to be run with selected plugins only. This can be controled by config file. Here is an example of such a file for CardReadout (only CardReadout plugin and it's dependecies will be loaded)
```json
{
	"plugins": {
		"features": ["CardReadout"]
	}
}
```

to run quickbox with this config, simply issue: 
```sh
./quickevent --config path_to_config_file
```
