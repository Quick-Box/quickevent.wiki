# Application profiles

Quickbox allows to be run with selected plugins only. This can be controled by profile file. Here is an example of such a file for CardReadout (only CardReadout plugin and it's dependecies will be loaded)
```json
{
	"plugins": {
		"features": ["CardReadout"]
	}
}
```

to run quickbox with this profile, simply issue: 
```sh
./quickevent --profile path_to_profile_file
```
