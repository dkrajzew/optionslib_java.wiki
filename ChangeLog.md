## master
* correcting misspelled "synonyms"
* improved error reporting
* API extensions
  * OptionsCont: added public String getValueAsString(String name) for retrieving the string representation of a named option's value
  * OptionsCont: added public String getTypeName(String name) for retrieving a named option's data type name
  * OptionsCont: added bool isDefault(String name) for retrieving whether the value of an option is its default value
  * OptionsCont: added String getSection(String optionName) for retrieving the help section of an option
  * OptionsCont: added String getDescription(String optionName) for retrieving an option's help description
  * OptionsCont: added String getHelpHead() for retrieving the head of the help output
  * OptionsCont: added String getHelpTail() for retrieving the tail of the help output

## 1.0
* base
