LanguageData is a command line application to generate LanguageDataIndex.txt which is now used by SIL.WritingSystems.LanguageLookup to search for languages.

The base data comes from the IANA subtag registry
http://www.iana.org/assignments/language-subtag-registry/language-subtag-registry

Additional language names and countries are added from the Ethnologue
https://www.ethnologue.com/codes/download-code-tables

## File format

The file LanguageDataIndex.txt is tab separated and has 6 fields

1. Language Code (BCP-47)
1. Three-letter language code (ISO 639-3)
1. Desired name for the language
1. 'M' if language is a macrolanguage otherwise '.'
1. Semi-colon separated list of names for the language
1. Semi-colon separated list of countries that it is spoken in
1. Primary country that the language is spoken in

## Updating data files in libpalaso

There is a libpalaso build configuration in TeamCity, 'LanguageData Check Continuous', that checks weekly for new data files. If there are new files then the build will turn red and fails with exit code 99.

The build configuration 'Generate and Test LanguageDataIndex' builds and tests the libpalaso master branch on linux64 using the latest language data files.

There is a script in libpalaso - build/getlanguagedata.sh

This script will get the latest files that were tested with 'Generate and Test LanguageDataIndex'. You will need to commit them manually.

libpalaso continuous builds continue to build with the language data files that are in git.