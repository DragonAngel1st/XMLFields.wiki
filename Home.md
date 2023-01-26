Welcome to the XMLFields wiki!

# Classes
##  ...

# Variables
## uuid (Universally unique identifiers) : String
### String of numbers and letters grouped within and separated by hyphens following the most common UUID standards. Lookup UUID on wikipedia [here](https://en.wikipedia.org/wiki/Universally_unique_identifier). Note like within this code, UUID are often used in XML fields like as unique keys in relational databases tables. For those who know how iOS cloudKit framework works, this also allows to quickly identify a parent to the current record without adding 2 way links between records. This also forces updates from child to parent making it uni-directional. (For more info on the subject see my CloudKit Swift project.
Please note that for simplicities sake, this UUID generator uses [mt19937](https://en.wikipedia.org/wiki/Mersenne_Twister) a pseudorandom number generator with uniform distribution called a [Marsenne Twister](https://en.wikipedia.org/wiki/Mersenne_Twister). To create a "real" UUID, you should use current system dates and MAC address as describe [here](https://en.wikipedia.org/wiki/Universally_unique_identifier). Also check my future projects for a complete UUID for any operating system. Also note that UUIDs are native to windows operating system and it's use is rarely used on other operating system. At the moment, I will not elaborate on other operating systems as this is not the goal of this project.

## description : String
### A short description if required on the type of xml field created

## subFields : vector\<baseXMLField\>
### A container for the XML sub fields. The sub fields are 
