*[This page contains documentation for the SILWritingSystems branch and does not reflect the current state of the master branch.]*

The SLDR contains standard LDML information sourced from the [CLDR](http://cldr.unicode.org/) and can be retrieved with the API's below.

## SLDR REST API ##
Usage: `https://ldml.api.sil.org/ws_id?[optional parameters list]`
where `ws_id` is the IETF language tag for the writing system and the optional parameters (delimited by `&`) are as follows:

Parameter   | Description
----------- | -----------
 `inc[]`	| Repeatable parameter for what elements to include in the generated LDML. If no `inc[]` parameter is used, then all elements are included. `<identity>` will always be included so it doesn't need to be specified.
`uid`		| This parameter causes the server to return a file with the following properties: `identity/special/sil:identity/@uid` is set to the specified uid value, or auto-generated if `uid=unknown`
`revid` 	| If specified, the value for this parameters is the value of `identity/special/sil:identity/@revid`
`ext` 		| Extension for returned LDML file; default `ext=xml`

[Reference](https://docs.google.com/a/sil.org/document/d/139PIKWID-w4VFg9nYubOeulvtShwJodIISgTEQcPY8U/edit#heading=h.kkei9lhvjn0t) to the SLDR API:

### Examples ###
https://ldml.api.sil.org/en-US?uid=123456&inc[]=characters&inc[]=collations&ext=ldml 
Requests the LDML file for language English, script Latin, region US, `uid`=123456, and containing elements `<identity>`, `<characters>`, and `<collations>`.  The file will have an ".ldml" extension

https://ldml.api.sil.org/en-Latn?uid=unknown&inc[]=layout
Automatically redirected to download the LDML file for language English, script Latin, region US, with a new `uid`, and containing elements `<identity>` and `<layout>`.
 



## SIL.WritingSystems.Sldr API ##
Usage: `Sldr.GetLdmlFile(<destination>, <ietfLanguageTag>, <output filename>)`

Parameter  			| Description
------------------- | -----------
 `destination` 		| Target path to save the LDML file
 `ietfLanguageTag`	| IETF language tag for the writing system
 `filename`			| Filename returned from the SLDR

Returns a status of one of the following:
- File not found 			: LDML file not found in the SLDR or SLDR cache
- Unable to Connect to SLDR	: Unable to connect to SLDR and LDML file not found in SLDR cache
- File from SLDR			: LDML file from SLDR
- File from SLDR cache		: LDML file not found in SLDR, but in SLDR cache

### SLDR Caching Mechanism ###
To facilitate scenarios where the user is offline and unable to access the SLDR, a caching mechanism is implemented as described in this [flowchart](https://trello-attachments.s3.amazonaws.com/55002994e79c5952cc96a2e3/1256x1060/260c0c2d15ad2f00c3012fca2cdf072d/sldr_control_flow.png)
The SLDR also handles scenarios where the user already has the latest LDML file from the SLDR, or when the SLDR redirects the user to the likely language tag.
